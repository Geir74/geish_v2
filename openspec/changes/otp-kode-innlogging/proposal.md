## Why

Engangskode (OTP) som fallback for magic link ble levert 2026-08-26 i PR #10
(`a2690ac`), **uten OpenSpec-change**. Den levende `auth`-speccen sier
fortsatt «Magic link er eneste innloggingsmetode» og at det ikke finnes andre
metoder — det stemmer ikke med koden som har vært i drift i over tre måneder.

Dette er en **retrofit**: speccen bringes i takt med faktisk oppførsel. Ingen
kode endres. Samme lærdom som `global-nav` (2026-09-01): en endring uten
spec-spor er usynlig for neste leser.

Oppdaget 2026-12-02 under grenopprydding: grenen `feat/otp-kode-innlogging`
så umerget ut, men innholdet var squash-merget via #10.

### Hvorfor funksjonen finnes

Jobb-PC-er har lenkeskannere som «klikker» magic-linken før brukeren rekker
det. Engangstokenet brukes da opp, og innloggingen feiler uten synlig grunn.
Koden fra samme e-post kan ikke brukes opp av en skanner.

## Beslutninger

- **D1** — OTP er en *fallback i samme e-post*, ikke en egen innloggingsmetode.
  Lenke og kode fullfører samme innlogging. (Geir, 2026-08-26, PR #10)
- **D2** — Kodefeltet håndhever ikke lengde eller format; Supabase eier formatet
  (`mailer_otp_length`, i dag 8 siffer). (Geir, 2026-08-26, `07b45e6`)
- **D3** — Retrofit som spec-only change, ingen kodeendring. (Geir, 2026-12-02)

## What Changes

- `auth`: kravet «Magic link er eneste innloggingsmetode» omdøpes og utvides
  til «E-post er eneste innloggingskanal, med magic link og engangskode».
  Forbudet mot passord og OAuth står uendret.
- `auth`: kravet for `/logg-inn`-kvitteringen beskriver kodefeltet, feilvisning
  og nullstilling ved ny utsending.

## Ikke med

- Egen OTP-only-flyt uten lenke (avvist: to flyter å vedlikeholde, ingen gevinst).
- OAuth (står fortsatt som `someday` i backlog).

## Impact

- **Berørte capabilities:** `auth` (MODIFIED/RENAMED).
- **Berørte filer:** kun `openspec/`. Ingen kode, ingen DB, ingen avhengigheter.
- **Ekstern forutsetning:** Supabase-e-postmalen for Magic Link må inneholde
  `{{ .Token }}`, ellers er kodefeltet dødt.
