## 1. Kode (allerede levert)

- [x] 1.1 Kodefelt i kvitteringen med `verifyOtp({ email, token, type: "email" })` — PR #10 (`a2690ac`).
- [x] 1.2 Placeholder speiler 8-sifret kode — `07b45e6`, inne via #10.
- [x] 1.3 Redirect etter kode følger trygg `next`-sti — `be61f55` (E6).
- [x] 1.4 Inngangspunkt: kodefeltet er synlig i kvitteringen på `/logg-inn` etter utsending.

## 2. Spec

- [x] 2.1 Spec-delta for `auth` (RENAMED + MODIFIED), skåret fra levende spec.
- [x] 2.2 `openspec validate otp-kode-innlogging --strict` grønn.

## 3. Verifisering (Geir)

- [x] 3.1 Magic Link-malen inneholder `{{ .Token }}` — bekreftet indirekte: Geir logget inn med kode i august 2026 (`07b45e6` ble skrevet etter at koden faktisk kom på 8 siffer). Ikke re-verifisert via Management API 2026-12-02: access-token ga 401.
- [x] 3.2 Innlogging med kode testet live av Geir, august 2026.

## 4. Småfeil funnet under retrofit

- [ ] 4.1 Kodekommentar i `LoginForm.tsx` sier «i dag 6 siffer», mens placeholder og D2 sier 8. Rett kommentaren i en egen liten change eller ved neste berøring av fila.

## 5. Lukking

- [ ] 5.1 Merge til master.
- [ ] 5.2 `openspec archive otp-kode-innlogging --yes` på master etter merge.
