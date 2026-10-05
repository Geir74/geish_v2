# E7 – Design og avveininger

## Hvor prosjektdata bor: TS-fil, ikke MDX

Blogg er filbasert MDX fordi poster er lange, prosa-tunge og skrives ofte.
Prosjekter er korte strukturerte poster – navn, én linje beskrivelse, status,
noen lenker. De endres sjelden, og de har ingen brødtekst.

Valgt: `src/content/projects.ts` som typed `as const`-array, samme mønster
som dagens slice men med egen fil og egen type. Build-time typesjekk fanger
feil felt, akkurat som `Dictionary` gjør for locale.

Avvist: MDX per prosjekt. Det ville gitt en brødtekst vi ikke vil ha –
dybden skal ligge i bloggpostene, ikke i prosjektfila. To steder å skrive
prosa om samme prosjekt er nøyaktig den dupliseringen Geir vil unngå.

Avvist: database. Ingen brukerinput, ingen mutasjon i runtime. SSG holder.

## Ingen /prosjekter/[slug]-detaljside

Cardet ER prosjektsiden. Geirs formulering: «prosjekt card med litt info,
status, kanskje et bilde, og linker til bloggposter og tråd i stua».

En detaljside per prosjekt ville trengt eget innhold å fylle den med, og da
er vi tilbake til en tredje redaksjonell flate. Lenkene fra cardet går
rett til blogg-tag-arkivet og Stua-rommet.

## Tag som koblingsnøkkel – og normaliseringen den krever

Prosjekt → bloggposter kobles på tag, ikke på eksplisitt liste. Grunn: en ny
post om utekjøkkenet skal dukke opp under prosjektet uten at prosjektfila
røres.

**Funn som må fikses:** dagens tags er inkonsistente.
- `no.ts` projects: `"#brød"`, `"#hund"`, `"#reise"`, `"#manifest"`, `"#webring"`
- bloggpost-frontmatter: `tag: hund`, `tag: liv`

Hash-prefiks er presentasjon, ikke data. Normaliseres til hash-løs lowercase
i datamodellen; hash legges på i rendring der designet vil ha den.

## Status: holder tre verdier?

`StatusBadge` har `Status = "live" | "wip" | "idea"` med en eksplisitt
designregel i koden: «Status med ord, ikke emoji. LIVE / WIP / IDÉ er kanon.»

Tre verdier passer programvare. For «alt jeg driver med» er de trangere:
et utekjøkken under bygging er WIP, men en potetavling som er høstet er
verken LIVE, WIP eller IDÉ. Et prosjekt som er lagt på is har ingen verdi.

**Åpent spørsmål til Geir (D1):** utvide `Status` med `"ferdig"` og `"pause"`,
eller tvinge alt inn i de tre som finnes? Å utvide rører design-system-
capability og den uttalte kanon-regelen, så det skal være et bevisst valg.
Forslag: utvид til fem. En portfolio over et liv trenger å kunne si at noe
er ferdig uten at det er «live».

## Stua-kobling: rom eller tråd?

Seedede rom: `geish-no`, `reik-no`, `prat`, `annet`, `blogg`. Bare to av dem
er prosjektrom. Surdeig, reise.geish.no, readme.riot og starter-kit har
ingen.

**Åpent spørsmål til Geir (D2):** tre alternativer.
1. Seed ett rom per prosjekt. Rent, men gir tomme rom – og discovery advarte
   eksplisitt mot å bygge beholdere før innhold.
2. La `stuaRoom` være valgfritt. Prosjekter uten rom viser ingen Stua-lenke.
   Minst arbeid, ingen tomme rom.
3. Prosjekter uten eget rom peker til `annet`.

Forslag: alternativ 2. Legg til rom når noen faktisk vil diskutere prosjektet.

## Bilde: valgfritt, og gjenbruk cover-pipelinen

`image` er valgfritt felt. Prosjekter uten bilde rendrer card uten – samme
tom-tilstand-mønster som homepage-spec allerede krever per seksjon.

Bilder går gjennom `tools/imgproc/webimg.js` til WebP, som bloggbilder, og
EXIF/GPS strippes. Ingen ny pipeline.

## Hva denne changen IKKE gjør

- Ingen detaljside per prosjekt.
- Ingen automatisk opprettelse av Stua-tråd per prosjekt (source_slug står
  klar til det, men det er fase 2).
- Ingen filtrering eller sortering på `/prosjekter` utover fast rekkefølge.
- Ingen endring i Stua-datamodellen.
