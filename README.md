# TrackAnalyzer

**TrackAnalyzer** (`trackanalyzer.html`) is a standalone, single-file HTML application for exploring, organizing, and analyzing large local collections of `.fit` and `.gpx` outdoor activity files. It runs 100% client-side in your browser with **zero external JavaScript imports** (Leaflet 1.9.4 is inlined) and never uploads or modifies your original files on disk.

## Getting Started

1. Download or clone this repository and open `trackanalyzer.html` directly in your browser (Chrome, Edge, Brave, Firefox, or Safari).
2. Click **Import Folder** (or drag and drop your tracks folder onto the page) to recursively scan `.fit` / `.gpx` files across all subfolders — or click **Load Sample Alpine Library** to explore all features immediately.
3. All parsed data is cached locally in your browser's IndexedDB. Use **Sync Folder** later to import only newly added files, and use **Data → Save State File to Tracks Folder (`trackanalyzer.state.json`)** to keep your edits, points, segments, and duplicate removals portable across browsers.

## Features

- **Local Folder & Subfolder Import (with Incremental Sync)**
  - Recursively imports `.fit`, `.gpx`, `.fit.gz`, and `.gpx.gz` files from a folder and all nested subfolders via folder picker, individual file selection, or drag-and-drop.
  - Built-in pure-JS **FIT binary parser** (supports normal records, compressed timestamps, developer data fields, laps, sessions, and foot-sport cadence normalization) and **GPX XML parser** (including heart rate and cadence extensions).
  - **Sync Folder** button with fast pre-parse skipping (`relativePath` + `fileSize`) and persistent directory linking (File System Access API where supported), so re-scanning a large folder imports only genuinely new files.

- **Automatic Categorization & Library Filtering**
  - Automatically classifies activities into **Run**, **Trailrun**, **Hike**, **Mountaineering**, **Mountainbiking**, **Cycling**, **Skiing**, and **Other**, with manual override per activity.
  - Filterable by **activity type**, **title / file path**, **distance**, **average pace**, **average speed**, **start date & time of day**, and **end date & time of day**, plus sortable columns, aggregate KPI cards, a stacked monthly distance bar chart, and preserved scroll position when returning from an activity detail view.

- **Activity Detail Viewer (Maps, Graphs & Telemetry)**
  - Switch between **Map + Graphs** (split view), **Map Only**, and **Graphs Only**.
  - **Interactive Canvas Charts** for Elevation, Pace, Speed, Heart Rate, Grade %, and Cadence (plotted by Distance or Time) with synchronized map-marker scrubbing.
  - **X/Y Graph Zooming & Panning**: mouse wheel (X), `Shift` + wheel (Y), drag-to-zoom box, `Shift` + drag to pan, double-click to reset, plus toolbar zoom buttons.
  - **Elevation Profile Repair (with Undo)**: detects and interpolates sudden spikes, dropouts, and impossible vertical jumps while preserving real peaks, recalculating ascent, descent, grade, and splits.
  - Standard statistics tiles plus bottom tabs for **1 km Splits**, **FIT Laps**, **Visited Points**, and **Matched Segments**.

- **Map Explorer & Heatmap Mode**
  - Displays all filtered tracks, defined points, and segments on a full-screen interactive map with multiple policy-compliant basemaps (**OpenTopoMap**, **Esri World Topo**, **Carto Voyager**, **Satellite Imagery**, **Carto Light**, **Carto Dark**).
  - **Grayscale Map Mode**: desaturates only the map tiles while keeping tracks, elevation/pace/HR gradients, markers, and heatmaps in full color.
  - **Cached Tile Heatmap**: switches from individual tracks to a Web Mercator thermal density heatmap rendered asynchronously in cached 256×256 tiles.
  - **Overlapping-Track Context Menu**: clicking anywhere multiple tracks overlap (in either Track or Heatmap mode) opens a scrollable menu of all tracks at that spot, with hover highlighting and 1-click navigation to the Activity Detail view.
  - Remembers your last map center, zoom level, basemap, and grayscale preference across sessions.

- **Geographic Points (Summits, Huts, Trailheads, Landmarks)**
  - Define points from within any track (snaps to track with elevation), by dropping a pin on the Map Explorer, or by entering coordinates manually.
  - Scans the entire library with a live-adjustable detection radius to count total visits, total passes, and category breakdowns, listing every matching activity (click any row to open it).

- **Track Segments & Leaderboards**
  - Define segments directly inside any activity by dragging on the elevation chart or adjusting Start/End sliders, with configurable matching tolerance and directional / bidirectional toggle.
  - Scans the entire library to compute **Personal Best (PR)**, average time, best pace/speed, **VAM (m/h)**, an **Effort Time Progression** chart, and a full clickable **Efforts Leaderboard**.

- **Year-by-Year Comparison (`Years` Tab)**
  - Compares years directly with category filters, selectable metrics (**Distance**, **Ascent**, **Moving Time**, **Activities**), individual year toggles, and a **YTD only** mode for apples-to-apples comparisons.
  - Includes a **Cumulative Progression (Jan–Dec)** chart with multi-year hover crosshair, a **Month-by-Month** grouped bar chart, and an **Annual Summary Table** with YoY % deltas and clickable year rows to filter the Library.

- **Files Overview & Duplicate Management (`Files` Tab)**
  - Lists all imported files with filename-independent duplicate detection (**Exact Duplicates** by start time, distance, and start location) plus a secondary **Possible Duplicates (±10 min start time)** suggestion check.
  - Supports 1-click **Keep 1 Per Duplicate Group** (preferring `.fit` over `.gpx` and richer sensor data), **Select Extra Duplicates**, and bulk or per-row removal.

- **Local Caching & Portable Cross-Browser State (`trackanalyzer.state.json`)**
  - Caches all parsed tracks, points, and segments locally in browser **IndexedDB** for instant reopening.
  - Exports/imports a portable `trackanalyzer.state.json` sidecar file (written directly into your linked tracks folder or downloaded) preserving all titles, categories, elevation repairs, duplicate/file removals, points, segments, and preferences across browsers—and auto-applies when found during folder import.
  - Includes a configurable **Export Reminder** (Daily, Weekly, Biweekly, Monthly, or custom day interval) that prompts you to back up your state file on schedule, plus a Light/Dark UI theme toggle and a built-in **Sample Alpine Library** for quick testing.
