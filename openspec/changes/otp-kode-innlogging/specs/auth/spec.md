# auth Specification

## RENAMED Requirements
- FROM: `### Requirement: Magic link er eneste innloggingsmetode`
- TO: `### Requirement: E-post er eneste innloggingskanal, med magic link og engangskode`

## MODIFIED Requirements

### Requirement: E-post er eneste innloggingskanal, med magic link og engangskode

Innlogging SHALL skje utelukkende via Supabase Auth magic link (OTP på e-post): brukeren oppgir e-postadresse, `signInWithOtp` sender en lenke, og lenken byttes mot en sesjon. Samme e-post SHALL også inneholde en engangskode som kan limes inn på kvitteringssiden og verifiseres med `supabase.auth.verifyOtp({ email, token, type: "email" })`. Lenke og kode er to måter å fullføre samme innlogging på, ikke to innloggingsmetoder. Det SHALL ikke finnes passordfelt, OAuth-knapper eller andre innloggingskanaler enn e-post. `shouldCreateUser` står på default — innlogging og registrering er samme flyt ("innlogget: ja/nei", ingen roller).

#### Scenario: e-post gir magic link
- **WHEN** en bruker skriver en gyldig e-postadresse på `/logg-inn` og sender skjemaet
- **THEN** kalles `supabase.auth.signInWithOtp` med adressen og `emailRedirectTo` mot `/auth/callback`, og Supabase sender en magic link til adressen

#### Scenario: ingen andre metoder eksponeres
- **WHEN** `/logg-inn` inspiseres
- **THEN** finnes ingen passordfelt og ingen OAuth-provider-knapper

#### Scenario: engangskode fullfører innlogging når lenken er brukt opp
- **WHEN** en lenkeskanner har åpnet magic-linken før brukeren, og brukeren limer inn engangskoden fra samme e-post på kvitteringssiden
- **THEN** kalles `verifyOtp` med adressen fra skjemaet og koden, sesjon opprettes, og brukeren sendes til trygg intern `next`-sti, eller `/konto` når `next` mangler eller er ugyldig

### Requirement: Innloggingsside /logg-inn med lenke-sendt-kvittering

`src/app/logg-inn/page.tsx` SHALL rendre et e-postskjema i zine-designsystemet (CSS-vars + CSS Modules, ingen nye UI-avhengigheter). Etter vellykket `signInWithOtp` SHALL skjemaet erstattes av en kvitteringstilstand som viser mottakeradressen, et felt for engangskode med egen innsendingsknapp, og en mulighet for å bruke en annen adresse. Kodefeltet SHALL bruke `inputMode="numeric"` og `autoComplete="one-time-code"`, men SHALL ikke håndheve lengde eller format — Supabase eier kodeformatet. Feil fra callbacken (`?feil=`-param) eller fra utsendingen SHALL vises som feilmelding med mulighet til å prøve igjen. En allerede innlogget bruker som besøker `/logg-inn` SHALL redirectes til `/konto`. All bruker-synlig copy SHALL hentes fra `t()` (`auth`-slice i `src/content/locales/no.ts`).

#### Scenario: kvittering etter sending
- **WHEN** skjemaet sendes med `geir@example.com` og `signInWithOtp` lykkes
- **THEN** vises en "lenke sendt"-kvittering som inkluderer `geir@example.com`, og skjemaet er ikke lenger synlig

#### Scenario: feil fra callback vises
- **WHEN** brukeren lander på `/logg-inn?feil=lenke` (utløpt/ugyldig magic link)
- **THEN** vises en feilmelding og e-postskjemaet slik at brukeren kan be om ny lenke

#### Scenario: innlogget bruker sendes videre
- **WHEN** en innlogget bruker navigerer til `/logg-inn`
- **THEN** redirectes hen til `/konto`

#### Scenario: ugyldig engangskode
- **WHEN** brukeren sender inn en feil eller utløpt kode i kvitteringen
- **THEN** vises feilmeldingen fra `auth.login.errorOtp`, kvitteringen blir stående, og brukeren kan prøve igjen eller be om ny lenke

#### Scenario: ny utsending nullstiller kodefeltet
- **WHEN** brukeren går tilbake og sender en ny lenke
- **THEN** er kodefeltet tomt og eventuell tidligere kodefeil skjult
