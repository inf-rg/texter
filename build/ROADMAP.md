# Texter – Roadmap

Offene Änderungen am Programm. Erledigtes steht in `build/README.md`.

## Zu entfernen

- **Datenschutz für dieses Dokument** (Datei › Optionen › Speichern): beide Optionen samt Code entfernen.
  - „Beim Speichern meinen Namen aus Kommentaren, Änderungen und Dateieigenschaften entfernen“
  - „Beim Speichern Datum und Uhrzeit von Kommentaren und nachverfolgten Änderungen weglassen“

  Im Code: Abschnitt „Privacy for this document“ in `crates/ui-egui/src/options.rs` und der Befehl `file.privacyOptions` in der Engine. (Eingetragen 2026-12-04, Carsten)

- **Recherche-Assistent** (Register Verweise, Gruppe „Research“, Befehl „Researcher“): samt zugehörigem Code entfernen.

  Im Code: Befehl `references.researcher` in `crates/engine/src/cmd/citations.rs`, Eintrag in `crates/engine/src/catalog.rs`, Schaltfläche in `crates/ui-egui/src/ribbon/references.rs`, Tastenhinweis in `crates/ui-egui/src/keytips.rs` und das Symbol in `crates/ui-egui/src/icons.rs`. (Eingetragen 2026-12-04, Carsten)

- **Dokumentenvergleich** („Vergleichen“ im Register Überprüfen): samt allem zugehörigen Code entfernen.

  Im Code: Befehl `review.compare` mit `crates/engine/src/cmd/tools/compare.rs` (Registrierung in `cmd/tools/specs.rs`, Verweise in `session/run.rs`, `cmd/fmt_revisions.rs` und `catalog.rs`), Dialog in `crates/ui-egui/src/dialogs/dialogs_review.rs`, Schaltfläche in `ribbon/review.rs`, Tastenhinweis in `keytips.rs`, Aufruf in `app/commands.rs` und die Dateiauswahl in `file_dialogs.rs`. (Eingetragen 2026-12-04, Carsten)

## Zu ändern

- **Standardbenutzer heißt „Texter User“** statt „WordCraft User“. Das ist der Name, unter dem Kommentare und Änderungen erscheinen, solange niemand einen eigenen Namen eingetragen hat.

  Im Code: `author: "WordCraft User"` in `crates/engine/src/session/lifecycle.rs`, außerdem die Ausnahme in `crates/ui-egui/src/i18n/audit.rs`. (Eingetragen 2026-12-04, Carsten)

- **Standard-Korrektursprache Deutsch (Deutschland)**: Rechtschreib- und Grammatikprüfung sollen ohne weitere Einstellung mit Deutsch (Deutschland, de-DE) arbeiten. (Eingetragen 2026-12-04, Carsten)

- **„WordCraft“ und „WordCrafter“ heißen für Nutzer „Texter“**: überall, wo der Name sichtbar ist (Fenstertitel, Menüs, Dialoge, Meldungen, Hilfetexte, Seitentitel im Browser). Ausnahme: Im Copyright-Vermerk bleibt „WordCraft“ stehen, ebenso der Hinweis, dass Texter auf WordCraft beruht, und die Lizenzangaben (MIT/Apache-2.0). Siehe auch den Eintrag „Texter User“ oben.

  Im Code: die Texte in `crates/ui-egui/src` und `apps/wordcraft-web` (Seitentitel in `index.html`), außerdem die deutschen Texte in `build/texter-de.tsv`. (Eingetragen 2026-12-04, Carsten)

- **.texter-Dateien nicht mit Microsoft Word öffnen lassen**: Texter speichert die Datei als mit Passwort verschlüsseltes Word-Paket (Office-Verschlüsselung, die der Code schon kann). Das Passwort ist fest eingebaut und für alle gleich. Texter und das Lehrermodul öffnen die Datei ohne Nachfrage. Word fragt dagegen nach einem Passwort, und auch Umbenennen in `.docx` hilft nicht.

  Grenze: Der Quellcode ist öffentlich, das Passwort lässt sich dort also finden. Das ist eine Hürde gegen das Bearbeiten in Word, kein Schutz gegen Fachleute. Ältere, unverschlüsselte .texter-Dateien sollen weiter geöffnet werden können.

  Im Code: Speichern in `cmd/file.rs` und `app/commands.rs` (Web), Öffnen über `check_openable` (Patch 10). (Eingetragen 2026-12-04, Carsten)

## Zu übersetzen

- **Menü „Paragraph Tools“** (Start-Register): Der Titel und alle Befehle sind noch englisch und müssen ins Deutsche übersetzt werden:
  - Paragraph Tools
  - Split Lines into Paragraphs
  - Add Blank Paragraphs Between
  - Separate Paragraphs
  - Delete Blank Paragraphs
  - Remove Leading Spaces
  - Remove Extra Spaces
  - Indent Leading Spaces
  - Indents to Leading Spaces
  - Join Lines
  - Delete Blank Paragraphs in the Whole Document
  - Remove Leading Spaces in the Whole Document
  - Remove Extra Spaces in the Whole Document

  Die deutschen Texte kommen in `build/texter-de.tsv`. Im Code stehen die Befehle in `crates/engine/src/cmd/para.rs` und das Menü in `crates/ui-egui/src/ribbon/home.rs`. (Eingetragen 2026-12-04, Carsten)

- **Schaltfläche „Track Changes“** (Register Überprüfen, Gruppe Änderungen): noch englisch, soll auf Deutsch heißen (z. B. „Änderungen nachverfolgen“). Beide Zustände betroffen, ausgeschaltet `Track\nChanges` und eingeschaltet `Track\nChanges ✓`.

  Im Code: `crates/ui-egui/src/ribbon/review.rs` (Beschriftung mit Zeilenumbruch, daher eigener Eintrag in `build/texter-de.tsv`). (Eingetragen 2026-12-04, Carsten)

- **Menüs „Annehmen“ und „Ablehnen“** (Register Überprüfen, Gruppe Änderungen): Vier Einträge sind noch englisch, die übrigen sind schon übersetzt.
  - Accept and Move to Next
  - Accept All Changes and Stop Tracking
  - Reject and Move to Next
  - Reject All Changes and Stop Tracking

  Im Code: `crates/ui-egui/src/ribbon/review.rs`; die deutschen Texte kommen in `build/texter-de.tsv`. (Eingetragen 2026-12-04, Carsten)
