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

Hinweis im Wortlaut, den CIG für Fan-Werke vorgibt (Fankit Agreement, Ziff. 2.7):

> This site is not endorsed by or affiliated with the Cloud Imperium or Roberts Space Industries group of companies. All game content and materials are copyright Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC. All rights reserved.

Kostenlos, ohne Werbung, ohne Gebühren. Die Tools nutzen kein Material aus dem Fankit; Spielbilder sind von CIG geduldet, eine ausdrückliche Erlaubnis gibt es dafür nicht (Einschätzung, siehe RSI-Nutzungsbedingungen Abschnitt XIII).

---

## English

Third-party data is fetched **at build time** and baked into the page: star-head.de as reference; your screenshots stay in your browser. Terms of use of these sources were not checked. Run-time downloads: Google Fonts (OFL), tesseract.js 5.1.1 (Apache-2.0) from jsDelivr with SRI. This site is not endorsed by or affiliated with the Cloud Imperium or Roberts Space Industries group of companies. All game content and materials are copyright Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC. All rights reserved. Free, no ads, no fees; no Fankit material is used.
