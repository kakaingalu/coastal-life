# 12 — Data, Asset Licensing and Attribution

## 1. Purpose
A file being publicly downloadable does not mean it is free to redistribute in a game. Every source must be reviewed before it enters a distributable build. This is a process requirement, not legal advice; verify exact terms at acquisition and release.

## 2. Geographic source policy

### OpenStreetMap
Record OSM when OSM roads, buildings, paths or POIs are used. OSM data is under ODbL. Provide required attribution and make licence clear publicly. Share-Alike obligations depend on the database/derived database and how it is used/distributed; do not assume all visual outputs or 3D models automatically have identical treatment. Review ODbL and OSM Foundation guidance. References: [OSM Copyright and Licence](https://www.openstreetmap.org/copyright), [OSM Foundation Attribution Guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines).

### Copernicus DEM
Record exact product/version, resolution, date, source page and applicable attribution/terms. Do not generalise terms across Copernicus products. Verify current terms when acquiring. Reference: [official Copernicus DEM page](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM).

### Building footprints
Record exact Microsoft or other dataset/release, subset method, licence and attribution. The [GlobalMLBuildingFootprints](https://github.com/microsoft/GlobalMLBuildingFootprints) README states CDLA Permissive 2.0. The separate [KenyaNigeriaBuildingFootprints](https://github.com/microsoft/KenyaNigeriaBuildingFootprints) README states ODbL. These are different releases; never transfer one licence to the other. Verify Diani coverage and local quality before use.

### Satellite/aerial imagery
Check provider terms for access, derivative works, redistribution, public display and commercial game use. Private modelling reference may still have restrictions. Do not ship imagery or use it as texture without explicit rights.

## 3. Models, textures, audio and fonts
Record creator/source, exact asset page or purchase reference, licence/version, attribution, permitted commercial use/modification/redistribution, restrictions on game redistribution, source/runtime paths and modifications. Marketplace visibility does not prove licence. Do not remove required creator metadata.

## 4. Source manifest fields
data/manifests/sources.json: source ID/name/provider/URL/product/version/date/coverage/CRS/licence/attribution/redistribution notes/checksum/raw path/processing version/output path/limitations.
data/manifests/assets.json: asset ID/creator/source URL/licence/attribution/modifications/runtime path/file size/texture dimensions/LOD/collision/asset classification.

## 5. Repository handling
Keep raw source data in ignored data/raw/ unless redistribution is allowed and storage is appropriate. Never commit credentials, API keys, private imagery, purchase details or user data. Do not bundle unlicensed references. Include required attribution and licence notices in credits or bundled notices as required.

## 6. Reference pages reviewed for handbook
Provider/maintainer pages were reviewed on 2026-12-21 as starting points, not substitutes for the exact licence and release used:
- [OSM Copyright and Licence](https://www.openstreetmap.org/copyright)
- [OSM Foundation Attribution Guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines)
- [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)
- [Microsoft GlobalMLBuildingFootprints](https://github.com/microsoft/GlobalMLBuildingFootprints)
- [Microsoft KenyaNigeriaBuildingFootprints](https://github.com/microsoft/KenyaNigeriaBuildingFootprints)

## 7. Release gate
Before public browser release, review every source/runtime asset. Confirm intended distribution is allowed, required attribution is included, share-alike duties are understood and no source material is accidentally exposed. Escalate ambiguous terms; do not guess.
