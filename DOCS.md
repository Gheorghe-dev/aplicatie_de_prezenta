# 🛠 Documentație Tehnică & Referință API (`DOCS.md`)

**Aplicație de Prezență (Attendly)** este o aplicație web self-hosted pentru evidența prezenței prin cod QR, construită cu **Next.js 14 (App Router)**, **TypeScript**, **Prisma + SQLite**, **Server-Sent Events (SSE)**, **ExcelJS + JSZip** și un lansator automat cu **Cloudflare Quick Tunnel**.

---

## 📋 Cuprins

1. [Prezentare tehnică și stiva tehnologică](#1-prezentare-tehnică-și-stiva-tehnologică)
2. [Diagrame de arhitectură și flux de date](#2-diagrame-de-arhitectură-și-flux-de-date)
3. [Structura completă a proiectului](#3-structura-completă-a-proiectului)
4. [Schema bazei de date SQLite & Inițializare](#4-schema-bazei-de-date-sqlite--inițializare)
5. [Referință completă Backend & API](#5-referință-completă-backend--api)
6. [Biblioteci interne (`src/lib/`)](#6-biblioteci-interne-srclib)
7. [Interfață Frontend & gestionarea stării](#7-interfață-frontend--gestionarea-stării)
8. [Lansator, scurtături și pipeline CI](#8-lansator-scurtături-și-pipeline-ci)
9. [Securitate și teste automate](#9-securitate-și-teste-automate)

---

## 1. Prezentare tehnică și stiva tehnologică

| Strat | Tehnologie / Pachet | Versiune (`package.json`) | Rol |
| :--- | :--- | :--- | :--- |
| Framework | `next` (App Router, `standalone`) | `14.2.35` | Pagini SSR, rute API, middleware |
| Runtime UI | `react`, `react-dom` | `^18` | Componente interactive client |
| Limbaj | `typescript` | `^5` | Tipizare statică strictă (`strict: true`) |
| Stilizare | `tailwindcss`, `class-variance-authority`, `clsx`, `tailwind-merge` | `^3.4.1` | Design tokens, teme Light/Dark |
| Iconițe & Notificări | `lucide-react`, `sonner`, `next-themes` | `^1.60.0` / `^2.0.8` / `^0.4.6` | Iconițe SVG, notificări toast, temă |
| ORM & Bază de date | `prisma`, `@prisma/client` | `^5.22.0` | Persistență SQLite (`AttendanceSheet`, `Attendee`) |
| Generare QR | `qrcode` | `^1.5.4` | Coduri QR PNG base64 (`640px`, nivel `M`) |
| Export Excel | `exceljs`, `jszip` | `^4.4.0` / `^3.10.2` | Generare `.xlsx` + injectare OOXML `FeaturePropertyBag` |
| Tunel public | `cloudflared` (opțional) | — | Tunel temporar HTTPS `https://*.trycloudflare.com` |
| Testare & Lint | `jest`, `ts-jest`, `@testing-library/jest-dom`, `eslint` | `^30.5.2` | Teste automate (`3` suite, `17` teste) și lint |

---

## 2. Diagrame de arhitectură și flux de date

### 2.1 Pornire, rezolvare port și inițializare tunel

```text
Attendly.lnk / Start-Attendly.bat
  │
  ▼
scripts/start-internet.js
  ├─► ensurePrerequisites() ──► copiază .env.example -> .env; template.db -> dev.db
  ├─► resolveAttendlyPort(3000..3025)
  │     ├─ Verifică GET /api/health -> { ok: true, service: "attendly" } (reutilizează instanța activă)
  │     └─ Altfel testează bind pe 127.0.0.1 + 0.0.0.0 și alege primul port liber (ex. 3001)
  ├─► pornește serverul Next.js (PORT=<port>, DATABASE_URL=file:./dev.db)
  │     └─ Așteaptă /api/health -> deschide http://localhost:<port>
  └─► pornește cloudflared (tunnel --url http://127.0.0.1:<port>)
        └─ Extrage https://*.trycloudflare.com -> scrie .tunnel_url + POST /api/tunnel
```

### 2.2 Check-in prin QR în timp real și sincronizare SSE

```text
Telefon (/attend/[token])                    Browser Gazdă (/)
  │                                            │
  │ POST /api/attend/[token] { name }          │ EventSource /api/sheets/[id]/stream
  ▼                                            │ (trimite snapshot la fiecare 2s;
[Rate Limit + validateAttendeeName]            │  HTTP poll fallback la 3s doar când SSE e căzut)
  │                                            │
  ▼                                            ▼
Tranzacție Prisma (SQLite dev.db) ───────► mergeIncomingAttendees()
  └─ INSERT Attendee (checked=false)           ├─ Protejează operațiile în zbor (toggle/delete/bulk)
                                               ├─ Evită re-render dacă snapshot-ul e identic
                                               └─ Evidențiază și afișează toast pentru nume noi
```

### 2.3 Pipeline export Excel (`.xlsx`) cu bife native

```text
GET /api/sheets/[id]/export  (sau GET /api/sheets/export)
  │
  ▼
Workbook ExcelJS
  ├─ Câte un worksheet per foaie (nume tab unic, sanitat, max. 31 caractere)
  ├─ Rând 1 înghețat (#0F1B2D bleumarin, text alb bold) + AutoFilter A1:C1
  ├─ Coloane: A=Name (safeExcelText), B=Checked (boolean), C=Registered At
  ├─ Zebră alternativă pe rânduri (#F8FAFC) + borduri fine
  │
  ▼ Buffer .xlsx brut
Post-procesor JSZip (injectExcelCheckboxes)
  ├─ Adaugă xl/featurePropertyBag/featurePropertyBag.xml (Checkbox + XFControls + XFComplement)
  ├─ Înregistrează Override în [Content_Types].xml
  ├─ Înregistrează Relationship în xl/_rels/workbook.xml.rels
  └─ Clonează fiecare stil <xf> distinct din Coloana B în xl/styles.xml (păstrând zebra),
     atașează <xfpb:xfComplement i="0"/> și actualizează celulele B2..B(n+1)
  │
  ▼
HTTP 200 (application/vnd.openxmlformats-officedocument.spreadsheetml.sheet)
```

### 2.4 Granița de securitate pentru tunelul public

```text
Cerere HTTP primită
  │
  ├──► Gazdă / LAN local (localhost, 127.0.0.1, 192.168.x.x)
  │      ├─ GET /                 -> AttendanceApp (workspace complet gazdă)
  │      ├─ /api/sheets/**        -> Permis (gestionare foi + export Excel)
  │      ├─ /api/attendees/**     -> Permis (bife, editare, ștergere)
  │      └─ POST /api/tunnel      -> Permis DOAR dacă isLoopbackRequest() === true
  │
  └──► Tunel public Cloudflare (cf-ray / cf-connecting-ip / *.trycloudflare.com)
         ├─ GET /                 -> Redirect 307 către cel mai recent /attend/<token> deschis
         ├─ /attend/[token]       -> Permis (formular check-in)
         ├─ /api/attend/[token]   -> Permis (cu limitare de rată per IP)
         ├─ /api/health           -> Permis
         └─ /api/sheets/**, /api/attendees/**, /api/tunnel -> 403 Forbidden (src/middleware.ts)
```

---

## 3. Structura completă a proiectului

```text
aplicatie_de_prezenta/
├── .env.example                      # Șablon variabile de mediu (DATABASE_URL=file:./dev.db)
├── .eslintrc.json                    # Configurație ESLint (next/core-web-vitals + typescript)
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md             # Șablon raportare bug
│   │   └── feature_request.md        # Șablon propunere funcționalitate
│   ├── pull_request_template.md      # Listă verificare Pull Request
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI (test, lint, build)
├── .gitignore                        # Excludere artefacte locale (.env, *.db, bin/, .next/)
├── CHANGELOG.md                      # Istoricul versiunilor
├── CONTRIBUTING.md                   # Ghid de contribuție
├── DOCS.md                           # Documentația tehnică curentă
├── LICENSE                           # Licența MIT
├── README.md                         # Pagina principală a repository-ului
├── SECURITY.md                       # Politica de securitate
├── Start-Attendly.bat                # Script lansator Windows
├── TUTORIAL.md                       # Tutorial de instalare și primii pași
├── USER_GUIDE.md                     # Ghid de utilizare zilnică
├── attendly.ico                      # Iconiță aplicație pentru scurtături Windows
├── jest.config.js                    # Configurație Jest (next/jest)
├── jest.setup.js                     # Configurație inițială Jest
├── next.config.mjs                   # Output standalone + headere HTTP de securitate
├── package.json                      # Dependențe și scripturi NPM
├── postcss.config.mjs                # Plugin Tailwind CSS pentru PostCSS
├── tailwind.config.ts                # Paletă de culori, fonturi și raze CSS
├── tsconfig.json                     # Opțiuni compilator TypeScript
├── prisma/
│   ├── schema.prisma                 # Schema SQLite (AttendanceSheet, Attendee)
│   ├── seed.ts                       # Creează foaia implicită dacă baza de date e goală
│   └── template.db                   # Bază de date SQLite curată pre-inițializată
├── public/
│   └── emblem.png                    # Emblemă aplicație
├── scripts/
│   ├── create-shortcuts.js           # Generează Attendly.lnk pe Desktop și în proiect
│   └── start-internet.js             # Detector port liber, server Next.js și manager tunel
├── src/
│   ├── middleware.ts                 # Blochează API-urile gazdei peste tunelul public
│   ├── app/
│   │   ├── error.tsx                 # Error boundary global React
│   │   ├── favicon.ico               # Favicon
│   │   ├── globals.css               # Variabile CSS Light/Dark + stiluri de bază
│   │   ├── icon.png                  # Iconiță aplicație
│   │   ├── layout.tsx                # Layout rădăcină, fonturi, ThemeProvider, Toaster
│   │   ├── not-found.tsx             # Pagină 404
│   │   ├── page.tsx                  # Workspace gazdă local; redirect tunel către /attend/<token>
│   │   ├── attend/[token]/page.tsx   # Pagină mobilă de check-in
│   │   └── api/
│   │       ├── health/route.ts       # Probă identitate serviciu & stare SQLite
│   │       ├── tunnel/route.ts       # Status tunel GET & înregistrare loopback POST
│   │       ├── attend/[token]/route.ts       # Metadate foaie GET & check-in public POST
│   │       ├── attendees/[id]/route.ts       # Bifare / redenumire PATCH & ștergere DELETE
│   │       └── sheets/
│   │           ├── route.ts          # Listare/auto-creare foi GET & creare foaie POST
│   │           ├── export/route.ts   # Descărcare .xlsx multi-foaie
│   │           └── [id]/
│   │               ├── route.ts      # Detalii GET, update/checkAll PATCH, ștergere DELETE
│   │               ├── attendees/route.ts    # Adăugare manuală participant POST
│   │               ├── export/route.ts       # Descărcare .xlsx pentru o foaie
│   │               ├── qr/route.ts           # Generare PNG QR + URL-uri public/LAN GET
│   │               └── stream/route.ts       # Stream SSE actualizări live GET
│   ├── components/
│   │   ├── AttendanceApp.tsx         # Controller principal tabel live & QR
│   │   ├── QRProjectionModal.tsx     # Modal Fullscreen pentru proiector
│   │   ├── ThemeProvider.tsx         # Wrapper next-themes
│   │   ├── branding/Logo.tsx         # Emblemă și logo
│   │   ├── shell/
│   │   │   ├── NetworkStatusPill.tsx # Badge Tunel/LAN + Copy Link + Open
│   │   │   └── ThemeToggle.tsx       # Comutator temă Light/Dark
│   │   └── ui/
│   │       ├── Button.tsx            # Componentă buton cu stare de încărcare
│   │       ├── Card.tsx              # Primitive Card
│   │       └── LiveBadge.tsx         # Indicator LIVE / CLOSED
│   └── lib/
│       ├── db-init.ts                # Inițializare DDL auto-reparatoare SQLite
│       ├── excel.ts                  # Validare, siguranță formule, export .xlsx + bife OOXML
│       ├── prisma.ts                 # Singleton PrismaClient
│       ├── qrcode.ts                 # Prioritizare URL Tunel/LAN + generare QR PNG
│       ├── rate-limit.ts             # Limitator de rată sliding-window per IP
│       ├── request-guard.ts          # Detecție tunel public vs loopback
│       └── utils.ts                  # cn(), formatare dată/oră, copyToClipboard()
└── tests/
    ├── excel.test.ts                 # Teste validare nume, tab-uri și XML bife .xlsx
    ├── qrcode.test.ts                # Teste QR, prioritate URL, IP privat și port
    └── security-and-rate-limit.test.ts # Teste gardă tunel/loopback și rate limiter
```

---

## 4. Schema bazei de date SQLite & Inițializare

### 4.1 Modele Prisma (`prisma/schema.prisma`)

#### `AttendanceSheet`

| Coloană | Tip | Valoare implicită / Constrângeri | Scop |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `@id @default(cuid())` | Identificator intern al foii |
| `title` | `String` | Obligatoriu (`1..120` caractere) | Titlul afișat și numele tab-ului Excel |
| `token` | `String` | `@unique @default(cuid())` | Token public folosit în `/attend/<token>` |
| `status` | `String` | `"open"` (`"open"` sau `"closed"`) | Controlează dacă `/attend/[token]` acceptă înscrieri |
| `createdAt` | `DateTime` | `@default(now())` | Data și ora creării (indexat) |
| `attendees` | `Attendee[]` | Relație (`onDelete: Cascade`) | Lista participanților de pe foaie |

#### `Attendee`

| Coloană | Tip | Valoare implicită / Constrângeri | Scop |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `@id @default(cuid())` | Identificator unic al rândului |
| `sheetId` | `String` | Cheie externă către `AttendanceSheet.id` | Foaia părinte (`onDelete: Cascade`) |
| `name` | `String` | Obligatoriu | Numele normalizat al participantului |
| `checked` | `Boolean` | `false` | Starea bifei în tabel și în Excel |
| `createdAt` | `DateTime` | `@default(now())` | Momentul înscrierii (ordonare crescătoare) |

### 4.2 Client Singleton și DDL Auto-Reparator (`src/lib/prisma.ts`, `src/lib/db-init.ts`)

- **`src/lib/prisma.ts`**: Păstrează o singură instanță `PrismaClient` în `globalThis` între reîncărcările Next.js.
- **`src/lib/db-init.ts`**: `ensureDatabaseSchema(prisma)` cache-uiește o promisiune de inițializare (`initPromise`), verifică în `sqlite_master` existența tabelei `AttendanceSheet` și rulează `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` dacă baza de date este goală. Dacă inițializarea eșuează (de ex. în timpul build-ului), `initPromise` este resetat la `null`.

---

## 5. Referință completă Backend & API

Toate rutele API (cu excepția `/api/tunnel`) apelează `await ensureDatabaseSchema(prisma)`, iar rutele `/api/sheets/**`, `/api/attendees/**` și `/api/tunnel` sunt blocate cu `403` peste tunelul public de `src/middleware.ts`.

### 5.1 Rute de sănătate și tunel

| Metodă & Rută | Acces | Corp cerere | Răspuns și coduri HTTP |
| :--- | :--- | :--- | :--- |
| `GET /api/health` | Public | — | `200` `{ ok: true, service: "attendly", db: "ok", uptimeMs }` sau `503` dacă SQLite e indisponibil. |
| `GET /api/tunnel` | Doar Gazdă / LAN (`403` peste tunel) | — | `200` `{ tunnelUrl, lanUrl, localUrl, bestUrl, isWorldwide, mode }`. |
| `POST /api/tunnel` | Doar Loopback (`403` în rest) | `{ url: string \| null }` | Validează protocolul `http:`/`https:`, salvează în memorie și returnează `200` `{ success: true, url }` (sau `400` la URL invalid). |

### 5.2 Rute pentru foi de prezență (Gazdă)

| Metodă & Rută | Corp cerere | Comportament și răspunsuri |
| :--- | :--- | :--- |
| `GET /api/sheets` | — | Listează toate foile (`createdAt desc`) cu `_count.attendees`. Dacă nu există nicio foaie, creează automat `"Attendance — DD/MM/YYYY"` (`status: "open"`). |
| `POST /api/sheets` | `{ title?: string }` | Creează o foaie nouă deschisă (titlu maxim `120` caractere) și returnează `201`. |
| `GET /api/sheets/[id]` | — | Returnează foaia împreună cu `attendees` ordonați după `createdAt asc` (sau `404`). |
| `PATCH /api/sheets/[id]` | `{ title?: string, status?: "open" \| "closed", checkAll?: boolean }` | Actualizează titlul, starea și/sau setează `checked` pentru toți participanții foii; returnează `200` cu foaia actualizată (sau `404`). |
| `DELETE /api/sheets/[id]` | — | Șterge foaia și toți participanții asociați (`200 { success: true }`, sau `404`). |
| `GET /api/sheets/[id]/qr` | — | Returnează `200` `{ qr, url, lanUrl, isWorldwide, baseUrl }`, unde `qr` este un PNG data URL base64. |
| `GET /api/sheets/[id]/stream` | — | Stream `text/event-stream` (`Cache-Control: no-cache, no-transform, no-store`, `X-Accel-Buffering: no`) care trimite starea inițială imediat și apoi `{ status, title, attendees }` la fiecare `2000ms`. |
| `GET /api/sheets/[id]/export` | — | Generează fișier `.xlsx` cu un tab prin `buildAttendanceExcel`, cu `X-Content-Type-Options: nosniff`. |
| `GET /api/sheets/export` | — | Generează workbook `.xlsx` multi-tab cu toate foile prin `buildAllSheetsExcel`. |
| `POST /api/sheets/[id]/attendees` | `{ name: string, checked?: boolean }` | Adăugare manuală de către gazdă. Validează cu `validateAttendeeName` (`400`), verifică duplicatele atomic în `$transaction` (`409`) și returnează `201`. |

### 5.3 Rute pentru participanți și check-in public

| Metodă & Rută | Acces | Corp cerere | Comportament și răspunsuri |
| :--- | :--- | :--- | :--- |
| `PATCH /api/attendees/[id]` | Doar Gazdă | `{ checked?: boolean, name?: string }` | Schimbă bifa și/sau redenumește participantul (verificând duplicatele pe aceeași foaie -> `409`). |
| `DELETE /api/attendees/[id]` | Doar Gazdă | — | Șterge participantul (`200 { success: true }`, sau `404`). |
| `GET /api/attend/[token]` | Public | — | Caută foaia după `token` (sau `id`). Returnează `200 { id, title, status }` sau `404 { code: "NOT_FOUND" }`. |
| `POST /api/attend/[token]` | Public | `{ name: string }` | Limită de rată `120` cereri / `60s` per IP. Validează numele (`400 NAME_REQUIRED`), verifică existența (`404 NOT_FOUND`) și starea deschisă (`403 SESSION_CLOSED`), apoi în `prisma.$transaction` returnează `200 ALREADY_REGISTERED` sau `201 SUCCESS`. |

---

## 6. Biblioteci interne (`src/lib/`)

### 6.1 Export Excel și injectare bife native (`src/lib/excel.ts`)

- **`normalizeAttendeeName(raw)`**: Elimină caracterele de control ASCII (`\u0000-\u001F`, `\u007F`) și caracterele zero-width (`\u200B-\u200D`, `\uFEFF`), apoi comprimă spațiile multiple.
- **`validateAttendeeName(raw)`**: Impune `1..120` caractere, cel puțin o literă Unicode (`/\p{L}/u`) și respinge caracterele inițiale `=`, `+`, `-`, `@`.
- **`safeExcelText(value)`**: Prefixază cu `'` eventualele șiruri care încep cu `=`, `+`, `-` sau `@`.
- **`sanitizeSheetName` & `makeUniqueSheetNames`**: Elimină caracterele ilegale Excel (`\ / * ? : [ ]`), limitează la `31` caractere și rezolvă coliziunile case-insensitive (`"Sesiune"`, `"Sesiune (2)"`).
- **`injectExcelCheckboxes(buffer, sheetRowCounts)`**:
  1. Adaugă `xl/featurePropertyBag/featurePropertyBag.xml` cu tipurile `Checkbox`, `XFControls`, `XFComplement` și `XFComplements`.
  2. Înregistrează tipul MIME în `[Content_Types].xml` și relația în `xl/_rels/workbook.xml.rels`.
  3. Clonează fiecare stil `<xf>` distinct din Coloana B (`B2..B(n+1)`) în `xl/styles.xml`, atașează extensia `<xfpb:xfComplement i="0"/>` și păstrează intactă alternanța de culori a rândurilor.

### 6.2 Rezolvare URL & generare QR (`src/lib/qrcode.ts`)

`pickBaseUrl(forceOrigin)` alege baza URL în această ordine:
1. URL-ul activ al tunelului Cloudflare (`memoryTunnelUrl`, `PUBLIC_TUNNEL_URL`/`TUNNEL_URL` sau `.tunnel_url` când `NODE_ENV !== 'test'`).
2. Variabila `APP_URL` (dacă nu este localhost).
3. `forceOrigin` non-localhost din cererea curentă.
4. IP-ul LAN IPv4 principal (`getLocalIpAddress()`, prioritizând interfețele Wi-Fi/WLAN și ignorând adaptoarele virtuale) + portul activ.
5. Fallback `http://localhost:${process.env.PORT || '3000'}`.

### 6.3 Gărzi de rețea și limitare de rată (`request-guard.ts`, `rate-limit.ts`)

- **`isPublicTunnelRequest(headers)`**: Detectează `cf-ray`, `cf-connecting-ip` sau hostname-uri `*.trycloudflare.com`.
- **`isLoopbackRequest(headers)`**: Permite accesul doar când nu este cerere de tunel și atât `host`, cât și `x-forwarded-for` (dacă există) sunt loopback (`localhost`, `127.0.0.1`, `[::1]`).
- **`checkRateLimit(ip, limit, windowMs)`**: Limitator sliding-window în memorie cu capacitate maximă `10.000` IP-uri (evicțiune FIFO) și timer `.unref()` pentru curățare la 5 minute.

---

## 7. Interfață Frontend & gestionarea stării

- **`src/middleware.ts`**: Blochează cu `403` rutele `/api/sheets/:path*`, `/api/attendees/:path*` și `/api/tunnel` dacă cererea vine prin tunel public.
- **`src/app/page.tsx`**: Server component (`force-dynamic`) care redirecționează traficul din tunel către cel mai recent `/attend/<token>` deschis și afișează `<AttendanceApp />` local.
- **`src/components/AttendanceApp.tsx`**:
  - Conectare SSE (`EventSource`) + polling HTTP condițional la 3s doar când SSE este deconectat.
  - Referințe anti-race (`activeSheetIdRef`, `pendingToggleIds`, `pendingBulkCheck`, `pendingDeleteIds`, `savingTitleRef`, `savingAttendeeIdRef`) și `mergeIncomingAttendees` pentru a evita suprascrierea stării optimiste sau re-render-urile inutile.
- **`src/components/QRProjectionModal.tsx`**: Modal Fullscreen cu sincronizare `fullscreenchange`, ascundere automată a controalelor la inactivitate, contor live și ultimele 5 nume înregistrate.
- **`src/components/shell/NetworkStatusPill.tsx`**: Afișează starea `Any Wi-Fi` / `Local Wi-Fi` și reduce frecvența interogării `/api/tunnel` de la `3s` la `20s` după conectare.

---

## 8. Lansator, scurtături și pipeline CI

- **`scripts/start-internet.js`**: Inițializează `.env` și `prisma/dev.db`, scanează porturile `3000..3025` verificând `/api/health` (`service === 'attendly'`), testează legarea atât pe `127.0.0.1`, cât și pe `0.0.0.0`, pornește Next.js și lansează `cloudflared` (validând pe Windows că `bin/cloudflared.exe` are > 1 MB și header `'MZ'`).
- **`scripts/create-shortcuts.js`**: Creează `Attendly.lnk` pe Desktop și în folderul rădăcină, cu iconița `attendly.ico`.
- **`next.config.mjs`**: Activează `output: 'standalone'`, `reactStrictMode: true`, `poweredByHeader: false` și headerele de securitate (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).
- **`.github/workflows/ci.yml`**: Rulează automat la fiecare `push` și `pull_request` pe `main` (Ubuntu, Node 20, `DATABASE_URL=file:./template.db`): `npm ci`, `npx prisma generate`, `npm test`, `npm run lint`, `npm run build`.

---

## 9. Securitate și teste automate

### Rezumatul testelor (`npm test` — 3 suite, 17 teste)

| Fișier test | Acoperire |
| :--- | :--- |
| `tests/excel.test.ts` | `normalizeAttendeeName`, `validateAttendeeName`, `safeExcelText`, `sanitizeSheetName`, `makeUniqueSheetNames`, `buildAttendanceExcel` și `buildAllSheetsExcel` (verificare XML `FeaturePropertyBag` + `xfComplement`). |
| `tests/qrcode.test.ts` | `generateQRCodeDataURL`, `getAttendanceUrl`, `isPrivateOrLocalUrl`, `pickBaseUrl` și `extractPortFromHost`. |
| `tests/security-and-rate-limit.test.ts` | `isPublicTunnelRequest`, `isLoopbackRequest` și limitatorul de rată `checkRateLimit`. |
