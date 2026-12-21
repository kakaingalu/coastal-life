# 14 — Runtime Contracts and Data Schemas

## 1. Purpose

This document is the shared implementation contract for AI agents. It prevents modules from inventing incompatible APIs, coordinate transforms, IDs, events or saved-data formats. If implementation must differ, update this document first and explain the reason.

All schemas below are versioned examples/required field descriptions. Do not treat sample placeholders as actual Diani coordinates.

## 2. Global conventions

- Runtime language: JavaScript ES modules.
- Use named exports for reusable modules.
- Use stable string IDs for assets, chunks, routes and discoveries.
- Use metres for world distances and seconds for simulation timing unless a field explicitly states otherwise.
- Use one documented axis convention and one central world transform.
- Public configuration/manifests contain no secrets.
- Validate external JSON manifests before consuming them.
- Errors should include a stable error code and a useful message.

## 3. Application lifecycle contract

The app coordinator exposes the equivalent of:
- createApplication(config): creates services without starting duplicate global loops.
- start(): initialises renderer, input, audio policy and initial critical world data.
- pause(reason): pauses simulation and clears held input.
- resume(): resumes only when critical world/player resources are ready.
- dispose(): stops loop, removes listeners, aborts outstanding loads and disposes owned resources.

Only app/main owns the lifecycle. Calling dispose more than once should be safe. A failed start must release partially created resources.

## 4. Core service ownership

**Renderer/scene:** one renderer, one global scene root and one active camera. UI modules never create a renderer.

**Clock/update loop:** one authoritative update loop. Physics uses a stable timestep; rendering may interpolate.

**Input manager:** maps browser keyboard events to semantic actions and exposes current/pressed/released state. It clears held states when the window loses focus, menus open or app pauses.

**Asset registry:** loads by stable asset ID, caches shared immutable assets, tracks references and exposes disposal/release behaviour. A chunk must not destroy an asset still used elsewhere.

**World manager:** loads/unloads chunks by stable ID and reports loading state, bounds and failures. It owns chunk scene nodes, not the global scene.

**Gameplay coordinator:** owns game mode, activity state, discovery progress and save orchestration.

**UI:** subscribes to state/events and emits commands. It never mutates physics, scene objects or save JSON directly.

**Audio manager:** owns audio lifecycle and group volumes; audio failure must not block gameplay.

## 5. Semantic input actions

Use these action identifiers consistently:
- accelerate
- brake
- steerLeft
- steerRight
- handbrake
- pause
- resetVehicle
- confirm
- cancel
- cameraToggle (only if a second camera mode is implemented)

Default key mapping is documented in docs/02 and can be changed in one configuration file. UI focus takes precedence over game input. Do not register duplicate window-level listeners in controllers.

## 6. Application/game events

Use a central event router or similarly small mechanism. Event names are stable and documented:
- app:loading
- app:ready
- app:error
- game:stateChanged
- world:chunkLoading
- world:chunkLoaded
- world:chunkFailed
- player:reset
- activity:started
- activity:checkpointReached
- activity:completed
- discovery:found
- save:loaded
- save:failed
- settings:changed

Payloads contain IDs and minimal structured data, not Three.js objects or DOM nodes. Unsubscribe listeners during disposal. Do not use the event bus as a substitute for direct function calls where a normal dependency is clearer.

## 7. World configuration schema

data/manifests/world-config.json must define:
- schemaVersion: integer.
- worldId: stable string.
- sourceCrs: source geographic CRS identifier.
- workingCrs: metric processing CRS identifier.
- originEasting and originNorthing: approved projected coordinate origin.
- metresPerUnit: normally 1.
- verticalReference: source vertical datum/interpretation.
- verticalOffsetMetres: applied offset where required.
- axisConvention: documented runtime axis orientation.
- chunkSizeMetres: chosen chunk grid size.
- boundaryFile: approved boundary path.
- generatedAt and pipelineVersion.

Do not populate origin values until the final boundary and transform are approved. The initial UTM 37S candidate must be validated for the selected boundary.

## 8. World/chunk manifest

data/manifests/world-manifest.json contains schemaVersion, worldId, worldConfig reference, chunkIndex path, assetManifest path and generation metadata.

Each chunk record contains:
- id: stable ID independent of file ordering.
- bounds: min/max coordinates in the agreed world CRS.
- files: relative paths for terrain, roads, buildings, water and placed objects where present.
- neighbours: adjacent chunk IDs.
- sourceReferences: dataset/source IDs.
- contentHash: optional hash for generated file integrity.
- lod/quality variants where available.
- flags for provisional or inferred geometry.

Chunk files must be relative to the application/static asset root and must not escape it with arbitrary filesystem paths.

## 9. Geographic feature schema

Processed features retain sourceName, sourceId, sourceVersion/retrievalDate, sourceLicense, featureType, originalTags/properties, geometry, processingVersion and isInferred. Dataset-level metadata records input/output CRS, transform and bounds. Preserve lineage through clipping, splitting and deduplication.

## 10. Asset manifest schema

data/manifests/assets.json entries contain:
- id: stable unique string.
- path: runtime-relative path.
- type: model, texture, audio, font or other approved type.
- sourceName and sourceUrl/creator.
- licence and attribution text/reference.
- permittedUse and redistribution note.
- fileSizeBytes and contentHash when measurable.
- lod variants, texture dimensions and collision metadata where relevant.
- status: approved, provisional or excluded.
- isPlaceholder boolean.

Every runtime asset must resolve to a manifest entry. Excluded/provisional items must not enter a public build without explicit review.

## 11. Activity/discovery data schema

Each activity entry contains schemaVersion, id, type, title, shortDescription, checkpointIds/ordered locations, completion rule, optional rewardText, sourceReferences and status. The first release uses only scenicRoute and discoveryStop types.

Each discovery contains id, title, description, category, worldPosition, triggerRadiusMetres, sourceReferences and verificationStatus. Do not place factual content into the game unless verificationStatus is approved.

## 12. Local save schema

Use one versioned record with:
- schemaVersion.
- gameVersion.
- updatedAt ISO timestamp.
- settings: graphics quality, render scale where supported and audio group volumes.
- progress: completedActivityIds and discoveredPointIds.
- lastSafeSpawn: position and rotation in agreed local world coordinates.
- optional activeActivityId only if activity resume is supported and tested.

Validate types, ranges, IDs and world bounds. Ignore unknown optional fields, reject incompatible major schema versions safely and provide a migration function for supported versions. A bad save must fall back to a clean new game. Do not store large assets, personal information or credentials.

Use browser storage only for small data. Prefer localStorage for the first small record unless measured size/transaction needs justify IndexedDB. Wrap all storage calls because browsers may deny or clear storage. Save on meaningful changes, not per frame.

## 13. Configuration and defaults

Keep graphics, vehicle handling, controls, chunk loading radii and debug options in configuration files. Validate values at boot and clamp user settings to safe ranges. Do not duplicate magic numbers across modules.

## 14. Failure and disposal contracts

A critical world manifest/chunk failure prevents world entry and displays retry guidance. An optional prop/audio failure is logged and skipped. Every module that registers listeners, timers, animation callbacks, physics bodies, audio nodes or GPU resources must expose cleanup and document ownership. Avoid global mutable state unless it is deliberately owned by app/core.

## 15. Contract change rule

If an agent needs to change a public interface, data schema, event name, world transform or save shape:
1. Explain the incompatibility and migration impact.
2. Update this document and affected tests.
3. Update all known consumers in the same integration change.
4. Record a decision if the change affects architecture or product direction.
5. Update PROJECT_STATUS and role handoff notes.
