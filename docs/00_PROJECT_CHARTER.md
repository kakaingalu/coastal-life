# 00 — Project Charter

## 1. Product identity
**Project:** Coastal Life  
**Genre direction:** single-player 3D coastal exploration and driving game.  
**Setting:** the Diani coast in Kwale County, Kenya.  
**Primary goal:** create a convincing, explorable 3D place recognisably grounded in the real Diani coastline and surrounding settlements.

Coastal Life is not a generic tropical island with a Diani label. Its identity comes from actual coastline, roads, settlement pattern, relationship between beach and inland areas, and selected recognisable landmarks. Visual design may be enhanced for playability and atmosphere, but geographic relationships must remain traceable to real data.

## 2. Agreed geographic direction
The initial world corridor is the coastal strip from the Tiwi area, through Diani Beach, to Galu Beach, with inland reach toward Ukunda and important road connections. The exact polygon and final boundary are **not yet approved**. The geographic lead must prepare a proposed boundary, show extracted coverage, record coordinates and ask the project owner to approve it before large-scale processing.

The project uses a **hybrid geographic/visual approach**:
- Preserve real coastline geometry, mapped roads, junctions, paths, settlement positions and landmark locations where reliable data is available.
- Use real building footprints to position and size reconstructed buildings where coverage and licence permit.
- Recreate façades, shopfronts, materials, roofs, fences, street props and vegetation as custom game assets.
- Enhance atmosphere, lighting, beach detail and tropical planting while maintaining geographic plausibility.
- Label guessed or artistically invented detail in metadata. Do not describe it as a surveyed real-world feature.

## 3. Experience target
The first playable milestone must prove three things together:
1. The location reads as Diani because land, coastline, roads and settlement structure align with source geography.
2. The scene feels like a coherent 3D environment rather than an extruded map or a field of primitive boxes.
3. A player can explore a small polished section smoothly in a browser on modest hardware.

**Recommended first-release experience:** single-player coastal driving and discovery. The player enters a bounded Diani area, chooses free drive or a short guided route, explores connected roads, discovers selected public places and completes simple destination/checkpoint activities. Lightweight local progress is saved in the browser. This recommendation is specified in docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md and is the working product baseline for planning. The project owner may revise it before broad content production.

The vehicle is an arcade-style traversal controller, not a racing simulator. Do not infer traffic AI, on-foot play, missions, an economy or a large lifestyle simulation from this decision.

## 4. Platform and technical direction
- Browser-first delivery.
- Three.js with WebGL for rendering.
- HTML/CSS for page shell, overlays and interface.
- JavaScript ES modules for game and application code.
- Vite as preferred local development/build tool.
- GLB/GLTF for runtime 3D models.
- Rapier 3D only when a physics-driven vehicle is required; do not add it to the geographic preview unnecessarily.
- Static hosting is sufficient for initial single-player client. Cloudflare Pages is preferred when build is ready.
- A thin desktop wrapper can be evaluated after web version is stable.

The browser renders on the player's device. GitHub stores source/history; it does not render gameplay remotely. Static hosting distributes files; it does not provide cloud-GPU gameplay.

## 5. Hardware and delivery constraints
Design for scalable settings and lower-end hardware. The initial development machine is modest (dual-core mobile i5, 6 GB RAM, GTX 950M-class 2 GB discrete GPU). This is a constraint to test against, not a guarantee that all scenes run at maximum settings.

Priorities: low/medium settings remain viable; do not load entire world as one unbounded scene; stream spatial chunks and release distant content; use LODs, instancing, texture compression, geometry budgets and controlled shadows; prefer a smaller polished environment over a huge empty map; do not make Unreal Engine 5 a project requirement.

## 6. MVP scope

### Build first
- Repository and reproducible browser project shell.
- Defined, owner-approved study boundary.
- Documented/licensed geographic source data.
- Terrain and coastline foundation.
- Real road and junction geometry.
- Building-footprint placement where data exists.
- Browser preview with debug overlays to validate alignment.
- Small coherent Diani scene and one basic traversal test.
- Simple performance settings and repeatable build instructions.

### Required before public MVP
- Complete title/menu/loading/error/pause/settings/credits journey.
- Free drive and the included guided route/discovery activities.
- Local versioned save for settings and lightweight progress.
- Low graphics option, keyboard usability and measured performance report.
- Full data/asset licence and attribution review.
- Reproducible static build, browser acceptance tests and rollback path.

### Defer
- Full Diani/Kwale coverage.
- Detailed interiors for every building.
- Large crowds and advanced NPC schedules.
- Complex missions, economy, shops and interaction systems.
- Multiplayer, accounts, cloud saves, online services and backend APIs.
- City-scale traffic simulation.
- On-foot player, console/mobile ports and full desktop installer.
- Photorealistic reconstruction of every structure.

## 7. Product quality principles
1. Geographic truth before visual decoration.
2. A small verified slice before a large unverified map.
3. Real assets and authored art before piles of primitive placeholders.
4. Performance is a design requirement, not a final optimisation pass.
5. Every external dataset and asset has a recorded source and licence.
6. Modular implementation so AI agents can work without breaking each other.
7. The project owner controls product direction; agents may recommend but may not silently redefine it.

## 8. Success definition
The first playable slice has an approved boundary and documented CRS; road/coast/building placements can be compared with reference data and have measured tolerances; terrain and scene use real scale and stable origin; a browser player can load and explore the scene and recognise plausible Diani; no blocking errors occur in agreed verification; performance is measured at low/medium settings; source datasets and assets have traceable usage rights.

The public MVP adds the complete player journey, working activities and local persistence, quality/accessibility checks, credits and release operations as specified in docs/13 through docs/16.

## 9. Open owner decisions
- Exact boundary polygon and first playable test area.
- Exact reference landmarks and guided route locations for first release.
- Final acceptance of the recommended coastal driving/discovery experience before broad content production.
- Final art-direction reference board and target realism.
- Final hosting URL/domain and desktop packaging choice.

Agents may continue reversible architecture and geographic preparation while these decisions are open. Do not download large datasets, model expensive landmarks or commit to a production host before the relevant owner approval.
