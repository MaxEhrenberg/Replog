# REPLOG

REPLOG ist ein schlanker Trainings-Tracker als installierbare Web-App. Trainingsdaten werden lokal im Browser gespeichert. Nach dem ersten Laden kann die App offline verwendet werden.

## Funktionen

- Krafttrainingspläne mit Übungen, Sätzen, Gewicht, Wiederholungen und Pausen-Timer
- Übungsbibliothek mit Suche sowie Muskelgruppen- und Gerätefiltern
- Trainingsverlauf mit abgeschlossenen Sätzen und Volumen
- Wochenrückblick mit Vergleich zur Vorwoche
- Kraft-, Körpergewichts- und Cardio-Verlauf
- Laufen und Radfahren mit Distanz, Dauer und Pace beziehungsweise Geschwindigkeit
- JSON-Export und Wiederherstellung eines Backups
- Offline-Cache und lokale IndexedDB-Datenspeicherung

## Schnellstart auf dem Mac

1. Lade `REPLOG.zip` herunter und entpacke die Dateien in einen eigenen Ordner.
2. Öffne `index.html` in einem aktuellen Browser.
3. Für die Offline-Funktion starte die Dateien im entpackten Ordner über einen lokalen Webserver:

   ```sh
   python3 -m http.server 8000
   ```

4. Öffne `http://localhost:8000` im Browser.

Die Daten bleiben in diesem Browserprofil auf diesem Gerät. Exportiere regelmäßig ein Backup, bevor du Browserdaten löschst.

## Auf iPhone oder iPad installieren

GitHub Pages ist für REPLOG bereits aktiviert. Öffne [REPLOG](https://maxehrenberg.github.io/Replog/) in Safari, lade die Seite vollständig und wähle **Teilen → Zum Home-Bildschirm**. Nach dem ersten Laden kann REPLOG offline verwendet werden. Die App speichert Daten getrennt pro Gerät und Browser; nutze den JSON-Export, um Backups zu erstellen oder Daten zu übertragen.

## Backup

In der App unter **AI Coach → Export JSON** wird `replog-backup.json` heruntergeladen. Zum Wiederherstellen wähle in derselben Ansicht die Datei aus. Das Wiederherstellen ersetzt die aktuell gespeicherten App-Daten.
