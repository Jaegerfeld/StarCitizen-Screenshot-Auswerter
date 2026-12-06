# StarCitizen Screenshot-Auswerter

Liest **Screenshots der Handelskonsolen** in Star Citizen (Reiter „Kaufen" und „Lokaler Marktwert") direkt **im Browser** aus und macht daraus eine **Prüftabelle** plus **JSON/CSV**: Ware, Preis je SCU, Bestand, Status, Ort, Zeitpunkt. Nichts wird hochgeladen, die Texterkennung läuft auf deinem Rechner.

**🌐 Online-Version:** im SC Cockpit: https://jaegerfeld.github.io/sc-cockpit/#/fracht/auswerter · Einzelseite: https://jaegerfeld.github.io/StarCitizen-Screenshot-Auswerter/app.html

Gedacht für zwei Dinge:

1. **star-head.de entlasten** – wer dort Preise pflegt, muss die Konsole nicht mehr abtippen, sondern prüft eine Tabelle und gibt die Datei weiter.
2. **Eigene Daten** – der Export lässt sich in den [Handels-Planer](https://github.com/Jaegerfeld/StarCitizen-Handels-Planer) laden (Ordner `eigene_daten/`) und ergänzt dort die star-head-Daten um die eigenen, frischen Preise.

## So geht's

1. **Vor dem Screenshot im Spiel:** links unter „Deine Inventare" den **Standort auswählen**. Dann steht der Ort im Bild und wird zugeordnet. Ohne Auswahl zeigt das Feld nur „Standort wählen".
2. **Frontal auf die Konsole schauen** und per SC-Screenshot-Taste (**Druck**, Datei `ScreenShot-JJJJ-MM-TT_hh-mm-ss-xxx.jpg` im Ordner `StarCitizen\LIVE\screenshots`) oder einem beliebigen Tool aufnehmen. Lange Listen: scrollen und mehrere Screenshots machen, die Auswertung führt sie zusammen.
3. **Seite öffnen** (online oder `SC_Screenshot_Auswerter.html` per Doppelklick) und die Bilder hineinziehen – einzeln oder ein ganzer Ordner. Je Bild dauert die Erkennung etwa 15 Sekunden; die Serien erscheinen, sobald sie gelesen sind.
4. **Prüfen:** Gelb markierte Zeilen gegen den Screenshot prüfen (Link in der Spalte „Bild"). Passen die Werte: **✓** klicken (oder „Alle offenen in dieser Serie bestätigen"). Passen sie nicht: Ware, Preis oder Bestand direkt in der Zelle korrigieren. Ist die Zeile keine Ware (Icon-Müll): **✕** entfernt sie aus dem Export. Der Zähler „noch zu prüfen" zeigt, wann alles durchgesehen ist; beim Export fragt die Seite nach, wenn noch gelbe Zeilen offen sind. Bei mehrdeutigem Ort (z. B. Orison: TDD oder Municipal Services) den Shop im Kopf der Serie wählen.
5. **Herunterladen:** „JSON" oder „CSV" – die Datei enthält die geprüften Werte.

## Was erkannt wird

| Reiter in der Konsole | Bedeutung | Spalten |
|---|---|---|
| **Kaufen** (Shop verkauft) | Du kaufst dort ein | Ware, Preis ¤/SCU, **Bestand SCU**, Status (z. B. „Sehr niedrige Bestände") |
| **Lokaler Marktwert** (Shop kauft) | Du verkaufst dort | Ware, Preis ¤/SCU, Status (z. B. „Ausverkauft") |

- Der aktive Reiter wird an der hell hinterlegten Reiter-Beschriftung erkannt, der Ort am Feld „Deine Inventare", der Zeitpunkt am SC-Dateinamen.
- Jedes Bild wird zweimal gelesen (zwei Kontraste); das Währungszeichen ¤ wird an seiner Glyphenform erkannt, damit aus „¤10.000" nicht „110.000" wird.
- Warennamen werden gegen die star-head-Warenliste abgeglichen, Preise gegen den letzten bekannten star-head-Preis plausibilisiert. Jede Unsicherheit steht als Hinweis in der Zeile; nichts wird stillschweigend geraten.
- Die Referenz (Waren, Shops, letzte Preise) steckt in der Seite und kommt aus der täglichen `data.json` des Handels-Planers; der Knopf „Neuesten Stand laden" holt sie frisch von GitHub Pages.

## Windows-OCR als Alternative

Die eingebaute Windows-OCR liest etwas genauer als die Browser-Erkennung, braucht aber Windows. Ordner oder Bilder auf `Windows_OCR_lesen.bat` ziehen: `ocr_engine.ps1` schreibt `ocr_words.json` neben die Screenshots; diese Datei dann in die Seite ziehen. Auswertung, Prüftabelle und Export sind dieselben.

## Grenzen (Stand 0.5.0)

- **Schräg aufgenommene Konsolen** (bis etwa 30° Verkantung): Die Seite entzerrt das rechte Panel über vier Ecken (automatisch gefunden oder von dir angeklickt) und stellt den Text per Schwellwert frei. Das liest spürbar schlechter als frontal; der Standort wird dabei oft nicht erkannt, dann den Shop von Hand wählen. Frontal davorstellen bleibt der beste Weg.
- Deutscher und englischer Spiel-Client werden erkannt (Reiter, Abschnitte, Status, Standort-Feld); die Dateiliste zeigt je Bild den erkannten Client. Andere Sprachen nicht.
- Zeigt die Konsole den Preis „je Container“ (`/UNITS`, wenn im Spiel eine Containergröße angewählt ist), rechnet die Seite über den star-head-Referenzpreis auf je SCU um und vermerkt den Teiler; ohne Referenz bleibt die Zeile zu prüfen.
- Warennamen kommen nur aus der Warenliste der Referenz. Eine Lesung wird einem dieser Namen zugeordnet (auch über ein Wort, das nur in einem Namen vorkommt) oder bleibt als „Ware nicht erkannt“ offen. Eine brandneue Ware fehlt, bis die Referenz sie kennt (`python auswerter_bauen.py --referenz` oder „Neuesten Stand laden“).
- Einzelne Preise bleiben unlesbar (z. B. wenn ein Icon in die Zahl ragt); sie sind markiert, nicht geraten.

## Dateiformat

`auswertung.json` / `auswertung.csv` (Semikolon, UTF-8): `system`, `ort`, `shop`, `standort_im_bild`, `art` (Kauf/Verkauf, aus Sicht des Spielers), `ware`, `preis_auec_scu`, `bestand_scu` (nur Kauf), `status`, `stand` (Zeitpunkt des Screenshots), `bild`, `konfidenz` (`ok` = Erkennung ohne Zweifel, `bestaetigt` = vom Menschen geprüft, `korrigiert` = vom Menschen geändert, `pruefen` = noch ungeprüft), `hinweise`. Schema-Kennung `sc-konsole-export/1`. Das Format ist ein Vorschlag und wird angepasst, sobald star-head ein Einreichformat festlegt.

## Selbst bauen

```bash
python auswerter_bauen.py             # bettet referenz.json in die App ein -> SC_Screenshot_Auswerter.html
python auswerter_bauen.py --referenz  # zieht vorher die Referenz frisch von GitHub Pages
```

Nur Python-Standardbibliothek. Die Online-Version wird täglich (05:30 UTC, nach dem Handels-Planer) per GitHub Actions neu gebaut.

## Lizenz

BSD-3-Clause, siehe `LICENSE`. This site is not endorsed by or affiliated with the Cloud Imperium or Roberts Space Industries group of companies. All game content and materials are copyright Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC. All rights reserved. Alle Quellen mit Bedingungen: [QUELLEN.md](QUELLEN.md). Texterkennung: [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0).
