# 10 — Performance and Quality Assurance

## 1. Quality is multidimensional
Track separately: geographic correctness, visual quality/coherence, playability/interaction reliability, and performance/loading. A screenshot cannot prove all four.

## 2. Target hardware philosophy
The developer's current machine is low-end by modern gaming standards (6 GB RAM, older dual-core mobile CPU and GTX 950M-class GPU). Treat it as a useful low-end test target, not a compatibility guarantee. Provide low/medium graphics paths.

## 3. Performance practices
Stream spatial chunks; use LODs; instance repeated vegetation/street assets; reduce draw calls through material discipline/batching; size/compress textures for viewing distance; limit dynamic shadows/post-processing; use simple nearby colliders; dispose GPU resources when chunks unload; avoid per-frame allocations and unnecessary geometry rebuilds; profile water/vegetation animation instead of recomputing large normals every frame without evidence.

## 4. Measurements
For a representative location record average/worst frame time or FPS, draw calls, visible triangles where available, active chunks, model/texture counts and approximate memory, initial load time and transitions, observable CPU/GPU bottlenecks, settings, hardware and browser. Set numeric targets only after a working baseline exists. Never invent results.

## 5. Geographic QA
Use vector overlays and fixed checkpoints to compare road centreline position, junction connectivity, coast shape, footprint placement, chunk seams and scale. Store screenshots and measured differences where useful. Flag missing/uncertain source data.

## 6. Gameplay QA
Check start, movement, steering/braking, reset, collisions, pause/resume, input focus, camera obstruction and chunk transitions. Test a normal route and edge cases.

## 7. Test policy
Add focused automated tests for coordinate transforms, schema validation, geometry generation and state transitions as implemented. Add browser smoke tests once a runnable project exists. Do not run builds/tests/deployments/downloads unless explicitly requested; when verification is requested, state exact command, environment and result.

## 8. Release blockers
Do not call a build release-ready if required geographic files are missing/unknown CRS; licences are incomplete; blocking browser errors exist; chunks have gaps or broken road continuity; essential controls fail; low/medium settings are unusable on target environment; or credentials/unlicensed assets/raw restricted data are included.
