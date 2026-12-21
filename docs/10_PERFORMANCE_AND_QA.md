# 10 — Performance and Quality Assurance

## 1. Quality dimensions

Verify these independently:
1. Geographic correctness and data provenance.
2. Visual coherence and asset quality.
3. Gameplay responsiveness and state reliability.
4. Loading, memory and frame-time performance.
5. UI/accessibility and browser compatibility.
6. Licence, privacy and release integrity.

A screenshot alone proves none of these completely.

## 2. Reference hardware

The developer's current machine is a useful low-end test target: older mobile i5 dual-core class CPU, 6 GB RAM and GTX 950M-class 2 GB GPU. Record the exact OS, browser, display resolution and graphics settings for each benchmark. This is a test reference, not a compatibility guarantee.

## 3. Provisional performance goal

Use **stable 30 FPS at 720p on Low settings** on the reference machine as an initial target for the bounded playable area. Treat it as a goal to measure, not a claimed result. Medium should improve visual quality without making the game unusable. Do not promise 60 FPS on this hardware.

Record average and 95th-percentile frame time after warm-up, worst visible spikes, loading time, active chunks, draw calls, triangles, texture/model counts and memory information where supported. Measure a representative route for at least several minutes, including chunk transitions.

## 4. Performance practices

Stream spatial chunks; use LODs; instance repeated vegetation/street assets; reduce draw calls through material discipline and batching; size/compress textures for viewing distance; limit dynamic shadows/post-processing; use simple nearby colliders; dispose GPU resources when chunks unload; avoid per-frame allocations and unnecessary geometry rebuilds; profile water/vegetation animation before adding complexity.

## 5. Geographic QA

Compare rendered output with source geometry at fixed checkpoints. Validate:
- source and output CRS, axis order, units and world origin;
- road centreline position, junction connectivity and continuity;
- coastline and beach placement;
- building footprint placement/orientation;
- selected landmark position and identity;
- chunk edges, terrain height continuity and water gaps;
- scale against known measurable distances.

Store screenshots, source overlays and measured differences where useful. State data gaps and inferred values.

## 6. Gameplay QA

Check cold start, new drive, continue, acceleration, braking, reverse, steering, collision, stuck/reset behaviour, camera obstruction, pause/resume, route start/retry/completion, discovery trigger, save/load, reset-save, window blur, tab switching, input focus and chunk transitions.

## 7. Browser and UI QA

Target current desktop Chromium browsers first (Chrome and Edge). Smoke-test Firefox where feasible. Test common desktop widths and keyboard-only menu use. Mobile and touch are not supported until explicitly tested and declared. Check WebGL unavailable/context-loss states and browser audio restrictions.

## 8. Test layers

- Unit: transforms, config validation, input mapping, game-state transitions, activity progression and save migrations.
- GIS/data: schema, CRS, geometry validity, extent/count checks, source provenance and deterministic generation.
- Integration: chunk load/unload, shared asset lifetime, road continuity, physics update order and activity/save coordination.
- Browser: title → new drive → play → pause → resume → complete activity → save → reload → continue.
- Manual: handling feel, camera, visual quality, geographic recognisability and performance on reference hardware.

## 9. Release blockers

Do not call a build release-ready if critical data files or CRS are missing/unknown; licences or attribution are incomplete; blocking browser errors exist; chunks have holes or broken road continuity; essential controls fail; saves can prevent launch; Low settings are unusable on the reference environment; essential keyboard accessibility fails; or credentials/restricted raw data/unlicensed assets are included.

## 10. Evidence policy

Every milestone report states what was tested, exact commands and environment, observed results, known defects and untested areas. Do not invent FPS, load time, geographic accuracy or browser compatibility numbers. A generated file is not proof of a working feature.
