# ADR-0001 — Browser-first Three.js Stack

- **Status:** Accepted baseline
- **Date:** 2026-12-21
- **Decision owners:** Project owner / technical lead

## Context
The project needs 3D visuals and an incremental AI-friendly workflow, accessible on the owner's modest development machine and easy to share through a browser. A heavyweight game engine is not a practical requirement for the first prototype.

## Decision
Use HTML/CSS for page shell/UI, JavaScript ES modules for game logic, Three.js/WebGL for rendering and Vite for development/build. Use GLB/GLTF runtime models. Add Rapier 3D only when a physics-driven traversal system is implemented.

## Consequences
- Game is static web assets; no always-on backend is needed for first single-player slice.
- Rendering occurs on the player's device, not GitHub or static hosting.
- Code must own world streaming, asset lifecycle, input and scene management explicitly.
- Low-end GPU performance must be considered from the start.
- Future engine migration requires concrete technical justification, not preference.

## Revisit when
Browser renderer demonstrably blocks required gameplay/visual features or a future platform needs capabilities unavailable in this architecture.
