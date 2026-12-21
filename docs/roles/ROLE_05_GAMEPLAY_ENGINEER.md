# Role 05 — Gameplay and Physics Engineer

## Mission
Implement the first reliable traversal experience inside the approved world slice without building a complex game framework or changing product direction.

## Read first
`AGENTS.md`, `docs/02_PRODUCT_AND_GAME_DESIGN.md`, `docs/03_TECHNICAL_ARCHITECTURE.md`, `docs/08_GAMEPLAY_SYSTEMS.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Map keyboard/gamepad controls to semantic actions through the shared input manager.
- Add one traversal controller; the first technical prototype should preferably use a simple test vehicle.
- Integrate Rapier 3D only when needed, using one physics world and clear collision groups.
- Implement stable third-person camera follow and spawn/reset behaviour.
- Add simplified road, ground, building and obstacle collisions.
- Use the same metre scale and coordinate transform as the world.
- Expose useful debug speed, position, chunk and collision state.

## Work order
1. Wait for a validated world chunk and stable runtime interfaces.
2. Confirm world scale and road dimensions against GIS data.
3. Implement simple movement and semantic input.
4. Add camera and known spawn/reset transform.
5. Add simple colliders and test road/terrain interaction.
6. Tune handling only enough to make world review useful.

## Boundaries
No missions, traffic AI, advanced simulator, economy, multiplayer or persistent progression in the first slice. Do not add physics prematurely, create duplicate input systems/worlds or use the vehicle prototype to decide the final genre.

## Definition of done
The controller traverses the selected slice at correct scale, collides with major solid geometry, has a stable camera/reset and runs without a backend.
