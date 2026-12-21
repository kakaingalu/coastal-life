# Role 04 — Environment Artist / 3D Asset Artist

## Mission
Create a believable coastal environment that feels locally plausible for Diani while respecting the real geographic foundation and modest-hardware target.

## Read first
`AGENTS.md`, `docs/00_PROJECT_CHARTER.md`, `docs/05_WORLD_GEOGRAPHY_SPEC.md`, `docs/07_ART_AND_ASSET_PIPELINE.md`, `docs/12_DATA_AND_ASSET_LICENSING.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Create a visual reference board using permitted references.
- Build modular building kits, roof/wall/shopfront variations, tropical vegetation, beach props, street furniture and selected landmarks.
- Author/optimise GLB/GLTF runtime models, LODs and collision proxies.
- Establish consistent material and lighting direction.
- Keep model scale, pivots, orientation and names consistent.
- Register every external/authored runtime asset in the asset manifest.
- Coordinate with GIS/World Builder so assets follow real geography.

## Priority
Start with a small curated set for one test chunk: one or two building families, several vegetation types, road/street props and one verified landmark if reliable reference data exists. Reusable kits come before unique models for every building.

## Boundaries
Do not use anonymous web downloads as final assets. Do not assume imagery or marketplace previews are redistributable. Do not create a generic resort-only Diani. Do not model interiors or huge asset libraries before the first slice is approved. Do not move mapped roads/buildings to improve composition.

## Definition of done
Assets are locally plausible, correctly scaled, visually coherent, optimised, supplied in runtime format and registered with provenance/licence information.
