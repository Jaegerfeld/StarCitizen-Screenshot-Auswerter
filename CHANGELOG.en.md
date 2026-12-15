# Changelog

All notable changes to this project. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), versions follow [SemVer](https://semver.org/). German version: [CHANGELOG.md](CHANGELOG.md).

## [0.10.1] – 2026-12-15

### Changed
- **Starts in your browser's language.** On the first visit the page now appears in the language of your browser: German for a German browser, otherwise English. A choice with **DE | EN** still applies and stays saved.

## [0.10.0] – 2026-12-15

### Added
- **“What's new?” in English.** In the English view the changelog now reads in English, all versions back to 0.1.0. The link at the bottom leads to the English file on GitHub.

## [0.9.5] – 2026-12-15

### Changed
- **English view:** the hint on the button “Load latest reference” is now in English too.

## [0.9.4] – 2026-12-06

### Changed
- The fan notice now uses the wording CIG requires for fan works (Fankit Agreement, section 2.7: “This site is not endorsed by or affiliated with …”) instead of a sentence of our own; it names the rights holders Cloud Imperium Rights LLC and Ltd.

## [0.9.3] – 2026-12-06

### Changed
- Sources brought up to date: new file `QUELLEN.md` (data, terms, fonts, tesseract.js), linked from the README and the page footer.
- Fan notice in the wording of the RSI terms of service (“Unofficial fan site … game content © CIG”).

## [0.9.2] – 2026-11-26

### Changed
- **This tool's address now redirects to the SC Cockpit.** The Screenshot Reader has moved into the [SC Cockpit](https://jaegerfeld.github.io/sc-cockpit/): Cargo (Screenshot reader). If you open https://jaegerfeld.github.io/StarCitizen-Screenshot-Auswerter/, you land in the matching area there; online your data is the same because cockpit and tool use the same browser storage.
- This page itself can still be reached: https://jaegerfeld.github.io/StarCitizen-Screenshot-Auswerter/app.html. Nothing has changed in the tool.

## [0.9.1] – 2026-11-22

### Fixed
- The header said “Nothing leaves your computer”, but the text recognition (Tesseract.js) and its language data come from the internet. Now it says exactly that: the screenshots stay on your computer, only the text recognition and, on request, the reference are loaded.

## [0.9.0] – 2026-11-21

### Added
- **“Manual + how-to” button in the header** (before “What's new?”): opens a dialog with tabs – quick guide, step-by-step tutorials and questions – in German and English; it follows the language setting even while it is open. The texts are in `ANLEITUNG.md` and `MANUAL.md` and are baked into the page like the changelog, so they also work in the offline copy.
- Shared header kit 4 (`kopfzeile.py`, byte-identical in all five tools); the small Markdown reader now also knows numbered lists.

## [0.8.1] – 2026-11-19

### Fixed
- **A price of 0 counted as a price.** Prices are always positive. If the leading digits were missing when reading (“OOO/SCU”), the table used to show 0, sometimes even as “ok”. Now it says “price unreadable” with the characters that were read; a second, good reading of the same picture wins. A price of 0 entered by hand is exported as empty.
- Test run with the 56 pictures from testers: rows with a price of 0 from 12 → 0.

## [0.8.0] – 2026-11-19

### Changed
- **Commodity names only from the commodity list.** The console only shows the commodities in the reference; the page matches every reading to one of these names or leaves it open. New about this:
  - A word that occurs in only one commodity name is enough (“!Spirits” → Distilled Spirits, “LUMINALIA GESCHENK” → Luminalia Gift, “CONSTRUCTION” → Construction Materials).
  - Remains of the “stock” column stuck to the name and sizes at the end of the row no longer interfere (“COBALT BESTAUD” → Cobalt, “COPPER BESTRO” → Copper instead of Copper (Ore), “HADANITE O SUI” → Hadanite).
  - The size in the line below “SHIP AMMUNITION” (“SIZE S3”) belongs to the name: ammunition sizes 1–7 appear as rows of their own instead of merged.

### Fixed
- **Stock lines were read as commodities of their own** and took price and stock away from the commodity above (“MITTLERE BESTÄNDE 107 SCU”, “NICHT VORRÄTIG 0 SCU”, “MAXIMALE” read as “NAXINATE”, which used to count as Carinite). They now belong to the commodity above.
- The balance line (“… AUEC”) is never read as a commodity any more.
- Test run with 56 pictures from one tester (Windows OCR): rows without a recognised commodity down from 25 to 3, rows to check down from 113 to 83; the remaining hints are real doubts (for example “STIN”: Tin or Stims?).

## [0.7.2] – 2026-11-10

### Changed
- **“More tools” now also lists the new ship purchase planner.** The shared files `kopfzeile.py` and `sc_design.py` now apply to five tools.

## [0.7.1] – 2026-11-01

### Changed
- **Comments and docstrings** follow the standard of [situation-report](https://github.com/Jaegerfeld/situation-report): a header block with author, license and purpose in every source file, English docstrings in Google style with `Args`/`Returns`/`Raises`, `#:` comments on constants, one sentence above every JavaScript function of the page. Nothing changes in behaviour.
- New file `CONTRIBUTING.md` with the shared rules of all four SC tools (checks, comments, versions, shared files).

## [0.7.0] – 2026-11-01

### Added
- **Shared design** of all four SC tools in `sc_design.py` (identical in all four repositories, like `kopfzeile.py`): colours for light and dark, fonts (Rajdhani for headings, Exo 2 for text), buttons, input fields, focus frames, delete button style.
- **Phone and tablet:** on narrow screens (below 920 px) tools with several areas show tabs at the top instead of columns side by side; the main content comes first. On touch devices buttons, fields and checkboxes are at least 44 px. No more sideways scrolling at 390 px width; wide tables only scroll inside their frame.
- More compact header on the phone: the one-liner is cut to two lines, “More tools” folds out.

### Changed
- Selection fields no longer get wider than the screen on the phone.

## [0.6.0] – 2026-11-01

### Added
- **“What's new?”** in the header: shows this changelog in a dialog, with the current version in the title and a link to the file on GitHub. The text is taken from `CHANGELOG.md` at build time and also works in the offline copy. Close it with Esc, a click outside or ✕.

### Changed
- **Uniform header** in all four SC tools (blueprint, Wikelo and trade planner, screenshot reader): kicker, title with version, one-liner, action row (language DE | EN with the active language visible, light/dark, “What's new?”, tool actions, “Load latest build”), a separate row “More tools” with the same targets in the same order, data line. The source is `kopfzeile.py`, identical in all four repositories.
- The GitHub link is now in the “What's new?” dialog instead of the header (as in all tools).

## [0.5.0] – 2026-10-29

### Added
- **English game client:** tabs BUY / LOCAL MARKET VALUE, sections IN STOCK / OUT OF STOCK / SELLABLE CARGO / IN DEMAND / NO DEMAND / CANNOT SELL, status lines (VERY LOW … MAX INVENTORY, … DEMAND), SHOP QUANTITY, YOUR INVENTORIES / SELECT LOCATION. German and English run through the same logic; the file list shows the recognised client for each picture, the export carries it in the field `client`.
- **Price per container** (`¤ …/UNITS`, when a container size is selected in the game): converted to a price per SCU using the star-head reference price (the divisor 2–32 is noted), otherwise marked “to check”.

### Changed
- Hint text and README: take screenshots in the game with **Print** (German **Druck**), not F12.

## [0.4.0] – 2026-10-28

### Added
- **Tilted shots** (up to about 30° of tilt): if the rough reading finds no tabs, the right-hand panel is straightened (homography from four corners) and the bright text is isolated by a threshold before Tesseract reads. The page first looks for the corners by itself (largest bright glass area); if that fails, it asks for four clicks on the corners of the panel. Corners you have set stay valid for the following pictures of the same size as long as they fit. Pictures read at an angle are marked in the file list.

## [0.3.0] – 2026-10-28

### Added
- **Confirming:** ✓ per row (values checked, they are right) and “Confirm all open rows in this series”. Confirmed rows lose their marking and go into the export with `konfidenz = bestaetigt`; the counter “still to check” counts down per series and overall. On export the page asks if yellow rows are still open.

## [0.2.1] – 2026-10-28

### Fixed
- `auswerter_bauen.py --referenz` passed the command line on to `referenz_aktualisieren`; the Pages build stopped with “No such file: --referenz”. The reference also accepts the tenth field (source) in the trade planner's `data.json` from 1.3.0 on.

## [0.2.0] – 2026-10-28

### Added
- **Browser app** `SC_Screenshot_Auswerter.html` (like the SC planners: one file, online on GitHub Pages): pictures by drag and drop or folder choice, text recognition in the browser with Tesseract.js (deu+eng), progress per picture, check table with editable cells, shop choice, JSON/CSV download, DE/EN, light/dark, a “Load latest” button for the reference.
- ¤ recognised by the shape of the glyph (square, lower than digits), fine reading of the location as a text block at two magnifications, the panel narrowed down by the labels of the tabs.
- `auswerter_bauen.py` embeds `referenz.json` in the app; the workflow builds daily (05:30 UTC) and publishes to Pages.
- `Windows_OCR_lesen.bat`: optionally use the Windows OCR (drag `ocr_words.json` onto the page).

### Changed
- The evaluation logic now only lives in JavaScript (one logic for words from Tesseract and from Windows OCR); `auswerter.py` and `pruefseite.html` are gone.

## [0.1.0] – 2026-10-28

### Added
- First prototype: read screenshots of trading consoles (German client) with Windows OCR – location, active tab (buy / local market value), commodity, price ¤/SCU, stock, status, time from the SC file name.
- Names matched against the star-head commodity list, shop assigned through the location (if ambiguous, a suggestion based on overlapping commodities), price plausibility against the last star-head value.
- Several scrolled screenshots of the same series are merged; two OCR readings per picture, contradictions are marked.
- Check table `auswertung.html` (editable, doubts marked, shop choice, JSON/CSV download, DE/EN, light/dark) as well as `auswertung.json` and `auswertung.csv` (schema `sc-konsole-export/1`).
- `referenz_aktualisieren.py` takes the reference data from the trade planner's `data.json`.
