# 15 — Test Plan and Acceptance Matrix

## 1. Purpose

This document defines how Coastal Life is verified. A milestone is complete only when its observable acceptance criteria pass and evidence is recorded. Documentation, generated assets and screenshots are not substitutes for a working build.

## 2. Test environments

Record OS, CPU/GPU, RAM, browser/version, display resolution, graphics setting, build identifier and test date. Use the developer's current modest laptop as a reference target, while documenting that it is not a universal compatibility guarantee.

Initial browser target: current desktop Chrome and Edge. Smoke-test Firefox where practical. Mobile/touch, Safari and consoles are unsupported until explicitly tested and added to the supported-platform statement.

## 3. Unit tests

Add focused automated tests as modules appear:
- geographic transform and inverse transform;
- unit conversion, world bounds and axis convention;
- world/chunk manifest validation;
- asset manifest uniqueness and path safety;
- input mapping and clearing held keys;
- game state transition validity;
- route checkpoint ordering and completion;
- discovery radius/progress rules;
- save validation, reset and migrations;
- graphics/settings validation.

Tests should be deterministic and use synthetic fixtures unless real data is explicitly licensed for test distribution.

## 4. GIS and generated-world tests

For every processed dataset/generated chunk verify:
- CRS is known and expected;
- coordinate axis order and units are correct;
- geometries are valid or invalidity is explicitly recorded;
- bounds fall within the approved area plus documented buffer;
- roads retain source lineage and junction connectivity;
- chunk cuts preserve road/terrain continuity;
- no unexplained duplicates, missing tiles or nodata gaps;
- manifests match actual output files and hashes;
- source and licence fields are complete.

Compare fixed geographic checkpoints and known distances. Report measured deviation and method; do not claim survey accuracy.

## 5. Integration tests

Verify:
- app boot and disposal without duplicated render loops/listeners;
- critical world manifest and spawn chunk loading;
- neighbouring chunk load/unload and resource cleanup;
- shared asset references remain valid while used;
- vehicle/physics update order and reset behaviour;
- menu pause blocks vehicle input;
- route start, checkpoint, completion, retry and abandonment;
- discovery triggers and progress;
- save load/write/reset and corrupted-save recovery;
- WebGL/audio failure does not leave a misleading or unusable screen.

## 6. Browser end-to-end test

The minimum complete player journey:
1. Open a clean browser profile and load the game.
2. See loading progress or a meaningful loading state.
3. Reach the main menu.
4. Start New Drive and enter the initial world.
5. Use controls to accelerate, brake, steer and reset.
6. Pause, change a setting and resume.
7. Start a guided route and reach its checkpoints.
8. Trigger a discovery point and complete the route.
9. Return to the menu and reload the page.
10. Continue and verify progress/settings persist.
11. Reset local save and verify a clean start.
12. Trigger a controlled missing-asset/error fixture and verify graceful recovery.

Automate as much of this as is reliable; retain a manual playtest for handling feel and geographic/visual review.

## 7. Performance test

On the reference machine:
- test at 1280×720 or the closest stable 720p render size;
- measure Low and Medium separately;
- warm up the scene before measurement;
- drive a representative route for several minutes including chunk transitions;
- record average/95th percentile frame time, worst spikes, load times, draw calls, triangles, active chunks and memory metrics where supported;
- note browser/OS background load and whether tests were repeated.

Provisional goal: stable 30 FPS at 720p Low for the bounded first-release area. This is a target to measure, not a verified claim. If it fails, reduce view distance, detail, shadows, texture sizes or playable area before adding expensive systems.

## 8. Accessibility and usability tests

- Navigate menu and settings with keyboard only.
- Verify focus visibility, logical order and no hidden focus traps.
- Verify text contrast and scalable/legible layout.
- Verify colour is not the only state signal.
- Verify pause and mute are easily reachable.
- Verify essential objectives can be understood without audio.
- Verify reduced-effects option where expensive motion/effects exist.

## 9. Licence and security tests

Before any public build:
- every shipped asset has an approved manifest record;
- all required attributions/third-party notices are present;
- no restricted raw GIS data or imagery is bundled;
- no keys, credentials, private user data or local environment files are included;
- static build references only intended public assets;
- user-controlled text is rendered safely and not injected as executable HTML;
- storage failures and invalid save contents cannot crash the game.

## 10. Acceptance matrix

| Area | Pass condition | Evidence |
|---|---|---|
| Install/build | Clean checkout installs and builds | Commands and build log |
| Geography | Approved boundary, CRS and layers align | GIS validation report and overlay |
| World | Chunk seams/roads/collisions are coherent | Preview and integration checks |
| Driving | Controls/camera/reset work reliably | Manual playtest and tests |
| Activities | Routes/discoveries complete and persist | E2E run and save fixture |
| UI | Menus/settings/credits work accessibly | Keyboard and viewport checks |
| Performance | Low settings meet measured goal or exception approved | Benchmark report |
| Licensing | All shipped materials cleared and credited | Manifest and release checklist |
| Release | URL/build tested and rollback possible | Deployment record |

## 11. Defect severity

- Blocker: prevents start/play, corrupts world/save, exposes secrets/restricted assets or creates serious legal risk.
- Critical: breaks a required MVP journey or makes the game unusable on target hardware.
- Major: important feature degraded but safe workaround exists.
- Minor: cosmetic or low-impact usability issue.

Blockers and critical defects must be resolved before public MVP release unless the owner explicitly accepts a documented limitation. Never hide known defects in release notes.
