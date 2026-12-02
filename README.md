# Central Plateau Land Cover (Haiti)

A static web page that maps 2025 land cover in about 2,200 km² of Haiti's Central Plateau in three classes, Open land (land that could be farmed), Trees and Water, at 20 m. You draw a rectangle or polygon, or upload a GeoJSON or KML file. The page then reports hectares and share per class and potential farmland, and lets you download the results as CSV or GeoJSON.

The map opens as a 3D terrain view (MapLibre, AWS Terrain Tiles elevation, drag with the right mouse button or Ctrl to tilt and rotate) with a flat 2D view one click away. Drawing an area switches to 2D.

Everything runs in the browser. The map is a single Cloud-Optimized GeoTIFF in `data/` that the browser reads in pieces over HTTP range requests, so there is no server to run. Areas you draw never leave your browser.

https://salten99.github.io/Haiti_Landcover/

## Status

**Preliminary.** The model is trained and applied in the same Central Plateau area. Its accuracy is being measured on independent validation points (`retrain_3class.py`, `assess_validation.py`). A country-wide version is planned once the imagery-source question is settled (see `national_map.py`).

## How the map is made

The map is built in the `land-classification` project:

1. **Imagery:** Sentinel-2 L2A cloud-masked median composites for three 2025 periods (pre-planting Feb–Mar, mid-season May–Jun, post-harvest Aug–Sep), from Google Earth Engine.
2. **Model:** a 3-class random forest on 105 band, index and season-statistic features (`scripts/retrain_3class.py --map`). It is trained on digitised polygons plus points where ESA WorldCover and the earlier map agree. Grassy fallow and farmland can't be told apart in the imagery, so they share Open land.
3. **Output:** the class map aggregated to 20 m (majority) and written as a COG plus `data/meta.json` by `scripts/national_map.py export-3class`. This version has no confidence layer, so `meta.json` says `"confidence": false` and the page hides those controls.

No farmer or plot data is published here.

## Local preview

```
python serve.py
```

Then open http://localhost:8000. `serve.py` adds the HTTP Range support that GitHub Pages also provides.
