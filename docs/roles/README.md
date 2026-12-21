# Role Guides — How to Divide the Work

Each role guide is a self-contained handoff for an AI agent. An agent must first read `AGENTS.md` and the session playbook, then read the role guide and domain specifications relevant to its task.

| Role | Owns | Main outputs | Dependencies |
|---|---|---|---|
| Project Director | Product direction, priorities, status and coordination | Milestone plans, acceptance criteria, status and ADR proposals | Owner decisions and workstream reports |
| Technical Architect | Browser app, core runtime, shared interfaces | Vite/Three.js shell, lifecycle, core services, module APIs | Charter and GIS/world contracts |
| GIS Engineer | Boundary, source data, CRS, provenance | Boundary, source manifests, processed layers and scripts | Owner boundary approval and licence review |
| World Builder | Runtime terrain, roads, buildings, coastline, chunks | Three.js world modules, generated chunks and debug previews | GIS outputs and runtime interfaces |
| Environment Artist | Art direction and 3D assets | GLB/GLTF models, materials, LODs and asset manifest | Approved world slice and licensing |
| Gameplay Engineer | Player/vehicle movement, camera, physics, reset | Traversal prototype and gameplay modules | Stable world scale and chunk interfaces |
| UI/Audio Designer | Loading, controls, pause/settings, ambience, accessibility | HTML/CSS UI, audio systems and provenance | App lifecycle and input contracts |
| QA/Performance Engineer | Geographic, gameplay, browser and performance verification | Tests, evidence, measured reports and defects | Working GIS/world/gameplay/UI outputs |
| Build/Release Engineer | Dependencies, builds, CI and static release | Reproducible build, workflow and release notes | Stable slice and owner release approval |

## Recommended collaboration order

1. Project Director confirms the next bounded milestone.
2. Technical Architect creates the minimum browser shell and publishes shared contracts.
3. GIS Engineer proposes the Tiwi–Diani–Galu/Ukunda boundary and source inventory; owner approves it.
4. GIS Engineer produces a small validated geographic extract.
5. World Builder creates one aligned terrain/road/building chunk and debug preview.
6. Environment Artist adds a curated set of legally usable assets.
7. Gameplay Engineer adds traversal after scale and chunks are stable.
8. UI/Audio Designer integrates the minimum controls and optional ambience.
9. QA/Performance Engineer verifies alignment, interactions and low/medium performance.
10. Build/Release Engineer prepares a browser preview after owner approval.

## Ownership boundaries

GIS owns source geometry and provenance. World Builder owns runtime mesh/scene generation and asset placement. Environment Artist owns visual asset files. Technical Architect owns shared interfaces and world-coordinate contracts. Project Director coordinates and escalates decisions. The project owner approves major product, legal, paid-service and public-release decisions.

Parallel work is allowed only when file ownership and interfaces do not overlap. Never let two agents independently define world transforms, chunk IDs, scene roots, input managers or manifest schemas.
