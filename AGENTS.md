# AGENTS.md — Guidelines for TrackAnalyzer

This repository contains **TrackAnalyzer** (`trackanalyzer.html`), a standalone, single-file HTML application for exploring, organizing, and analyzing local collections of `.fit` and `.gpx` outdoor activities.

See [ARCHITECTURE.md](ARCHITECTURE.md) for a detailed breakdown of the single-file layout, modules, data models, storage schema, and rendering pipelines.

---

## 1. Core Principles & Non-Negotiable Constraints

1. **Single-File, Zero-Build Architecture**
   - The entire application lives in `trackanalyzer.html` and must open directly in any modern browser (Chrome, Edge, Brave, Firefox, Safari) via `file://` or a local static server—no bundler, no npm runtime, and no backend server.
2. **100% Client-Side & Non-Destructive**
   - All parsing, analytics, caching, and image exporting happen locally in the browser.
   - **Never** upload user tracks, metadata, or telemetry to any remote service.
   - **Never** modify, rename, or delete the user's original `.fit` / `.gpx` files on disk. File System Access API (`showDirectoryPicker`) uses `mode: 'read'` for importing/syncing and only requests `readwrite` when the user explicitly saves the portable `trackanalyzer.state.json` sidecar file.
3. **Zero External JavaScript or Font Imports**
   - **No `<script src="...">`** tags—Leaflet 1.9.4 CSS and JS are inlined directly in `trackanalyzer.html`.
   - **No external `<link href="http...">`** tags (e.g., no Google Fonts). Use local system UI and monospace font stacks so opening the page triggers **zero outbound network requests** until the user renders a map.
4. **Strict Content Security Policy (CSP) & Referrer Hardening**
   - Keep `<meta name="referrer" content="no-referrer" />` in `<head>`.
   - Keep the strict `<meta http-equiv="Content-Security-Policy">` in `<head>`:
     - `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; connect-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none';`
     - `img-src` must remain explicitly restricted to `'self'`, `data:`, `blob:`, and the configured map tile hosts (`https://*.tile.opentopomap.org`, `https://server.arcgisonline.com`, `https://*.basemaps.cartocdn.com`).
   - Do not introduce `fetch()`, `XMLHttpRequest`, `WebSocket`, `sendBeacon()`, `eval()`, or `new Function()`.
5. **Map Tile Policy Compliance**
   - Do **not** add `tile.openstreetmap.org` (which blocks `file://` / un-referrered traffic under OSM's tile usage policy).
   - Use only the configured basemap layers (`opentopo`, `topo`, `voyager`, `sat`, `light`, `dark`).
   - Keep grayscale map mode isolated to map tiles only (never desaturate tracks, heatmaps, markers, or overlays).
6. **XSS & DOM Injection Hygiene**
   - Treat all imported `.fit`, `.gpx`, and `trackanalyzer.state.json` fields (`title`, `fileName`, `relativePath`, `poi.name`, `poi.icon`, `seg.name`, IDs) as untrusted input.
   - Always escape interpolated HTML/attribute values with `Utils.escapeHtml(...)`, or assign via `.textContent`.
   - Whitelist category keys against `CATEGORY_META` (`Object.prototype.hasOwnProperty.call(CATEGORY_META, type)`).
   - **Never** introduce inline `onclick="..."` HTML attributes or global `window.__*` callback hooks; use delegated `data-*` listeners or direct DOM event bindings.

---

## 2. Engineering & UX Guidelines

- **State Portability (`trackanalyzer.state.json`)**:
  - Any user edit (title, category, elevation repair, deleted/kept files, points, segments, UI preferences) must be persisted to IndexedDB (`Storage.put` / `Storage.putMany`) and reflected in `trackanalyzer.state.json` (`schemaVersion: 3`) export and import/auto-restore.
  - Mark manual overrides with `_editedTitle = true` / `_editedType = true` so cross-browser imports and re-syncs preserve them.
- **Scroll & View State Preservation**:
  - Preserve vertical scroll position (`window.scrollY` and `.master-list` `scrollTop`) when navigating from overview views (`library`, `points`, `segments`) to Activity Detail and back, and when re-rendering lists after inline or bulk edits.
- **Performance on Large Libraries**:
  - Keep Sync Folder pre-parse skipping fast (`relativePath` + `fileSize` + moved-file detection) so large folders do not re-parse unchanged files.
  - Keep track coordinates/elevation/time in typed arrays (`Float32Array` / `Float64Array`) and render heavy visualizations (charts, heatmaps, export cards) on `<canvas>`.
- **Documentation Integrity**:
  - Keep `README.md` (English) and `README.de.md` (German) aligned when adding user-facing features.

---

## 3. Required Pre-Commit Validation

Before committing any change to `trackanalyzer.html`, run the following Node.js check from the repository root to verify security invariants and JS syntax across both inline `<script>` blocks:

```bash
node -e '
const fs = require("fs");
const html = fs.readFileSync("trackanalyzer.html", "utf8");
const extScripts = html.match(/<script\b[^>]*\bsrc\s*=/gi) || [];
const extLinks = html.match(/<link\b[^>]*\bhref\s*=\s*["'\'']https?:/gi) || [];
const inlineOnclick = html.match(/\bonclick\s*=\s*"/gi) || [];
const hasCsp = /http-equiv="Content-Security-Policy"/i.test(html);
const hasRef = /name="referrer"\s+content="no-referrer"/i.test(html);
if (extScripts.length || extLinks.length || inlineOnclick.length || !hasCsp || !hasRef) {
  console.error("Security check failed", { extScripts: extScripts.length, extLinks: extLinks.length, inlineOnclick: inlineOnclick.length, hasCsp, hasRef });
  process.exit(1);
}
const regex = /<script\b[^>]*>([\s\S]*?)<\/script>/gi;
let m, idx = 0;
while ((m = regex.exec(html)) !== null) { idx++; new Function(m[1]); }
console.log(`Validated ${idx} inline script blocks, 0 external scripts/links, 0 inline onclick.`);
'
```
