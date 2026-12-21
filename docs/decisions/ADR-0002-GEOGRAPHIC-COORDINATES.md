# ADR-0002 — Geographic Coordinates and Local World Space

- **Status:** Accepted baseline, subject to validation with final boundary
- **Date:** 2026-12-21
- **Decision owners:** Project owner / GIS lead / technical lead

## Context
The world is based on real Diani geography. Geographic source data uses longitude/latitude, while Three.js needs local metric Cartesian coordinates for geometry, movement and physics.

## Decision
Retain source coordinates in WGS84 (EPSG:4326). Use UTM zone 37S (EPSG:32737) as initial candidate metric working CRS for Diani and validate it against approved polygon/tooling. Convert to a local game origin and use one game unit per metre by default.

## Consequences
- Never use degrees directly as metre coordinates.
- One central transform is shared by GIS generation and browser runtime.
- Store exact origin, CRS, vertical assumptions and scale in world-config.json.
- All chunks, roads, terrain, buildings, player movement and collision geometry use same transform.
- If boundary/projection validation suggests a better CRS, propose replacement ADR before changing production data.
