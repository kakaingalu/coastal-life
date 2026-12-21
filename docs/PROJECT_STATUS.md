# Coastal Life — Project Status

**Status date:** 2026-12-21  
**Overall state:** project handbook and expanded implementation specification are prepared; game implementation has not started or been verified in this repository.

## Confirmed project facts

- Repository: kakaingalu/coastal-life.
- Default branch: main.
- Repository visibility: public, as explicitly chosen by the project owner for this public-purpose project. Do not change visibility or tell agents to make it private.
- Setting: Diani coast, Kwale County, Kenya.
- Geographic study corridor: Tiwi → Diani Beach → Galu Beach, with inland connections toward Ukunda.
- Fidelity: hybrid reconstruction — preserve real geography and enhance visual detail.
- Platform: browser-first 3D using Three.js/WebGL, HTML/CSS, JavaScript ES modules and Vite.
- Initial game recommendation: single-player coastal driving and discovery, with free drive, a small set of guided routes and landmark discovery.
- Initial release: client-side/local; no account, backend or multiplayer.
- Performance: Low/Medium settings; provisional goal is stable 30 FPS at 720p Low on the reference machine, to be measured rather than assumed.

## Documentation baseline

The handbook covers project charter, session continuity, product design, architecture, repository structure, geography, GIS processing, art/assets, gameplay, UI/audio/accessibility, QA, roadmap, licensing, role guides and architecture decisions.

The expanded app specification adds:
- Recommended player loop and first-release content boundary.
- Runtime module ownership, APIs, events and data/save schemas.
- Test plan and pass/fail acceptance matrix.
- Release operations, static hosting, security, privacy and rollback requirements.
- Explicit distinction between internal preview and public MVP release.

## Actual implementation status

At this status update, the repository baseline contains documentation and project metadata only. No Vite/Three.js app shell, production source modules, geographic extract, runtime assets, gameplay system, automated tests or deployment has been verified. Check the current tree before assuming this remains true after later commits.

## Completed documentation work

- Corrected public repository guidance so agents do not request a private repository.
- Replaced inconsistent privacy statements in the core handoff docs.
- Defined a practical first-release recommendation without committing to large-simulation features.
- Added detailed gameplay/content, runtime-contract, testing and release/security specifications.
- Extended the roadmap from a geographic preview to a complete public MVP.

## Not yet implemented or approved

- Exact geographic boundary polygon and precise first playable test area.
- Geographic sources downloaded, clipped, licensed and validated.
- Vite/Three.js application shell.
- Terrain, coast, road, building, landmark and environment meshes.
- Vehicle, physics/collision, UI, audio, discovery, activities and local saves.
- Automated tests, browser playtest, performance measurements and deployment.
- Exact landmarks/routes and final art-direction reference board.
- Final owner ratification of the recommended driving-and-discovery content scope.

## Next exact work

1. Create the minimal Vite + JavaScript + Three.js shell (M0).
2. In parallel, prepare the proposed boundary and source/licence coverage inventory (M1); do not begin large acquisition until the owner approves the boundary.
3. Publish the runtime module skeleton and shared contracts before parallel implementation.
4. Build one geographically validated environment chunk, then add vehicle traversal.
5. Complete the player journey, discovery/activity loop and local save before public MVP QA.

## Status discipline

When state changes, update the date and move work among planned, in progress, complete and blocked. Link commit/artefact evidence where available. Distinguish document completion from implemented code, source-data acquisition, test execution and deployment. Never mark a milestone complete based on a plan or a code-generation claim alone.
