# WATTA Photon Explorer — Local Development Guide

This document provides everything needed to run, debug, and extend **WATTA Photon Explorer** (`explorer/watta_photon_explorer.html`) locally in Visual Studio Code.

## 1. Project Overview

WATTA Photon Explorer is a self-contained, client-side web application for inspecting ICESat-2 ATL03 (Global Geolocated Photon Data) and ATL06 (Land Ice Height) HDF5 granules, discovering granules via NASA CMR, exporting cropped download scripts, and overlaying closest-in-time Sentinel-2 / Landsat optical imagery on the ground track map.

- **Current Format**: Single-file HTML application (`watta_photon_explorer.html`) with zero build step.
- **Core Stack (loaded via CDN)**:
  - **UI Styling**: Tailwind CSS (CDN) + Inter & JetBrains Mono fonts.
  - **Maps & Drawing**: Leaflet 1.9.4 + Leaflet.draw 1.0.4 (using keyless Esri World Imagery, Esri World Light Gray, and OpenStreetMap tiles).
  - **Client-Side HDF5 Engine**: `h5wasm@0.7.8` (lazy-loaded on first `.h5` upload; IIFE primary with ESM fallback).
  - **Plotting**: Custom High-DPI HTML5 `<canvas>` scatter/profile renderer (handles 100k+ photons interactively with strided decimation).

## 2. Running Locally in Visual Studio Code

Because the app uses `<script type="module">`, `fetch()`, and WebAssembly (`h5wasm`), **do not** open it directly via `file://`. Serve it over `http://localhost`:

### Option A: VS Code Live Server (Easiest)

1. Install the **Live Server** extension (`ritwickdey.LiveServer`).
2. Right-click `explorer/watta_photon_explorer.html` → **Open with Live Server**.

### Option B: Python / Node CLI in VS Code Terminal

From the `explorer/` directory:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open `http://localhost:8000/watta_photon_explorer.html`.

### Ignored Data & Credentials

The repository `.gitignore` ignores large HDF5 downloads and local credentials so they are never committed:

```gitignore
*.h5
*.hdf5
icesat2_raw/
icesat2_cropped/
icesat2_subset/
icesat2_harmony_subset/
.netrc
.env
```

## 3. Codebase Map (`watta_photon_explorer.html`)

All application logic lives inside the single `<script type="module">` block, organized into numbered sections:

| Section | Key Symbols / Functions | Responsibility |
| --- | --- | --- |
| 1. UI Helpers | `showToast`, `copyTextFallback`, `setLoadingState` | Toast notifications, clipboard helper, HDF5 loading overlay. |
| 2. HDF5 WASM Loader | `getH5Wasm`, `withH5File` | Lazy-loads `h5wasm@0.7.8`, validates the `\x89HDF\r\n\x1a\n` superblock signature (catches accidental HTML login redirects), mounts bytes to Emscripten virtual FS. |
| 3. HDF5 Parser | `parseAtl03File`, `parseAtl06File`, `photonSegmentIndex`, `photonAlongTrackDistance`, `extractConfidencePerPhoton` | Parses ATL03 Releases 001–007 (handles both `ph_ndx_beg` and `ph_index_beg`), extracts `sc_orient`, beam strength, `data_start_utc`, and optional ATL06 `h_li` / `x_atc`. |
| 4. State & Demo Data | `state`, `generateDemoGranule`, `extractTrackDate`, `loadRealGranuleFromFiles` | Central reactive state, West Greenland demo transect, ATL06 interpolation for relative elevation, optional client-side AOI bounding-box cropping. |
| 5. Canvas Renderer | `renderMainPlot`, `renderOverviewPlot`, `viridisColor`, `CONF_COLORS` | High-DPI plot rendering with Classic Blue, Signal Confidence, and Viridis height colormaps; ATL06 line overlay; measurement tool; overview strip. |
| 6. Ground Track Map | `BASE_TILE_LAYERS`, `mapController` | Leaflet map synchronized with plot viewport and cursor; centers on track midpoint when loading new granules. |
| 6B. Optical Imagery | `opticalController` | Queries Microsoft Planetary Computer STAC (`sentinel-2-l2a`, `landsat-c2-l2`) for scenes within ±Days and ≤Cloud%; renders XYZ tiles via Planetary Computer TiTiler with Highlight Optimized Natural Color (`cbrt(0.6 * R)`) or Standard RGB. |
| 7. Plot Interactions | `setupCanvasInteractions`, `clientToMainData`, `updateMeasureHud` | Box zoom, pan, wheel zoom, Shift/Alt axis locks, `R` reset, 2-point distance/slope measurement, overview drag. |
| 8. NASA CMR Search | `AOI_PRESETS`, `searchState`, `normalizePolygonForCmr`, `resolveLatestProductVersion`, `queryCmrProductGranules`, `executeCmrSearch`, `generateDownloadScript` | Interactive AOI drawing (box/polygon with CCW ring normalization), CMR collection & granule search (Earthdata Cloud `NSIDC_CPRD` compatible), RGT/Cycle pairing for ATL03+ATL06, and download script export (`harmony_py`, `earthaccess_py`, `curl_sh`). |
| 9. Event Wiring | `syncVarMenuUi`, `wireEventListeners`, `DOMContentLoaded` | Connects all DOM controls, variable preset modal, drag-and-drop, and initializes the demo granule. |

## 4. External APIs & Important Technical Details

### NASA CMR (No Auth Required for Discovery)

- **Collections**: `https://cmr.earthdata.nasa.gov/search/collections.umm_json` (uses `has_granules=true`; do not re-add `provider=NSIDC_ECS`, as recent ICESat-2 releases live under Earthdata Cloud `NSIDC_CPRD`).
- **Granules**: `https://cmr.earthdata.nasa.gov/search/granules.umm_json` (polygons must be counter-clockwise; handled by `normalizePolygonForCmr`).

### NASA Harmony (Used by Exported `harmony_py` and `curl_sh` Scripts)

- ICESat-2 (ATL03 / ATL06) Harmony Trajectory Subsetter supports spatial (`bboxSubset`) and temporal cropping, but does **not** support server-side variable subsetting (`variableSubset: false`). Sending `variable=` parameters returns HTTP 422.
- Authentication in `curl_sh` uses an explicit `Authorization` header (from `$EARTHDATA_TOKEN` or `~/.netrc`) on the Harmony request and must **not** forward that header to the presigned AWS S3 redirect URL.

### Microsoft Planetary Computer STAC + TiTiler (Optical Imagery)

- **Endpoint**: `https://planetarycomputer.microsoft.com/api/stac/v1/search`
- **TileJSON**: `https://planetarycomputer.microsoft.com/api/data/v1/item/tilejson.json`
- **Highlight Optimized Natural Color (`cbrt(0.6 * R)`)**:
  - **Sentinel-2 L2A**: `rescale=dnMin,dnMax` (`dnMin = 1000` for Processing Baseline ≥ 04.00, else `0`; `dnMax = dnMin + 16667`) + `color_formula=Gamma RGB 3`.
  - **Landsat C2 L2**: `rescale=7273,67879` + `color_formula=Gamma RGB 3`.

## 5. Known Caveats & Suggested Next Steps

### Quick Cleanups

- ~~**Minor Toast Label**~~ *(Done)*: Updated `downloadScriptBtn`'s toast message for Harmony scripts to `'server-side AOI crop'` to match the UI note.
- **Verify Sentinel-2 & Landsat Combined Mode**: If any scene fails to render tiles in `opticalController.displayScene`, open Chrome/Firefox DevTools → Network tab and inspect the `tilejson.json` and tile responses from `planetarycomputer.microsoft.com`.

### Recommended Local Enhancements

1. **Modularize with Vite (Optional)**: If the codebase grows further, split `<script type="module">` into:
   - `src/hdf5Parser.js`
   - `src/plotRenderer.js`
   - `src/mapController.js`
   - `src/opticalController.js`
   - `src/cmrSearch.js`
   - `src/scriptExporters.js`
2. **Web Worker for HDF5 Parsing**: Move `h5wasm` parsing into a Web Worker so loading large 200–500 MB `.h5` files never freezes the UI thread.
3. **DEM Reference Overlay**: `geophys_corr/dem_h` is already parsed when enabled in the Full Diagnostic variable preset—adding a toggleable green dashed reference DEM line on `mainCanvas` is straightforward.
4. **Polygon Cropping in Harmony & Local Scripts**: Currently exported scripts crop using the AOI bounding box (`searchState.bbox`); `generateDownloadScript` can be extended to pass GeoJSON polygons when `searchState.mode === 'polygon'`.
5. **Security Reminder**: If you previously pasted an Earthdata Bearer token into a terminal log or chat, rotate/revoke it at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov/).

## 6. Attributions & References

- **CMR Query & ICESat-2 RGT/Cycle Pairing Architecture**: Adapted from [evetion/SpaceAltimetry.jl](https://github.com/evetion/SpaceAltimetry.jl) (MIT License — Maarten Pronk).
- **Sentinel-2 Highlight Optimized Natural Color**: Adapted from Marko Repše's [Sentinel Hub Custom Script](https://sentinel-hub.github.io/custom-scripts/sentinel-2/highlight_optimized_natural_color/).
- **Client-Side HDF5 Engine**: [h5wasm](https://github.com/usnistgov/h5wasm) (NIST).
