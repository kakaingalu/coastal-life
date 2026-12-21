# 03 — Technical Architecture

## 1. Architecture objective
Build a browser-first 3D game that can be developed in small pieces by multiple AI agents, loaded as a static web application, and scaled down for modest hardware. Keep the architecture intentionally simple until a real feature requires more complexity.

## 2. Approved direction

| Layer | Direction | Notes |
|---|---|---|
| Document/UI shell | HTML | One semantic entry document; no framework required initially |
| Styling | CSS | Responsive panels, overlays, loading screens and settings |
| Game/application code | JavaScript ES modules | Small modules with explicit exports and ownership |
| Dev/build | Vite | Local module server and static production bundle |
| 3D renderer | Three.js | WebGL rendering and scene graph |
| Model format | GLB/GLTF | Runtime delivery format; retain source files separately where licence permits |
| Physics | Rapier 3D, when needed | Add only for actual dynamic collision/vehicle/character work |
| Geography processing | Python GIS scripts | Use suitable open geospatial tooling outside the browser build |
| Source control | Git/GitHub | Private repository; data provenance and version history |
| Hosting | Static hosting | Cloudflare Pages is the preferred later option |
| Backend | None for first local single-player slice | Add only when a proven online feature requires it |

Use JavaScript rather than introducing TypeScript immediately. TypeScript may be reconsidered when module count and team size make static contracts materially valuable; do not convert the project solely for fashion.

## 3. Runtime boot sequence
1. index.html provides the canvas host and UI mount points.
2. src/main.js creates the application and invokes the boot sequence.
3. src/app/ owns lifecycle, loading, configuration and error reporting.
4. src/core/ owns shared renderer, scene, camera, timing and input services.
5. src/world/ loads visible world chunks and terrain/roads/buildings/environment layers.
6. src/gameplay/ owns game state and high-level gameplay orchestration.
7. src/ui/ displays controls, loading/error states, settings and debug tools.

There must be one application lifecycle and one authoritative render/update loop. Do not create competing render loops or independently owned global scenes.

## 4. Coordinate and world scale
Source geographic data retains WGS84 latitude/longitude (EPSG:4326) in source manifests. For metric processing, UTM zone 37S (EPSG:32737) is the initial candidate for Diani; validate it against the chosen boundary and GIS tooling. Convert projected coordinates into local game coordinates by subtracting a documented local origin. Never render raw longitude/latitude as metres.

Centralise world origin, scale (default one game unit equals one metre), vertical datum/height assumptions and transform in src/config/world-config.js and the world manifest. No individual system may invent its own transform.

## 5. Scene and module ownership
- src/core/: renderer, camera, clock/time-step, input abstraction, resource management and debug hooks.
- src/world/: chunks, terrain, coastline, roads, buildings, landmarks and environment placement.
- src/physics/: physics world integration and collider creation; no gameplay module creates a second physics world.
- src/player/: player/vehicle controller and camera-target interface.
- src/gameplay/: game state, world entry, interaction routing and vertical-slice loop.
- src/ui/: DOM elements and UI state; no direct geographic-source manipulation.
- src/audio/: sound loading, mixing and spatial audio when implemented.
- scripts/: offline processing and generation. Browser runtime never performs large GIS conversions.

## 6. World chunking
Do not load the entire Tiwi–Diani–Galu corridor into one unrestricted scene. Divide it into chunks using a documented spatial grid or measured scheme. Initial experiments may use roughly 500 m to 1 km chunks; this is only a tuning starting point. Chunk boundaries use a stable global coordinate reference and adjacent terrain/road edges must meet.

Chunk loading supports nearby activation, adjacent preloading where practical, distance-based LOD, releasing distant GPU resources, collision only near the player, stable terrain/road/water/vegetation seams and debug display of current/neighbour chunk IDs.

## 7. Asset loading
Use a central manifest with stable IDs, paths, licence information, file size, texture sizes, LOD information and variants. Use GLB/GLTF at runtime. Compress geometry/textures only after browser compatibility is confirmed. Avoid huge uncompressed textures by default.

## 8. Performance instrumentation
Expose an optional debug panel with FPS/frame time, draw calls, triangle count where available, active chunks and approximate loaded asset counts. Disable it in normal release mode. Performance work must be evidence-driven.

## 9. Error and loading behaviour
Show useful progress while chunks/assets load. Missing optional assets are logged and handled gracefully; missing critical world data produces a clear error. Do not swallow exceptions or show a misleading empty world.

## 10. Build and deployment
Local development uses package scripts once implemented. Production output is a static web bundle; hosting should not require a long-running Node server. Cloudflare Pages is a preferred later option, not an approved deployment yet. Do not configure secrets, custom domains or production hosting without owner approval.
