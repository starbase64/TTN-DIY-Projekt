# TTN DIY-Projekt 0.2.0 · macOS 13+

## Deutsch

1. ZIP entpacken und die App nach Programme kopieren. Die alte Version vorher beenden. Nur eine Kopie der App in Programme behalten.
2. App einmal starten. Der Testbuild ist ad hoc signiert und nicht von Apple notarisiert. Falls macOS ihn blockiert, verwende einen lokal gebauten oder regulär signierten Build.
3. Example.nc im Finder auswählen. Die Leertaste sollte eine herzförmige Kontur zeigen. Für Miniaturen in der Symbolansicht die Symbolvorschau in den Darstellungsoptionen einschalten und die Symbole vergrößern. Falls nötig beide TTN-Erweiterungen in den macOS-Einstellungen für Erweiterungen unter Quick Look aktivieren.
4. Zum Öffnen per Doppelklick ist TTN als Betrachter registriert. Eine vorhandene Standard-App hat Vorrang. Bei Bedarf im Finder eine NC-Datei markieren, ⌘I drücken und unter „Öffnen mit“ TTN DIY-Projekt auswählen. „Alle ändern“ betrifft auch andere Dateien derselben Endung. Auch wissenschaftliche NetCDF-Dateien können .nc heißen.
5. Bei Problemen im App-Menü „Finder-Diagnose …“ wählen und die betroffene Datei öffnen. Alternativ Diagnose.command neben Example.nc ausführen. Der Bericht öffnet sich in TextEdit. Vor dem Teilen prüfen. Keine Dateien werden hochgeladen oder an eine Maschine geschickt. Der Test ändert keine Zuordnungen und löscht keinen Finder-Cache.

Die Finder-Vorschau verarbeitet lokalen G-Code mit aktiven XY-Laserbahnen (M3/M4, S > 0) bis 16 MiB. Komplexe oder nicht unterstützte Befehle können abweichend aussehen. Die Vorschau dient nur zur Orientierung. Für technische Daten und Fahrwege das Dokument in der App öffnen.

## English

Extract the ZIP, quit the previous version and copy the app to Applications. Launch it once. This ad-hoc signed development build is not notarized. If macOS blocks it, use a local or distribution-signed build. Select Example.nc and press Space for a heart outline. Enable icon previews in Finder view options and enable both Quick Look extensions in System Settings if necessary. To override an existing default viewer, use Get Info → Open with → TTN DIY-Projekt. Change All affects other files with the same extension, including potential NetCDF files.

Use Finder diagnostics in the app menu to select a file, or run Diagnose.command next to Example.nc. Review the report in TextEdit before sharing. Neither file associations nor caches are modified. Quick Look accepts local laser G-code up to 16 MiB. Unsupported instructions may cause differences from the viewer.
