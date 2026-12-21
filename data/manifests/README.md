# Data Manifest Placeholders

The following manifests are expected as the GIS pipeline is implemented:

- world-boundary.geojson: owner-approved polygon for the first study corridor.
- sources.json: geographic dataset inventory including provenance, CRS, retrieval date, licence and checksum.
- world-config.json: source/working/runtime CRS, local origin, scale, vertical reference assumptions and chunk scheme.
- assets.json: runtime models, textures, audio and fonts with source and licence metadata.

Do not create fake example data that could be mistaken for approved geography. Add a manifest only when content is grounded in an actual source or clearly labelled as a template.
