# Politică de Securitate (`SECURITY.md`)

## Arhitectura de securitate

**Aplicație de Prezență (Attendly)** rulează pe calculatorul gazdei și poate expune opțional linkul de check-in prin **Cloudflare Quick Tunnel** (`https://*.trycloudflare.com`). Modelul de securitate aplică următoarele controale:

1. **Izolarea interfeței gazdei peste tunelurile publice:**
   - `src/middleware.ts` verifică `isPublicTunnelRequest(req.headers)` (prezența headerelor `cf-ray`, `cf-connecting-ip` sau a unui hostname `*.trycloudflare.com`) și blochează accesul la `/api/sheets/**`, `/api/attendees/**` și `/api/tunnel` cu codul HTTP `403 Forbidden`.
   - `src/app/page.tsx` redirecționează vizitatorii veniți prin tunel de la `/` direct către cea mai recentă foaie deschisă `/attend/<token>` (sau afișează o notificare dacă nu există nicio sesiune deschisă).

2. **Înregistrarea tunelului exclusiv de pe loopback:**
   - `POST /api/tunnel` acceptă cereri doar de pe interfața locală (`localhost`, `127.0.0.1`, `[::1]`, verificat prin `isLoopbackRequest`) și validează strict protocoalele `http:` sau `https:`.

3. **Validarea datelor și protecția fișierelor Excel:**
   - `validateAttendeeName` elimină caracterele de control ASCII și caracterele Unicode zero-width, impune lungimea `1..120` caractere cu cel puțin o literă Unicode (`\p{L}`) și respinge prefixele de formule (`=`, `+`, `-`, `@`).
   - `safeExcelText` prefixează cu apostrof (`'`) orice valoare text care ar putea fi interpretată ca formulă la exportul `.xlsx`.
   - Rutele de export și `next.config.mjs` setează `X-Content-Type-Options: nosniff` și headere de securitate (`X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`).

4. **Limitare de rată (Rate Limiting) și tranzacții atomice:**
   - `POST /api/attend/[token]` aplică o limită per IP bazată pe fereastră glisantă (`120` cereri / `60s`, cu maxim `10.000` IP-uri reținute simultan în memorie).
   - Verificarea duplicatelor (case-insensitive) și inserarea participantului rulează atomic în `prisma.$transaction`.

---

## Raportarea unei vulnerabilități

Dacă descoperiți o problemă de securitate, vă rugăm să nu o publicați într-un Issue public înainte de remediere. Deschideți un *Private Security Advisory* pe GitHub sau contactați direct administratorul repository-ului cu pașii de reproducere.
