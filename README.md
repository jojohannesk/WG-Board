# Die Box: WG-Einkaufsliste + Abrechnung fürs Küchen-Tablet

Eine einzelne Web-App (`index.html`) für das Xiaomi Pad 6 in der Küche.
Ihr tragt ein, was fehlt, hakt beim Einkaufen ab, wer gekauft hat und was es gekostet hat.
Die **Abrechnung** zeigt dann, wer wem wie viel überweisen muss.
Alle Kosten werden gleichmäßig auf alle WG-Mitglieder geteilt, und die App berechnet dafür die kleinstmögliche Zahl an Überweisungen.

Die Daten liegen **nur auf dem Tablet** (im Browser-Speicher). Es gibt keinen Server, keine Anmeldung und keine Cloud.

## Bedienung
1. **⚙︎ Einstellungen**: WG-Mitglieder mit Namen und Farbe anlegen. Hier lässt sich auch die Schnellauswahl (Klopapier, Spüli …) anpassen.
2. **Etwas fehlt**: oben eintippen oder einen Schnellauswahl-Chip antippen.
3. **Eingekauft**: die gekauften Sachen antippen (mehrere gehen auch, wenn sie aus einem Einkauf stammen), dann **✓ Gekauft** drücken, die Person wählen und den Betrag eingeben.
   Einkäufe, die nicht auf der Liste standen, trägst du rechts über **+ Einkauf ohne Liste eintragen** ein.
4. **Monatsende**: Unter **Abrechnung** steht, wer wem wie viel schuldet. Nach dem Überweisen auf **Abrechnung abschließen** drücken. Dann beginnt ein neuer Zeitraum, und der alte bleibt unter „Frühere Abrechnungen“ einsehbar.

Wer sich vertippt hat, kann Einkäufe in der Abrechnung über das Mülleimer-Symbol löschen. Die Sachen landen dann wieder auf der Liste.

**Sprache:** Oben rechts schaltet **DE / EN** die ganze Oberfläche zwischen Deutsch und Englisch um. Gängige Sachen wie Klopapier, Spülmittel oder Milch werden dabei mitübersetzt (Toilet paper, Dish soap, Milk). Selbst eingetippte Sachen bleiben so, wie sie geschrieben wurden.

**Schriften:** Die verspielten Schriften (Fredoka, Nunito) kommen von Google Fonts und werden nach dem ersten Laden zwischengespeichert. Ohne Internet beim allerersten Start fällt die App auf eine Systemschrift zurück.

## Aufs Tablet bringen

### Variante A (empfohlen): kostenlos über GitHub Pages hosten
1. Auf github.com ein neues **öffentliches** Repository anlegen (z. B. `wg-board`).
2. Mit „Add file → Upload files“ alle Dateien aus diesem Ordner hochladen: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Unter *Settings → Pages → Branch: main / root* speichern. Nach etwa einer Minute ist die App unter `https://<dein-name>.github.io/wg-board/` erreichbar.
4. Diese Adresse auf dem Tablet öffnen. Sie funktioniert danach auch ohne Internet.

Es wird nur der App-Code hochgeladen. Eure Einkäufe und Namen bleiben auf dem Tablet.
Bei Updates lädst du einfach die neue `index.html` hoch.

### Variante B: ohne Hosting
`index.html` per USB aufs Tablet kopieren und in Fully Kiosk als `file:///sdcard/Download/index.html` öffnen.
Auch das funktioniert, nur die Offline-/App-Installation (PWA) fällt weg, was im Kiosk-Betrieb egal ist.

## Tablet als Küchen-Board einrichten
1. Im Play Store **Fully Kiosk Browser** installieren (die Grundfunktionen sind gratis).
2. *Start URL* = die Adresse aus Variante A (bzw. B).
3. Empfohlene Einstellungen:
   - *Web Content Settings → Enable File Downloads* an (für das Backup)
   - *Device Management → Keep Screen On* an
   - *Device Management → Launch on Boot* an
   - optional *Screensaver/Motion Detection*: Bildschirm nachts dimmen oder ausschalten
   - optional *Kiosk Mode*, damit niemand versehentlich aus der App rausgeht
4. Tablet per USB-C dauerhaft laden. Falls HyperOS es anbietet, unter *Akku → Akkuschutz* das Laden auf 80 % begrenzen, um den Akku zu schonen.
5. In den Android-Einstellungen **„Browserdaten automatisch löschen“ o. ä. nicht aktivieren**, sonst sind die Daten weg.

## Backup
Nach jedem Abschluss bietet die App ein Backup an (eine JSON-Datei im Download-Ordner).
Über ⚙︎ → *Backup einspielen* lässt sich alles wiederherstellen, z. B. auf einem neuen Gerät.
