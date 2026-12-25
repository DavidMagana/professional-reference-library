# Geospatial mapping & visual storytelling

A curated set of repositories for interactive maps, editorial atlases, data layers and cinematic map animations. Research references, not claims of implementation, unrestricted commercial use, or free hosting.

| Resource | Best use |
| --- | --- |
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) | WebGL map engine, camera motion, vector/raster styles. BSD-3-Clause. |
| [PMTiles](https://github.com/protomaps/PMTiles) | Single-file tile archives on static storage; test byte-range support and bandwidth. |
| [Turf](https://github.com/Turfjs/turf) | Spatial analysis of source GeoJSON; use calculated areas/distances only where data quality supports them. MIT. |
| [OpenFreeMap](https://github.com/hyperknot/openfreemap) | OpenStreetMap-based basemap and self-hosting research; verify current service terms and OSM attribution. |
| [deck.gl](https://github.com/visgl/deck.gl) | GPU-rendered layers for dense geographic data and advanced visualization. |
| [D3](https://github.com/d3/d3) | Custom SVG/canvas geographic projections, charts and editorial graphics. |
| [Leaflet](https://github.com/Leaflet/Leaflet) | Lightweight interactive map alternative when 3D is unnecessary. |
| [OpenLayers](https://github.com/openlayers/openlayers) | GIS-heavy applications with diverse source/projection formats. |
| [OSMnx](https://github.com/gboeing/osmnx) | Offline road-network analysis and other OpenStreetMap features; observe licensing and usage policies. |
| [Remotion](https://github.com/remotion-dev/remotion) | Optional programmatic video export; review license and free-use eligibility before commercial deployment. Already cross-listed in media streaming. |

## Suggested implementation sequence

1. MapLibre + small, properly licensed map extract and documented data provenance.
2. PMTiles for efficient self-hosted tiles; Turf only for meaningful geometry calculations.
3. Editorial data layers and accessible tap/select controls; do not imply survey-grade precision.
4. Add deck.gl or Remotion only for a validated visual use case. Avoid loading every library.

Distinguish authoritative source data from illustrative markup; show dates and source attribution; test mobile, keyboard/tap alternatives and reduced motion. Do not treat a map as a legal survey or verified property valuation. Check licensing, performance, API limits and accessibility before deployment.
