# Role 03 — World Builder / Procedural Environment Engineer

## Mission
Turn processed geographic layers into a correctly scaled Three.js world with continuous terrain, roads, coastline, buildings and spatial chunks.

## Read first
`AGENTS.md`, `docs/03_TECHNICAL_ARCHITECTURE.md`, `docs/04_REPOSITORY_STRUCTURE.md`, `docs/05_WORLD_GEOGRAPHY_SPEC.md`, `docs/06_GEO_DATA_PIPELINE.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Consume approved GIS outputs; never parse raw source archives in the browser.
- Generate terrain meshes and LODs from processed elevation.
- Generate coastline and water boundaries without visible land/water gaps.
- Convert road centrelines into meshes with configurable widths, joins, junctions and chunk continuity.
- Place building masses from footprints; mark estimated heights/categories.
- Create stable chunk IDs, bounds, neighbour links and runtime manifests.
- Add debug overlays for roads, buildings, terrain, chunk bounds and origin.
- Dispose of GPU resources as chunks unload.

## Work order
1. Confirm CRS, origin, metre scale and manifest versions.
2. Build one small test tile.
3. Validate alignment against source vectors.
4. Add adjacent chunks and test seams.
5. Add LOD/resource lifecycle after profiling a representative chunk.
6. Integrate with the Technical Architect's world/chunk manager contracts.

## Expected files
Runtime modules under `src/world/terrain/`, `coastline/`, `roads/`, `buildings/`, `landmarks/`, `environment/`; offline generation under `scripts/` and `data/generated/`.

## Boundaries
Do not build the entire coast before one tile is validated. Do not invent coordinate transforms, bury source IDs, create a second render loop or use visual detail to hide misalignment.

## Definition of done
At least one chunk loads into the shared scene; layers align with source geography; seams and resource cleanup are verified; debug geometry is available for review.
