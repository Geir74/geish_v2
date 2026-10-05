# blog Specification

## ADDED Requirements

### Requirement: Tag-arkivrute /blogg/tag/[tag]

Ruten `/blogg/tag/[tag]` SHALL liste alle publiserte poster med den gitte
taggen, nyeste først. Ruten MUST være statisk generert for hver tag som
finnes blant postene.

Sammenligning MUST gjøres hash-løst og case-insensitivt, slik at
`/blogg/tag/brød` matcher frontmatter `tag: brød` uavhengig av om kilden
skriver `#brød` eller `Brød`.

En tag uten poster MUST gi 404, ikke en tom liste.

Ruten SHALL følge samme responsive regler som øvrige bloggruter per
`RESPONSIVE.md`.

#### Scenario: tag-arkiv lister matchende poster
- **WHEN** GET sendes til `/blogg/tag/hund` og minst én publisert post har `tag: hund`
- **THEN** responsen er 200 og inneholder tittel og lenke for hver matchende post, nyeste først

#### Scenario: ukjent tag gir 404
- **WHEN** GET sendes til `/blogg/tag/finnes-ikke`
- **THEN** responsen er 404

#### Scenario: draft-poster utelates
- **WHEN** en post med `draft: true` har den etterspurte taggen
- **THEN** posten vises ikke i arkivet

#### Scenario: hash-løs matching
- **WHEN** en tag-verdi i en kilde er skrevet `#brød` og ruten er `/blogg/tag/brød`
- **THEN** posten matcher

## MODIFIED Requirements

### Requirement: Content-API med getAllPosts, getPostBySlug, getAllSlugs

`src/content/posts.ts` SHALL eksportere tre typesikre, server-side funksjoner:

- `getAllPosts(): Promise<Post[]>` — leser alle `.mdx`-filer, validerer frontmatter, sorterer etter `published` (nyeste først), ekskluderer drafts i prod.
- `getPostBySlug(slug: string): Promise<{ post: Post; mdxSource: string } | null>` — returnerer post + rå MDX-content for kompilering, eller `null` hvis ikke funnet.
- `getAllSlugs(): Promise<string[]>` — returnerer alle non-draft slugs, brukes av `generateStaticParams`.
- `getPostsByTag(tag: string): Promise<Post[]>` — returnerer publiserte poster med matchende tag, nyeste først. Matching MUST være hash-løs og case-insensitiv.
- `getAllTags(): Promise<string[]>` — returnerer alle unike tags blant publiserte poster, hash-løst og lowercase.

`Post`-typen MUST eksporteres og inneholde alle frontmatter-felt + utledet `slug` + alltid-satt `readTimeMin`.

#### Scenario: getAllPosts returnerer sortert
- **WHEN** flere `.mdx`-filer finnes med ulike `published`-datoer
- **THEN** `getAllPosts()` returnerer arrayet sortert nyeste-først

#### Scenario: getPostBySlug returnerer null for ukjent slug
- **WHEN** `getPostBySlug("finnes-ikke")` kalles
- **THEN** returneres `null` (ikke kaster)

#### Scenario: getAllSlugs returnerer slugs for static generation
- **WHEN** `getAllSlugs()` kalles
- **THEN** returneres en `string[]` med alle non-draft post-slugs

#### Scenario: getPostsByTag filtrerer og sorterer
- **WHEN** `getPostsByTag("hund")` kalles
- **THEN** alle returnerte poster har `tag` lik `"hund"`, ingen har `draft: true`, og de er sortert nyeste først

#### Scenario: getPostsByTag matcher hash-løst
- **WHEN** en kilde oppgir taggen som `"#brød"` og `getPostsByTag("brød")` kalles
- **THEN** posten med `tag: brød` returneres

#### Scenario: getAllTags normaliserer
- **WHEN** `getAllTags()` kalles
- **THEN** ingen verdi begynner med `#`, alle er lowercase, og hver tag forekommer én gang
