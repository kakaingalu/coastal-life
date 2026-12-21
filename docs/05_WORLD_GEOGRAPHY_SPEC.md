# 05 — World Geography Specification

## 1. Geographic identity and coverage
The target setting is Diani coast, Kwale County, Kenya. The initial study corridor runs north from the Tiwi coastal area, through Diani Beach and its settlement/road connections, south to Galu Beach, with inland reach toward Ukunda and connecting roads.

This is a named-area scope, not an approved surveyed polygon. The exact boundary must be proposed as GeoJSON, reviewed visually and approved by the project owner before large downloads or intensive world generation.

## 2. Geographic fidelity
The world is a hybrid reconstruction. Preserve real geographic structure where reliable data exists: coastline/beach orientation; main, secondary and access roads and junctions; relevant paths; mapped building footprint locations/orientations; selected public landmarks/POIs; the relative position of beach, settlement, inland routes and vegetation zones.

Custom-authored or enhanced elements may include façades, roofs/interiors, walls, gates, fences, shop signs, street furniture, palms, shrubs, grass, beach props, lighting, sky, atmospheric effects and soundscape. Label mapped features, inferences and artistic additions separately.

## 3. Geographic coordinate contract
- Source vectors: WGS84 longitude/latitude, normally EPSG:4326.
- Metric working CRS: UTM zone 37S (EPSG:32737) is the initial candidate; validate against final boundary and GIS tooling.
- Runtime game space: local Cartesian coordinates in metres, with a documented origin near the first playable slice.
- Default scale: one game unit equals one metre.
- Height/elevation: preserve source vertical units and document vertical datum/offset. Do not assume DEM and building heights share a reference.

Perform conversion in one documented pipeline. Store source CRS, output CRS, origin, vertical offset and scale in data/manifests/world-config.json; expose runtime transform in src/config/world-config.js.

## 4. Boundary approval deliverable
GIS lead must produce a valid data/manifests/world-boundary.geojson, a labelled preview showing Tiwi, Diani Beach, Galu Beach and Ukunda, a boundary explanation and approximate area, source coverage summary for roads/buildings/terrain, and known data gaps. Owner approval is required before large or high-detail acquisition.

## 5. Road network
Preserve mapped centreline geometry and junction connectivity. Do not draw straight lines between settlements. Retain source IDs, road class, name where available, surface, access tags and lineage. Runtime road meshes support class-based widths, smooth joins, connected junctions, curves derived from source geometry, shoulders/sidewalks where appropriate, terrain/building integration, chunk continuity and separate markings/signs. Inferred widths must be labelled and configurable, not called surveyed widths.

## 6. Buildings
Footprints define placement and plan shape, not visual appearance. Retain polygon, orientation, source ID, tags and height/level attributes where present. Missing heights are estimated placeholders with explicit inference flags. Do not represent every footprint as a verified real building or invent business identities. Verify named landmark identity/location before custom modelling.

## 7. Terrain and water
Use elevation for broad topography and road-grade context. A global 30 m DEM cannot provide fine curbs, building pads, dunes or beach micro-topography. Higher-detail data, procedural refinement or authored geometry is required for those. Treat shoreline, water level and tidal/beach appearance as visual/gameplay systems rather than inferring them only from DEM pixels. Avoid land/water gaps.

## 8. Accuracy validation
Compare rendered output with source geometry for coastline alignment, primary road centrelines/junctions, building clusters, selected landmarks and chunk seams. Record method and tolerance; never claim metre accuracy unless measured. Use vector debug overlays.

## 9. Known limitations
Open mapping data may be incomplete or uneven. Height, width, access, surface and POI attributes may be absent or outdated. A map-aligned recreation is not cadastral/survey-grade. Treat private property and real-world identities carefully; do not invent private details.
