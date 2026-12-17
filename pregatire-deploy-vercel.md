# Pregătire pentru deploy pe Vercel

Scopul: la fiecare push pe `main`, GitHub Actions construiește proiectul și îl publică automat pe Vercel.

Pregătiți **acasă** proiectul cu pașii de mai jos. La laborator vom face doar trei lucruri:
1. creăm contul de Vercel;
2. legăm proiectul la domeniul cursului;
3. legăm Vercel la GitHub Actions (adăugăm cele 3 secrete).

---

## Partea 1 — Ce faceți voi (fără AI)

- [ ] Aveți cont GitHub și știți parola, pentru că vă veți loga cu el pe Vercel.
- [ ] Aveți instalate Git și Node.js LTS (`node --version` afișează 22 sau mai mare).
- [ ] Proiectul vostru e într-un repo GitHub **al vostru** (nu în repo-ul laboratorului), cu codul pe branch-ul `main`.
- [ ] Proiectul pornește local: `npm install` funcționează, iar `npm run build` (dacă există) trece fără erori.
- [ ] **Nu** aveți parole, chei API sau fișiere `.env` urcate în repo.
- [ ] V-ați ales **2–3 variante de nume** pentru domeniu (ex. `nume-proiect.com`), pentru cazul în care prima e luată. La laborator îl cumpărați din Vercel.
- [ ] Aveți la voi un **card** cu care puteți plăti online (un domeniu costă de obicei câțiva euro/dolari pe an, în funcție de extensie).

Apoi deschideți proiectul în VS Code, porniți asistentul AI (Codex sau ce folosiți) și dați-i textul din Partea 2, copiat integral.

---

## Partea 2 — Textul pentru AI

Copiați tot ce e între cele două linii.

---

````text
Pregătește acest proiect pentru deploy automat pe Vercel prin GitHub Actions.
Lucrează în pași și arată-mi diff-ul înainte să consideri sarcina terminată.

REGULI
- Nu crea conturi, nu cere și nu scrie tokenuri, parole sau chei. Secretele se adaugă
  manual mai târziu, în GitHub.
- Nu rescrie aplicația și nu schimba framework-ul. Modifici doar fișierele enumerate mai
  jos. Nu modifica package.json.
- Nu urca nimic secret în repo.

PASUL 1 — Analiză (fără editare)
Spune-mi ce tip de proiect este (site static, React/Vite, Next.js, server Express etc.),
în ce folder se află aplicația (rădăcina repo-ului sau un subfolder, ex. `client/`),
care e comanda de build și în ce folder rezultă build-ul.
Dacă repo-ul are mai multe aplicații (ex. `client/` și `server/`), spune-mi care trebuie
publicată și oprește-te să te întreb înainte de a continua.
Raportează, FĂRĂ să repari, orice nu funcționează pe Vercel:
- bază de date într-un fișier local (ex. SQLite): pe Vercel fișierele nu se păstrează;
- server WebSocket permanent (ex. `ws`, Socket.IO);
- workeri sau cozi care rulează continuu (ex. BullMQ, Redis);
- server care doar face `app.listen(...)` fără să fie compatibil cu funcțiile Vercel;
- fișiere încărcate de utilizatori salvate pe disc.

PASUL 2 — .gitignore
Asigură-te că .gitignore conține cel puțin:
node_modules/
.env
.env*.local
.vercel

PASUL 3 — vercel.json la rădăcina proiectului
Dacă nu există, creează-l exact așa. Dacă există, adaugă doar cheia "git" și păstrează restul:
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "git": { "deploymentEnabled": false }
}
(Deploy-ul îl face doar GitHub Actions; așa evităm deploy dublu.)

PASUL 4 — .github/workflows/deploy.yml
Creează fișierul exact cu acest conținut. Ai voie să schimbi doar:
- `working-directory: .` → folderul aplicației găsit la Pasul 1 (ex. `client`);
- `node-version`, dacă proiectul cere altă versiune;
- elimini pasul `npm test --if-present` dacă scriptul `test` din package.json este cel
  implicit (`echo "Error: no test specified" && exit 1`), pentru că acela pică mereu;
- dacă aplicația nu are package.json (site static simplu), elimini din jobul `build`
  pașii `setup-node`, `npm ci`, `npm test` și `npm run build`.

name: Deploy pe Vercel

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: .
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test --if-present
      - run: npm run build --if-present

  deploy:
    needs: build
    runs-on: ubuntu-latest
    env:
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
    steps:
      - name: Secretele Vercel lipsesc încă
        if: ${{ env.VERCEL_TOKEN == '' }}
        run: echo "::notice::Deploy sărit - secretele Vercel se adaugă la laborator."
      - uses: actions/checkout@v4
        if: ${{ env.VERCEL_TOKEN != '' }}
      - name: Instalează Vercel CLI
        if: ${{ env.VERCEL_TOKEN != '' }}
        run: npm install --global vercel@latest
      - name: Ia setările proiectului de pe Vercel
        if: ${{ env.VERCEL_TOKEN != '' }}
        run: vercel pull --yes --environment=production --token="$VERCEL_TOKEN"
      - name: Construiește pentru Vercel
        if: ${{ env.VERCEL_TOKEN != '' }}
        run: vercel build --prod --token="$VERCEL_TOKEN"
      - name: Publică pe Vercel
        if: ${{ env.VERCEL_TOKEN != '' }}
        run: vercel deploy --prebuilt --prod --token="$VERCEL_TOKEN"

Dacă proiectul nu are package-lock.json, rulează `npm install` local ca să-l generezi
(npm ci are nevoie de el) și adaugă-l în commit.

PASUL 5 — Verificare
În folderul aplicației, rulează local `npm ci`, apoi pașii `npm test` / `npm run build`
care au rămas în workflow, și spune-mi rezultatul. Arată-mi diff-ul complet și un rezumat de 3-5 rânduri: ce ai schimbat și ce
probleme de compatibilitate cu Vercel ai găsit la Pasul 1. Spune-mi clar folderul
aplicației, pentru că îl voi folosi la laborator.
````

---

## Partea 3 — Ce verificați voi după AI

- [ ] Diff-ul atinge doar `.gitignore`, `vercel.json`, `.github/workflows/deploy.yml` (și eventual un `package-lock.json` nou). Dacă AI-ul a modificat altceva, inclusiv `package.json`, refuzați.
- [ ] Ați notat folderul aplicației spus de AI (rădăcina sau, de exemplu, `client`). Vă trebuie la laborator.
- [ ] În repo nu există `.env`, tokenuri sau parole.
- [ ] Faceți commit și push pe `main`.
- [ ] Pe GitHub, în tab-ul **Actions**, rularea „Deploy pe Vercel” e **verde**. Jobul `deploy` afișează mesajul „Deploy sărit - secretele Vercel se adaugă la laborator.” Asta e normal până la laborator.
- [ ] Dacă AI-ul a raportat probleme de compatibilitate (SQLite, WebSocket, workeri etc.), notați-le și aduceți-le la laborator. Nu le „reparați” singuri înainte.

Dacă jobul `build` e roșu, deschideți-l, citiți eroarea și reparați-o înainte de laborator. Proiectul trebuie să se construiască pe GitHub, nu doar pe calculatorul vostru.

---

## Partea 4 — Ce facem la laborator (doar de citit)

1. **Cont Vercel:** pe vercel.com → Sign Up → planul Hobby → „Continue with GitHub”.
2. **Legăm proiectul**, din rădăcina repo-ului. Dacă aplicația e într-un subfolder, îl setăm ca Root Directory în setările proiectului de pe Vercel:

   ```bash
   npx vercel login
   ```

   ```bash
   npx vercel link
   ```

   Comanda creează `.vercel/project.json`, cu `orgId` și `projectId`. Folderul `.vercel` nu se urcă în repo (e în `.gitignore`). E normal ca `vercel link` să adauge și el câteva rânduri în `.gitignore`.
3. **Token:** pe Vercel → Account Settings → Tokens → creați un token.
4. **Legăm Vercel la GitHub Actions:** în repo-ul GitHub → Settings → Secrets and variables → Actions → New repository secret, de trei ori:
   - `VERCEL_TOKEN` = tokenul de la pasul 3;
   - `VERCEL_ORG_ID` = `orgId` din `.vercel/project.json`;
   - `VERCEL_PROJECT_ID` = `projectId` din `.vercel/project.json`.
5. **Primul deploy:** Actions → „Deploy pe Vercel” → Run workflow. De acum, fiecare push pe `main` publică automat.
6. **Cumpărăm domeniul și îl legăm de site:**
   1. Verificați ce nume sunt libere (sau căutați direct pe vercel.com → Domains):

      ```bash
      npx vercel domains search nume-proiect
      ```

   2. Pe vercel.com → **Domains** → căutați numele ales → **Buy**. Plătiți cu cardul. Prețul se vede înainte de confirmare.
   3. În proiect → **Settings → Domains** → **Add** → scrieți domeniul cumpărat. Pentru că e cumpărat din Vercel, DNS-ul și certificatul HTTPS se configurează automat, fără setări manuale.
   4. Așteptați câteva minute, apoi deschideți `https://domeniul-vostru` în browser. Trebuie să vedeți aplicația.
   5. De acum, fiecare push pe `main` publică automat și pe domeniul vostru.

   Domeniul se reînnoiește anual și se plătește din nou. Dacă nu vreți să-l păstrați după curs, dezactivați reînnoirea automată din pagina domeniului, din Vercel.
