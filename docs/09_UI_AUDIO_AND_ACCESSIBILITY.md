# 09 — UI, Audio and Accessibility

## 1. UI principles

The world is the primary interface. Use accessible HTML/CSS overlays for menus and essential information. Keep the HUD small and readable over sand, sky and foliage. Do not make essential settings or information available only as 3D objects or audio.

## 2. Required screens and flows

### Boot/loading
Show Coastal Life branding, current loading stage and progress when measurable. If critical data fails, show a readable error, retry action and diagnostic reference. Do not show a fake percentage when progress cannot be measured.

### Main menu
Provide New Drive, Continue when a valid save exists, Settings, Credits and Quit/return behaviour appropriate to the browser. Continue should be hidden/disabled when no valid save exists.

### In-game HUD
Display only essential driving feedback: speed where available, current activity/checkpoint prompt and a concise control hint. Do not add a complex dashboard or minimap before needed. An optional simple vector route overview can be added when it materially helps navigation.

### Pause menu
Provide Resume, Restart Current Activity when applicable, Settings, Return to Main Menu and a confirmation before discarding unsaved activity state.

### Settings
Required: graphics quality (Low/Medium initially), resolution/render scale where supported, audio controls when audio exists, control help, accessibility/reduced-effects option if expensive effects are used, and Reset Local Save with confirmation. Persist settings locally.

### Activity/discovery feedback
Show activity name, objective/checkpoint state, discovery title and short description, completion feedback and clear next actions. Avoid blocking the game with long text.

### Credits
List project credits and required data/asset attributions. Credits are a release requirement, not optional decoration.

## 3. Responsive layout and input

Target desktop browser first. The canvas should resize with the viewport without distorting aspect or leaking memory. Menus must work with mouse and keyboard. Buttons need visible focus states and meaningful accessible names. The game must not steal keyboard input while a form/control has focus.

Mobile/touch control layout is deferred until a mobile performance and control target is approved. Do not claim mobile support merely because the canvas resizes.

## 4. Audio direction

When licensed resources are available, use restrained coastal ambience (wind, birds, waves) and basic vehicle/effect sounds. Separate ambience, effects/vehicle and music volumes. Respect browser autoplay restrictions. Audio must be optional and non-blocking; essential objectives and warnings require visual equivalents.

## 5. Accessibility

- Maintain readable contrast and legible text at common desktop sizes.
- Use labels and focus indicators for interactive UI.
- Support keyboard navigation for menus/settings.
- Do not communicate state by colour alone.
- Avoid rapid flashing and unnecessary camera shake.
- Offer reduced motion/effects where relevant.
- Provide a way to mute all audio.
- Keep pause, restart and settings available without precise mouse interaction.
- Do not trap keyboard focus in hidden panels.

## 6. UI state boundary

UI components display application/game state and emit user commands. Gameplay owns route, discovery and save truth. UI must not set vehicle velocity, mutate chunk state or directly write save data.

## 7. Acceptance

A new player can start, understand controls, pause, resume, change graphics/audio settings, complete an activity, view discovery feedback and reach credits. Keyboard focus remains usable and the UI stays legible at supported desktop viewport sizes.
