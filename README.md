# WATTA Photon Explorer

**WATTA Photon Explorer** is a browser-based tool for discovering, visualizing, and comparing **ICESat-2 ATL03** (photon-level elevation) and **ATL06** (land-ice height) HDF5 granules alongside **Sentinel-2** and **Landsat** optical imagery.

Everything runs **100% client-side in your browser**—no software installation is required, and any `.h5` granules or polygons you load stay strictly on your own computer.

👉 **Launch the live app:** [https://woutersbert.github.io/watta-photon-explorer/][(https://woutersbert.github.io/watta-photon-explorer/](https://github.com/woutersbert/watta-photon-explorer/blob/main/index.html))

---

## Key Features

### Photon Explorer (Inspect & Compare `.h5` Granules)
- **Direct HDF5 loading in the browser**: Drag and drop or select ICESat-2 ATL03 (Releases 001–007) and optional ATL06 `.h5` files—parsed locally via WebAssembly (`h5wasm`). Starts with a West Greenland demo transect so you can try the interface immediately.
- **Multi-file comparison**: Load two or more ATL03 `.h5` files simultaneously to compare repeat passes or overlapping tracks. Photons from each file are rendered in distinct colors and automatically aligned by **Latitude (°)**, with per-file visibility toggles and **per-file beam selectors** (helpful when matching strong beams across spacecraft forward/backward yaw flips).
- **Interactive high-DPI plotting**: Smoothly explore 100k+ photons with box zoom, pan, scroll zoom, overview-strip navigation, Auto-Fit Y, WGS84 vs. relative-to-ATL06 elevation mode, and a 2-point distance/slope measurement tool.
- **Flexible styling & filtering**: Color photons by **File**, **Single Color**, **ATL03 Signal Confidence**, or **Elevation (Viridis)**; filter by minimum signal confidence; adjust marker size and opacity.
- **Memory-friendly variable profiles**: Choose *Standard*, *Fast Profile Only*, or *Full Diagnostic* HDF5 variable presets (plus optional client-side AOI cropping) to keep browser memory usage low on large granules.
- **Synchronized ground track map & optical imagery**: View full tracks, the active plot window, and live cursor position on satellite, terrain, or street basemaps, and overlay the closest cloud-free **Sentinel-2** or **Landsat** scene using **Highlight Optimized Natural Color** (designed to avoid snow/ice saturation) or Standard RGB.

### Granule Search (NASA CMR Discovery & Download Scripts)
- **Flexible Area of Interest (AOI)**: Draw a bounding box or polygon directly on the map, jump to polar presets, enter manual coordinates, or **upload your own polygon** (`.geojson`/`.json`, `.kml`, `.kmz`, zipped Shapefile `.zip`, `.shp` + `.prj`, or `.wkt`). Projected Shapefiles (e.g. Polar Stereographic or UTM) are automatically reprojected to WGS84 when a `.prj` file is included.
- **Optical imagery preview on the search map**: Search and overlay Sentinel-2 / Landsat imagery near any user-specified target date with customizable max cloud cover (`%`) and search window (`± days`) to inspect surface conditions (e.g., supraglacial lakes or sea ice) beneath candidate ICESat-2 tracks.
- **NASA CMR search & ATL03/ATL06 pairing**: Query the latest ICESat-2 releases (including Earthdata Cloud collections), filter by date range and optional Reference Ground Track (RGT), preview granule footprints on the map, and automatically identify paired ATL03 + ATL06 orbits (matching RGT and cycle).
- **Ready-to-run download scripts**: Export direct URL lists (`urls.txt`) or cropped download scripts:
  - **Python (NASA Harmony)**: server-side spatial & temporal cropping via `harmony-py`.
  - **Bash (`curl` + NASA Harmony)**: server-side spatial & temporal cropping with zero Python package dependencies.
  - **Python (`earthaccess` + `h5py`)**: downloads discovered granules and applies both AOI cropping and variable subsetting locally.

---

## Quick Start

1. Open [WATTA Photon Explorer](https://woutersbert.github.io/watta-photon-explorer/index.hmtl) in a modern desktop browser (Chrome, Edge, Firefox, or Safari).
2. **To inspect local data**: Click **Load ATL03 .h5** (or drag and drop one or more `.h5` files anywhere on the page). Add additional `.h5` files at any time to compare them in Latitude mode, and optionally load matching **ATL06 .h5** files for elevation reference.
3. **To find new data**: Switch to the **Granule Search (CMR)** tab, draw or upload your AOI polygon, choose a date range, and click **Search NASA CMR**. Use the **Optical Imagery** bar above the map to overlay Sentinel-2 or Landsat scenes near any date of interest.

> **Note on NASA Earthdata accounts**: No login is required to explore local `.h5` files, search NASA CMR, upload polygons, or browse Sentinel-2/Landsat imagery. You only need a free [NASA Earthdata Login](https://urs.earthdata.nasa.gov/) if you download ICESat-2 `.h5` granules.

---

## Plot Controls & Shortcuts

| Action | Control |
| --- | --- |
| Zoom into region | Left-drag in **Zoom Box** mode, or mouse **Scroll** |
| Pan | **Right-drag**, or left-drag in **Pan** mode |
| Lock zoom/pan to X or Y axis | Hold **Shift** (X-axis) or **Alt** (Y-axis) |
| Reset to full track | Press **R** or click **Reset View** |
| Navigate along track | Click or drag the red window in the **Track Overview** strip |
| Measure distance & slope | Click **Measure**, then click two points on the plot |

---

## Running Locally

Because the app uses WebAssembly (`h5wasm`) and browser `fetch()` requests, serve it over `http://localhost` rather than double-clicking it via `file://`:

```bash
# Python 3 (from the folder containing index.html / watta_photon_explorer.html)
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or use the **Live Server** extension in Visual Studio Code).

---

## Privacy & Client-Side Processing

- All HDF5 parsing, photon filtering, plotting, and polygon parsing run **locally inside your browser**.
- Your `.h5` files and uploaded GIS polygons are never uploaded to any external server.
- Network requests are only made to public CDN libraries and public geospatial APIs (NASA CMR, Microsoft Planetary Computer STAC/TiTiler, and Esri/OpenStreetMap basemap tiles).

---

## Acknowledgments

- **NASA CMR query & ICESat-2 RGT/Cycle pairing architecture**: Adapted from [evetion/SpaceAltimetry.jl](https://github.com/evetion/SpaceAltimetry.jl) (MIT License — Maarten Pronk).
- **Highlight Optimized Natural Color (`cbrt(0.6 * R)`)**: Adapted from Marko Repše's [Sentinel Hub Custom Script](https://sentinel-hub.github.io/custom-scripts/sentinel-2/highlight_optimized_natural_color/).
- **Open-source libraries & services**: [h5wasm](https://github.com/usnistgov/h5wasm) (NIST), [Leaflet](https://leafletjs.com/), [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw), [shpjs](https://github.com/calvinmetcalf/shapefile-js), [JSZip](https://stuk.github.io/jszip/), [Tailwind CSS](https://tailwindcss.com/), NASA CMR / Harmony, and Microsoft Planetary Computer.

## License

MIT License — see `LICENSE` for details.
