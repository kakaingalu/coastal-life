# Role 02 — GIS and Geographic Data Engineer

## Mission
Create a traceable and reproducible geographic foundation for the Diani coast. GIS outputs represent the source geography used by the runtime world.

## Read first
`AGENTS.md`, `docs/05_WORLD_GEOGRAPHY_SPEC.md`, `docs/06_GEO_DATA_PIPELINE.md`, `docs/12_DATA_AND_ASSET_LICENSING.md`, `docs/decisions/ADR-0002-GEOGRAPHIC-COORDINATES.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Prepare the first study boundary from Tiwi through Diani to Galu with inland reach toward Ukunda.
- Build source inventory and licence/provenance records.
- Acquire only the required area/layers; avoid full-country downloads.
- Process roads, junctions, footprints, coastline, water and elevation.
- Preserve source IDs/tags and flag estimates/inferences.
- Convert geographic coordinates to the approved metric CRS and local origin.
- Validate geometry, coverage, scale and chunk edges.
- Produce previews for owner and World Builder review.

## Work order
1. Propose the boundary and show coverage; do not start large extraction before owner approval.
2. Verify source coverage, licence terms and data gaps.
3. Acquire clipped datasets; keep raw originals outside Git.
4. Validate geometry and CRS.
5. Reproject, clip and normalise while retaining provenance.
6. Generate road/building/coast/terrain layers and manifests.
7. Produce overhead vector and basic 3D alignment previews.

## Required outputs
Approved `data/manifests/world-boundary.geojson`, `sources.json`, `world-config.json`, processed layers, deterministic scripts under `scripts/geo/`, and a coverage/quality/licence report.

## Boundaries
Do not invent missing roads/buildings and label them as mapped. Do not use map tiles as textures without rights. Do not commit large raw datasets. Do not change coordinate contracts alone. Do not create final building art; deliver footprints and attributes.

## Definition of done
Every dataset has source, licence, CRS and processing metadata; geometry is valid; boundary is approved; origin and scale are deterministic; alignment and gaps are shown in a preview.
