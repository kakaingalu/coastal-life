# 09 — UI, Audio and Accessibility

## 1. UI principles
The world is the primary interface. Keep HUD small, readable and unobtrusive. Use HTML/CSS overlays for menus rather than making every control a 3D object. Support common desktop browser sizes and keep text legible over bright sand, sky and foliage.

## 2. First UI requirements
- Loading/progress state with useful failure message.
- Basic controls hint.
- Pause/resume control.
- Graphics quality setting (low/medium initially; high only after profiling).
- Audio mute/volume setting when audio exists.
- Development debug-panel toggle.
- Clear reset action during prototype.

Do not build complex maps, inventory, quest journal, minimap or social UI before the game loop requires them.

## 3. Audio direction
When implemented, use subtle coastal wind, birds, waves and location-appropriate ambience plus restrained road/vehicle sound. Register every clip and its licence. Separate ambient/effects/music controls. Use spatial audio only where useful and efficient.

## 4. Accessibility
Provide text labels for controls/settings; do not communicate state by colour alone; keep contrast readable; support keyboard navigation; avoid focus traps; provide reduced-effects option if expensive screen effects are added; avoid rapid flashing; make essential information understandable without audio.

## 5. Acceptance
A new player can start, understand controls, pause and change basic quality settings. UI does not obscure the play area or block canvas access on smaller desktop viewports.
