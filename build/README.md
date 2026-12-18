# Texter

Texter ist ein Textverarbeitungsprogramm für den Browser, angepasst für Projektarbeiten am Rhein-Gymnasium Köln.

Es beruht auf [WordCraft](https://github.com/storytold/wordcraft) (Version siehe `build/config.env`) und ist gegenüber dem Original so verändert:

- Der Discord-Code ist vollständig entfernt (`build/01-discord-entfernen.patch`).
- Oberfläche, Rechtschreibung und Silbentrennung gibt es nur auf Deutsch und Englisch.
- Entfernt für Projektarbeiten (`build/02-entschlacken.patch`): Sendungen/Serienbrief (mit Umschlägen und Etiketten), Entwickler-Tab, Vorlesen und Diktieren, „Als Standard-App festlegen“, Update-Prüfung, die Agenten-/MCP-Schnittstelle (Optionen-Seite „Agents“, `window.wordcraft` im Browser, `wordcraft-cli mcp`) und die Mustervorlagen Handbuch, Brief und Lebenslauf.
- Schreibprotokoll (`build/10-schreibprotokoll.patch`): Texter speichert Dokumente als `.texter` (intern ein `.docx`) und legt darin ein Arbeitsprotokoll ab (Teil `customxml/texterprotokoll.xml`): Schreibsitzungen, Schreibzeit, Wortzahl, getippte und gelöschte Zeichen, Einfügungen getrennt nach „aus diesem Dokument“ und „von außen“, große Einfügungen ab 300 Zeichen. Textinhalte stehen nicht darin. Jede Sitzung trägt eine SHA-256-Prüfsumme über die vorige (Hash-Kette); ein von Hand geändertes Protokoll wird als verändert angezeigt. Geöffnet werden nur `.texter`-Dateien mit Protokoll, gespeichert wird nur als `.texter`, eine Kopie ohne Protokoll gibt es nur als PDF. Die Statusleiste zeigt „Protokoll läuft“; ein Klick darauf oder *Überprüfen → Arbeitsstatistik* zeigt die Tabelle.
- Nur PDF-Export (`build/11-nur-pdf-export.patch`): Alle anderen Export- und Speicherformate sind samt Code entfernt (PNG-Bild, Word-XML, Word 2003, OpenDocument, RTF, HTML, Markdown, Text, LaTeX, Word-Vorlagen und „Als Vorlage speichern“, in der Kommandozeile `render`, `text` und `convert --format`). Übrig bleiben Speichern als `.texter`, PDF-Export und Drucken.
- Bearbeitungsjournal (`build/13-bearbeitungsjournal.patch`): Neben dem Protokoll legt Texter ein Journal aller Textänderungen ab (Teil `customxml/texterjournal.xml`): Ort, entfernter und eingefügter Text; Tippen wird in 10-Sekunden-Blöcken zusammengefasst. Text, der von außen eingefügt wurde (nicht vorher im selben Dokument kopiert oder ausgeschnitten), ist mit dem öffentlichen Schlüssel der Schule versiegelt (X25519 Sealed Box) und nur mit dem Lehrermodul lesbar; im Journal sehen Schüler nur seine Länge. Beim Öffnen wird das Journal nachgespielt und muss den Text der Datei ergeben, und seine SHA-256-Prüfsumme steht in der Hash-Kette des Protokolls. *Arbeitsstatistik* zeigt das Ergebnis der Prüfung, das Journal und „Journal entfernen…“ (nach der Bewertung; die Kennzahlen bleiben, das Entfernen wird vermerkt). Der öffentliche Schlüssel kommt beim Bau aus `TEXTER_PUBLIC_KEY` in `build/config.env`; ist er leer, wird von außen eingefügter Text nur mit seiner Länge vermerkt.
- Schlüssel vom Schulserver (`build/15-schluessel-vom-server.patch`): Den öffentlichen Schlüssel für versiegelte Einfügungen holt Texter bei jedem Start von der Adresse `TEXTER_SCHLUESSEL_URL` in `build/config.env` (eine `schluessel.json` im Webspace der Schule) und merkt ihn sich im Browser. Jede `.texter`-Datei merkt sich zusätzlich den Schlüssel, mit dem sie zuletzt versiegelt hat, und benutzt ihn, wenn der Server nicht erreichbar ist. Ein Schlüsselwechsel in einem Dokument wird in der Arbeitsstatistik als Warnung angezeigt. Dateien für den Server und Anleitung: `build/schulserver/`.
- Name im Browser (`build/14-name-texter.patch`): Seitentitel, Ladehinweis („Loading Texter…“) und die Meldung bei einem Startfehler nennen Texter statt WordCraft.
- Deutsche Texte für die Texter-Ergänzungen: `build/texter-de.tsv`, beim Bau an den deutschen Katalog von craft-i18n angehängt.
- Lizenzhinweis (`build/12-lizenz-mit.patch`): Der Dialog *Info* nennt die MIT-Lizenz und die Anpassungen für Texter.

## Aufruf

Über GitHub Pages: https://inf-rg.github.io/texter/

## Neu bauen

Die Seite im Hauptverzeichnis wird automatisch von GitHub Actions gebaut (`.github/workflows/texter-build.yml`), sobald sich etwas in `build/` ändert, oder von Hand über *Actions → Texter bauen → Run workflow*.

- Andere WordCraft-Version oder Sprachen: `build/config.env` anpassen.
- Weitere Änderungen am Programm: als zusätzliche `.patch`-Datei in `build/` ablegen (werden in Namensreihenfolge angewendet).

Dateien außerhalb von `build/` und `.github/` werden bei jedem Bau überschrieben.

## Lizenz

WordCraft steht wahlweise unter MIT oder Apache-2.0. Texter nutzt WordCraft unter der **MIT-Lizenz** (`LICENSE-MIT`); der ursprüngliche Copyright-Vermerk „Copyright (c) 2026 ArtCraft Team and the WordCraft contributors“ bleibt erhalten. Anpassungen für Texter: Copyright (c) 2026 Carsten Reinhardt, Rhein-Gymnasium Köln, ebenfalls unter der MIT-Lizenz. `LICENSE-APACHE` liegt bei, weil es zum Original gehört. Schriften und andere Bestandteile haben eigene Lizenzen, siehe `ATTRIBUTION.md`, `NOTICE` und die `OFL-*.txt`-Dateien.
