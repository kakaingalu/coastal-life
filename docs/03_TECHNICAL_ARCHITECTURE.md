# 03 — Technical Architecture

## 1. Architecture objective

Build a browser-first 3D game that can be developed in small pieces by multiple AI agents, loaded as a static web application and scaled down for modest hardware. Keep architecture intentionally simple. Establish stable interfaces before parallel agents implement dependent systems.

## 2. Approved technology direction

| Layer | Direction | Notes |
|---|---|---|
| Document/UI shell | HTML | One semantic entry document |
| Styling | CSS | Responsive menus, overlays and panels |
| Application/game code | JavaScript ES modules | Small modules with explicit exports |
| Development/build | Vite | Local dev server and static production bundle |
| 3D renderer | Three.js | WebGL renderer and scene graph |
| Runtime model format | GLB/GLTF | Optimised runtime files |
| Physics | Rapier 3D when required | One authoritative physics world |
| Geographic processing | Python GIS scripts | Offline, deterministic processing |
| Source control | Git/GitHub | Public repository; never commit secrets/restricted data |
| Hosting | Static hosting | Cloudflare Pages is preferred when approved |
| Backend | None for first release | Local single-player experience |

Use JavaScript initially. Do not introduce React, Next.js, TypeScript, a backend or a database without a demonstrated requirement and a documented decision.

## 3. Runtime boot and shutdown

1. index.html contains the canvas host, accessible UI mount points and metadata.
2. src/main.js creates one application instance and handles fatal boot errors.
3. src/app/ owns startup, lifecycle, loading, configuration and top-level state.
4. src/core/ owns renderer, clock, input, camera services, event routing and asset loading.
5. src/world/ owns world manifests, chunk loading, scene layers and spatial queries.
6. src/player/ and src/vehicles/ own player representation and vehicle control.
7. src/gameplay/ owns game state, activity orchestration, discovery and save coordination.
8. src/ui/ owns DOM presentation and menu/settings state.
9. src/audio/ owns audio context, ambience and effects.
10. app.dispose() stops animation, removes listeners, aborts requests and disposes GPU/audio resources.

There must be one application lifecycle, one renderer, one authoritative scene root and one render/update loop. No subsystem may start its own permanent animation loop.

## 4. Coordinate and world scale

Source geographic vectors retain WGS84 longitude/latitude, normally EPSG:4326. UTM zone 37S (EPSG:32737) is the initial metric candidate; validate against the chosen boundary. Convert projected coordinates into local Cartesian game coordinates by subtracting one documented local origin. Default scale is one game unit equals one metre.

Centralise origin, scale, vertical reference, transform version and axis convention in data/manifests/world-config.json and src/config/world-config.js. Use one explicit axis convention throughout the runtime. Never render longitude/latitude as metres or independently invent transforms in modules.

## 5. Scene and module ownership

- src/app/: application boot, lifecycle, loading and top-level failure recovery.
- src/core/: renderer, scene root, clock, input manager, event bus, asset registry, camera utilities and resource disposal.
- src/config/: defaults and validated settings/world configuration.
- src/world/: chunk index, chunk lifecycle, terrain, coast, roads, buildings, landmarks and environment placement.
- src/physics/: one physics world, collision groups, stepping and collider factories.
- src/player/ and src/vehicles/: player/vehicle controller and camera target.
- src/gameplay/: game state, activities, discoveries and save orchestration.
- src/ui/: title menu, HUD, pause/settings, route selection, loading/error and credits.
- src/audio/: audio lifecycle, ambience and effects.
- scripts/: offline GIS, asset and generated-output validation.
- tests/: unit, integration and browser tests.

GIS source processing must never happen in the browser runtime.

## 6. Update and render loop

Use one loop with a capped/fixed simulation timestep for physics and a render step that can interpolate where necessary. Clamp very large delta time after tab suspension; pause or safely resume physics when document visibility changes. Do not make simulation speed depend directly on an unstable frame rate. Avoid per-frame object allocation in hot paths.

Suggested order: collect input → update gameplay state → update controller/physics → update nearby world state → update camera → render → update optional diagnostics. The exact order must be documented in code and tests once implemented.

## 7. World streaming

Do not load the entire Tiwi–Diani–Galu corridor into one unrestricted scene. Divide it into stable spatial chunks. Initial experiments may use roughly 500 m–1 km chunks, then tune from data. A chunk has a stable ID and bounds in global projected/local coordinates.

World manager responsibilities:
- Load the initial spawn chunk before entering play.
- Preload adjacent chunks where useful.
- Add/remove chunk scene nodes without replacing the global scene root.
- Activate collision only where needed.
- Release geometry, materials and textures when no longer referenced.
- Avoid duplicate shared assets and maintain stable road/terrain seams.
- Report chunk loading failures and current/adjacent IDs in debug mode.

## 8. Asset loading and ownership

Use a central asset registry/manifest with stable IDs, paths, licence data, content hashes, file size, texture dimensions, LOD and collision metadata. Share immutable loaded assets where possible. Define which subsystem owns each instantiated scene object and who disposes it. Never dispose a shared texture/model while another chunk still uses it.

## 9. State, events and persistence

Use explicit application/game states, semantic input actions and typed-by-convention event names documented in docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md. Avoid stringly typed state scattered through DOM attributes. Save only settings and small game-progress records locally; do not persist world geometry or source GIS files in browser storage.

## 10. Loading, errors and resilience

Show a loading screen with meaningful stages. Distinguish critical resources from optional resources. Missing critical world/chunk files stop world entry and show a retryable error; missing optional props/audio are logged and skipped. Catch and surface WebGL context loss, asset failures, invalid saves and storage failures. Never silently display an empty world as if it loaded correctly.

## 11. Performance instrumentation

An optional debug panel should show FPS/frame time, draw calls, triangles where available, active chunks, loaded model/texture counts, memory information where supported and current player coordinates. Debug tools must be disabled or hidden in production builds unless explicitly enabled.

## 12. Build and static hosting

The production output is a static web bundle. Hosting must not require a long-running Node server. Keep package scripts, dependency versions and lockfile reproducible. Do not add deployment secrets or configure a production domain without owner approval. Build/release requirements are in docs/16.

## 13. Architecture acceptance

The application has one lifecycle and one update/render loop; each subsystem has clear ownership; coordinate transforms are centralised; chunk and asset cleanup work; errors are visible; local persistence is versioned; a clean checkout can reproduce the build; and no backend is required for first-release gameplay.
