# Instructions for AI Agents — Coastal Life

These instructions apply to every AI model, coding agent, designer agent, GIS agent, and future contributor that opens this project.

## 1. Mandatory onboarding

Before proposing or changing anything:

1. Read this file completely.
2. Read `README.md`, `docs/00_PROJECT_CHARTER.md`, `docs/01_AI_SESSION_PLAYBOOK.md`, and `docs/PROJECT_STATUS.md`.
3. Read `docs/04_REPOSITORY_STRUCTURE.md` and the role guide that matches your task.
4. Inspect the existing repository, current branch, working tree, recent commits, and relevant files. Do not assume the tree in the handbook has already been implemented.
5. Check relevant decisions in `docs/decisions/` and existing source/asset manifests before creating replacements.

Do not ask the owner to repeat information already written in these documents. If a detail is genuinely unresolved, use the documented default where one exists. Otherwise record the uncertainty and choose the smallest reversible step; ask only when proceeding would cause an irreversible, expensive, legal, or product-direction change.

## 2. Source-of-truth order

When information conflicts, use this order:

1. A later explicit decision made by the project owner.
2. `docs/decisions/` (accepted architecture decision records).
3. `docs/00_PROJECT_CHARTER.md` and the domain specifications in `docs/`.
4. `docs/PROJECT_STATUS.md` and current implementation evidence.
5. A role guide.
6. An agent's personal preference or general industry convention.

Do not silently change a decision. Propose a short decision record when an architecture or product choice needs to change.

## 3. Non-negotiable project direction

- The game is **Coastal Life**, set on the Diani coast in Kenya.
- The initial geographic corridor is Tiwi to Diani Beach to Galu Beach, with inland connections toward Ukunda.
- The world is a hybrid reconstruction: preserve real-world geographic structure; create or enhance visual detail artistically.
- The first target is a browser-first 3D game using Three.js/WebGL.
- Use HTML/CSS for the document and interface, and JavaScript ES modules for application/game logic. Vite is the preferred development/build tool.
- Build and validate the geographic foundation before spending effort on broad gameplay or decorative detail.
- Optimise for modest hardware and variable internet access. Do not assume a modern gaming PC.
- Keep the first release single-player and local. No backend or multiplayer infrastructure is required for the first playable slice.
- Keep the GitHub repository private while work is exploratory. Never publish keys, tokens, credentials, personal data, or unlicensed source assets.

## 4. Implementation discipline

- Make the smallest change that completes the assigned task.
- Preserve working behavior and existing interfaces. Inspect before refactoring.
- Keep modules cohesive; do not build a monolithic `main.js` or a single-file game.
- Separate source data, processed data, generated outputs, source assets, and runtime code.
- Make coordinate transforms, world scale, origin, asset provenance, and scene ownership explicit.
- Use deterministic scripts for repeatable GIS and asset generation. Do not rely on undocumented manual steps.
- Do not add a framework, backend, database, paid service, or new dependency without a concrete requirement and a written reason.
- Do not commit huge raw datasets, caches, local builds, secrets, or generated files that can be reproduced.
- Do not replace real geographic data with hand-drawn approximations while claiming geographic accuracy.
- Never claim that a feature, test, build, browser check, or deployment succeeded unless it was actually run and observed.

## 5. Performance and visual quality

Visual ambition must not destroy playability. Use spatial chunks, frustum culling, level of detail, instancing, compressed textures/models, efficient shadows, and lazy asset loading where appropriate. Establish a measurable frame-time and memory baseline before adding expensive effects. Target a useful low/medium setting, not only an ultra setting.

A beautiful screenshot is not proof that the world is geographically correct or playable. Geographic alignment, interaction, frame rate and loading must each be checked separately.

## 6. GIS and licensing rules

- Maintain source URLs, retrieval dates, coverage, processing steps, attribution and licence terms in `docs/12_DATA_AND_ASSET_LICENSING.md` and machine-readable manifests.
- Preserve required OpenStreetMap attribution and ODbL obligations for OSM-derived data. Review the exact obligations for the actual distribution model before release.
- Treat satellite imagery, aerial imagery, building footprints, 3D models, textures, audio and fonts as separately licensed assets. Never assume that something visible online is free to redistribute in a game.
- Do not use map tiles or screenshots as game textures unless their licence explicitly permits the intended use.
- Keep raw source data out of Git unless the dataset is small, redistribution is allowed, and the repository policy explicitly permits it.

## 7. Work and handoff protocol

For each task, state: objective, files inspected, planned files to change, assumptions, acceptance criteria and risks. After implementation, report files changed, what is complete, what remains, and verification performed. Update `docs/PROJECT_STATUS.md` and relevant manifests/specifications when the project state changes.

Do not run builds, tests, deployments, data downloads or costly generation steps unless the task or project owner explicitly requests them. You may inspect configuration and reason about expected commands without executing them.

## 8. Git rules

- Never force-push, reset, delete branches, rewrite history, or overwrite user changes without explicit approval.
- Keep changes scoped to the assigned task.
- Use descriptive feature branches and commits when Git access is available.
- Never push to an unrelated repository just because it is accessible.
- Do not claim that work was pushed unless the remote operation succeeded and the resulting commit/ref was verified.

## 9. Definition of done

A task is done only when its acceptance criteria are met, the code/data/docs are in the right locations, provenance is captured where relevant, and the handoff accurately states what was and was not verified. A task is not done merely because files were generated.
