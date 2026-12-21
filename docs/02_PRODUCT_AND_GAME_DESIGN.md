# 02 — Product and Game Design

## 1. Product premise

Coastal Life is a single-player 3D coastal exploration and driving game grounded in the real geography of Diani, Kwale County, Kenya. Its identity comes from the relationship between coastline, beach access, roads, junctions, settlements, local landmarks and the transition between beach-facing and inland areas.

The aim is a small but coherent game that feels like a recognisable place, not a generic tropical map. Geographic relationships must be traceable to data; visual detail may be enhanced where source information is missing.

## 2. Recommended first-release definition

The recommended first release is a **coastal driving and discovery game**, not a full life simulator, racing simulator or online world.

The player enters a bounded Diani area, chooses free drive or a guided coastal route, drives through the environment, discovers selected places and completes simple destination/checkpoint activities. Progress is local to the browser. A small finished area is more valuable than a huge unfinished map.

This is the working product recommendation requested for planning. Major content expansion, named real-world business representation and any change of genre still require owner approval.

## 3. Experience pillars

### Sense of place
Preserve the real coastline orientation, road alignment, junction topology, settlement pattern and selected verified landmarks.

### Freedom to explore
Free drive is the default activity. The player should be able to leave a route, explore the connected playable roads and return without being punished.

### Believable coastal atmosphere
Use plausible vegetation, architecture, road edges, lighting, water, sound and environmental variation. Avoid a resort-only or generic tropical depiction.

### Clear, low-friction play
A player should reach the world quickly, understand the controls, pause, change graphics settings and resume without an account.

### Accessible performance
A coherent low-quality graphics option is mandatory. The game must not require a high-end GPU or a large download before the first playable scene.

## 4. First playable vertical slice

The first slice must contain:
- One owner-approved geographic test area.
- One continuous section of real road and its connected junctions.
- Coastline/beach geometry where relevant to the selected area.
- Building masses, vegetation and a few verified or clearly labelled landmarks.
- One basic drivable vehicle.
- Third-person chase camera.
- Keyboard controls, reset, pause and a small controls hint.
- Collision for the road/ground and major solid obstacles.
- Debug toggles for source roads, footprints, terrain, chunk bounds and player position.

The vehicle is initially an arcade-style traversal controller. It is not a realistic drivetrain or racing system.

## 5. Recommended first-release content boundary

Use the following planning target, then tune it to the verified area and performance baseline:
- One continuous playable district/chunk group, not the entire Tiwi–Diani–Galu corridor.
- One vehicle with a stable camera and configurable handling.
- Free-drive mode.
- Three short guided route activities using a reusable checkpoint/destination system.
- A small set of discoverable, verified public landmarks or scenic points.
- A simple in-game map or route overview rendered from the game's own vector road data; do not use restricted third-party map tiles.
- Local save of settings and lightweight discovery/activity progress.
- A small coastal ambience/audio set if licensed assets and performance allow.

The count of three routes is a content planning target, not a claim that those routes or landmarks have already been selected. Exact route geometry and place names must be verified.

## 6. Player journey

1. Boot: show title/loading screen and initialise graphics, input and critical world data.
2. Main menu: New Drive, Continue when a valid local save exists, Settings and Credits.
3. World entry: spawn at a safe, documented transform and show essential controls.
4. Play: free drive or select a guided route.
5. Discovery: entering a verified discovery radius shows a short label and progress feedback.
6. Activity completion: reaching all route checkpoints or the destination shows completion feedback.
7. Pause: allow resume, restart activity, settings or return to menu.
8. Save: persist lightweight progress and settings locally; show a useful error if storage is unavailable.
9. Return: Continue restores the last safe spawn/progress where possible; if a save is invalid, start safely and explain.

## 7. Activity design

Use data-driven activity definitions rather than hardcoding each route in the UI. First activity templates:
- **Scenic route:** reach an ordered set of checkpoints and a final destination.
- **Discovery stop:** reach a verified public viewpoint/landmark and trigger a brief information card.

Do not require combat, time pressure, currency, inventory or an NPC quest system. Timed racing, deliveries, business simulation and story missions are future possibilities, not first-release requirements.

## 8. Player, camera and controls

For the first release, the player is represented by the vehicle. On-foot movement is deferred until the driving/world slice is stable and the owner prioritises it.

Use central semantic input actions rather than reading keys independently in each module. Initial keyboard mapping should be configurable:
- Accelerate: W or Arrow Up.
- Brake/reverse: S or Arrow Down.
- Steer: A/D or Left/Right.
- Handbrake: Space, if handling requires it.
- Pause: Escape.
- Reset vehicle: R.
- Camera mode: C only if a second stable camera mode exists.

Do not make controls depend on a specific physical keyboard layout. Do not let game actions fire while a text field or menu has focus.

## 9. Progression and local persistence

Progression should reward exploration, not require grinding:
- Remember discovered points.
- Remember completed guided routes.
- Remember basic settings and the last safe spawn.
- No currency, player level, inventory, crafting, purchases or monetised rewards in the first release.

Use a versioned local save format. A corrupted or outdated save must not prevent the game from starting. Provide a reset-save action in settings/credits. Cloud sync and accounts are not required.

## 10. Scope boundaries

### Required for the first public MVP
- Start/menu flow, playable world, vehicle traversal, free drive, basic guided routes/discovery, pause/settings, local save, readable credits/attribution, loading and error states, low graphics setting and reproducible release build.

### Explicitly deferred
- On-foot character, interiors, complex NPCs, AI traffic, police, multiplayer, accounts, cloud saves, backend, social features, economy, inventory, crafting, combat, procedural missions, large quest chains, weather simulation, day/night simulation, vehicle dealerships, vehicle customisation and mobile/console ports.

### Prohibited shortcuts
- Do not create fictional real-world businesses or attribute invented claims to actual people.
- Do not label inferred building heights, road widths or landmarks as surveyed facts.
- Do not use copyrighted music, logos, maps, imagery or models without the required rights.
- Do not optimise only for screenshots while leaving movement or loading unreliable.

## 11. Visual and audio direction

Use locally plausible coastal architecture, road edges, vegetation, sand, water, signage and ambient sound, with reference evidence where possible. Mix beach-facing, residential, roadside and inland settlement cues; do not depict Diani as only resorts. Distinctive real landmarks require verified references. Fictional composite props/signage should be visibly fictional and must not impersonate existing businesses.

Audio is optional until the first stable gameplay loop exists. Separate ambience, vehicle/effects and music volume. Essential controls and objectives must never depend on sound.

## 12. Acceptance

The first public MVP is functionally complete only when a new player can start, enter the approved world, drive, pause/resume, complete the included route/discovery activities, save and continue locally, change basic settings, understand credits/attribution and recover from common errors. Geographic accuracy, performance, accessibility, licences and release checks are separate required gates defined in docs/15 and docs/16.
