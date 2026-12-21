# Coastal Life — Project Status

**Status date:** 2026-12-21  
**Overall state:** documentation baseline committed; game implementation has not started or been verified in this repository.

## Confirmed direction
- Name: Coastal Life.
- Setting: Diani coast, Kwale County, Kenya.
- Initial named corridor: Tiwi → Diani Beach → Galu Beach; inland reach toward Ukunda.
- Fidelity: hybrid reconstruction — real geographic structure with artistically enhanced visual detail.
- Browser-first 3D game using Three.js/WebGL, HTML/CSS and JavaScript ES modules; Vite preferred.
- Geographic foundation comes before broad gameplay.
- First slice is single-player/local; no backend required.
- Provide low/medium settings for modest hardware.

## Documentation committed
- Mandatory AI agent rules and session continuity protocol.
- Product/game design and first-slice scope.
- Technical architecture, coordinate contract and intended repository structure.
- Geographic specification and GIS pipeline.
- Art/asset pipeline and provenance rules.
- Gameplay, UI/audio, accessibility, performance and QA specifications.
- Milestone roadmap and data/asset licensing policy.
- Nine role guides and role ownership boundaries.
- Three initial architecture decision records.

## Actual repository state at this baseline
- Repository: kakaingalu/coastal-life.
- Default branch: main.
- GitHub currently reports visibility as public. The project owner should change it to private before adding proprietary game code or non-public source material.
- This repository contains documentation only at this stage; no game shell or geographic source output has been verified.

## Not yet implemented or verified
- Exact geographic boundary polygon has not been prepared or approved.
- No geographic sources have been downloaded, clipped or validated.
- No Vite/Three.js application shell exists in this baseline.
- No terrain, coast, road, building, landmark or environment meshes have been generated.
- No gameplay, vehicle, physics, UI or audio systems have been implemented.
- No build, automated test, browser playtest or deployment has been run.

## Next actions
1. Set repository visibility to private.
2. Establish minimal Vite + JavaScript + Three.js shell (M0).
3. Prepare boundary proposal and source coverage/licence inventory (M1).
4. Build and validate the Diani geographic foundation (M2).

## Open decisions and blockers
- Exact boundary polygon and precise first playable test area require owner approval after an overview preview.
- Long-term gameplay loop is not approved. A simple vehicle is the preferred first traversal experiment only.
- Reference landmarks and final art-direction board remain to be selected.

## Update rule
When state changes, update date, move items among planned/in progress/complete/blocked, link commits/artefacts when available, and distinguish inspection from execution. Never mark a milestone complete based only on a plan or code-generation claim.
