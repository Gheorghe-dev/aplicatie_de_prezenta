# Ghid de Contribuție (`CONTRIBUTING.md`)

Vă mulțumim pentru interes! Contribuțiile — raportări de bug-uri, îmbunătățiri ale documentației sau Pull Request-uri — sunt binevenite.

---

## Fluxul de dezvoltare

1. **Fork & Clonează repository-ul:**
   ```bash
   git clone https://github.com/<utilizatorul-tau>/aplicatie_de_prezenta.git
   cd aplicatie_de_prezenta
   npm install
   cp .env.example .env
   cp prisma/template.db prisma/dev.db
   ```

2. **Creează un branch dedicat:**
   ```bash
   git checkout -b feat/numele-functionalitatii
   ```

3. **Respectă convențiile și invarianții de arhitectură:**
   - Păstrează formularul mobil `/attend/[token]` minimalist și fără fricțiune (doar nume).
   - Păstrează izolarea tunelului public în `src/middleware.ts`, `src/lib/request-guard.ts` și `src/app/page.tsx`.
   - Menține compatibilitatea bifelor native `.xlsx` (`FeaturePropertyBag` + `xfComplement`) și protecția anti-formule în `src/lib/excel.ts`.

4. **Verifică local înainte de a deschide un Pull Request:**
   ```bash
   npm test
   npm run lint
   npm run build
   ```

5. **Nu include în commit** fișiere locale sau generate: `.env`, `prisma/*.db` (cu excepția `prisma/template.db`), `bin/cloudflared*`, `.tunnel_url`, `*.lnk`, `.next/` sau `node_modules/`.
