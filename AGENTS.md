# Instructions for AI Agents — Coastal Life

These instructions apply to every AI model, coding agent, designer, GIS agent, and contributor working in this repository.

## 1. Mandatory onboarding

Before proposing or changing anything:

1. Read this file completely.
2. Read README.md, docs/00_PROJECT_CHARTER.md, docs/01_AI_SESSION_PLAYBOOK.md and docs/PROJECT_STATUS.md.
3. Read docs/04_REPOSITORY_STRUCTURE.md and the role guide matching your task.
4. Inspect the actual repository, branch, working tree, recent commits and relevant files. Never assume a planned folder or feature already exists.
5. Check relevant decisions in docs/decisions/ and existing manifests before creating replacements.

Do not ask the owner to repeat information already documented. Use a documented default where one exists. For reversible low-risk details, choose the simplest option and record the assumption. Ask only before an irreversible, expensive, legal, security-sensitive or major product-direction decision.

## 2. Source-of-truth order

When information conflicts, use this order:

1. A later explicit decision made by the project owner.
2. Accepted decision records in docs/decisions/.
3. docs/00_PROJECT_CHARTER.md and the relevant domain specifications.
4. docs/PROJECT_STATUS.md and verified implementation evidence.
5. Role guides.
6. An agent's preference or general convention.

Do not silently override an accepted decision. Record a proposed change and its trade-offs.

## 3. Non-negotiable project direction

- The game is Coastal Life, set on the Diani coast in Kwale County, Kenya.
- The geographic study corridor runs Tiwi → Diani Beach → Galu Beach, with inland connections toward Ukunda.
- Use a hybrid reconstruction: preserve real geographic structure and enhance visual detail artistically.
- The initial platform is a browser-first 3D game using Three.js/WebGL, JavaScript ES modules, HTML/CSS and Vite.
- Establish and validate the geographic foundation before broad content production.
- Optimise for modest hardware and variable internet access.
- The first game release is single-player and client-side. No backend, accounts or multiplayer are required.
- The recommended product baseline is a small coastal driving and discovery game: free drive, a small number of guided routes and landmark discovery. See docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md. Treat this as the working recommendation; do not expand it into a large life simulator without an owner decision.
- The vehicle prototype validates scale and traversal; it does not authorise racing systems, traffic AI or complex vehicle simulation.

## 4. Public repository and safe contribution

The project owner has chosen to keep kakaingalu/coastal-life public because this is a public-purpose project. Do not tell the owner to make it private and do not change repository visibility.

Public repository rules:
- Never commit API keys, tokens, passwords, private keys, personal data, credentials or machine-specific secrets.
- Never commit raw datasets, imagery, models, audio or fonts unless redistribution is permitted and the repository policy intentionally allows it.
- Public source code and documentation must not expose restricted source material or private information.
- Keep original large GIS datasets in ignored data/raw/ unless redistribution is clearly permitted.
- Record source, version, retrieval date, licence, attribution and processing lineage.
- If a proposed contribution needs confidential material, keep that material outside the public repository and ask the owner to approve a safe workflow. Do not change repository visibility yourself.

## 5. Implementation discipline

- Make the smallest change that completes the assigned milestone.
- Preserve working behaviour and existing interfaces. Inspect before refactoring.
- Keep modules cohesive; avoid monolithic main.js files.
- Separate source data, processed data, generated outputs, authoring assets and runtime assets.
- Make coordinate transforms, world scale, origin, chunk IDs, scene ownership and asset provenance explicit.
- Use deterministic scripts for repeatable GIS and asset generation.
- Do not add a framework, backend, database, paid service or dependency without a concrete requirement and written reason.
- Do not commit huge raw datasets, caches, local builds, secrets or reproducible generated output without a reason.
- Never replace real geographic data with hand-drawn approximations while claiming geographic accuracy.
- Never claim a feature, test, build, browser check or deployment succeeded unless it was actually run and observed.

## 6. Performance and visual quality

Visual ambition must not destroy playability. Use spatial chunks, frustum culling, LODs, instancing, compressed textures/models, efficient shadows and lazy loading where appropriate. Measure before adding expensive effects. Maintain a useful low graphics setting; do not optimise only for a high-end gaming PC.

A screenshot does not prove geographic accuracy, interaction reliability or performance. Verify each separately.

## 7. GIS and licensing rules

- Maintain source URLs, retrieval dates, coverage, processing steps, attribution and licence terms in docs/12_DATA_AND_ASSET_LICENSING.md and machine-readable manifests.
- Preserve required OpenStreetMap attribution and ODbL obligations. Review the actual obligations for the actual distribution model.
- Treat satellite/aerial imagery, building footprints, 3D models, textures, audio and fonts as separately licensed.
- Never assume that material visible online is free to redistribute in a game.
- Do not use map tiles or screenshots as game textures unless their licence permits that exact use.
- Do not identify private people or reproduce private property interiors/details without appropriate authority.

## 8. Work and handoff protocol

Before work, state the objective, files inspected, planned changes, assumptions, acceptance criteria and risks. After work, report exact files changed, completed behaviour, remaining work and verification performed. Update docs/PROJECT_STATUS.md and the relevant manifest/specification when project state changes.

Do not run builds, tests, deployments, downloads or costly generation unless the task or owner explicitly requests them. When verification is requested, report exact commands, environment and observed result.

## 9. Git rules

- Never force-push, reset, delete branches, rewrite history or overwrite user changes without explicit approval.
- Keep changes scoped to the assigned task.
- Use descriptive branches and commits.
- Never push to an unrelated repository because it is accessible.
- Do not claim work was pushed unless the remote operation succeeded and the resulting commit/ref was verified.

## 10. Definition of done

A task is done only when acceptance criteria are met, code/data/docs are in the correct locations, provenance is captured where relevant, and the handoff states what was and was not verified. File generation alone is not completion.
