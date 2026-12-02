# 🎓 Aplicație de Prezență (Attendly) — Sistem de Prezență prin Cod QR

<p align="center">
  <strong>Aplicație web simplă, fără conturi sau liste preîncărcate, pentru evidența prezenței prin cod QR: participanții scanează codul QR, își introduc numele, iar gazda gestionează totul într-un tabel live stil Excel cu bife interactive și export nativ <code>.xlsx</code>.</strong>
</p>

<p align="center">
  <a href="https://github.com/Gheorghe-dev/aplicatie_de_prezenta/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/Gheorghe-dev/aplicatie_de_prezenta/ci.yml?branch=main&style=for-the-badge&label=CI" alt="Status CI" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-14.2-black?style=for-the-badge&logo=next.js" alt="Next.js 14.2" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/SQLite-Prisma-2D3748?style=for-the-badge&logo=prisma" alt="Prisma SQLite" />
  <img src="https://img.shields.io/badge/Excel-.xlsx%20Checkboxes-1F7A5A?style=for-the-badge&logo=microsoftexcel" alt="Export Excel cu bife" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-emerald?style=for-the-badge" alt="Licență MIT" />
  </a>
</p>

---

## 📋 Cuprins

- [Prezentare generală](#-prezentare-generală)
- [Cum funcționează aplicația](#-cum-funcționează-aplicația)
- [De ce această aplicație?](#-de-ce-această-aplicație)
- [Funcționalități principale](#-funcționalități-principale)
- [Ghid de pornire rapidă](#-ghid-de-pornire-rapidă)
  - [Opțiunea A: Lansator inteligent (Recomandat)](#opțiunea-a-lansator-inteligent-recomandat)
  - [Opțiunea B: Pornire manuală (Dezvoltare sau Producție)](#opțiunea-b-pornire-manuală-dezvoltare-sau-producție)
- [Export Excel (.xlsx) și bife native](#-export-excel-xlsx-și-bife-native)
- [Model de securitate și izolare tunel](#-model-de-securitate-și-izolare-tunel)
- [Arhitectura sistemului](#-arhitectura-sistemului)
- [Verificare și teste automate](#-verificare-și-teste-automate)
- [Comenzi NPM disponibile](#-comenzi-npm-disponibile)
- [Documentație completă](#-documentație-completă)
- [Contribuții](#-contribuții)
- [Licență](#-licență)

---

## 🌐 Prezentare generală

**Aplicație de Prezență (Attendly)** elimină foile de hârtie, formularele complicate, conturile de utilizator și importul prealabil de liste pentru cursuri universitare, laboratoare, seminarii, workshopuri și evenimente.

Aplicația rulează local pe calculatorul gazdei cu o bază de date **SQLite** (`prisma/dev.db`), oferind control total asupra datelor locale fără abonamente sau servere externe obligatorii. Atunci când participanții trebuie să scaneze codul QR de pe date mobile (**4G/5G**) sau dintr-o altă rețea Wi-Fi, lansatorul poate porni opțional un **Cloudflare Quick Tunnel** (`https://*.trycloudflare.com`), expunând exclusiv pagina publică de check-in (`/attend/<token>`).

> **Notă de confidențialitate:** Când activați tunelul opțional Cloudflare Quick Tunnel, traficul către linkul public de check-in trece prin infrastructura Cloudflare atât timp cât procesul este pornit. În rețeaua locală (Wi-Fi comun), aplicația funcționează complet offline față de internet prin IP-ul local (`LAN`).

---

## 🎤 Cum funcționează aplicația

**Fluxul unei sesiuni de prezență durează câteva secunde:**

1. **Pornire instantanee:** Gazda pornește aplicația (din `Start-Attendly.bat` sau `node scripts/start-internet.js`). La prima rulare se creează automat o foaie de prezență deschisă (`Attendance — DD/MM/YYYY`).
2. **Afișare cod QR:** Gazda redenumește foaia (opțional) și afișează codul QR în panoul din dreapta sau în modul **Fullscreen** pe proiector.
3. **Scanare de pe telefon:** Participanții scanează codul QR cu camera telefonului, introduc **doar numele** și apasă **Register Attendance**.
4. **Monitorizare live:** Numele apar în timp real în tabelul stil Excel (`#`, `A — Name`, `B — Checked`, `C — Time`), unde gazda poate bifa, edita, filtra, adăuga manual sau șterge rânduri și poate închide/redeschide înregistrările.
5. **Export oficial în Excel:** Cu un singur click pe **Export Excel (.xlsx)** (sau **Export All (.xlsx)** pentru toate foile), se descarcă un fișier Excel formatat, cu bife clicabile reale în Coloana B.

---

## 💡 De ce această aplicație?

| Metode tradiționale | Aplicație de Prezență (Attendly) |
| :--- | :--- |
| **Foi de hârtie:** Semnături ilizibile, timp pierdut la transcriere manuală și erori de centralizare. | **Check-in instant prin QR:** Participanții își scriu numele direct de pe telefon, iar lista se actualizează live în format tabelar. |
| **Sisteme RFID / Biometrice scumpe:** Hardware dedicat în fiecare sală, mentenanță costisitoare și dependență de furnizor. | **Fără hardware suplimentar:** Folosește doar calculatorul/proiectorul existent și camera oricărui smartphone. |
| **Platforme SaaS cu conturi și abonamente:** Necesită crearea de conturi, parole uitate, import de liste și stocare în cloud terț. | **Fără fricțiune și local-first:** Nicio autentificare pentru participanți, zero liste preîncărcate și bază de date SQLite stocată local. |

---

## ✨ Funcționalități principale

- **📱 Check-in mobil exclusiv prin nume (`/attend/[token]`):** Formular minimalist, optimizat pentru telefon, cu confirmare imediată, feedback haptic pe dispozitivele compatibile și protecție atomică împotriva dublurilor (case-insensitive).
- **📊 Tabel live stil Excel (`/`):** Actualizare în timp real prin **Server-Sent Events (SSE)** la fiecare 2 secunde (cu fallback automat prin HTTP polling), editare inline a numelui, filtrare instantanee, adăugare manuală, ștergere rânduri și bifare individuală sau globală (**Toggle All**).
- **📑 Suport multi-foaie:** Creare, redenumire, comutare între foi, închidere/redeschidere QR (`Close QR` / `Reopen QR`), golire sau ștergere foaie.
- **🖥 Mod proiecție Fullscreen (`QRProjectionModal`):** Vizualizare cu contrast ridicat pentru videoproiector, contor live de participanți, ultimele 5 înregistrări și copiere rapidă a linkului.
- **✅ Export nativ `.xlsx` cu bife reale:**
  - Export pentru foaia activă (`GET /api/sheets/[id]/export`)
  - Export consolidat pentru toate foile (`GET /api/sheets/export`, câte un tab per foaie)
  - Injectează metadate OpenXML Excel 365 (`FeaturePropertyBag` + `xfComplement`) peste valorile booleene `TRUE` / `FALSE`, păstrând alternanța culorilor pe rânduri și protecția anti-formule.
- **🌐 Acces Wi-Fi local sau internet fără configurare router:** Cloudflare Quick Tunnel opțional (`cloudflared`) pentru scanare de pe 4G/5G sau rețele externe, cu indicator de stare (`Any Wi-Fi` / `Local Wi-Fi`).
- **🛡 Izolare strictă a interfeței de administrare:** `src/middleware.ts` și `src/app/page.tsx` blochează endpoint-urile gazdei peste tunelul public (`403 Forbidden`) și redirecționează `/` către formularul activ `/attend/<token>`.
- **⚡ Lansator inteligent & scurtătură Windows:** `Start-Attendly.bat` și `scripts/start-internet.js` detectează automat porturile ocupate (alegând primul port liber din `3000..3025`), verifică identitatea serviciului prin `/api/health`, pornesc `cloudflared` dacă este prezent și deschid browserul.

---

## 🚀 Ghid de pornire rapidă

### Cerințe preliminare

- **Node.js 20 LTS sau mai nou** (testat pe Node 20 și Node 24)
- **Git**
- *(Opțional, doar pentru scanare din afara rețelei Wi-Fi locale, ex. 4G/5G)* [**cloudflared**](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) instalat în `PATH` sau plasat în `bin/cloudflared.exe` (Windows) / `bin/cloudflared` (macOS/Linux).

### Instalare din sursă

#### Windows (PowerShell)

```powershell
# 1. Clonează repository-ul
git clone https://github.com/Gheorghe-dev/aplicatie_de_prezenta.git
cd aplicatie_de_prezenta

# 2. Instalează dependențele (rulează automat și `prisma generate`)
npm install

# 3. Creează fișierul de mediu și baza de date SQLite inițială
Copy-Item .env.example .env
Copy-Item prisma\template.db prisma\dev.db

# 4. Construiește aplicația pentru producție
npm run build
```

#### macOS / Linux (Bash/Zsh)

```bash
# 1. Clonează repository-ul
git clone https://github.com/Gheorghe-dev/aplicatie_de_prezenta.git
cd aplicatie_de_prezenta

# 2. Instalează dependențele (rulează automat și `prisma generate`)
npm install

# 3. Creează fișierul de mediu și baza de date SQLite inițială
cp .env.example .env
cp prisma/template.db prisma/dev.db

# 4. Construiește aplicația pentru producție
npm run build
```

> Pentru explicații detaliate pas cu pas, consultați **[TUTORIAL.md](TUTORIAL.md)**.

### Opțiunea A: Lansator inteligent (Recomandat)

- **Windows:** Faceți dublu click pe `Start-Attendly.bat`, sau rulați o singură dată `npm run shortcuts` pentru a crea o scurtătură pe Desktop (`Attendly.lnk`).
- **macOS / Linux / Cross-platform:**
  ```bash
  node scripts/start-internet.js
  ```

Scriptul `scripts/start-internet.js` scanează porturile `3000..3025`, pornește serverul Next.js pe primul port liber, lansează tunelul `cloudflared` (dacă este disponibil) și deschide automat `http://localhost:<port>` în browser.

### Opțiunea B: Pornire manuală (Dezvoltare sau Producție)

```bash
# Mod dezvoltare (hot reload)
npm run dev

# Sau mod producție (după `npm run build`)
npm start
```

Deschideți **[http://localhost:3000](http://localhost:3000)** în browserul calculatorului gazdă.

---

## 📊 Export Excel (.xlsx) și bife native

- **O singură foaie:** Apăsați **Export Excel (.xlsx)** (`GET /api/sheets/[id]/export`).
- **Toate foile:** Când există cel puțin două foi, apăsați **Export All (.xlsx)** (`GET /api/sheets/export`).

Fiecare foaie de lucru exportată include:
- Antet fixat (*freeze panes*) cu fundal bleumarin (`#0F1B2D`), text alb bold și **AutoFilter** activat pe `A1:C1`:
  - **Coloana A (`Name`)**: Numele participantului, protejat împotriva injecției de formule (`=`, `+`, `-`, `@`).
  - **Coloana B (`Checked`)**: Valori booleene reale (`TRUE` / `FALSE`, compatibile cu formule precum `=COUNTIF(B2:B50, TRUE)`) **împreună cu** metadatele OpenXML Excel 365 (`xl/featurePropertyBag/featurePropertyBag.xml`: `Checkbox`, `XFControls`, `XFComplement`) pentru afișare ca bife clicabile.
  - **Coloana C (`Registered At`)**: Data și ora exactă a înregistrării.
- Rânduri alternate alb / gri-albăstrui (`#F8FAFC`) și borduri fine, păstrate intacte după clonarea stilurilor pentru bife.

---

## 🛡 Model de securitate și izolare tunel

```text
Cerere primită
  │
  ├──► Gazdă / Rețea locală LAN (localhost, 127.0.0.1, 192.168.x.x)
  │      ├─ GET /                 -> Interfața completă a gazdei (tabel + QR)
  │      ├─ /api/sheets/**        -> Permis (gestionare foi, SSE, export .xlsx)
  │      ├─ /api/attendees/**     -> Permis (bifare, editare, ștergere rând)
  │      └─ POST /api/tunnel      -> Permis EXCLUSIV de pe loopback (localhost / 127.0.0.1 / ::1)
  │
  └──► Tunel public Cloudflare (cf-ray / cf-connecting-ip / *.trycloudflare.com)
         ├─ GET /                 -> Redirecționare 307 către cel mai recent /attend/<token> deschis
         ├─ /attend/[token]       -> Permis (pagina mobilă de check-in)
         ├─ /api/attend/[token]   -> Permis (cu rate limit: 120 cereri / 60s per IP)
         ├─ /api/health           -> Permis
         └─ /api/sheets/**, /api/attendees/**, /api/tunnel -> 403 Forbidden (src/middleware.ts)
```

- **Validare strictă a numelor (`validateAttendeeName`):** Elimină caracterele de control ASCII și caracterele invizibile zero-width, impune lungimea `1..120` caractere cu cel puțin o literă Unicode (`\p{L}`) și respinge prefixele de formule (`=`, `+`, `-`, `@`).
- **Protecție la concurență:** Verificarea duplicatelor (case-insensitive) se face atomic în interiorul unei tranzacții `prisma.$transaction`.

Pentru detalii complete, consultați **[SECURITY.md](SECURITY.md)**.

---

## 🏗 Arhitectura sistemului

```text
┌────────────────────────────────────────────────────────┐
│              Calculator Gazdă (Profesor / Host)        │
│                                                        │
│  ┌──────────────────────┐    ┌──────────────────────┐  │
│  │ Next.js 14 Web & API │◄──►│ Bază de date SQLite  │  │
│  │ (Port 3000..3025)    │    │ (prisma/dev.db)      │  │
│  └──────────┬───────────┘    └──────────────────────┘  │
└─────────────┼──────────────────────────────────────────┘
              │
   ┌──────────┴───────────┐
   │ Cloudflare Quick     │  (Opțional, HTTPS temporar)
   │ Tunnel (cloudflared) │
   └──────────┬───────────┘
              │ Internet public (https://*.trycloudflare.com)
     ┌────────┴────────┐
     ▼                 ▼
┌──────────┐     ┌──────────┐
│ Telefon  │     │ Telefon  │
│ (4G / 5G)│     │ (Wi-Fi)  │
└──────────┘     └──────────┘
```

### Structura proiectului

```text
aplicatie_de_prezenta/
├── prisma/
│   ├── schema.prisma               # Modelele SQLite AttendanceSheet & Attendee
│   ├── seed.ts                     # Inițializare foaie implicită
│   └── template.db                 # Șablon SQLite curat pre-migrat
├── scripts/
│   ├── create-shortcuts.js         # Generator scurtături Windows (.lnk)
│   └── start-internet.js           # Detector port liber, server Next.js & cloudflared
├── src/
│   ├── middleware.ts               # Blochează API-urile gazdei peste tunelul public
│   ├── app/
│   │   ├── page.tsx                # Workspace gazdă (redirecționează vizitatorii din tunel)
│   │   ├── attend/[token]/page.tsx # Pagină mobilă de check-in prin QR
│   │   └── api/                    # Rute REST, stream SSE și export .xlsx
│   ├── components/
│   │   ├── AttendanceApp.tsx       # Tabel live stil Excel, sincronizare SSE & card QR
│   │   ├── QRProjectionModal.tsx   # Modal Fullscreen pentru proiector
│   │   └── shell/                  # NetworkStatusPill & ThemeToggle
│   └── lib/
│       ├── db-init.ts              # Inițializare DDL auto-reparatoare pentru SQLite
│       ├── excel.ts                # Validare, siguranță formule, .xlsx & bife OOXML
│       ├── qrcode.ts               # Prioritizare URL (Tunel/LAN) & generare QR PNG
│       ├── rate-limit.ts           # Limitator de rată sliding-window per IP
│       └── request-guard.ts        # Detecție tunel public vs cereri loopback
├── tests/                          # Suită de teste unitare și de integrare Jest
├── Start-Attendly.bat              # Lansator rapid Windows
├── TUTORIAL.md                     # Tutorial pas cu pas de instalare și primii pași
├── USER_GUIDE.md                   # Ghid complet de utilizare zilnică
└── DOCS.md                         # Documentație tehnică completă și referință API
```

---

## 🧪 Verificare și teste automate

Proiectul include teste automate Jest și pipeline CI în `.github/workflows/ci.yml`:

```bash
# Rulează suita de teste automate (3 suite, 17 teste)
npm test

# Rulează verificarea ESLint
npm run lint

# Verifică compilarea TypeScript și build-ul de producție
npm run build
```

---

## 📜 Comenzi NPM disponibile

| Comandă | Descriere |
| :--- | :--- |
| `npm run dev` | Pornește serverul Next.js în modul dezvoltare pe `0.0.0.0:3000` |
| `npm run build` | Verifică tipurile TypeScript și construiește pachetul de producție |
| `npm start` | Pornește serverul Next.js în modul producție |
| `npm test` | Rulează toate testele Jest (`3` suite, `17` teste) |
| `npm run lint` | Rulează verificarea ESLint |
| `npm run db:generate` | Regenerează Prisma Client din `prisma/schema.prisma` |
| `npm run db:seed` | Creează foaia de prezență implicită dacă baza de date este goală |
| `npm run shortcuts` | Creează scurtătura `Attendly.lnk` pe Desktop și în folderul proiectului |

---

## 📚 Documentație completă

- **[TUTORIAL.md](TUTORIAL.md)** — Tutorial pas cu pas de instalare, configurare `cloudflared`, prima sesiune și depanare.
- **[USER_GUIDE.md](USER_GUIDE.md)** — Ghid complet de utilizare zilnică pentru gazdă și participanți.
- **[DOCS.md](DOCS.md)** — Documentație tehnică detaliată: diagrame de flux, schemă Prisma, referință API REST/SSE și structura XML a bifelor Excel.
- **[SECURITY.md](SECURITY.md)** — Politica de securitate și izolarea tunelului public.
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — Ghid pentru contribuitori și fluxul de Pull Request.
- **[CHANGELOG.md](CHANGELOG.md)** — Istoricul versiunilor și modificărilor.
- **[ATTENDLY_DOCUMENTATION.md](ATTENDLY_DOCUMENTATION.md)** — Referință tehnică extinsă (ediția în limba engleză).

---

## 🤝 Contribuții

Contribuțiile sunt binevenite! Consultați **[CONTRIBUTING.md](CONTRIBUTING.md)** pentru fluxul de lucru, regulile de arhitectură și verificările necesare înainte de a deschide un Pull Request.

---

## 📄 Licență

Acest proiect este distribuit sub **[Licența MIT](LICENSE)**.
