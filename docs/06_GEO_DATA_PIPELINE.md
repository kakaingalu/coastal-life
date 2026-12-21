# 06 — GIS and Geographic Data Pipeline

## 1. Objective
Create a reproducible offline pipeline that transforms licensed geographic sources into runtime-ready terrain, coastline, road, building-placement and landmark datasets. A future agent must be able to rerun it from recorded inputs without undocumented manual steps.

## 2. Proposed source types

### OpenStreetMap
Use OSM for roads, tracks, paths, building footprints, land use, water features and selected POIs. Prefer a small polygon extract through Overpass or a suitable regional extract service rather than downloading all of Kenya. Preserve original tags and OSM IDs. OSM data is under ODbL; record attribution and review share-alike obligations for actual distribution. Do not assume online OSM map tiles may be copied as game textures.

### Copernicus DEM
Copernicus DEM GLO-30 is a global 30 m digital surface model; GLO-90 is coarser. DSM can include buildings, infrastructure and vegetation, so treat it as broad regional context, not detailed beach/curb/road data. Check official product access and exact attribution terms at acquisition time. Record product, tile, source page and notice. Official page: https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM

### Building footprints
Check Microsoft's current GlobalMLBuildingFootprints first. Its README states CDLA Permissive 2.0; verify that current tiles include Diani. The separate older KenyaNigeriaBuildingFootprints repository states ODbL and contains a very large Kenya-wide archive. These are distinct releases with different licences. Do not conflate their terms. Inspect local quality and compare with OSM before selecting/merging. Keep lineage and deduplication rules. Sources: https://github.com/microsoft/GlobalMLBuildingFootprints and https://github.com/microsoft/KenyaNigeriaBuildingFootprints

### Aerial/satellite imagery
Imagery may support visual review but is not automatically licensed for redistribution or game texturing. Sentinel-2-scale imagery supports broad land-cover context, not detailed façades. Kenya Space Agency access can be explored subject to application and usage terms.

## 3. Required pipeline stages
1. Boundary: create and approve world-boundary.geojson.
2. Source discovery: identify coverage and read usage terms.
3. Acquire: download only required layers/area; preserve originals under ignored data/raw/.
4. Inventory: record source/date/version/licence/checksum/coverage/limitations.
5. Validate: geometry validity, CRS, duplicate IDs, coordinates and geometry types.
6. Reproject: use agreed metric CRS and record transform/local origin.
7. Clip: clip to boundary plus controlled buffer for chunk continuity.
8. Normalise: standardise schema while retaining source IDs/tags.
9. Generate: runtime roads, building placements, terrain and chunks.
10. Validate outputs: counts, extents, coordinate ranges, invalid features and seams.
11. Publish internally: place small approved runtime outputs under data/generated/ and update manifests.

## 4. Initial data schema
Every processed feature should retain source_name, source_id/reference, source_version or retrieval date, source_license, feature_type, tags/properties, geometry, source/output CRS at dataset level, processing_version and is_inferred where estimated. Do not reduce source data to anonymous vertices before provenance/identity are recorded.

## 5. Road processing
Extract appropriate road/path classes; preserve original line geometry/tags; repair invalid lines only with logged transformations; split/clip at chunk boundaries while retaining source ID and segment index; densify only for mesh generation; estimate width only when absent and store rule; validate connected intersections/endpoints.

## 6. Building processing
Extract polygons/tags; repair invalid rings with logged rules; remove exact duplicates with recorded merge decision; keep multipolygons valid; retain levels/height/use tags. Where height is missing, assign a provisional visual category from explicit inference rules and never label as measured. Export footprints/attributes for procedural generation.

## 7. Terrain processing
Acquire DEM tiles for approved boundary plus buffer; mosaic/reproject; clip; confirm nodata, units, pixel size and vertical interpretation; create low-resolution distant LOD and suitable local detail only if justified; record source raster, resampling, output resolution and vertical offset.

## 8. Manifests
data/manifests/sources.json contains each source and licence record. world-config.json defines boundary, CRS, origin, scale and vertical assumptions. world-boundary.geojson stores approved polygon. Generated outputs record manifest version used.

## 9. Practical tools
Use a small reproducible Python geospatial toolchain such as GDAL/OGR, GeoPandas, Shapely, Rasterio and pyproj when justified. Do not add all tools without need. Pin versions once scripts exist. GIS is offline build work, not browser runtime logic.

## 10. Acceptance
Boundary is recorded and approved; every input has provenance/licence; processed layers use agreed CRS and valid geometry; roads/buildings/coast are clipped consistently; origin/scale deterministic; repeat runs with same inputs/scripts are equivalent or explain nondeterministic fields; missing/poor source coverage is reported.
