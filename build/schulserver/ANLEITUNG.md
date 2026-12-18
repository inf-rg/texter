# Schlüssel auf dem Schulserver

Texter versiegelt Text, der von außen eingefügt wird, mit dem öffentlichen Schlüssel der Schule. Diesen Schlüssel holt Texter bei jedem Start vom Schulserver. Lesen kann den versiegelten Text nur das Lehrermodul mit dem passenden privaten Schlüssel.

## Einmalig einrichten

1. **Schlüsselpaar erzeugen:** `schluessel-erzeugen.html` auf dem eigenen Computer im Browser öffnen (Doppelklick genügt) und auf „Neues Schlüsselpaar erzeugen“ klicken. Es werden zwei Dateien heruntergeladen:
   - `schluessel.json`: der öffentliche Schlüssel, kommt auf den Server.
   - `texter-privater-schluessel.json`: der private Schlüssel. Er bleibt auf diesem Computer, kommt nie auf den Server oder ins Repository und wird später ins Lehrermodul eingebaut. Sicher aufbewahren.
2. **Hochladen per FTP:** Im Webspace der Schule im Hauptverzeichnis (dort, wo Joomla liegt) einen Ordner `texter` anlegen und hineinladen:
   - `schluessel.json`
   - `.htaccess` (aus diesem Ordner; der Name beginnt mit einem Punkt, im FTP-Programm ggf. versteckte Dateien anzeigen lassen)
3. **Prüfen:** `https://<schuldomain>/texter/schluessel.json` im Browser öffnen. Es muss der Text mit `"format": "texter-schluessel-v1"` erscheinen. Die Adresse muss mit `https://` beginnen, sonst blockiert der Browser den Abruf aus Texter.
4. **Adresse eintragen:** In `build/config.env` bei `TEXTER_SCHLUESSEL_URL=` die Adresse aus Schritt 3 eintragen. Danach baut GitHub Texter einmal neu. Das ist nur beim ersten Mal nötig.

Joomla bleibt unberührt. Die `.htaccess` erlaubt nur `https://inf-rg.github.io` den Abruf (CORS) und braucht das Apache-Modul `mod_headers`, das bei üblichen Webhostern aktiv ist.

## So verhält sich Texter

- Beim Start holt Texter `schluessel.json` und merkt sich den Schlüssel im Browser. Ist der Server nicht erreichbar, nimmt Texter den gemerkten.
- Jede `.texter`-Datei merkt sich außerdem den Schlüssel, mit dem sie zuletzt versiegelt hat. Hat der Browser noch keinen Schlüssel (neuer Rechner, Server nicht erreichbar), versiegelt Texter mit dem aus der Datei weiter. Gespeichert wird in jedem Fall.
- Wird ein Dokument mit einem anderen Schlüssel weitergeschrieben als zuvor, steht in der *Arbeitsstatistik* eine Warnung mit dem Zeitpunkt des Wechsels. Ein von Hand geänderter Schlüssel in der Datei fällt außerdem über die Prüfsumme des Protokolls auf („verändert“).
- Gibt es gar keinen Schlüssel, wird von außen eingefügter Text nur mit seiner Länge vermerkt.

## Schlüssel wechseln

Neues Schlüsselpaar wie oben erzeugen und nur die neue `schluessel.json` hochladen. Texter benutzt den neuen Schlüssel ab dem nächsten Start, ohne Neubau. Den alten privaten Schlüssel und das alte Lehrermodul behalten: Text, der vorher versiegelt wurde, lässt sich nur damit lesen.
