# REPLOG

REPLOG ist ein schlanker Trainings-Tracker als installierbare Web-App. Trainingsdaten werden lokal im Browser gespeichert. Die App benötigt nach dem ersten Laden keine Verbindung zum Internet.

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
3. Für die Offline-Funktion der installierbaren Web-App starte die Dateien über einen lokalen Webserver im entpackten Ordner:

   ```sh
   python3 -m http.server 8000
   ```

4. Öffne `http://localhost:8000` im Browser.

Die Daten bleiben in diesem Browserprofil auf diesem Gerät. Lösche die Browserdaten nicht, bevor du ein Backup exportiert hast.

## Auf iPhone oder iPad installieren

Eine PWA kann iOS nur von einer HTTPS-Adresse aus installiert werden. Das Repository enthält einen GitHub-Actions-Workflow für GitHub Pages:

1. Stelle in GitHub unter **Settings → Pages** die Quelle **GitHub Actions** ein.
2. Führe den Workflow `Deploy REPLOG to GitHub Pages` aus oder pushe den Workflow auf den Branch `main`.
3. Öffne die angezeigte Pages-Adresse in Safari, lade die Seite einmal vollständig und wähle **Teilen → Zum Home-Bildschirm**.

Nach dem ersten Laden kann REPLOG offline verwendet werden. Die App speichert Daten getrennt pro Gerät und Browser; nutze den JSON-Export, um Backups zu erstellen oder Daten zu übertragen.

## Backup

In der App unter **AI Coach → Export JSON** wird eine Sicherungsdatei `replog-backup.json` heruntergeladen. Zum Wiederherstellen wähle in derselben Ansicht die Datei aus. Das Wiederherstellen ersetzt die aktuell gespeicherten App-Daten.
