# Geographic and Generated Data

This directory separates source data, processed datasets, generated outputs and provenance.

- raw/: original downloaded files. Normally ignored by Git. Do not add large datasets or files with unclear redistribution rights.
- processed/: cleaned/clipped/projected vectors and rasters used by world-generation pipeline.
- generated/: runtime-ready terrain, road, building, coastline and chunk outputs.
- manifests/: source catalogue, approved boundary, world coordinate configuration and asset inventory.

Every dataset must be traceable to a source, retrieval date, licence, CRS and processing version. Keep source IDs/tags wherever possible. Read docs/06_GEO_DATA_PIPELINE.md and docs/12_DATA_AND_ASSET_LICENSING.md before adding data.
