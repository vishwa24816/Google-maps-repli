# Maps — Google Maps-style web map (single file)

A lightweight, Google Maps-like interactive map built with **MapLibre GL JS** and completely free, no-API-key services. Everything lives in one file, [`map.html`](./map.html) — no build step, no bundler, no backend.

![Stack](https://img.shields.io/badge/MapLibre_GL_JS-4.7.1-4264fb) ![Tiles](https://img.shields.io/badge/Tiles-OpenFreeMap-green) ![Key](https://img.shields.io/badge/API_Key-None-success)

## Features

| Area | What it does |
|---|---|
| **Map styles** | 5 OpenFreeMap base styles under the **Map** thumbnail: **Liberty** (default, full detail + 3D buildings), **Positron** (clean light minimal), **Bright** (high-contrast colorful), **Dark** (dark mode), **Fiord** (dark blue/gray) |
| **Satellite hybrid** | **Satellite** toggle lays Esri World Imagery *under* the current style's roads and labels, like Google Earth. Works on top of any of the 5 styles |
| **Search** | Google-style search pill (top-left) with live autocomplete via OpenStreetMap Nominatim. Enter picks the first result, Esc closes suggestions |
| **Category chips** | Restaurants, Cafés, Hotels, Petrol, ATMs — one click searches the *visible* map area and drops clickable blue dots for each result |
| **Directions panel** | Permanent panel above the scale bar (bottom-left) with **From** and **To** location-selector fields — navigation is done here, not by clicking the map |
| **Current location** | 🎯 button on the From row (and the map's locate button) uses browser geolocation, fills From with “Current location”, and re-routes |
| **Swap / Clear** | ⇄ swaps From ↔ To and recomputes; ✕ on To clears destination, pin, and route |
| **Routing modes** | Drive / Bike / Walk via OSRM, with fastest-route time and distance, blue route line, and auto-zoom to fit |
| **Map click** | Click anywhere → reverse-geocoded address pin + popup (quick actions still just pin; routing starts from the panel or the popup's Directions button) |
| **Controls** | Locate-me, zoom +/−, fullscreen (right side), metric scale bar (bottom-left) |

Closing the directions panel collapses it to a **Directions** pill in the same spot; click it to reopen (your From/To values are kept).

## Responsive layout

One stylesheet adapts the UI at three breakpoints (no separate mobile site):

| Breakpoint | Layout |
|---|---|
| **Desktop (>1024px)** | 392px search pill, layer card top-right, 368px directions panel bottom-left above the scale bar, map controls bottom-right |
| **Tablet (641–1024px)** | Search narrows (max 460px, keeping clear of the layer card), directions panel 348px |
| **Mobile (≤640px)** | Search goes full-width at the top; layer thumbnails move below it and the style menu opens full-width; locate/zoom/fullscreen controls sit above the directions sheet on the right; the directions panel becomes a bottom sheet spanning the screen width, with safe-area padding for notched phones; 44px touch targets; From/To inputs use 16px text so iOS Safari doesn't auto-zoom on focus |

Other mobile touches: `dvh` units so panels track the *visible* viewport as mobile browser chrome shows/hides, horizontally scrollable category chips, `max-height` + internal scrolling on short (landscape) screens, and `touch-action: manipulation` to remove tap delays. Performance: preconnects to the tile/font CDNs, `display=swap` fonts, lazy-loaded thumbnails, and the MapLibre script loads at the end of `<body>` instead of blocking the head.

## Quick start

You need internet (tiles, geocoding, and routing are fetched from free public services) and a local web server:

```powershell
# from this folder (C:\Users\admin\Desktop\Dive)
python -m http.server 8000
# then open http://localhost:8000/map.html
```

On macOS/Linux: `python3 -m http.server 8000`.

Opening `map.html` directly as a file (`file://`) also works in most browsers, but serving over `http://localhost` is recommended — geolocation behaves more predictably there.

Default view: **Bangalore** `[77.5946, 12.9716]`, zoom 12.

**Deploying (e.g. Vercel):** the repo root contains `index.html` (identical to `map.html`) — static hosts serve `index.html` at `/`, whereas `map.html` alone would 404 at the root URL. Import the repo on Vercel with the defaults (no build command, output directory = repo root) and it just works; every push to `main` auto-deploys.

## How to use

1. **Search a place** — type in the top-left “Search Maps” box, pick a suggestion. You fly there and get a red pin with its address.
2. **Browse a category** — click a chip (e.g. *Restaurants*); results within the current view appear as blue dots. Click a dot to pin that place.
3. **Get directions without touching the map**
   - In the bottom-left panel, type in **To**, pick from the dropdown.
   - Type in **From**, pick from the dropdown — or click 🎯 to use your current location.
   - The route, time, and distance update automatically. Switch **Drive / Bike / Walk** anytime; use ⇄ to reverse.
   - If you set only **To**, From defaults to the map center (labeled as such) so a route is shown right away — then refine From.
4. **Change the look** — top-right: **Map** opens the 5-style menu; **Satellite** toggles imagery under the labels/roads of the current style.
5. **Click-to-pin** — click anywhere for its address. The popup's **Directions** button opens the panel with that place as destination.

## Tech stack & services (all free, no keys)

| Purpose | Service | Notes |
|---|---|---|
| Map rendering | [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) 4.7.1 (unpkg CDN) | WebGL vector tiles |
| Base map styles/tiles | [OpenFreeMap](https://openfreemap.org) (`tiles.openfreemap.org/styles/...`) | Liberty / Positron / Bright / Dark / Fiord |
| Satellite imagery | Esri World Imagery tile server | Raster layer inserted under the vector labels/roads |
| Geocoding | [Nominatim](https://nominatim.org/) (OpenStreetMap) | Search + reverse geocode; debounced 350 ms, please keep usage polite (≤1 req/s) |
| Routing | [OSRM](https://project-osrm.org/) demo servers via FOSSGIS (`routing.openstreetmap.de`) | `routed-car`, `routed-bike`, `routed-foot` profiles |
| Icons / font | Material Icons + Roboto (Google Fonts) | Load-bearing ligature font — needs internet |

### Architecture notes

- **Single file**: `map.html` contains markup, CSS, and JS. JS sections: map init → satellite/route layers → markers & destination → geolocation → search → map click → routing → From/To selectors → controls.
- **Style switching**: switching base styles wipes custom sources/layers in MapLibre, so the satellite raster and route line are re-added after every style load. (MapLibre 4.7.1 doesn't reliably fire `style.load` on `setStyle`, so re-attachment polls `map.isStyleLoaded()` — see `ensureLayers()` in the code.) Your route survives style changes because the last route geometry is kept in `routeData` and restored.
- **Navigation state**: a `navActive` flag separates *pinning* (search/map click — no route) from *navigating* (panel selectors, swap, locate, mode switch, popup Directions — route draws). Closing the panel or clearing **To** resets it.
- **Markers**: red `location_on` pin = destination, blue dot = origin, small blue dots = category results.

## Customization

- **Start location / zoom** — in `map.html`, the `maplibregl.Map` constructor:
  ```js
  center: [77.5946, 12.9716], // [Longitude, Latitude]
  zoom: 12
  ```
- **Add another base style** — add its URL to the `STYLES` object, then add a matching `.style-item` button (with a `data-style` name and a `.sw-*` swatch class) in the style menu markup. Three places, ~30 seconds.
- **Change satellite provider** — replace the tile URL in the `sat` source (must allow CORS and follow `{z}/{y}/{x}`).
- **Routing profiles** — the `PROFILES` object maps `drive/bike/walk` to OSRM endpoints.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Blank/gray map | No internet, or an ad-blocker/CDN issue. Check the browser console; tiles come from `tiles.openfreemap.org` and `server.arcgisonline.com` |
| Search returns nothing | Nominatim is rate-limited; wait a few seconds and retry. Needs ≥3 characters |
| “Location unavailable” toast | Browser denied geolocation (common in embedded/headless browsers). Allow location permission for the page, or set From via the selector — the app falls back to routing from the map center |
| “Could not find a route” | Start/end too far from the road network for the chosen mode (try Drive), or the free OSRM demo is busy — retry |
| Brief empty flash on style switch | Expected: the new style's tiles stream in; satellite/route layers re-attach automatically |
| Icons show as words (“search”, “close”) | Material Icons font failed to load — check internet/fonts.googleapis.com access |

## Limitations

- Turn-by-turn instructions, traffic, and saved places are not included (by design — this is a display + routing demo).
- The public Nominatim/OSRM endpoints are shared community services with fair-use limits — fine for personal/light use, not production traffic.
- Routing quality depends on OpenStreetMap coverage for the chosen profile.

## Credits & attribution

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors · Styles/tiles by [OpenFreeMap](https://openfreemap.org) / OpenMapTiles · Satellite imagery © Esri, Maxar, Earthstar Geographics · Geocoding by Nominatim · Routing by OSRM/FOSSGIS.
