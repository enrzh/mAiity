<p align="center">
  <img src="https://enrzh.github.io/mAiity/icon.png" width="96" alt="mAiity icon">
</p>

# mAiity

mAiity is a map app for finding places, saving locations and planning routes on the web and iPhone.

[Website](https://enrzh.github.io/mAiity/) · [Website in German](https://enrzh.github.io/mAiity/de/) · [aiity.de](https://aiity.de/)

<p align="center">
  <img src="https://enrzh.github.io/mAiity/map-blocks.jpg" width="100%" alt="Berlin buildings shown as blocks along the Spree">
</p>

<p align="center">
  <img src="https://enrzh.github.io/mAiity/map-paper.jpg" width="49%" alt="Berlin streets on a paper map">
  <img src="https://enrzh.github.io/mAiity/map-dark.jpg" width="49%" alt="Central Berlin with pale streets on a dark background">
</p>

<p align="center">
  <img src="https://enrzh.github.io/mAiity/map-phone.jpg" width="22%" alt="Paper map of Berlin with a search field on iPhone">
</p>

© OpenStreetMap contributors, Protomaps

> **Development is paused.** There is no public instance.
> You can build the [web](#run-the-web-client) and [iPhone](#ios) clients from this repository.

Switch between Apple Maps and custom MapLibre styles without changing the
search or navigation controls. You can browse nearby places, search by
address and use race mode on driving routes.

| aiity family | What it does |
|---|---|
| **aiity** | Chat with AI agents and build small tools in the conversation. |
| **[Syllivra](https://enrzh.github.io/sAiity/)** | Generate subtitles locally for audio playing on your Mac. |
| **mAiity** | Find places and navigate on the web and iPhone. |

---

## Engineering focus

Phase 0 goal: **one `style.json` renders identically on web and iOS**, from tiles
you control, with no third-party API key. Everything runs on the open
**MapLibre + OpenStreetMap/Protomaps** stack — no Google Maps (see notes below).

```
        ┌─ base geometry (roads, water, buildings, land) ─┐
OSM ────┤   → Protomaps v4 vector schema (PMTiles)         │→ style.json → web + iOS
        └──────────────────────────────────────────────────┘
        ┌─ POI density (your differentiator) ─────────────┐
Overture ┐                                                 │
 + FSQ   ┴→ tippecanoe → pois.pmtiles (overlay layer) ─────┘
```

## Layout

| Path | What |
|---|---|
| `style/style.json` | **The shared artifact.** Web imports it; iOS bundles it. Edit once, both change. |
| `web/` | Vite + MapLibre GL JS v5 + pmtiles. |
| `ios/` | SwiftUI app via `maplibre/swiftui-dsl` (XcodeGen). |
| `data/` | `build-tiles.sh` (base) + `build-pois.sh` (Overture + Foursquare overlay). |
| `infra/` | nginx config for self-hosting `.pmtiles` (byte-range + CORS). |

## Run the web client

```bash
cd web
npm install
npm run dev     # http://localhost:5173
```

Out of the box it renders the **Protomaps keyless demo tiles** — proof that the
renderer + style work with zero setup. Nothing to build first.

## Make it *your* map (self-hosted tiles)

```bash
# 1. cut a small region from Protomaps' hosted planet build
brew install protomaps/tap/pmtiles
./data/build-tiles.sh              # -> web/public/region.pmtiles  (edit data/bbox.env)

# 2. point the style at your file: in style/style.json change
#    sources.protomaps.url  ->  "pmtiles://http://localhost:5173/region.pmtiles"
```

## Add rich POIs (Overture + Foursquare)

```bash
pip install overturemaps && brew install duckdb tippecanoe
./data/build-pois.sh               # -> web/public/pois.pmtiles
# then add a pois source + symbol layer to style/style.json
```

## iOS

```bash
brew install xcodegen
cd ios && xcodegen generate && open MapsApp.xcodeproj
```

The app bundles `style/style.json` and renders it with MapLibre Native — same map
as the web. (Uses the `pmtiles://` scheme, supported by MapLibre Native iOS.)

## Notes / gotchas

- **No Google Maps.** Its cloud styling can't load custom sprites/fonts/texture
  packs, and its ToS forbids scraping its data to build your own map. Richer POI
  data comes from **Overture + Foursquare Open Places** — legal, free, owned.
- **PMTiles hosting** must return HTTP **byte-range** + CORS `Range` or MapLibre
  shows a blank map with no error. See `infra/nginx-pmtiles.conf`; Cloudflare R2
  does both natively.
- **Attribution** (`© OpenStreetMap`, Protomaps) is baked into the style and must
  stay visible — it's an ODbL requirement, in every tier.
- `swiftui-dsl` is pre-1.0: pin the version; drop to raw `MLNMapView` for
  anything it hasn't wrapped.

## Roadmap

**Phase 0** uses one shared map style for both clients, with your own tiles and points of interest.

Plans included tools for creating and managing texture packs, offline downloads and an Android client.
