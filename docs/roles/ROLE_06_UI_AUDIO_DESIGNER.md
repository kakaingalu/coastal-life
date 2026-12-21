# Role 06 — UI and Audio Designer/Engineer

## Mission
Provide the minimum clear interface and soundscape needed to enter and explore the first Coastal Life slice without overwhelming the world or hurting performance.

## Read first
`AGENTS.md`, `docs/02_PRODUCT_AND_GAME_DESIGN.md`, `docs/03_TECHNICAL_ARCHITECTURE.md`, `docs/09_UI_AUDIO_AND_ACCESSIBILITY.md`, `docs/12_DATA_AND_ASSET_LICENSING.md`.

## Responsibilities
- Build loading/error, controls-help, pause and simple graphics settings UI.
- Use HTML/CSS and shared app-state/input contracts.
- Prevent menu keyboard input leaking into gameplay.
- Ensure readable contrast and keyboard navigation.
- Add coastal ambience only when suitable licensed sounds are available.
- Separate ambient/effects/music levels and expose mute/volume controls.
- Register audio, fonts and visual assets in manifests.

## Boundaries
Do not build inventory, minimap, quest journal, social UI or a large HUD before approval. Keep geographic debug tools in development builds. Do not use unlicensed audio or autoplay that violates browser policies.

## Definition of done
A new player can understand controls, pause/resume and change basic graphics settings; the UI is accessible; audio has provenance and can be muted/adjusted.
