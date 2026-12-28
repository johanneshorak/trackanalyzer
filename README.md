# TrackAnalyzer

**English** | [Deutsch](README.de.md)

**TrackAnalyzer** (`trackanalyzer.html`) is a standalone, single-file HTML application for exploring, organizing, and analyzing large local collections of `.fit` and `.gpx` outdoor activity files. It runs 100% client-side in your browser with **zero external JavaScript or font imports** (Leaflet 1.9.4 is inlined), strict Content Security Policy (CSP) hardening, and never uploads or modifies your original files on disk.

## Getting Started

1. Download or clone this repository and open `trackanalyzer.html` directly in your browser (Chrome, Edge, Brave, Firefox, or Safari).
2. Click **Import Folder** (or drag and drop your tracks folder onto the page) to recursively scan `.fit` / `.gpx` files across all subfolders — or click **Load Sample Alpine Library** to explore all features immediately.
3. All parsed data is cached locally in your browser's IndexedDB. Use **Sync Folder** later to import only newly added files (and automatically update paths of moved files), and use **Data → Save State File to Tracks Folder (`trackanalyzer.state.json`)** to keep your edits, points, segments, and duplicate removals portable across browsers.

## Screenshots

### Activity Library
![Activity Library](screenshots/library.png)

### Activity Detail View (Map, Synchronized Charts & Telemetry)
![Activity Detail View](screenshots/activity-detail.png)

### Social Media (9:16) & Title Card (16:9) Overview Export
![Export Overview Card](screenshots/export-card.png)

### Map Explorer & Heatmap Mode
![Map Explorer](screenshots/map-explorer.png)

### Track Segments, Category Filters & Effort Progression
![Track Segments](screenshots/segments.png)

### Year-by-Year Comparison
![Year-by-Year Comparison](screenshots/years.png)

## Features

- **Local Folder & Subfolder Import (with Incremental Sync & Move Tracking)**
  - Recursively imports `.fit`, `.gpx`, `.fit.gz`, and `.gpx.gz` files from a folder and all nested subfolders via folder picker, individual file selection, or drag-and-drop.
  - Built-in pure-JS **FIT binary parser** (supports normal records, compressed timestamps, developer data fields, laps, sessions, and foot-sport cadence normalization) and **GPX XML parser** (including heart rate and cadence extensions).
  - **Sync Folder** with fast pre-parse skipping (`relativePath` + `fileSize`), persistent directory linking (File System Access API where supported), **automatic moved-file path updates** so reorganizing subfolders updates cached paths without re-importing duplicates, and a detailed **Sync / Import Report** modal after **Sync Folder** and **+ Files**.

- **Automatic Categorization & Library Filtering**
  - Automatically classifies activities into **Run**, **Trailrun**, **Hike**, **Mountaineering**, **Mountainbiking**, **Cycling**, **Skiing**, and **Other** with high-contrast category colors and manual override per activity.
  - Filterable by **activity type** (left-click to include, **right-click to exclude** categories), **title / file path**, **distance**, **average pace**, **average speed**, **start date & time of day**, and **end date & time of day**, plus sortable columns, aggregate KPI cards, a stacked monthly distance bar chart with **interactive hover tooltips**, and preserved vertical scroll position when returning from an activity detail view.

- **Activity Detail Viewer (Maps, Graphs & Telemetry)**
  - Switch between **Map + Graphs** (split view), **Map Only**, and **Graphs Only**.
  - **Interactive Canvas Charts** for Elevation, Pace, Speed, Heart Rate, Grade %, and Cadence (plotted by Distance or Time) with synchronized map-marker scrubbing.
  - **X/Y Graph Zooming & Panning**: mouse wheel (X), `Shift` + wheel (Y), drag-to-zoom box, `Shift` + drag to pan, double-click to reset, plus toolbar zoom buttons.
  - **Elevation Profile Repair (with Undo)**: detects and interpolates sudden spikes, dropouts, and impossible vertical jumps while preserving real peaks, recalculating ascent, descent, grade, and splits.
  - Standard statistics tiles plus bottom tabs for **1 km Splits**, **FIT Laps**, **Visited Points**, and **Matched Segments**.

- **Social Media (9:16) & Title Card (16:9) Overview Export**
  - Export full-resolution **PNG** or **JPG** overview cards directly from any activity's detail view in **Social Media Portrait (`9:16`, 1080 × 1920 px)** or **Title Card Landscape (`16:9`, 1920 × 1080 px)**.
  - **Two Background Modes**:
    - **Map Layer**: choose any of the 6 map layers with auto-fit framing, manual zoom (`−` / `Auto` / `+`), optional grayscale mode, and background dimming.
    - **Custom Image**: pick or drag-and-drop your own photo with **Zoom (`100%–250%`)**, **X/Y Offset sliders**, **direct drag-to-pan** on the live preview, **Grayscale image** toggle, and background dimming.
  - **Customizable Data & Overlays**: editable card title with adjustable **Title Font Size (`36–110 px`)**, selectable text position (**Split**, **All Bottom**, **All Top**), toggleable stats (defaults: Title, Start Date, Duration, Distance, Elevation Gain; optional: Category, Start Time, Elapsed Time, Elevation Loss, Max Elevation, Avg Pace, Avg Speed, Avg/Max HR, Cadence), plus optional **Elevation Profile** and **Track** overlays (with selectable track colors).
  - Rendered with crisp **white text and a black outer boundary** so data stays legible over any map or photo.

- **Map Explorer & Heatmap Mode**
  - Displays all filtered tracks, defined points, and segments on a full-screen interactive map with multiple policy-compliant basemaps (**OpenTopoMap**, **Esri World Topo**, **Carto Voyager**, **Satellite Imagery**, **Carto Light**, **Carto Dark**).
  - **Grayscale Map Mode**: desaturates only the map tiles while keeping tracks, elevation/pace/HR gradients, markers, and heatmaps in full color.
  - **Cached Tile Heatmap**: switches from individual tracks to a Web Mercator thermal density heatmap rendered asynchronously in cached 256×256 tiles.
  - **Overlapping-Track Context Menu**: clicking anywhere multiple tracks overlap (in either Track or Heatmap mode) opens a scrollable menu of all tracks at that spot, with hover highlighting and 1-click navigation to the Activity Detail view.
  - Remembers your last map center, zoom level, basemap, and grayscale preference across sessions.

- **Geographic Points (Summits, Huts, Trailheads, Landmarks)**
  - Define points from within any track (snaps to track with elevation), by dropping a pin on the Map Explorer, or by entering coordinates manually.
  - Filter visits by **activity category**, adjust the detection radius live, and inspect total visits, total passes, category breakdowns, mini-map overlays, and every matching activity (click any row to open it).

- **Track Segments & Leaderboards**
  - Define segments directly inside any activity by dragging on the elevation chart or adjusting Start/End sliders, with configurable matching tolerance and directional / bidirectional toggle.
  - Filter efforts by **activity category** and inspect **Personal Best (PR)**, average time, best pace/speed, **VAM (m/h)**, an interactive **Effort Time Progression** chart with hover tooltips (showing date, title, rank/PR delta, exact time, pace, speed, VAM, and HR; click any point to open the activity), and a full clickable **Efforts Leaderboard**.

- **Year-by-Year Comparison (`Years` Tab)**
  - Compares years directly with category filters, selectable metrics (**Distance**, **Ascent**, **Moving Time**, **Activities**), individual year toggles, and a **YTD only** mode for apples-to-apples comparisons.
  - Includes a **Cumulative Progression (Jan–Dec)** chart with multi-year hover crosshair, a **Month-by-Month** grouped bar chart, and an **Annual Summary Table** with YoY % deltas and clickable year rows to filter the Library.

- **Files Overview & Duplicate Management (`Files` Tab)**
  - Lists all imported files with filename-independent duplicate detection (**Exact Duplicates** by start time, distance, and start location) plus a secondary **Possible Duplicates (±10 min start time)** suggestion check.
  - Supports 1-click **Keep 1 Per Duplicate Group** (preferring `.fit` over `.gpx` and richer sensor data), **Select Extra Duplicates**, and bulk or per-row removal.

- **Local Caching & Portable Cross-Browser State (`trackanalyzer.state.json`)**
  - Caches all parsed tracks, points, and segments locally in browser **IndexedDB** for instant reopening.
  - Exports/imports a portable `trackanalyzer.state.json` sidecar file (written directly into your linked tracks folder or downloaded) preserving all titles, categories, elevation repairs, duplicate/file removals, points, segments, and preferences across browsers—and **auto-applies automatically** on initial folder import when present in the folder.
  - Includes a configurable **Export Reminder** (Daily, Weekly, Biweekly, Monthly, or custom day interval), a Light/Dark UI theme toggle, and a built-in **Sample Alpine Library** for quick testing.

- **Privacy & Security**
  - **100% local execution**: zero external JavaScript, zero external font requests on startup (uses local system font stacks), and zero telemetry or file uploads.
  - **Hardened browser headers**: enforces `<meta name="referrer" content="no-referrer">` and a strict Content Security Policy (`connect-src 'none'`, `object-src 'none'`, and an explicit `img-src` allowlist limited to the configured map tile providers).
  - All dynamic UI rendering escapes untrusted strings and avoids inline `onclick` handlers.
