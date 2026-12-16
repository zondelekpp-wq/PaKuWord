# MaZuZoWord – work plan

## Branches
- `main` – what users get (GitHub Pages). Changed **once a month** by the release.
- `dev` – daily work. Every daily session commits here.

## Daily session (every day, on `dev`)
1. **New domain:** take the first unchecked domain from the queue below, add it to `categories.js` (names in all 8 languages + icon) and write **30 entries** for it in `en` and in `pl`.
2. **+30 to existing domains:** add **30 more entries in total** to the existing domains (per language), always choosing the domains with the fewest entries first (ties: oldest first). Can be one domain or split, e.g. 15 + 15.
3. **Biographies:** while any of the 50 figures lacks a biography, add the next **2 figures** (chronological order from `figures.js`) to `figtext-en.js` and `figtext-pl.js`.
4. Put the day's entries in `pack-YYYY-MM-DD-en.js` and `pack-YYYY-MM-DD-pl.js`, append both to `catalog.js`.
5. `node _validate.js` → must be `OK`.
6. Tick the domain below and add one line to the log. Commit and push to `dev`.

**Cadence:** daily while any of the 50 figure biographies is missing. Once all 50 biographies exist (en and pl), the same session runs **once a week** (7 days after the previous pack); on other days nothing changes.

## Monthly release (1st day of the month)
Merge `dev` into `main`, set `PW_VERSION` to the release date, write the newest `PW_CHANGES` entry in all 8 languages (new domains by name, number of new words, new biographies, fixes), validate, rebuild the download package with `python3 _build_zip.py`, push `main`, merge `main` back into `dev`. Users see a “What’s new” screen once on their next visit (it can be read aloud).

## Domain queue
- [x] his – History
- [x] mat – Mathematics
- [x] arc – Archaeology
- [x] cook – Cooking
- [x] art – Art
- [x] ast – Astronomy
- [x] phy – Physics
- [x] bio – Biology
- [x] chem – Chemistry
- [x] mus – Music
- [x] phi – Philosophy
- [x] geo – Geography
- [x] it – Computing & IT
- [x] fin – Personal finance
- [x] eco – Ecology & climate
- [x] lit – Literature
- [x] archi – Architecture
- [x] spo – Sport
- [x] ling – Linguistics
- [x] soc – Sociology
- [ ] civ – Civics & government
- [ ] econ – Economics
- [ ] eng – Engineering
- [ ] film – Film & theatre
- [ ] myth – Mythology
- [ ] edu – Education
- [ ] neuro – Neuroscience
- [ ] geol – Geology
- [ ] ocean – Oceans & seas
- [ ] meteo – Weather & meteorology
- [ ] bot – Botany & gardening
- [ ] zoo – Zoology
- [ ] media – Media & journalism
- [ ] mkt – Marketing
- [ ] work – Work & careers
- [ ] aid – First aid
- [ ] sec – Online safety
- [ ] photo – Photography
- [ ] fash – Fashion & textiles
- [ ] logic – Logic & critical thinking

## Status
- Words: en 1230, pl 1230 (med 54, law 54, gen 54, psy 54, biz 54, his 54, mat 54, arc 54, cook 48, art 48, ast 48, phy 48, bio 48, chem 48, mus 48, phi 48, geo 48, it 48, fin 48, eco 48, lit 48, archi 48, spo 48, ling 48, soc 30)
- Figure biographies: 50 / 50 (en, pl) – complete; content sessions now run weekly
- Other languages (de, es, fr, zh, uk, lv): interface ready, words fall back to English – planned later.

## Log
- 2026-11-21 – v1: 5 domains, 30 words en + 30 pl, biographies 1–10, reading aloud, monthly updates. Released as 2026.11.21.
- 2026-11-22 – new domain History (his, 30 words); +6 each to med, law, gen, psy, biz; 60 words en + 60 pl; biographies 11–12 (Gutenberg, Leonardo da Vinci).
- 2026-11-23 – new domain Mathematics (mat, 30 words); +6 each to med, law, gen, psy, biz; 60 words en + 60 pl; biographies 13–14 (Albrecht Dürer, Nicolaus Copernicus).
- 2026-11-24 – new domain Archaeology (arc, 30 words); +6 each to med, law, gen, psy, biz; 60 words en + 60 pl; biographies 15–16 (Miguel de Cervantes, Galileo Galilei).
- 2026-11-25 – new domain Cooking (cook, 30 words); +6 each to med, law, gen, psy, biz; 60 words en + 60 pl; biographies 17–18 (William Shakespeare, Rembrandt).
- 2026-11-26 – new domain Art (art, 30 words); +6 each to med, law, gen, psy, biz; 60 words en + 60 pl; biographies 19–20 (Isaac Newton, Carl Linnaeus).
- 2026-11-27 – new domain Astronomy (ast, 30 words); +6 each to his, mat, arc, cook, art; 60 words en + 60 pl; biographies 21–22 (Antoine Lavoisier, Wolfgang Amadeus Mozart).
- 2026-11-28 – new domain Physics (phy, 30 words); +6 each to ast, med, law, gen, psy; 60 words en + 60 pl; biographies 23–24 (Alexander von Humboldt, Jane Austen).
- 2026-11-29 – new domain Biology (bio, 30 words); +6 each to phy, biz, his, mat, arc; 60 words en + 60 pl; biographies 25–26 (Mary Anning, Charles Darwin).
- 2026-11-30 – new domain Chemistry (chem, 30 words); +6 each to bio, cook, art, ast, phy; 60 words en + 60 pl; biographies 27–28 (Frédéric Chopin, Taras Shevchenko).
- 2026-12-01 – new domain Music (mus, 30 words); +12 to chem, +6 each to bio, med, law; 60 words en + 60 pl; biographies 29–30 (Ada Lovelace, Florence Nightingale).
- 2026-12-01 – release 2026.12.01 on main: 10 new domains (his, mat, arc, cook, art, ast, phy, bio, chem, mus), +600 words en + 600 pl since 2026.11.21, biographies 11–30; What's new in 8 languages; PaKuWord.zip rebuilt.
- 2026-12-02 – new domain Philosophy (phi, 30 words); +12 to mus, +6 each to gen, psy, biz; 60 words en + 60 pl; biographies 31–32 (Gregor Mendel, Louis Pasteur).
- 2026-12-03 – new domain Geography (geo, 30 words); +12 to phi, +6 each to his, mat, arc; 60 words en + 60 pl; biographies 33–34 (Dmitri Mendeleev, Krišjānis Barons).
- 2026-12-04 – new domain Computing & IT (it, 30 words); +12 to geo, +6 each to cook, art, ast; 60 words en + 60 pl; biographies 35–36 (Auguste Escoffier, Vincent van Gogh).
- 2026-12-05 – new domain Personal finance (fin, 30 words); +12 to it, +6 each to phy, bio, chem; 60 words en + 60 pl; biographies 37–38 (Sigmund Freud, Nikola Tesla).
- 2026-12-06 – new domain Ecology & climate (eco, 30 words); +12 to fin, +6 each to mus, phi, geo; 60 words en + 60 pl; biographies 39–40 (Rainis, Marie Skłodowska-Curie).
- 2026-12-07 – new domain Literature (lit, 30 words); +12 to eco, +6 each to it, fin, med; 60 words en + 60 pl; biographies 41–42 (Maria Montessori, Lesya Ukrainka).
- 2026-12-08 – new domain Architecture (archi, 30 words); +12 to lit, +6 each to eco, law, gen; 60 words en + 60 pl; biographies 43–44 (Howard Carter, Lise Meitner).
- 2026-12-09 – new domain Sport (spo, 30 words); +12 to archi, +6 each to lit, psy, biz; 60 words en + 60 pl; biographies 45–46 (Albert Einstein, Alexander Fleming).
- 2026-12-13 – new domain Linguistics (ling, 30 words); +18 to spo, +6 each to archi, his; 60 words en + 60 pl; biographies 47–48 (Srinivasa Ramanujan, Frida Kahlo).
- 2026-12-14 – new domain Sociology (soc, 30 words); +18 to ling, +6 each to mat, arc; 60 words en + 60 pl; biographies 49–50 (Alan Turing, Wangari Maathai) – all 50 biographies done, weekly cadence from now on (next session 2026-12-21).
