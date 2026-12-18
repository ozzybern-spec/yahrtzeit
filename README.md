# Israeli Yahrtzeit — יזכור

**Live: https://ozzybern-spec.github.io/yahrtzeit/** (installable on a phone's home screen)

A daily yahrzeit list for Israel's fallen soldiers and security personnel and for civilian victims of terror. Open the site and it shows everyone whose yahrzeit falls on today's Hebrew date, so people can say *hashkava*, learn *mishnayot* or say *Tehillim* for them.

> **Data (October 2026):** about 25,800 fallen soldiers and security personnel from the Ministry of Defense site, izkor.gov.il, and 5,296 civilian victims of terror from the National Insurance Institute site, laad.btl.gov.il. Records whose official dates disagree or are partial are listed in `data/needs-review.txt`.

## Features
- **Today's yahrzeits** by Hebrew date. Go to another day with the arrows, by swiping, with the arrow keys, by tapping the date for a picker, or from the scrollable strip of days, which shows how many people are remembered on each day. An "after sunset" switch moves to the next Hebrew day.
- **Prayer names** are always in Hebrew, with the father's name only: "פלוני בן/בת אלמוני" (gender from the official record). They show under the person's full name, in English mode too.
- **Copy all names:** one tap copies the day's list (within the current filters) as Hebrew prayer names, one per line, ready for a *hashkava* or a WhatsApp group.
- **Share today:** makes a portrait image with the Hebrew date, the number remembered and the first names, for WhatsApp and the like (downloads on a computer).
- **Details panel:** tap a name to see all of the person's details and biography, copy their prayer name, share, open the official record, or **add to calendar** (a calendar file with the next ten yahrzeits, converted from the Hebrew date). Pull the panel down to close it.
- **Search** by name, town, unit or place of attack, with each result's next yahrzeit.
- **Filters:** civilians or security forces, and by war (official war dates; see `src/periods.js`). Neither official list records how a soldier died, so there is no battle/terror/accident filter.
- **Hebrew and English**, with right-to-left layout in Hebrew. English names come from izkor.gov.il; the rest (all civilians, about 1,200 soldiers) are transliterated via `data/en/names.json` and places via `data/en/places.json` (see `scripts/english.mjs`). Biographies are published in Hebrew only; English mode shows a one-time machine translation (28,635 of 28,636; see below), otherwise the Hebrew.
- **Koren-style transliteration** of Hebrew terms in English: dates (*Ḥeshvan*, *Shevat*, *Tammuz*) and terms in the biographies (*Hagana*, *Palmaḥ*, *aliya*, *mitzva*…), applied on display by `src/koren.js`. People's and places' names keep their official English spellings.
- **Calendar:** tap the date for a Hebrew month view with the number remembered each day.
- **Timeline tab:** one dot for each person, grouped by year of death, newest first (security forces, then civilians). Tap a dot for the name and then the details; the war buttons jump to each war; pinch (or − / +) to make the dots bigger.
- **Installable app:** it can be added to a phone's home screen and works offline.
- Light (default) and dark modes, switched from the top bar. No build step and no backend, so it can be hosted on GitHub Pages.

## Run
```bash
npm install      # only needed for tests and scripts
npm start        # serves at http://localhost:8080
npm test
```

## How yahrzeits are calculated
`src/yahrzeit.js` uses [`@hebcal/hdate`](https://github.com/hebcal/hdate), which follows the algorithm in *Calendrical Calculations* (Reingold and Dershowitz):
- A death after sunset counts as the next Hebrew day. Set `afterSunset: true` on the record, or give the Hebrew date directly as `hebrewDate: {yy, mm, dd}`.
- A death on 30 *Ḥeshvan* or 30 *Kislev* falls back to the 29th in years where that month is short.
- A death in *Adar* of a regular year falls in a leap year according to the custom chosen in About: *Adar I* (Ashkenazi, the default) or *Adar II* (Sephardi). The choice is remembered on the device.
- A death in *Adar II* is observed in the last *Adar* of the year.

## Data
Built by `scripts/build-data.mjs` from the raw crawls in `data/raw/` (not committed):
- `data/index.json`: a compact entry per person for the daily view and search (keys are documented in `indexEntry()`; the app expands them in `expand()`), including the father's name (`p`) for prayer names.
- `data/people/<id>.json`: details and biography, loaded when someone opens that person.
- `data/needs-review.txt`: official Hebrew and Gregorian dates more than a day apart, or dates without a day.

Fathers' names: soldiers from izkor.gov.il's father field (25,305 of 25,751); civilians from the parents line, which lists the mother first ("בן שושנה ושלמה" → שלמה), with first names known as fathers' or mothers' names in the soldiers' records used to read one-parent lines and surnames that start with ו (`fatherFromLabel()`; 4,534 of 5,296). Without a father the prayer name is the name alone.

An official Hebrew date is used when it is within a day of the Gregorian date (a death after sunset is the next Hebrew day, and a death at night is often recorded a day apart); otherwise the Gregorian date is used.

```bash
# Civilian victims of terror (laad.btl.gov.il). Its search pages are blocked outside Israel, so pages are loaded by ID.
NODE_USE_ENV_PROXY=1 node scripts/scrape-laad.mjs 1 48000 4   # data/raw/laad.jsonl; safe to rerun
NODE_USE_ENV_PROXY=1 node scripts/scrape-laad-bio.mjs 8       # biographies for older crawls
# Fallen soldiers and security personnel (izkor.gov.il), from its sitemap; run shards 0-7 in parallel.
NODE_USE_ENV_PROXY=1 node scripts/scrape-izkor.mjs 4 0 8      # data/raw/izkor.jsonl; safe to rerun
node scripts/build-data.mjs
```
Before relying on the data, confirm with the Ministry of Defense and the National Insurance Institute that their terms allow this use.

The demo generator (`npm run demo-data`) and CSV importer (`npm run import`) still write the old single-file `data/fallen.json` format.

### English biographies (one-time translation)
`scripts/translate-bios.mjs` translated every biography with Claude Haiku 5.5 through the Message Batches API (half price). All but one are done: 28,635 of 28,636, for about $7.70 in total. `izkor-517131` is blocked by the API's content filter and stays in Hebrew; it is listed in `data/en/untranslated.txt`. It needs an API key from console.anthropic.com (the Claude Max plan does not cover API use) in `YIZKOR_API_KEY` (cloud sessions don't pass `ANTHROPIC_API_KEY` through; that name works on your own computer).
```bash
node scripts/translate-bios.mjs sample 20   # 20 biographies → data/raw/bio-sample.md, with a cost estimate for the rest
node scripts/translate-bios.mjs submit      # everything not yet translated, in batches of 8,000 (the API caps a batch at 256 MB)
node scripts/translate-bios.mjs status      # usually done within an hour (at most 24)
node scripts/translate-bios.mjs collect     # writes data/en/bios.jsonl and cvEn into data/people/<id>.json
node scripts/translate-bios.mjs redo ids.json   # retranslate a JSON list of ids now, more carefully (prints its cost)
npm run bump && git add -A && git commit -m "English biographies" && git push   # publish
```
`data/en/bios.jsonl` is kept in the repo, so a full rebuild keeps the translations and a later `submit` only sends new ones. Translations are checked for self-corrections, guessed names and translator's notes before they are kept. Hebrew-term spellings are left as translated; Koren spelling is applied when a biography is shown.

## Deploy
Live at https://ozzybern-spec.github.io/yahrtzeit/ (the repository was renamed from `israeli-yahrtzeit`; the old address no longer works). GitHub Pages publishes straight from `main` (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), so pushing to `main` updates the site; the repository must stay public for Pages on a free account. Run `npm run bump` before publishing so phones load the new version instead of cached files. `.github/workflows/test.yml` runs the tests on every push.

## Possible next steps
- Sign-ups so people can claim a name to say *hashkava* or learn *mishnayot* for (this needs a small backend).
- A daily email or WhatsApp digest.
- Visitors adding memories or photos (needs a backend and moderation).
