# Istoricul Modificărilor (`CHANGELOG.md`)

Toate modificările importante ale proiectului **Aplicație de Prezență (Attendly)** sunt documentate în acest fișier.

---

## [1.2.0] — 2026-12-02

### Adăugat și actualizat
- **Publicare ca `Gheorghe-dev/aplicatie_de_prezenta`:** Metadatele din `package.json`, badge-urile CI și referințele repository-ului au fost aliniate la noul repository public.
- **Suită completă de documentație profesională în limba română:**
  - `README.md` restructurat cu badge-uri, cuprins, tabel comparativ, diagrame ASCII, ghid rapid, model de securitate și comenzi NPM.
  - `USER_GUIDE.md` — Ghid complet de utilizare zilnică pentru gazdă și participanți.
  - `DOCS.md` — Documentație tehnică completă: diagrame de flux, schemă SQLite/Prisma, referință API REST/SSE/Export, detalii OOXML `FeaturePropertyBag` și descrierea testelor.
  - `TUTORIAL.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md` și șabloanele `.github/` actualizate integral în limba română.

---

## [1.1.3] — 2026-11-30

### Adăugat
- **Check-in simplificat prin cod QR (`/attend/[token]`):** Participanții scanează codul QR și introduc doar numele, cu confirmare imediată și detecție atomică a duplicatelor.
- **Tabel live stil Excel pe gazdă (`/`):** Sincronizare în timp real prin SSE (`/api/sheets/[id]/stream`, cu fallback automat pe HTTP polling), editare inline, filtrare, adăugare manuală, ștergere rânduri, bife individuale și **Toggle All**.
- **Export nativ Excel (`.xlsx`):**
  - Export pentru o foaie (`GET /api/sheets/[id]/export`) și export multi-foaie (`GET /api/sheets/export`).
  - Injectare OpenXML Excel 365 `FeaturePropertyBag` + `xfComplement` cu păstrarea culorilor alternate pe rânduri și a valorilor booleene `TRUE`/`FALSE`.
- **Mod proiecție Fullscreen (`QRProjectionModal`):** Vizualizare de contrast înalt cu contor live și ultimele 5 înregistrări.
- **Izolare securizată a tunelului public:** `src/middleware.ts` și `src/lib/request-guard.ts` protejează API-urile gazdei și ruta `/` împotriva accesului prin Cloudflare Tunnel, iar `POST /api/tunnel` acceptă doar cereri loopback.
- **Lansator inteligent de port și binar:** `scripts/start-internet.js` detectează porturile libere (`3000..3025`), validează `cloudflared` și creează scurtături Windows prin `scripts/create-shortcuts.js`.
