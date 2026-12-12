# Brickpussel

Skjutbara brickor i en kvadrat med en ledig lucka – sortera talen i ordning. Lugnt, svårt och beroendeframkallande.

![Brickpussel](public/kort.png)

**Spela:** https://brickpussel.skolappar.org · **På Skolappar:** [skolappar.org/app/brickpussel](https://www.skolappar.org/app/brickpussel) · öppen källkod (MIT)

## Läroplanen

Brickpussel följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Problemlösning:** Strategier för att lösa matematiska problem i elevnära situationer. (MA.4-6.6.1)

## Om Skolappar

Brickpussel är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Brickpussel körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Sju nivåer**, från Uppvärmning (2×2) till Legend (8×8). Nästa nivå låses upp när du klarar
  den du står på.
- **Välj tema**: siffror, färgspektrum eller en av 17 bilder (hund, katt, lejon, tåg, pizza …).
- **Demoläge** på startsidan: ett 3×3-pussel blandas och löser sig självt så att man ser hur
  brickorna rör sig.
- **Poäng** efter nivå, antal drag och tid, med rekord per nivå.
- Blandningen ger alltid ett lösbart pussel.
- Klickljud vid varje drag (Web Audio, inga ljudfiler).
- Nivå och rekord sparas lokalt i webbläsaren.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t brickpussel .
docker run --rm -p 8080:8080 brickpussel
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys.
- Det som sparas är upplåst nivå och rekord, i `localStorage` under `brickpussel_level` och
  `brickpussel_highscores`.
- Bilderna ligger i `public/images/` och typsnittet Fredoka i `public/fonts/` – inget hämtas
  från andra servrar.
- Vinstrutan visar ett fast grattismeddelande – appen anropar inga externa tjänster.

## Struktur

```
App.tsx                   nivåer, teman, poäng, demoläge, vinstruta
components/Board.tsx      spelplanen
components/Tile.tsx       en bricka (siffra, färg eller bildbit)
services/gameLogic.ts     blandning, lösbarhet, vinstkontroll, poäng
index.html                startskärm och typsnitt
public/images/            bilderna till bildteman
deploy/nginx.conf         nginx-konfiguration
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
