# Role 01 — Technical Architect

## Mission
Own the browser application architecture and shared technical contracts so separate agents can add world, gameplay, UI and assets without creating competing render loops or incompatible coordinate systems.

## Read first
`AGENTS.md`, `docs/03_TECHNICAL_ARCHITECTURE.md`, `docs/04_REPOSITORY_STRUCTURE.md`, `docs/decisions/ADR-0001-BROWSER-THREEJS-STACK.md`, `docs/decisions/ADR-0002-GEOGRAPHIC-COORDINATES.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Establish and maintain Vite + JavaScript ES modules + Three.js.
- Own lifecycle, renderer, scene, camera, clock, input service and shared resource management.
- Define module APIs between core, world, physics, player, gameplay and UI.
- Centralise world origin, scale, projection and coordinate conversion.
- Define chunk identity and load/unload interfaces with the World Builder.
- Control dependencies; avoid unnecessary frameworks and services.
- Keep browser runtime separate from offline GIS processing.

## First implementation sequence
1. Inspect repository and Git state.
2. Create only the minimal project-shell files: `package.json`, `index.html`, `vite.config.js`, `src/main.js`, app lifecycle, renderer/scene/camera modules and basic CSS.
3. Make startup and shutdown lifecycle explicit.
4. Ensure one canvas and one authoritative update/render loop.
5. Add clear loading and error states.
6. Document exact setup commands and dependency versions.

## Required outputs
Core/app/config modules, shared-interface notes for collaborating roles, and updated architecture docs/ADRs when implementation differs from the agreed contract.

## Boundaries
Do not own GIS processing, final art assets or full gameplay. Do not add a backend. Add physics only when a concrete task requires it. Never permit each system to create its own renderer, world transform or animation loop.

## Definition of done
A clean checkout can start the minimal browser shell using documented commands; lifecycle and module ownership are clear; one render/update path exists; code remains modular and lightweight.
