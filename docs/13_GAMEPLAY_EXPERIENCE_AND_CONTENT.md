# 13 — Gameplay Experience and Content Specification

## 1. Purpose and decision status

This document turns Coastal Life into a concrete, achievable first-release experience.

**Recommended product baseline:** a single-player coastal driving and discovery game set in a bounded, geographically grounded Diani area. The player can free-drive, follow short coastal routes and discover selected public places.

This is the project's recommended working baseline, not evidence that these features exist in code. The owner may revise it. Until then, agents may implement reversible foundations that support it; they must not create expensive or irreversible content beyond the approved geographic scope.

## 2. Player promise

The player should feel that they are exploring a recognisable version of Diani rather than driving through a generic tropical game map. The game should be easy to enter, enjoyable to move through and clear about what the player can do. A short, polished experience is the target.

## 3. Core loop

1. Launch the game and choose New Drive or Continue.
2. Enter the world at a safe spawn.
3. Choose free drive or a guided route.
4. Drive through connected real-world-inspired roads and environment.
5. Discover a verified scenic point or reach a route checkpoint.
6. Receive concise feedback and update local progress.
7. Continue exploring, retry the route, pause or return to the menu.
8. Progress and settings persist locally in the same browser profile.

The loop must remain enjoyable without a mission, NPC, economy or network connection.

## 4. Modes

### Free Drive
The player can drive around the currently available connected road area without needing to start an activity. Reset returns the vehicle to a known safe location. Free Drive is the default mode.

### Guided Route
The player selects a curated route card, sees a simple objective, follows ordered in-world checkpoints and receives a completion result. The route may be restarted or abandoned without corrupting saved progress.

No competitive ranking, multiplayer ghost, leaderboard or time trial is required.

## 5. Activity templates

Implement only two data-driven templates for the first release:

**Scenic route**
- Stable activity ID and display title.
- Ordered checkpoint IDs and coordinates.
- Start condition and final destination.
- Optional short description.
- Completion condition and completion message.
- Optional recommended route line for UI display.

**Discovery stop**
- Stable discovery ID and category.
- Verified public location/point coordinates.
- Trigger radius.
- Display title and short factual description.
- Data-source reference for real-world claims.
- Optional thumbnail only when image rights are clear.
- Completion state persisted locally.

Activity logic belongs in gameplay modules. The UI reads activity state and sends commands; it does not directly mutate checkpoints or save records.

## 6. First-release content targets

Use these as planning limits, not claims about current content:
- One connected playable district or group of world chunks.
- One drivable vehicle.
- Free Drive.
- Up to three short guided routes.
- A small group of verified discovery points selected with the first area.
- One coherent lighting/time-of-day setup.
- A restrained coastal ambience set if licensed assets are available.
- A simple in-game road/route overview generated from game data if navigation needs it.

Do not expand the world to the full named corridor merely to meet a content count. Choose a manageable slice where terrain, roads, coastline and landmarks can be validated.

## 7. Vehicle feel

The first vehicle is an accessible arcade-style vehicle. Prioritise:
- Immediate, predictable acceleration and braking.
- Stable steering that becomes less sensitive at higher speed if needed.
- Predictable reversing and low-speed manoeuvring.
- Plausible collision response and a reliable reset.
- A camera that follows smoothly without obstructing the road.

Avoid realistic engine/gearbox simulation, tyre deformation, damage, customisation, vehicle garages and multiple vehicle classes until a playable baseline is measured.

## 8. World and representation standards

The world should include a balanced view of coastal and inland Diani rather than only luxury resorts. Use verified references for distinctive real landmarks. Generic shops, residences, signs and NPC-free environmental props may be fictional composites; do not place invented claims on real business names or private identities.

Never expose private resident information. Do not reproduce the interior of private properties from restricted imagery. Clearly distinguish mapped data, inferred data and authored game content in manifests and internal notes.

## 9. Difficulty, scoring and rewards

The first release does not need difficulty tiers, currency or score economies. Completing a route or discovery point updates a simple progress record and provides feedback. If route duration is later displayed, label it as an approximate suggestion rather than a real-world travel guarantee.

## 10. On-foot play and future content

On-foot movement is a possible future expansion, not a first-release dependency. It would require a character controller, animation set, foot collision, interaction range, camera, new UI and additional QA. Do not create empty on-foot systems now.

Traffic, pedestrians, business interactions, deliveries, time trials, day/night, weather, missions, multiplayer and broader district coverage all need separate product decisions and performance budgets.

## 11. Content authoring requirements

Keep route and discovery content data-driven. Each entry needs a stable ID, display text, coordinates in the agreed world coordinate system, visibility/availability, completion condition and provenance reference for factual real-world information. Validate duplicate IDs, out-of-world coordinates and missing references before a build.

## 12. First-release acceptance

A player can start a new drive, continue a valid local save, freely drive the approved area, select and complete the included guided routes, discover included points, receive feedback, pause/resume, change settings and return to the menu. Activities work after reload with valid progress. There are no required network accounts or unimplemented UI promises.
