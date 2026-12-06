# Quellen und Drittanbieter · Sources and third parties

Stand 06.12.2026. Der Screenshot-Auswerter holt fremde Daten **beim Bau** (Python-Skripte, `urllib`) und legt sie in die Seite; im Browser lädt er zur Laufzeit nur, was unter „Zur Laufzeit nachgeladen“ steht.

**Spalte „Bedingungen“:** „nicht geprüft“ = keine Nutzungsbedingungen gefunden oder nicht gelesen (Stand 06.12.2026).

## Daten

| Quelle | Was | Weg | Bedingungen |
|---|---|---|---|
| [star-head.de](https://star-head.de) | Warenliste und letzte Preise als Referenz (Namensabgleich, Plausibilität) | `referenz_aktualisieren.py` → `referenz.json`, beim Bau eingebettet | nicht geprüft |
| Deine Bildschirmfotos | Handelskonsolen | werden nur in deinem Browser gelesen, nichts wird versendet | — |

## Zur Laufzeit nachgeladen

| Was | Von | Lizenz | Hinweis |
|---|---|---|---|
| Schriften Exo 2 und Rajdhani | Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) | SIL Open Font License | ohne Verbindung Systemschriften; Google sieht dabei deine IP-Adresse |
| tesseract.js 5.1.1 | cdn.jsdelivr.net (mit SRI-Prüfsumme) | Apache-2.0 | Texterkennung, erst beim ersten Gebrauch; Kern und Sprachdaten lädt die Bibliothek nach ihrer Voreinstellung selbst nach (vermutlich ebenfalls jsDelivr, nicht geprüft) |

## Marke und Fan-Hinweis

Inoffizielle Fan-Seite, nicht mit Cloud Imperium Games verbunden (Hinweis nach Abschnitt XIII der [RSI-Nutzungsbedingungen](https://robertsspaceindustries.com/en/tos), Stand 30.10.2026). Star Citizen® ist eine Marke von Cloud Imperium Games. Kostenlos, ohne Werbung, ohne Gebühren.

---

## English

Third-party data is fetched **at build time** and baked into the page: star-head.de as reference; your screenshots stay in your browser. Terms of use of these sources were not checked. Run-time downloads: Google Fonts (OFL), tesseract.js 5.1.1 (Apache-2.0) from jsDelivr with SRI. This is an unofficial Fansite, not affiliated with Cloud Imperium Games; Star Citizen® is a trademark of CIG; game content © CIG. Free, no ads, no fees.
