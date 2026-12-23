# TTN DIY-Projekt · macOS 0.2.0 · Windows 0.1.0 · Android 0.1.4

[Änderungsprotokoll](CHANGELOG.md)

**Laser viewer and photo engraving for the LONGER Ray5 miniS 10 W · 130 × 120 mm**

[macOS 0.2.0 ZIP](https://github.com/starbase64/TTN-DIY-Projekt/raw/refs/heads/main/downloads/TTN-DIY-macOS-0.2.0.zip) · [Android APK](https://github.com/starbase64/TTN-DIY-Projekt/raw/refs/heads/main/downloads/TTN-DIY-Projekt-0.1.4.apk) · [Windows x64 ZIP](https://github.com/starbase64/TTN-DIY-Projekt/raw/refs/heads/main/downloads/TTN-DIY-Windows-0.1.0.zip) · [Deutsch](#deutsch)

## English

Open a laser file locally. Zoom, pan, inspect feed rates, reveal empty moves and scrub through the toolpath by segment. The viewer reports active bounds, travel limits, lengths, S settings and approximate runtime. Photo conversion creates centered engraving-only NC from JPG/PNG with no automatic transfer to a machine. No CNC or 3D printing support in this release.

- English by default, German on German devices. Info → Follow system, or switch it off and choose Pearl (light) or Obsidian (dark). App updates are directly below the appearance controls. Android checks GitHub at startup. Desktop update checks are manual. Project files stay on the device.
- Windows 10/11 x64. Extract everything. Launch TTN-DIY.exe for the portable viewer, or run Install.cmd for Explorer previews, thumbnails and Open With. If a default already exists, right-click an .nc file and select Open with → Choose another app → TTN-DIY.exe → Always. The executable starts an Edge app window or your default browser. A random single-use loopback URL serves the local viewer and file from memory. Reloading that URL will not work. Use Open instead.
- The Explorer extension uses native, apartment-threaded COM in the standard shell preview host. Loading/rendering for the pane is asynchronous. A fixed bitmap is reused during resize. Thumbnails are synchronous with limits. Only .nc is registered. Built and tested on Windows CI. Not code-signed for Windows.
- Android 8+ with current WebView. Use Open or share files to the app. Version 0.1.2 handles NC files reported as application/x-netcdf in Android’s Open with and Share menus. Signed test APK. No broad storage permission. Apple builds are for development, without App Store signing.
- Read the limitations and safety notes below. Measurements are XY centerlines without kerf. This software is a viewer, not a machine safety check.

### Android updates from 0.1.3

Install the signed APK once over your previous version. The app checks the public version.json at launch. This sends no laser files. Choose Download to update or Later to keep working. You can also use Updates at any time. Save work before updating. Android may require permission to install from this source or confirmation. If the restart is blocked, tap the update notification or reopen the app manually. The updater checks the SHA-256 digest, package name, signing certificate and version before handing the APK to Android. It requests a restart on successful replacement. Offline checks do not interrupt the viewer.

### Android · opening linked files

Open a direct HTTPS laser file link with TTN DIY-Projekt, or use Share → TTN DIY-Projekt if a browser handles the link itself. Android and the browser decide which apps are offered. At first import select or create TTN_Apps in internal storage. The app creates TTN DIY-Projekt inside the chosen folder, saves a new document, checks the bytes, and opens that copy. The folder grant is remembered. Previously saved local files open in place. Direct links must be accessible without browser login. Limit 16 MiB. No automatic transfer to a machine.

### Finder · macOS 13+

Version 0.2.0 adds two native Quick Look extensions, Finder file opening and a diagnostic report. Use the universal macOS artifact from the download link above. [Finder setup and limitations](apple/Finder.md). The Apple release has its own update channel and leaves Android and Windows untouched.

## Deutsch

Datei öffnen, zoomen, verschieben und per Schieberegler den Bearbeitungsverlauf prüfen. Die Anzeige trennt aktive Laserbahnen von Leerfahrten. Die Zeitschätzung basiert auf Bahnlänge, Vorschub, Eilgang, Beschleunigung und G4-Pausen. Eilgang 5.000 mm/min und Beschleunigung 400 mm/s² sind anpassbare Annahmen. Steuerung, Datenübertragung und Bedienpausen können das Ergebnis verändern. Die Holzansicht simuliert keine genaue Materialreaktion.

### Windows einrichten

1. ZIP ganz entpacken. TTN-DIY.exe startet den Viewer ohne Installation. TTN-DIY.html muss neben der EXE bleiben. Intern wird ein Edge-Appfenster oder der Standardbrowser verwendet. Die Datei wird einmalig über 127.0.0.1 lokal geladen. Zum Dateiwechsel Öffnen verwenden.
2. Install.cmd mit Administratorbestätigung ausführen. Vorschau mit Alt+P, Miniaturen ab mittelgroßen Symbolen. Bei bereits geladenen alten Erweiterungen einmal ab- und anmelden. Das Setup beendet keine Explorer-Prozesse. Es sichert geänderte Registrierungswerte unter Program Files/TTN DIY-Projekt. Vorherigen NC-Preview-Uninstaller nicht nachträglich über die neue Zuordnung laufen lassen.
3. Bestehende Standard-App bei Bedarf einmal im Explorer ändern. Rechtsklick auf .nc → Öffnen mit → Andere App auswählen → TTN-DIY.exe → Immer. Die installierte EXE liegt im Ordner TTN DIY-Projekt unter Programme. Der geschützte UserChoice wird nicht überschrieben.
4. Bei Problemen die betroffene Datei auf Diagnose.cmd ziehen. Ohne Datei läuft das mitgelieferte Beispiel. Das Protokoll im Temp-Ordner erfasst Dateigröße, Registrierungen, Host-Test, Abbruch, Größenwechsel und Miniatur. Es öffnet sich im Editor. Vor dem Teilen Pfade prüfen. Kein automatischer Upload. Der Test verwendet einen eigenen Testhost und bildet nicht jeden Explorer-Zustand ab.
5. Explorer-Aus.cmd pausiert die vom Setup gesetzten Vorschauzuordnungen. Explorer-Ein.cmd aktiviert sie wieder. Bei einem benutzerspezifischen Fremdhandler kann dieser weiterhin greifen. Uninstall.cmd stellt frühere Werte einschließlich einer eventuell fehlerhaften Altversion wieder her. Geladene DLLs können bis zur Abmeldung gesperrt bleiben.

### Android und Apple

Android ab 8 mit aktuellem WebView. Version 0.1.2 unterstützt „Öffnen mit“ und „Teilen“ auch für NC-Dateien mit dem Typ application/x-netcdf. In „Direkt speichern“ nach dem Speichern auf „Öffnen“ tippen und TTN DIY-Projekt auswählen. Wissenschaftliche NetCDF-Daten sind kein Laser-G-Code. Standardsprache Englisch, bei deutscher Gerätesprache Deutsch. Unter Info → Design folgt die App standardmäßig dem System. Schalte „System folgen“ aus und wähle Pearl (hell) oder Obsidian (dunkel). Direkt darunter findest du die Updateprüfung. Die manuelle Prüfung unter „Updates“ bleibt verfügbar. Die Dateien werden lokal verarbeitet.

**Android-Updates ab 0.1.3** — Installiere diese APK einmal über die vorhandene App. Bei jedem Start prüft die App die Versionsdatei auf GitHub. Bei einem Update kannst du „Herunterladen“ oder „Später“ wählen. Speichere offene Arbeiten vorher. Android kann eine einmalige Freigabe für diese Quelle und eine Bestätigung verlangen. Die App prüft SHA-256, Paketnamen, Signatur und Version und übergibt die APK an Android. Nach erfolgreicher Installation fordert sie einen Neustart an. Falls das System den Neustart blockiert, öffne die App über die Benachrichtigung „Update installiert“ oder über das App-Symbol. Eine fehlende Verbindung unterbricht den Viewer nicht.

**Datei aus dem Internet speichern und öffnen** — Einen direkten HTTPS-Link mit TTN DIY-Projekt öffnen. Falls der Browser selbst übernimmt, den Link gedrückt halten und über „Link teilen“ an TTN DIY-Projekt senden. Beim ersten Import im internen Speicher den Ordner `TTN_Apps` wählen oder neu anlegen und den Zugriff erlauben. Die App merkt sich den Ordner und legt darin `TTN DIY-Projekt` an. Sie speichert die Datei als neues Dokument, prüft die Kopie und öffnet sie im Viewer. Lokale Dateien werden direkt geöffnet. Unterstützt werden öffentlich zugängliche Direktlinks bis 16 MiB, unter anderem NC, G-Code, SVG, DXF, LBRN, LBRN2 und XCS. Bei Anmeldeseiten oder privaten Downloads die Datei zuerst im Browser speichern und anschließend lokal öffnen.

macOS 0.2.0 ergänzt zwei Finder-Erweiterungen, die Übergabe per Doppelklick und eine Diagnose im App-Menü. Die Leertaste zeigt das Motiv mit Abmessungen im Vorschautitel. Die App akzeptiert .nc, .gcode, .gc, .ngc und .tap. Die Standard-App bleibt eine Entscheidung des Nutzers. [Anleitung und Diagnose](apple/Finder.md). Für reale iPhones/iPads ist ein eigener signierter Xcode-Build erforderlich.

## Formats / Formate

| Input | Scope / Umfang |
| --- | --- |
| NC, GCODE, GC, NGC, TAP | GRBL XY, G0–G3 (I/J, R), G20/21, G90/91, M3/4/5, F, S. No macros, offsets beyond basic G92, proprietary binary data or machine simulation. |
| SVG | Static geometry preview. Scripts, external images, styles and references may be omitted. |
| DXF | ASCII ENTITIES, LINE, LWPOLYLINE (straight segments), ARC, CIRCLE. Default mm, approximate bounds. |
| LBRN, LBRN2 | Selected XML rectangles, ellipses and path vertices. Curves approximated by chords. |
| XCS | First uncompressed JSON canvas only, basic shapes and some paths. |
| JPG, PNG, BMP, WebP | Raster engraving export / Bildgravur als NC speichern. |

Vector previews are partial. Text, embedded images, transforms, units, groups, machine settings and layers may be missing or inaccurate. Never use these previews to infer job time or exact cutting geometry. Vektorvorschauen zeigen nur einen Teil der Geometrie, keine verlässlichen Maschinenparameter. Grenzen im Viewer 32 MiB, mobil 16 MiB, Vektoren 8 MB, 2 Mio. Segmente. Explorer-Miniaturen unter 16 MiB, Vorschau unter 32 MiB mit Rechenlimit.

## Safety / Sicherheit

The photo preset is a starting point for 4 mm laser-compatible poplar plywood. GRBL M4, $30=1000, $31=0, $32=1, 35%, 1600 mm/min, 0.10 mm spacing, bottom-left work origin. Check focus, framing, material and ventilation, use suitable laser protection and supervise continuously. Do not send an unverified file to a laser. The app has no machine connection.

Fotoprofil nur als Ausgangspunkt für 4 mm lasergeeignete Pappel. Vor dem Lasern Einstellungen, Fokus, Arbeitsnullpunkt unten links und Fahrwege prüfen. Auf einem Reststück testen. Geeigneter Laserschutz, Absaugung und ständige Aufsicht erforderlich. Kein automatischer Maschinenstart.
