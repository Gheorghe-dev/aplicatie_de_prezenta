# 🚀 Tutorial de Instalare și Primii Pași

Acest ghid pas cu pas vă arată cum să instalați **Aplicație de Prezență (Attendly)** de la zero, să porniți prima sesiune de prezență prin cod QR și să exportați tabelul în Excel (`.xlsx`) cu bife clicabile.

---

## 📋 Cuprins

1. [Cerințe preliminare](#1-cerințe-preliminare)
2. [Clonare și instalare](#2-clonare-și-instalare)
3. [Pornirea aplicației](#3-pornirea-aplicației)
4. [Desfășurarea unei sesiuni de prezență](#4-desfășurarea-unei-sesiuni-de-prezență)
5. [Exportul în Excel (.xlsx)](#5-exportul-în-excel-xlsx)
6. [Backup și resetarea datelor](#6-backup-și-resetarea-datelor)
7. [Depanare rapidă](#7-depanare-rapidă)

---

## 1. Cerințe preliminare

Asigurați-vă că aveți instalate pe calculatorul gazdă:

1. **Node.js 20 LTS sau mai nou** — Descărcați de pe [nodejs.org](https://nodejs.org/). Verificați în terminal:
   ```bash
   node -v
   npm -v
   ```
2. **Git** — Descărcați de pe [git-scm.com](https://git-scm.com/).
3. *(Opțional)* **Cloudflare Tunnel (`cloudflared`)** — Necesar doar dacă participanții scanează codul QR de pe **date mobile (4G/5G)** sau dintr-o **altă rețea Wi-Fi** decât calculatorul gazdă:
   - **Windows:** `winget install Cloudflare.cloudflared` (sau copiați `cloudflared.exe` în `bin/cloudflared.exe`)
   - **macOS:** `brew install cloudflared`
   - **Linux:** Descărcați binarul `cloudflared` din lansările oficiale Cloudflare și acordați permisiune de execuție (`chmod +x`).

> **Notă:** Dacă nu instalați `cloudflared`, aplicația funcționează fără nicio problemă în aceeași rețea Wi-Fi locală folosind adresa IP a calculatorului (de exemplu `http://192.168.1.10:3000/attend/<token>`).

---

## 2. Clonare și instalare

### Windows (PowerShell)

```powershell
git clone https://github.com/Gheorghe-dev/aplicatie_de_prezenta.git
cd aplicatie_de_prezenta
npm install
Copy-Item .env.example .env
Copy-Item prisma\template.db prisma\dev.db
npm run build
```

### macOS / Linux (Bash/Zsh)

```bash
git clone https://github.com/Gheorghe-dev/aplicatie_de_prezenta.git
cd aplicatie_de_prezenta
npm install
cp .env.example .env
cp prisma/template.db prisma/dev.db
npm run build
```

*(Opțional — doar pe Windows)* Dacă doriți o scurtătură pe Desktop (`Attendly.lnk`) pentru pornire cu un singur click:

```powershell
npm run shortcuts
```

---

## 3. Pornirea aplicației

### Metoda 1: Lansatorul inteligent (Recomandat)

- **Windows:** Faceți dublu click pe `Start-Attendly.bat` (sau pe scurtătura de pe Desktop creată cu `npm run shortcuts`).
- **Orice sistem de operare:**
  ```bash
  node scripts/start-internet.js
  ```

Ce face lansatorul automat:
1. Verifică porturile `3000..3025` și alege primul port liber (nu intră în conflict dacă portul `3000` este ocupat de altă aplicație).
2. Pornește serverul de producție Next.js (sau serverul de dezvoltare dacă nu există `.next/BUILD_ID`).
3. Lansează `cloudflared` (dacă este instalat în `PATH` sau în `bin/`) și afișează atât **URL-ul public de scanare** (`https://*.trycloudflare.com`), cât și **URL-ul local** (`http://localhost:<port>`).
4. Deschide automat pagina gazdei în browser.

### Metoda 2: Pornire manuală (doar rețea locală)

```bash
npm run dev       # Mod dezvoltare pe http://localhost:3000
# sau
npm start         # Mod producție (necesită `npm run build` înainte)
```

---

## 4. Desfășurarea unei sesiuni de prezență

### Pe calculatorul gazdă (`/`)

1. **Foaia implicită:** La prima deschidere se creează automat o foaie deschisă (`Attendance — DD/MM/YYYY`).
2. **Redenumirea foii:** Apăsați iconița creion de lângă titlu, scrieți numele cursului sau evenimentului (ex. `Laborator 3 — Fizică`) și apăsați `Enter`.
3. **Proiectarea codului QR:**
   - Apăsați **Fullscreen** în cardul QR din dreapta pentru a proiecta codul mare pe videoproiector (`Esc` închide modul Fullscreen).
   - Sau apăsați **Copy Link** pentru a copia și trimite linkul de check-in direct în chat.
4. **Actualizări live și bife:**
   - Pe măsură ce participanții își trimit numele, rândurile apar în timp real în tabel (`#`, `A — Name`, `B — Checked`, `C — Time`).
   - Apăsați bifa din dreptul unui nume (sau oriunde în celula `B — Checked`) pentru a bifa/debifa persoana.
   - Folosiți bifa din antetul coloanei `B — Checked` pentru a bifa sau debifa toți participanții simultan.
   - Folosiți **Add name manually…** pentru adăugare de la tastatură, iconița creion de pe rând pentru corectarea unui nume sau **Filter names…** pentru căutare rapidă.
5. **Închiderea sau redeschiderea înregistrării:**
   - Apăsați **Close QR** când timpul de prezență a expirat; scanările ulterioare vor primi mesajul **Registration Closed**. Apăsați **Reopen QR** pentru a relua.
6. **Mai multe foi:**
   - Apăsați **New Sheet** în bara de sus pentru o foaie nouă (alt curs, altă grupă sau alt eveniment) și comutați între foi din selectorul dropdown.

### Pe telefonul participantului (`/attend/[token]`)

1. Deschideți camera telefonului și scanați codul QR.
2. Introduceți **Numele complet** (de exemplu `Popescu Andrei`).
3. Apăsați **Register Attendance**.
4. Va apărea confirmarea **Attendance Registered!** cu numele și ora exactă. Dacă aceeași persoană trimite din nou același nume, aplicația răspunde **Already Registered** fără a crea un rând duplicat.

---

## 5. Exportul în Excel (`.xlsx`)

1. Apăsați **Export Excel (.xlsx)** pentru a descărca foaia activă (`<nume-foaie>-YYYY-MM-DD.xlsx`).
2. Dacă aveți mai multe foi create, apăsați **Export All (.xlsx)** pentru a le descărca pe toate într-un singur workbook (`attendly-all-sheets-YYYY-MM-DD.xlsx`), fiecare foaie într-un tab separat.
3. Deschideți fișierul în Microsoft Excel:
   - **Coloana A (`Name`)**: Numele participanților.
   - **Coloana B (`Checked`)**: Bife clicabile native în Excel 365 (cu valori booleene reale `TRUE` / `FALSE` pentru formule precum `=COUNTIF(B2:B50, TRUE)`).
   - **Coloana C (`Registered At`)**: Data și ora exactă a înregistrării.

---

## 6. Backup și resetarea datelor

Toate foile și numele sunt salvate local în `prisma/dev.db`:

- **Backup:** Opriți serverul și copiați fișierul `prisma/dev.db` într-un folder sigur.
- **Resetare completă:** Opriți serverul și înlocuiți `prisma/dev.db` cu `prisma/template.db` (sau ștergeți `prisma/dev.db` și reporniți aplicația).

---

## 7. Depanare rapidă

| Simptom | Cauză și rezolvare |
| :--- | :--- |
| Bara de sus afișează `Local Wi-Fi` în loc de `Any Wi-Fi` | `cloudflared` nu a fost găsit în `PATH` sau în `bin/`. Instalați `cloudflared` și reporniți `Start-Attendly.bat` / `node scripts/start-internet.js`. |
| Telefonul pe 4G/5G nu poate deschide linkul QR | Verificați ca bara de sus să indice `Any Wi-Fi` (tunel activ). Fără tunel, telefoanele trebuie să fie conectate la aceeași rețea Wi-Fi ca PC-ul gazdă. |
| Portul `3000` este ocupat de altă aplicație | Folosiți `Start-Attendly.bat` sau `node scripts/start-internet.js` — selectează automat următorul port liber (`3001`, `3002`, ...) și îl include în codurile QR. |
| Eroare Prisma Client după un `git pull` | Rulați `npx prisma generate` și `npm run build`. |
