# OmniSearch 3.6 — startup instructions

Latest version: open index.html, click Load database, and select both data/knowledge-data.json and data/number-reference.json. The status is JSON not loaded until successful import. The Python launcher starts the server but does not import the latest database. Archived releases automatically load their own original JSON. Settings > Version history switches versions after five seconds. Keep the entire folder together. These instructions supersede all earlier startup instructions below.

---

# Automatic JSON loading (v3.5 archive update)

Open index.html after extracting the entire ZIP. All archived releases now load their original databases automatically; wait for “JSON loaded”. When opening a local file, OmniSearch uses a matching offline snapshot in the root data/offline folder. The separate JSON files and manual loader remain available as a fallback. The root start.py also works. Keep the folder structure intact. Settings includes all versions and a five-second switch screen.

---

# OmniSearch 3.3 — Settings & Interface Languages

## Start here
1. Extract the entire ZIP. Keep the folder structure intact.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Click **Load database** and select BOTH `data/knowledge-data.json` and `data/number-reference.json` at the same time (hold Command on Mac or Ctrl on Windows). The browser may block automatic JSON loading from local files; this manual method needs no Python or internet.
4. Or, if you have Python 3, run `python3 start.py` (Windows: `py start.py`) from the extracted project folder. It starts a local-only HTTP server and opens OmniSearch automatically. Press Ctrl+C in the terminal when finished.

## Database scope
- **1,001,379 searchable reference records**: 54,327 stored topics (all 52,948 previous topics + 1,379 language-related references), and 947,052 additional computed positive integer records (2,201 through 949,252). These are not one million independent encyclopedia articles. The integer range is encoded compactly in JSON and facts are calculated exactly when needed. Search `Number 123456`, `123456`, or `Number reference` to access them. Browse all includes all records; random chooses a stored topic rather than a computed number.
- **194,584 dictionary entries**: 20,000 preserved plus 174,584 new attested spellings from CMUdict, Hunspell and TextBlob. Entries include inflections, names and rare forms, not just distinct English headwords. 1,544 entries have offline definitions, and 188 have a primary example sentence. Most are lexical references only. Pronunciation is approximate where available; POS is corpus-derived where available. Missing fields are shown as unavailable. An optional online lookup can supply definitions/examples/additional senses when the Free Dictionary API has them. No million-word dictionary source was available; the target of 1,000,100 was not reached.

## Languages
The original 7,910 language records are unchanged. New: 115 ISO 639-5 language groups, 182 ISO 15924 script codes, and 1,082 Unicode CLDR locales. Click Languages to browse only these 9,289 records. Search by language name or identifier (e.g. eng, Latn, en-US). Groups, scripts and locales are not individual languages. Sources: pycountry 24.6.1 and Babel 2.18.0; see added license files.

## Language geography (3.2)
Search for a language, then click **Countries & map**. The interactive offline map highlights official/de facto official, regional official and other recorded usage. Click a country or its list entry for source estimates and script-variant details. The list can be filtered by status. The model adds 1,487 language-territory associations across 697 of the original 7,910 ISO language records and 257 countries and territories. The other language records remain searchable and display a clear no-data message. These estimates and classifications come from Unicode CLDR via Babel 2.18.0, not a complete or live census. Missing data does not mean the language is not spoken there. Map outlines: Natural Earth public domain; approximate small-territory points: CountryInfo and supplemental coordinates. The same two JSON files are still used for startup; no extra import is needed.

## Settings (3.3)
Click **Settings** in the top bar. Choose Light, Dark, or System (follows the device appearance), and select English, Español, Français, Deutsch, 简体中文 or 日本語 for the interface. The **Show Languages tab** checkbox controls whether Languages appears between Encyclopedia and Dictionary. The language database remains accessible through encyclopedia searches even when the dedicated tab is hidden. Settings are applied immediately and saved in browser local storage when available. Interface translations are built in; search queries and database articles/definitions, separate apps, map source notes and PDF guides retain their original language. No additional JSON file is needed.

## Apps
Click the arrow on the right. Calculator, Clock & Timer, and Videos are ordinary relative HTML links, opening separate browser tabs. Each page has a full screen button. Keep the clock tab open; browser throttling or sleep can delay timers or alarms. In Videos, click Connect folder and select your local `Videos- David` folder. Actual video media is not included. Browser support for video codecs and local storage varies.

## Project files
- `index.html`: search interface, dark mode, pagination and drawer.
- `data/knowledge-data.json`: stored encyclopedia and dictionary.
- `data/number-reference.json`: compact computed number range.
- `data/manifest.json`: counts and source metadata.
- `apps/calculator.html`, `apps/clock.html`, `apps/videos.html`: independent apps.
- `help.pdf`: quick start and reference guide.
- `how-to-start.pdf`: original quick-start PDF (startup procedure unchanged).
- `READMD.md`: this file (spelling requested); `README.md` is a conventional duplicate.
- `start.py`: optional Python 3 local launcher.
- `licenses/`: source notices for lexical datasets.

## Sources and limitations
Original OmniSearch content retained; ISO language and region data via pycountry, CMUdict, TextBlob, Hunspell en_US, Unicode 15.1 (Python unicodedata), and other original scientific datasets listed in the manifest. TextBlob sentiment lexicon includes WordNet glosses. See licenses and https://wordnet.princeton.edu/license-and-commercial-use and https://www.unicode.org/license.txt. The original reference facts were not independently re-verified. Online dictionary requests send the searched word to dictionaryapi.dev. No video files are uploaded by the local video player.

The original help PDF page describes version 3.0; its appended 3.1 page gives the current counts and Languages instructions.


## Version history (3.4)
Open Settings > Version history, choose a release, and click Switch version. Wait five seconds. Older pages have a Settings button if needed. Keep the versions folder intact. Each release has its original database; if opening directly, select that release’s data files when prompted. Prefer the root start.py local server. Future releases must preserve snapshots and update the embedded JSON registry on every archived index.html. See version-history.pdf.
