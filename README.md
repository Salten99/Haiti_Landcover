# Central Plateau Land Cover (Haiti)

A static web page that maps 2025 land cover in about 2,200 km² of Haiti's Central Plateau in six classes, Farmland, Forest, Water, Bare, Urban and Road, at 10 m. You draw a rectangle or polygon, or upload a GeoJSON or KML file. The page then reports hectares and share per class and potential farmland, and lets you download the results as CSV or GeoJSON.

The map opens as a 3D terrain view (MapLibre, AWS Terrain Tiles elevation, drag with the right mouse button or Ctrl to tilt and rotate) with a flat 2D view one click away. Drawing an area switches to 2D.

Everything runs in the browser. The map is a single Cloud-Optimized GeoTIFF in `data/` that the browser reads in pieces over HTTP range requests, so there is no server to run. Areas you draw never leave your browser.

https://salten99.github.io/Haiti_Landcover/

## Status

**Preliminary.** The model is trained and applied in the same Central Plateau area. On independent validation points, collapsed to open land, trees and water, it scores about 77% (76.5% on all 94 points; `rebuild_original_map.py 10m gapfill`, `assess_validation.py`). The Earth Engine Feb–Mar composite has a hole over the south (17% of the area); there the same model reads the Planetary Computer Feb–Mar composite instead (`fill_pre_season_gap.py`), so the whole area is mapped. A country-wide version is planned once the imagery-source question is settled (see `national_map.py`).

## How the map is made

The map is built in the [`land-classification`](https://github.com/Salten99/haiti-land-classification) project (private: it holds partner field data). `data/meta.json` records the commit that built the current map in `pipeline_commit`.

1. **Imagery:** Sentinel-2 L2A cloud-masked median composites for three 2025 periods (pre-planting Feb–Mar, mid-season May–Jun, post-harvest Aug–Sep), from Google Earth Engine.
2. **Model:** a rebuild of the Rushing & Rudzinski random forest (91 band and season-statistic features) trained on Peanut/Beans plots and digitised Forest/Bare/Water squares, run on every 10 m pixel (`scripts/rebuild_original_map.py 10m`). The page uses the raw prediction: the OSM cleanup and speck filter lowered accuracy at 10 m (72.4% vs 77.4%).
3. **Output:** Peanut and Beans merged into Farmland, the model's own Urban folded into Bare, OSM town outlines and every pixel an OSM building touches set to Urban, OSM roads and tracks (`scripts/fetch_osm_roads.py`, no footpaths) drawn one pixel wide as Road, and the 10 m class map written as a COG plus `data/meta.json` by `scripts/national_map.py export-6class`. This version has no confidence layer, so `meta.json` says `"confidence": false` and the page hides those controls.

No farmer or plot data is published here.

## Publishing a new map

With this repo cloned at `CRSM/Haiti_Landcover` and the pipeline at `CRSM/haiti-fields/land-classification`:

```
cd haiti-fields/land-classification
python scripts/national_map.py export-6class          # writes ../../Haiti_Landcover/data/ (or pass --web-dir)
cd ../../Haiti_Landcover
git add data/meta.json data/landcover_2025_10m.tif    # never hedge_detections or confirmed_plots
git commit -m "Update land cover map" && git push     # GitHub Pages redeploys
```

## Local preview

```
python serve.py
```

Then open http://localhost:8000. `serve.py` adds the HTTP Range support that GitHub Pages also provides.
