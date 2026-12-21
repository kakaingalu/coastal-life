# 08 — Gameplay Systems Specification

## 1. Scope
Gameplay starts after the world foundation can be loaded and inspected. The first prototype is local single-player traversal and validates movement against a real, correctly scaled world.

## 2. First systems

### Application/game state
Use explicit states: boot/loading, ready/in-world, paused and error. Centralise transitions; do not use ad hoc DOM flags to control gameplay.

### Input
Create one input manager mapping physical keyboard/gamepad input to semantic actions. Keyboard-only is sufficient initially. UI controls must not trigger game input while a menu is active.

### Traversal prototype
The preferred initial experiment is one test vehicle on a short real road segment. Implement throttle, brake/reverse, steering, camera follow, reset and basic collision. Tune against actual road width/scale. Do not attempt a complex vehicle simulator or realistic drivetrain before basic handling works.

### Physics
If needed, use one authoritative Rapier 3D world with documented timestep, collision groups, ground/road colliders and simplified vehicle colliders. Avoid detailed per-triangle colliders across all assets. Use simplified static colliders and activate distant-chunk physics only when nearby.

### Camera
Use a stable third-person camera with damping and collision/occlusion handling sufficient to avoid walls/terrain. Keep tuning in config.

### Reset and debug
Provide a development reset to known spawn transform and debug readouts for world coordinates, speed, current chunk and collision state. Disable/remove debug helpers in release mode.

## 3. Not required yet
No multiplayer, accounts, cloud saves, backend, mission economy, inventory, crafting, combat, police, advanced pedestrian AI, traffic simulation, NPC schedules, dealerships or persistent progression in the first slice.

## 4. Future extension boundaries
Later approved features remain isolated: src/player/, src/vehicles/, src/physics/, src/gameplay/, future src/ai/ and src/missions/. Do not create feature folders before there is an approved feature and real need.

## 5. Acceptance
The controller starts at a documented point inside the selected chunk; controls are responsive and do not conflict with menus; scale feels plausible; vehicle moves/steers/brakes/resets predictably; major solids collide; camera is stable; traversal works offline after static assets load.
