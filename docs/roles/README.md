# Role Guides — Workstream Ownership and Handoffs

Each specialist guide is a self-contained work handoff. Every agent first reads AGENTS.md, README.md, docs/01_AI_SESSION_PLAYBOOK.md and docs/PROJECT_STATUS.md, then reads its role guide and the relevant domain contracts.

| Role | Owns | Main outputs | Must coordinate with |
|---|---|---|---|
| Project Director | Product scope, priorities, status and decisions | Milestone plans, decisions, status and integration report | Owner and all leads |
| Technical Architect | App shell, lifecycle, shared interfaces and integration | Vite/Three.js runtime, contracts, module integration | All runtime roles |
| GIS Data Engineer | Boundary, source data, CRS and provenance | GeoJSON, processed layers, manifests and repeatable scripts | Owner, licensing and World Builder |
| World Builder | Runtime terrain, roads, buildings, coastline and chunks | World modules, chunk manifests and previews | GIS, Architect and Environment Artist |
| Environment Artist | Art direction and 3D assets | GLB/GLTF models, materials, LOD/collision proxies and asset manifest | World Builder and Licensing |
| Gameplay Engineer | Vehicle, input, camera, discovery, activities and saves | Controllers, activity system and local persistence | Architect, UI and QA |
| UI/Audio Designer | Menu, HUD, pause/settings, accessibility and sound | HTML/CSS UI, audio routing and credits presentation | Gameplay and Architect |
| QA/Performance Engineer | Geographic, gameplay, browser, accessibility and performance verification | Tests, benchmark evidence, defects and release gate | All workstreams |
| Build/Release Engineer | Dependencies, build, CI, static hosting and release | Reproducible build, deployment, release notes and rollback | Architect, QA and Owner |

## Recommended order of work

1. Project Director confirms a bounded milestone and reports unresolved owner decisions.
2. Technical Architect creates the minimal application shell and publishes runtime contracts.
3. GIS Engineer proposes the Tiwi–Diani–Galu/Ukunda boundary and source inventory.
4. Owner approves the geographic boundary and any material licensing/paid-data decision.
5. GIS Engineer creates a small validated geographic extract and world manifest.
6. World Builder generates one aligned terrain/road/building chunk.
7. Environment Artist adds curated, licensed assets.
8. Gameplay Engineer integrates vehicle movement and camera.
9. Gameplay Engineer adds discovery, route activities and local save only after world interfaces are stable.
10. UI/Audio Designer completes the player journey, controls, accessibility and attribution UI.
11. QA/Performance Engineer verifies geography, gameplay, storage, browser, accessibility and low-end performance.
12. Build/Release Engineer prepares an internal preview, then a public MVP candidate after owner approval.

## Shared contracts and ownership rules

All agents use docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md as the single source for runtime interfaces and manifest/save shapes. Do not independently redefine coordinate transforms, chunk IDs, scene roots, input action names, asset IDs, event names or save schemas.

GIS owns source geometry and provenance. World Builder owns runtime mesh/scene generation and chunk placement. Environment Artist owns authoring/runtime asset files. Technical Architect owns global lifecycle, scene root, renderer, update loop and shared services. Gameplay owns simulation/activity/save truth. UI owns presentation and user commands only. QA owns evidence, not silent implementation changes. Project Director coordinates; the project owner approves product direction, licensing risk, paid services and public release.

Parallel work is allowed only when file ownership and interfaces are explicit. Before parallel tasks, record the assigned files, inputs, outputs, branch and integration owner in the task prompt.
