# TrackAnalyzer

[English](README.md) | **Deutsch**

**TrackAnalyzer** (`trackanalyzer.html`) ist eine eigenständige Einzeldatei-HTML-Anwendung zum Durchsuchen, Organisieren und Analysieren großer lokaler Sammlungen von `.fit`- und `.gpx`-Outdoor-Aktivitäten. Sie läuft zu 100 % lokal im Browser **ohne externe JavaScript- oder Schriftarten-Imports** (Leaflet 1.9.4 ist direkt eingebettet), nutzt eine strikte Content Security Policy (CSP) und lädt niemals Originaldateien hoch oder verändert sie auf der Festplatte.

## Erste Schritte

1. Dieses Repository herunterladen oder klonen und `trackanalyzer.html` direkt im Browser öffnen (Chrome, Edge, Brave, Firefox oder Safari).
2. Auf **Import Folder** klicken (oder den Aktivitäten-Ordner per Drag-and-Drop auf die Seite ziehen), um `.fit`- und `.gpx`-Dateien rekursiv über alle Unterordner einzulesen — oder **Load Sample Alpine Library** anklicken, um alle Funktionen sofort mit Beispieldaten zu testen.
3. Alle eingelesenen Daten werden lokal in der **IndexedDB** des Browsers zwischengespeichert. Mit **Sync Folder** werden später nur neu hinzugekommene Dateien importiert (und Pfade verschobener Dateien automatisch aktualisiert). Über **Data → Save State File to Tracks Folder (`trackanalyzer.state.json`)** lassen sich Bearbeitungen, Punkte, Segmente und Duplikat-Entscheidungen browserübergreifend sichern.

## Screenshots

### Aktivitäten-Bibliothek
![Aktivitäten-Bibliothek](screenshots/library.png)

### Detailansicht (Karte, synchronisierte Diagramme & Telemetrie)
![Detailansicht](screenshots/activity-detail.png)

### Social-Media- (9:16) & Titelkarten-Export (16:9)
![Übersichtskarte exportieren](screenshots/export-card.png)

### Karten-Explorer & Heatmap-Modus
![Karten-Explorer](screenshots/map-explorer.png)

### Streckensegmente, Kategoriefilter & Zeitentwicklung
![Streckensegmente](screenshots/segments.png)

### Jahresvergleich
![Jahresvergleich](screenshots/years.png)

## Funktionen

- **Lokaler Ordner- & Unterordner-Import (mit inkrementeller Synchronisierung & Verschiebe-Erkennung)**
  - Importiert `.fit`-, `.gpx`-, `.fit.gz`- und `.gpx.gz`-Dateien rekursiv aus einem Ordner samt aller Unterordner per Ordnerauswahl, Einzeldatei-Auswahl oder Drag-and-Drop.
  - Integrierter Pure-JS **FIT-Binärparser** (unterstützt normale Records, komprimierte Zeitstempel, Developer-Felder, Runden/Laps, Sessions und Schrittfrequenz-Normalisierung) sowie **GPX-XML-Parser** (inkl. Herzfrequenz- und Tritt-/Schrittfrequenz-Erweiterungen).
  - **Sync Folder** mit schnellem Pre-Parse-Überspringen (`relativePath` + `fileSize`), dauerhafter Ordnerverknüpfung (File System Access API, sofern unterstützt), **automatischer Pfadaktualisierung bei verschobenen Dateien** sowie einem detaillierten **Sync- / Import-Bericht** nach **Sync Folder** und **+ Files**.

- **Automatische Kategorisierung & Bibliotheksfilter**
  - Klassifiziert Aktivitäten automatisch in **Run** (Laufen), **Trailrun**, **Hike** (Wandern), **Mountaineering** (Bergsteigen), **Mountainbiking**, **Cycling** (Radfahren), **Skiing** (Skifahren) und **Other** (Sonstiges) — mit kontrastreichen Kategoriefarben und manueller Änderungsmöglichkeit pro Aktivität.
  - Filterbar nach **Aktivitätstyp** (Linksklick zum Einschließen, **Rechtsklick zum Ausschließen** einzelner Kategorien), **Titel / Dateipfad**, **Distanz**, **Durchschnittspace**, **Durchschnittsgeschwindigkeit**, **Startdatum & -uhrzeit** sowie **Enddatum & -uhrzeit**; dazu sortierbare Spalten, aggregierte KPI-Karten, ein gestapeltes Monats-Distanzdiagramm mit **interaktiven Hover-Tooltips** und Erhalt der vertikalen Scrollposition bei Rückkehr aus der Detailansicht.

- **Aktivitäten-Detailansicht (Karten, Diagramme & Telemetrie)**
  - Umschaltbar zwischen **Map + Graphs** (geteilte Ansicht), **Map Only** und **Graphs Only**.
  - **Interaktive Canvas-Diagramme** für Höhe, Pace, Geschwindigkeit, Herzfrequenz, Steigung (%) und Kadenz (über Distanz oder Zeit) mit synchronisiertem Kartenmarker beim Überfahren mit der Maus.
  - **X/Y-Diagramm-Zoom & -Panning**: Mausrad (X), `Shift` + Mausrad (Y), Zoom-Auswahlrahmen per Ziehen, `Shift` + Ziehen zum Verschieben, Doppelklick zum Zurücksetzen sowie Zoom-Buttons in der Werkzeugleiste.
  - **Höhenprofil-Reparatur (mit Rückgängig-Funktion)**: erkennt und interpoliert plötzliche Ausreißer, Sprünge und fehlerhafte Messwerte unter Erhalt echter Gipfel und berechnet Höhenmeter, Steigung und Splits neu.
  - Übersichtliche Statistik-Kacheln sowie Tabs für **1-km-Splits**, **FIT-Laps**, **Besuchte Punkte** und **Erkannte Segmente**.

- **Social-Media- (9:16) & Titelkarten-Export (16:9)**
  - Exportiert hochauflösende **PNG**- oder **JPG**-Übersichtskarten direkt aus der Detailansicht im **Social-Media-Hochformat (`9:16`, 1080 × 1920 px)** oder **Titelkarten-Querformat (`16:9`, 1920 × 1080 px)**.
  - **Zwei Hintergrund-Modi**:
    - **Kartenebene**: Auswahl aus allen 6 Kartenebenen mit automatischer Track-Einpassung, manuellem Zoom (`−` / `Auto` / `+`), optionalem Graustufenmodus und Hintergrund-Abdunklung.
    - **Eigenes Hintergrundbild**: Bild auswählen oder per Drag-and-Drop einfügen — mit **Bild-Zoom (`100 %–250 %`)**, **X/Y-Versatz-Reglern**, **direktem Ziehen in der Vorschau** zum Positionieren, **Graustufen-Option** und Abdunklungsregler.
  - **Anpassbare Daten & Overlays**: bearbeitbarer Kartentitel mit einstellbarer **Titelschriftgröße (`36–110 px`)**, wählbarer Textposition (**Split**, **Alles unten**, **Alles oben**), frei wählbaren Kennzahlen (Standard: Titel, Startdatum, Dauer, Distanz, Höhenmeter; optional: Kategorie, Startzeit, Gesamtzeit, Abstieg, maximale Höhe, Ø-Pace, Ø-Geschwindigkeit, Ø-/Max-HF, Kadenz) sowie optionalen **Höhenprofil-** und **Track-Overlays** (inkl. wählbarer Trackfarbe).
  - Kontrastreiche **weiße Schrift mit schwarzer Kontur** für klare Lesbarkeit vor jedem Karten- oder Fotohintergrund.

- **Karten-Explorer & Heatmap-Modus**
  - Zeigt alle gefilterten Tracks, definierten Punkte und Segmente auf einer Vollbild-Karte mit richtlinienkonformen Kartenebenen (**OpenTopoMap**, **Esri World Topo**, **Carto Voyager**, **Satellitenbilder**, **Carto Light**, **Carto Dark**).
  - **Graustufen-Kartenmodus**: entsättigt ausschließlich die Kartenkacheln, während Tracks, Farbverläufe, Marker und Heatmaps vollfarbig bleiben.
  - **Gecachte Kachel-Heatmap**: wechselt von einzelnen Tracks zu einer asynchron berechneten Web-Mercator-Heatmap mit 256×256-Kachelcache.
  - **Kontextmenü für überlappende Tracks**: Ein Klick auf eine Stelle mit mehreren Tracks (im Track- oder Heatmap-Modus) öffnet ein scrollbares Auswahlmenü mit Hover-Hervorhebung und direktem Sprung in die Detailansicht.
  - Merkt sich den letzten Kartenausschnitt, Zoomfaktor, Kartenstil und Graustufenmodus über Sitzungen hinweg.

- **Geografische Punkte (Gipfel, Hütten, Ausgangspunkte, Wegpunkte)**
  - Punkte direkt aus einem Track heraus (mit Einrasten auf den Track inkl. Höhe), per Klick im Karten-Explorer oder über manuelle Koordinateneingabe definieren.
  - Filterung nach **Aktivitätskategorie**, live anpassbarer Erkennungsradius, Gesamtzahl der Besuche und Passagen, Kategorie-Aufschlüsselung, Mini-Karte sowie vollständige Liste aller passenden Aktivitäten (Klick öffnet die Detailansicht).

- **Streckensegmente & Bestenlisten**
  - Segmente direkt in einer Aktivität durch Aufziehen im Höhendiagramm oder über Start/Ende-Regler definieren — mit einstellbarer Toleranz sowie Richtungs- oder Bidirektional-Option.
  - Filterung nach **Aktivitätskategorie** mit **Persönlicher Bestzeit (PR)**, Durchschnittszeit, bester Pace/Geschwindigkeit, **VAM (m/h)**, interaktivem **Zeitentwicklungs-Diagramm mit Hover-Tooltips** (Datum, Titel, Rang/PR-Differenz, exakte Zeit, Pace, Geschwindigkeit, VAM und HF; Klick öffnet die Aktivität) sowie vollständiger **Bestenliste**.

- **Jahresvergleich (`Years`-Tab)**
  - Direkter Vergleich mehrerer Jahre mit Kategoriefiltern, wählbarer Metrik (**Distanz**, **Höhenmeter**, **Bewegungszeit**, **Aktivitäten**), einzelnen Jahres-Schaltern und einem **YTD-Modus** für faire Vergleiche im laufenden Jahr.
  - Enthält ein **Kumulatives Verlaufsdiagramm (Jan–Dez)** mit Mehrjahres-Fadenkreuz, ein gruppiertes **Monats-Balkendiagramm** sowie eine **Jahresübersichtstabelle** mit prozentualer Vorjahresänderung (klickbare Jahreszeilen filtern die Bibliothek).

- **Dateiübersicht & Duplikat-Verwaltung (`Files`-Tab)**
  - Listet alle importierten Dateien mit dateinamen-unabhängiger Duplikat-Erkennung (**Exakte Duplikate** anhand von Startzeit, Distanz und Startkoordinaten) sowie einer zusätzlichen Prüfung auf **Mögliche Duplikate (±10 Min. Startzeit)**.
  - Unterstützt 1-Klick-Bereinigung (**Keep 1 Per Duplicate Group**, bevorzugt `.fit` gegenüber `.gpx` und umfangreichere Sensordaten), **Select Extra Duplicates** sowie Massen- oder Einzelentfernung.

- **Lokales Caching & portabler browserübergreifender Zustand (`trackanalyzer.state.json`)**
  - Speichert alle eingelesenen Tracks, Punkte und Segmente lokal in der Browser-**IndexedDB** für sofortiges Wiederöffnen.
  - Exportiert und importiert eine portable `trackanalyzer.state.json`-Begleitdatei (direkt im verknüpften Aktivitäten-Ordner oder per Download), die alle Titel, Kategorien, Höhenreparaturen, Duplikat-/Dateientfernungen, Punkte, Segmente und Einstellungen browserübergreifend erhält — und beim ersten Ordner-Import **automatisch angewendet** wird.
  - Beinhaltet eine konfigurierbare **Export-Erinnerung** (täglich, wöchentlich, zweiwöchentlich, monatlich oder benutzerdefiniertes Tagesintervall), ein helles/dunkles UI-Design sowie eine integrierte **Sample Alpine Library** zum schnellen Ausprobieren.

- **Datenschutz & Sicherheit**
  - **100 % lokale Ausführung**: kein externes JavaScript, keine externen Schriftarten-Anfragen beim Start (verwendet lokale Systemschriften) und keinerlei Telemetrie oder Datei-Uploads.
  - **Gehärtete Browser-Header**: setzt `<meta name="referrer" content="no-referrer">` sowie eine strikte Content Security Policy (`connect-src 'none'`, `object-src 'none'` und eine explizite `img-src`-Allowlist ausschließlich für die konfigurierten Kartenkachel-Server).
  - Alle dynamischen UI-Ausgaben maskieren Benutzereingaben und verzichten vollständig auf Inline-`onclick`-Handler.
