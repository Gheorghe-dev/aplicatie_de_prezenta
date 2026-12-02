# 📘 Ghid de Utilizare Zilnică — Aplicație de Prezență

Acest ghid descrie utilizarea de zi cu zi a aplicației **Aplicație de Prezență (Attendly)** din perspectiva gazdei (profesor / organizator) și a participanților (studenți / invitați).

---

## 📋 Cuprins

1. [Pornirea și oprirea aplicației](#1-pornirea-și-oprirea-aplicației)
2. [Spațiul de lucru al gazdei](#2-spațiul-de-lucru-al-gazdei)
3. [Gestionarea mai multor foi de prezență](#3-gestionarea-mai-multor-foi-de-prezență)
4. [Proiecția Fullscreen a codului QR](#4-proiecția-fullscreen-a-codului-qr)
5. [Experiența participantului pe telefon](#5-experiența-participantului-pe-telefon)
6. [Exportul rapoartelor în Excel](#6-exportul-rapoartelor-în-excel)
7. [Confidențialitate și limite](#7-confidențialitate-și-limite)
8. [Întrebări frecvente](#8-întrebări-frecvente)

---

## 1. Pornirea și oprirea aplicației

### Pornire recomandată (cu tunel opțional și detecție automată a portului)
- **Windows:** Dublu click pe `Start-Attendly.bat` sau pe scurtătura de Desktop `Attendly.lnk` (creată cu `npm run shortcuts`).
- **macOS / Linux:** Rulați `node scripts/start-internet.js` din folderul proiectului.

Lansatorul pornește serverul Next.js pe primul port liber din intervalul `3000..3025`, inițializează `prisma/dev.db` din `prisma/template.db` dacă lipsește, pornește `cloudflared` dacă este instalat și deschide interfața gazdei în browser.

### Oprire
- Închideți fereastra de terminal a lansatorului sau apăsați `Ctrl + C`. Procesele pornite (serverul Next.js și tunelul `cloudflared`) se închid automat și fișierul temporar `.tunnel_url` este șters.

---

## 2. Spațiul de lucru al gazdei

Accesând `http://localhost:<port>` pe calculatorul gazdă aveți acces la următoarele controale:

### Bara de sus
- **Logo Aplicație:** Reîncarcă pagina principală `/`.
- **Selector de foi (dropdown):** Apare automat când există cel puțin două foi în baza de date (în bara de sus pe ecrane mari și deasupra titlului pe ecrane înguste).
- **Buton `New Sheet`:** Creează imediat o foaie nouă deschisă (`Attendance — DD/MM/YYYY`) și comută pe ea.
- **Indicator rețea (`NetworkStatusPill`):**
  - Afișează **`Any Wi-Fi`** (tunel Cloudflare activ, funcționează și pe 4G/5G) sau **`Local Wi-Fi`** (doar dispozitive din aceeași rețea locală).
  - Oferă butoane rapide pentru copierea linkului activ de check-in și deschiderea lui într-un tab nou.
- **Comutator temă (`ThemeToggle`):** Schimbă între tema luminoasă (*Light*) și tema întunecată (*Dark*).

### Antetul foii și acțiuni
- **Badge de stare:** `LIVE` (verde pulsatil) când codul QR acceptă înregistrări, respectiv `CLOSED` când sesiunea este închisă.
- **Contor rezumat:** Afișează în timp real numărul total de nume și câte dintre ele sunt bifate (`N names · M checked`).
- **Redenumire inline:** Apăsați iconița creion de lângă titlul foii, introduceți denumirea dorită (max. `120` caractere) și confirmați cu `Enter` sau click pe bifă (`Escape` anulează).
- **`Close QR` / `Reopen QR`:** Blochează sau repornește imediat înregistrările pe linkul QR al foii curente.
- **`Clear` / `Delete`:**
  - Dacă există o singură foaie, o golește și creează o foaie implicită curată.
  - Dacă există mai multe foi, șterge foaia selectată și comută pe următoarea.

### Tabelul live stil Excel (Coloana din stânga)
- **Filtrare instantanee (`Filter names…`):** Apare când există cel puțin un participant și filtrează lista fără a schimba numărul de ordine `#`.
- **Adăugare manuală (`Add name manually…`):** Permite gazdei să adauge direct un participant de la tastatură, util pentru participanții fără telefon sau cu baterie descărcată.
- **Coloanele tabelului:**
  - `#`: Ordinea cronologică a înscrierii.
  - `A — Name`: Numele participantului; apăsați iconița creion de pe rând pentru corectarea unui typo.
  - `B — Checked`: Bifă interactivă (click pe checkbox sau oriunde în celula `B`). Checkbox-ul din antetul coloanei bifează sau debifează toate rândurile simultan.
  - `C — Time`: Ora înregistrării (ascunsă automat pe ecrane foarte înguste `< 640px`).
  - **Acțiuni pe rând:** Editare (`Pencil`) și ștergere (`Trash2`).

---

## 3. Gestionarea mai multor foi de prezență

Puteți folosi foi separate pentru fiecare curs, laborator, grupă sau zi:
- Toate foile sunt păstrate local în `prisma/dev.db`.
- Fiecare foaie are propriul său token unic `/attend/<token>`, astfel încât linkul QR al unei foi anterioare nu adaugă accidental persoane într-o foaie nouă.
- Puteți închide foile vechi (`Close QR`) păstrând în continuare datele pentru vizualizare sau export ulterior.

---

## 4. Proiecția Fullscreen a codului QR

Apăsați **Fullscreen** în cardul QR din dreapta pentru a deschide modul de proiecție:
- Afișează codul QR la rezoluție mare, cu contrast ridicat pe fundal alb, ușor de scanat din spatele sălii.
- Afișează contorul live de înregistrări și ultimele **5** nume înregistrate în timp real.
- Include un buton pentru comutarea în modul nativ Fullscreen al browserului (`Esc` revine la fereastra normală).

---

## 5. Experiența participantului pe telefon

1. Participantul scanează codul QR cu camera telefonului.
2. Browserul deschide `/attend/<token>` și afișează titlul foii.
   - Dacă sesiunea a fost închisă, apare mesajul **Registration Closed**.
   - Dacă linkul nu există, apare **Invalid QR Code**.
   - Dacă apare o întrerupere de rețea, butonul **Try Again** reîncarcă starea foii.
3. Participantul scrie numele său (ex. `Ionescu Maria`) și apasă **Register Attendance**.
   - Numele trebuie să conțină cel puțin o literă (între `1` și `120` caractere) și nu poate începe cu caractere de formulă (`=`, `+`, `-`, `@`).
4. Aplicația confirmă instantaneu **Attendance Registered!** (însoțit de vibrație haptică pe telefoanele compatibile).
   - Dacă același nume este trimis din nou (indiferent de majuscule/minuscule), se afișează **Already Registered** fără a dubla rândul.
   - Linkul **Register another name** permite înregistrarea unei alte persoane de pe același telefon, dacă este necesar.

---

## 6. Exportul rapoartelor în Excel

- **Export Excel (.xlsx):** Descarcă foaia curentă ca `<titlu-slug>-YYYY-MM-DD.xlsx`.
- **Export All (.xlsx):** Apare când există cel puțin două foi și descarcă toate foile într-un singur fișier `attendly-all-sheets-YYYY-MM-DD.xlsx`, fiecare foaie pe propriul tab (cu nume unice de maximum 31 de caractere).

### Structura fișierului Excel exportat
- **Rândul 1 (înghețat + AutoFilter):** `Name`, `Checked`, `Registered At`.
- **Coloana B (`Checked`):** Conține valori booleene `TRUE` / `FALSE` și metadate OpenXML `FeaturePropertyBag`:
  - În **Microsoft Excel 365 (Desktop & Web)**, celulele din Coloana B apar ca **bife clicabile reale**.
  - Puteți folosi direct formule Excel standard, de exemplu `=COUNTIF(B2:B100, TRUE)` pentru numărul total de participanți bifați.
  - În versiuni mai vechi de Excel, LibreOffice Calc sau Google Sheets, Coloana B afișează curat `TRUE` / `FALSE`.

---

## 7. Confidențialitate și limite

- **Separare strictă față de internet:** Vizitatorii care intră prin linkul public Cloudflare (`*.trycloudflare.com`) nu pot vedea lista cu ceilalți participanți și nu pot accesa `/api/sheets/**` sau `/api/attendees/**` (primesc `403 Forbidden`). Accesarea rădăcinii `/` prin tunel redirecționează automat către formularul public `/attend/<token>`.
- **Fără verificare biometrică sau GPS:** Aplicația colectează exclusiv numele introdus de participant, fără conturi, camere suplimentare sau geolocalizare. Gazda poate verifica prezența fizică folosind bifele din Coloana B (`Checked`).

---

## 8. Întrebări frecvente

**Pot folosi aplicația fără internet?**  
Da. Dacă laptopul gazdă și telefoanele sunt pe aceeași rețea Wi-Fi (sau hotspot creat de laptop/telefon), codul QR folosește automat IP-ul local din rețea și nu necesită `cloudflared`.

**De ce nu văd butonul `Export All (.xlsx)`?**  
Butonul apare automat doar atunci când există cel puțin două foi de prezență create.

**Unde sunt salvate datele?**  
Toate foile și numele sunt stocate local în fișierul SQLite `prisma/dev.db`.
