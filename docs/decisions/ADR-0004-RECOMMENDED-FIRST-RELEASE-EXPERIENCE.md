# ADR-0004 — Recommended First-Release Game Experience

- **Status:** Proposed working baseline; owner ratification pending before broad content production.
- **Date:** 2026-12-21
- **Decision owner:** Project owner
- **Scope:** Product/gameplay direction for the first public Coastal Life release.

## Context

The project already establishes a browser-first, geographically grounded 3D game set on the Diani coast. A vehicle traversal prototype is the smallest practical way to test real road scale, camera, collision and player movement. The previous handbook did not define a complete first-release player loop, which could cause agents to invent different game genres or overbuild unrelated systems.

## Recommendation

Make the first public release a **single-player coastal driving and discovery game**:
- Free Drive across one bounded, connected and geographically validated Diani area.
- One accessible arcade-style vehicle and a third-person camera.
- A small number of guided scenic routes using ordered checkpoints.
- Verified public discovery points with short information cards.
- A complete player journey: title/menu, New Drive, Continue, loading/error, pause, settings, credits and reset.
- Versioned local browser save for settings and lightweight progress.
- Static hosting; no accounts, backend, multiplayer or cloud services.

The first release should prioritise a small coherent environment over a large unfinished map.

## Explicit exclusions

Do not infer approval for on-foot play, racing/leaderboards, AI traffic, pedestrians, business simulation, deliveries, currency, inventory, crafting, combat, complex missions, multiplayer, account services or mobile/console ports.

## Consequences

Positive:
- A clear, testable player loop.
- Vehicle traversal directly validates geographic scale and world construction.
- A small release can be built without a backend or paid infrastructure.
- Route/discovery content can be data-driven and expanded later.

Trade-offs:
- It will not yet represent a full day-to-day life simulation.
- The player is represented by a vehicle; on-foot interaction is deferred.
- Content variety is limited until the first area is stable.

## Approval rule

This is a recommended default, not a historical owner decision. Agents may use it to design interfaces and reversible foundations. The owner must confirm the experience and first route/landmark content before expensive authored content or major gameplay implementation.

## Related specifications

- docs/02_PRODUCT_AND_GAME_DESIGN.md
- docs/08_GAMEPLAY_SYSTEMS.md
- docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md
- docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md
