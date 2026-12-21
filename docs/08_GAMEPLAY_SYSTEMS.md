# 08 — Gameplay Systems Specification

## 1. Gameplay objective

Deliver a small, complete single-player driving and discovery experience over a bounded, geographically grounded Diani area. The game should be playable without accounts, a backend or multiplayer services.

See docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md for the proposed player loop, modes and content boundary. This document defines system responsibilities.

## 2. Application and game states

Use explicit states:
- boot: create renderer, input, configuration and application services.
- loading: load critical world and player assets with progress.
- menu: title, new drive, continue, settings and credits.
- ready/in-world: normal play.
- paused: simulation/physics paused; UI remains interactive.
- activity-complete: short feedback with continue/retry/free-drive actions.
- error: critical failure with a clear recovery action.

State transitions must be centralised. Invalid transitions should be rejected or logged. UI visibility must follow state, not become the source of game state.

## 3. Input system

Create one input manager that maps keyboard events to semantic actions. Initial actions: accelerate, brake, steer-left, steer-right, handbrake, pause, reset-vehicle, confirm, cancel and camera-toggle only when implemented. Support key rebinding later; initially keep mappings in config.

Ignore gameplay input when a text field, button/menu or other interactive UI has focus. Clear held inputs on blur, visibility change, pause and disposal to prevent stuck throttle/steering. Gamepad is future scope.

## 4. Vehicle traversal

The first controller is a simple arcade-style vehicle:
- Configurable acceleration, maximum speed, braking, reverse, steering response and traction.
- Stable behaviour at low and high speed; steering should be speed-sensitive where useful.
- Predictable ground/road contact and collision response.
- Camera follow with damping and obstacle/terrain occlusion handling.
- Reset to a known safe transform when the vehicle is stuck or overturned.
- Tuning values stored in a configuration file, not buried in update code.

Do not build a complex drivetrain, tyre simulation, damage system, customisation or vehicle collection for MVP.

## 5. Physics

Use one authoritative Rapier 3D world only when required. Define timestep, gravity, collision groups and update order once. Use simplified colliders for terrain, roads and major obstacles. Do not create one high-poly collider per visual mesh or enable collision on every distant chunk.

If the initial prototype can meet requirements with simpler collision, do not add Rapier prematurely. Document the chosen collision implementation.

## 6. Camera

Use a third-person chase camera with configurable distance, height, damping and look-ahead. Avoid clipping through large obstacles where practical. Camera must not jitter when the vehicle crosses chunk boundaries. Camera controls should not capture UI mouse/keyboard input while a menu is open.

## 7. World interaction and discovery

Use data-driven discovery points with stable IDs, location, trigger radius, player-facing title, short factual description, category and source/provenance reference where real-world facts are stated. Entering a discovery radius may show a brief non-blocking label and update local progress.

Only use verified public locations. Fictional or composite content must be labelled and must not impersonate actual businesses or individuals.

## 8. Activities

The MVP activity engine needs only two reusable templates:
- ordered checkpoint route with a destination and completion state;
- single discovery destination with a short completion card.

Activity states: locked/available, active, completed. A retry returns the activity to a safe start. Leaving the route should not corrupt the save. Use configuration/data definitions for route checkpoints and descriptions. Do not add a generic quest framework until a real need exists.

## 9. Local save

Persist only small local data: settings, completed route IDs, discovered point IDs and last safe spawn. Validate schema version and values on load. Handle missing, corrupted, stale or unavailable storage gracefully. Save after meaningful progress and settings changes; avoid writing every frame. Provide reset-save. No user account, cloud sync or server authority.

## 10. UI integration

UI receives state and presentation events; it does not mutate physics or world objects directly. Required screens and controls are specified in docs/09_UI_AUDIO_AND_ACCESSIBILITY.md. Ensure pause freezes physics and vehicle input but does not freeze the menu.

## 11. Audio

Separate ambience, vehicle/effects and music volume. Start audio only after browser user interaction when required by autoplay policy. Dispose audio nodes and stop active sounds when the application shuts down. Audio may be omitted in a development slice until licensed assets are available.

## 12. Not required for MVP

No multiplayer, accounts, cloud saves, backend, mission economy, inventory, crafting, combat, police, advanced pedestrian AI, traffic simulation, NPC schedules, dealerships, on-foot player, procedural story system or persistent online progression.

## 13. Acceptance

Player can enter the world at a documented spawn; vehicle controls work and reset; camera remains usable; pause/resume is reliable; route and discovery activities update correctly; local progress saves and resumes; input does not leak through menus; world chunks load/unload without breaking play; and errors are recoverable. Verify with docs/15 acceptance matrix.
