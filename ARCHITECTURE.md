# TrackAnalyzer Architecture

This document describes the technical architecture of **TrackAnalyzer** (`trackanalyzer.html`). See [AGENTS.md](AGENTS.md) for development rules and security invariants.

---

## 1. Single-File Document Structure

`trackanalyzer.html` is a self-contained HTML5 document organized into six contiguous layers:

1. **`<head>` & Security Headers**
   - Inline SVG data-URI favicon, `<meta name="referrer" content="no-referrer">`, and strict `<meta http-equiv="Content-Security-Policy">`.
2. **Inlined Leaflet 1.9.4 (CSS + JS)**
   - First `<style>` and first `<script>` block contain Leaflet 1.9.4 inlined verbatim so zero external JS or CSS files are fetched.
3. **Application Stylesheet (`<style>`)**
   - CSS custom properties (`:root` and `[data-theme="dark"]`) defining surfaces, borders, typography (system UI & monospace stacks), and high-contrast activity category colors (`--cat-run` through `--cat-other`).
4. **Top Navigation Bar & 7 View Containers (`<main>`)**
   - `#view-library` — Activity Library (KPI cards, category chips, wildcard search, advanced filters, monthly volume chart, bulk action bar, full-title bar, sortable table).
   - `#view-activity` — Activity Detail (editable type & title, auto-shown full-title bar, meta strip, inline Point/Segment creation banners, stats grid, Leaflet map + interactive Canvas telemetry charts, bottom tabs for Splits / Laps / Visited Points / Matched Segments).
   - `#view-map` — Full-screen Map Explorer (tracks, cached tile heatmap, points, segments, overlapping-track context menu).
   - `#view-points` — Geographic Points master-detail view (category filters, radius slider, mini-map, matching activities table with bulk selection).
   - `#view-segments` — Track Segments master-detail view (category filters, tolerance/bidirectional controls, mini-map, PR/VAM KPIs, interactive Effort Time Progression chart, efforts leaderboard with bulk selection).
   - `#view-files` — Files & Duplicates overview (wildcard search, Exact & ±10 min Possible Duplicate grouping, bulk dedup, bulk edit, removal).
   - `#view-years` — Year-by-Year Comparison (category chips, metric selector, YTD mode, cumulative curve, monthly grouped bars, YoY summary table).
5. **Global Overlays**
   - `#import-progress-overlay` (cancellable batch import modal), `#modal-root` (shared modal container supporting standard and wide layouts), `#toast-stack` (transient notifications).
6. **Application Script (IIFE `<script>`)**
   - All application logic is encapsulated in a single Immediately Invoked Function Expression (`(() => { ... })();`) split into 10 logical modules.

---

## 2. JavaScript Modules

| Section | Module | Responsibility |
| --- | --- | --- |
| 1 | `CATEGORY_META`, `Utils` | Activity category definitions, Haversine distance, duration/pace/speed/elevation/date formatters, `escapeHtml`, `catBadgeHtml` (static & clickable variants), `compileWildcardMatcher` (`*` / `?` glob matching), bounding-box & quantile helpers. |
| 2 | `FitParser` | Pure-JS Garmin FIT binary decoder (`DataView`). Handles header/CRC validation, definition & data messages, compressed timestamp headers, developer data fields, laps, sessions, and foot-sport cadence normalization (half-cadence → spm). |
| 3 | `GpxParser` | Pure-JS GPX XML parser (`DOMParser`) supporting `<trk>`/`<trkseg>`/`<trkpt>`, timestamps, elevation, and Garmin/Cluetrust HR & cadence extensions. |
| 4 | `Analytics` | Track post-processing (cumulative distance, smoothed speed/pace/grade, moving vs. elapsed time, ascent/descent), auto-categorizer (sport metadata + speed/grade/path heuristics), filename-independent duplicate fingerprinting (`contentKey`), ±10 min possible-duplicate clustering, elevation spike repair (`repairElevationProfile` + non-destructive backup/undo), 1 km splits, Point proximity matching, and Segment matching (forward & bidirectional). |
| 5 | `Storage` | Thin Promise wrapper around browser **IndexedDB** (`TrackAnalyzerDB_v1`, version 2) with `get`, `getAll`, `put`, `putMany`, `delete`, `clear`, and `clearAll`. |
| 6 | `DemoGenerator` | Generates a realistic synthetic Alpine dataset (Innsbruck / Nordkette / Patscherkofel activities, points, and segments) for instant offline exploration. |
| 7 | `ChartEngine` | High-DPI `<canvas>` chart renderer: Library monthly stacked volume chart, Activity Detail multi-series synchronized telemetry chart (with X/Y zoom, pan, hover scrub, and segment highlight), Segment Effort Time Progression chart (with hover crosshair & hit-testing), and Year-by-Year cumulative & monthly bar charts. |
| 8 | `MapHelper` | Leaflet wrapper managing the 6 policy-compliant tile layers, escaped `poiIcon` markers, metric-colored polylines, and the custom `L.GridLayer` Web Mercator tile heatmap (`createHeatmapLayer`) rendered asynchronously on a dedicated `heatmapPane` (`zIndex: 350`). |
| 8B | `CardExporter` | Offscreen/live `<canvas>` renderer for **Social Media (9:16, 1080×1920)** and **Title Card (16:9, 1920×1080)** exports. Handles CORS-enabled tile fetching with session caching, Web Mercator track projection, custom image cover-fit/zoom/pan/grayscale, elevation profile & route silhouette overlays, and high-contrast white-with-black-outline typography. |
| 9 | `App` | Central state store (`App.state`), view router (`switchView` with scroll preservation), file/folder import & incremental sync pipeline, sidecar state export/import (`trackanalyzer.state.json`), view renderers, modals (Export Card, Bulk Edit, Data Tools, Export Reminder, New Point), and delegated event bindings (`bindEvents`). |

---

## 3. Data Model

### Activity Record (`activities` store)
- **Identity & Source**: `id`, `fileName`, `relativePath`, `fileSize`, `format` (`FIT` | `GPX`), `contentKey` (start timestamp + distance + start coordinates).
- **Metadata**: `title`, `type` (`run` | `trailrun` | `hike` | `mountaineering` | `mountainbiking` | `cycling` | `skiing` | `other`), `_editedTitle`, `_editedType`, `_repairedEle`, `_origEleBackup`.
- **Summary Metrics**: `startTime`, `endTime`, `distance` (m), `movingTime` (s), `elapsedTime` (s), `elevGain` (m), `elevLoss` (m), `minEle`, `maxEle`, `avgSpeed` (km/h), `maxSpeed` (km/h), `avgPace` (s/km), `avgHr`, `maxHr`, `avgCadence`, `bbox` (`[minLat, minLon, maxLat, maxLon]`).
- **Track Series (`track`)**: Compact typed arrays (`lat`, `lon`, `ele`, `time`, `dist`, `speed`, `grade`, `hr`, `cad`) plus `splits` and `laps`.

### Geographic Point (`points` store)
- `id`, `name`, `icon`, `lat`, `lon`, `ele`, `radius` (meters), `createdAt`.

### Track Segment (`segments` store)
- `id`, `name`, `sourceActivityId`, `coords` (`[[lat, lon], ...]`), `distance`, `elevGain`, `elevLoss`, `avgGrade`, `tolerance` (meters), `bidirectional` (boolean), `createdAt`.

---

## 4. Storage, Sync & Portable State

```text
User's Local Tracks Folder (read-only for .fit/.gpx)
   │
   ├─► Folder Picker / Sync Folder / Drag & Drop
   │      ├─ Pre-parse skip: unchanged (relativePath + fileSize)
   │      ├─ Move detection: updates cached relativePath in-place
   │      └─ Auto-detects trackanalyzer.state.json on import
   │
   ▼
Browser IndexedDB (TrackAnalyzerDB_v1)
   ├─ activities  (keyPath: 'id')
   ├─ points      (keyPath: 'id')
   ├─ segments    (keyPath: 'id')
   └─ meta        (keyPath: 'key' — linked dir handle, deletedFiles, pendingEdits)
   │
   ├─► localStorage (lightweight UI prefs)
   │      ta_theme, ta_map_layer, ta_map_view, ta_map_gray, ta_export_rem
   │
   └─► Portable Sidecar Export (trackanalyzer.state.json, schemaVersion: 3)
          Preserves titles, categories, elevation repairs, kept/deleted files,
          points, segments, and UI preferences across browsers.
```

---

## 5. Rendering & Performance Patterns

- **Cached Tile Heatmap**: `MapHelper.createHeatmapLayer` projects all filtered trackpoints once into Web Mercator world coordinates and renders 256×256 canvas tiles asynchronously on demand with an LRU tile cache (450 tiles). Placing it in a dedicated `heatmapPane` (`zIndex: 350`) ensures it renders above all basemap layers and is unaffected by CSS tile grayscale filters.
- **High-DPI Canvas Charts**: `ChartEngine` scales backing canvas dimensions by `window.devicePixelRatio` and performs O(N) downsampling / binary search for smooth 60 fps scrubbing and X/Y zooming.
- **Overview Card Export**: `CardExporter` loads map tiles with `crossOrigin = 'anonymous'` into a session cache so tweaking titles, stats, zoom, or overlays re-renders instantaneously without re-fetching tiles, and degrades gracefully if a tile server is unreachable.

---

## 6. Security Architecture

- **Network Boundary**: CSP enforces `connect-src 'none'` and `default-src 'none'`, blocking arbitrary outbound requests. Only the explicitly allowlisted map tile hosts can be loaded as images (`img-src`), and `<meta name="referrer" content="no-referrer">` strips referrers.
- **DOM Safety**: Dynamic strings are escaped through `Utils.escapeHtml` or assigned via `.textContent`. Interactive controls (popup actions, inline category picker, bulk checkboxes) use delegated event listeners and `data-*` attributes instead of inline `onclick` handlers.
