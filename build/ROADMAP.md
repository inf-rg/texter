# Texter – Roadmap

Offene Änderungen am Programm. Erledigtes steht in `build/README.md`.

## Zu entfernen

- **Datenschutz für dieses Dokument** (Datei › Optionen › Speichern): beide Optionen samt Code entfernen.
  - „Beim Speichern meinen Namen aus Kommentaren, Änderungen und Dateieigenschaften entfernen“
  - „Beim Speichern Datum und Uhrzeit von Kommentaren und nachverfolgten Änderungen weglassen“

  Im Code: Abschnitt „Privacy for this document“ in `crates/ui-egui/src/options.rs` und der Befehl `file.privacyOptions` in der Engine. (Eingetragen 2026-12-04, Carsten)

## Zu ändern

- **Standardbenutzer heißt „Texter User“** statt „WordCraft User“. Das ist der Name, unter dem Kommentare und Änderungen erscheinen, solange niemand einen eigenen Namen eingetragen hat.

  Im Code: `author: "WordCraft User"` in `crates/engine/src/session/lifecycle.rs`, außerdem die Ausnahme in `crates/ui-egui/src/i18n/audit.rs`. (Eingetragen 2026-12-04, Carsten)
