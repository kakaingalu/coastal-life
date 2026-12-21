# 11 — Roadmap and Milestone Acceptance

The project is geography-first. Every milestone must produce an observable result. The milestones below distinguish the first geographic preview from a complete first public game MVP.

## M0 — Repository and browser shell

**Deliver:** Vite + JavaScript + Three.js shell; one application lifecycle/render loop; loading/error UI; package scripts and lockfile; safe public-repository rules.

**Accept when:** a clean checkout installs, starts and builds the blank 3D shell; no unnecessary backend/framework is introduced; no secrets are present.

## M1 — Geographic boundary and source inventory

**Deliver:** proposed boundary GeoJSON; labelled overview of Tiwi, Diani Beach, Galu Beach and Ukunda; area/coverage summary; source/licence register; known gaps.

**Accept when:** owner approves the exact boundary and the source coverage/licence review is documented. Do not mass-download before approval.

## M2 — Diani geographic foundation

**Deliver:** cleaned road/junction layers; building footprints where available; coastline/water; DEM terrain; central coordinate transform/origin; first chunk metadata and manifests; overhead and 3D previews.

**Accept when:** layers align in metric space; CRS/scale/origin are recorded; geometry is valid; output can be compared with source; gaps are reported.

## M3 — First environment slice

**Deliver:** one selected road/coast/settlement slice; road mesh and junctions; representative buildings/landmark assets; tropical vegetation/street props; lighting/material pass; chunk loading and debug.

**Accept when:** slice is coherent, aligned and free of obvious seams/gaps; major objects have suitable collision where needed.

## M4 — Playable traversal prototype

**Deliver:** one arcade-style vehicle; camera rig; keyboard input; basic collision/reset; pause and controls overlays; local single-player flow.

**Accept when:** player can traverse the selected route with usable handling/camera/scale, reliable collision/reset and no online service.

## M5 — Visual and performance polish

**Deliver:** LODs/instancing; texture/model optimisation; Low/Medium settings; performance report; improved lighting/materials and licensed selected ambience.

**Accept when:** measured performance meets the provisional goal or exceptions are documented and the playable area is reduced/tuned.

## M6 — Internal browser preview

**Deliver:** static preview build; controlled feedback instructions; versioned build identifier; licence/attribution review for preview assets.

**Accept when:** hosted preview loads, client bundle has no secrets, feedback can be collected and known limitations are stated. This is not automatically the public MVP release.

## M7 — Complete player journey

**Deliver:** title/main menu; New Drive and Continue; robust loading/error states; pause/resume; settings; credits; safe spawn and recovery; versioned local save for settings and progress.

**Accept when:** the whole player journey works from fresh browser storage and from an existing valid save; corrupted or unavailable storage does not prevent play.

## M8 — Discovery and activity loop

**Deliver:** data-driven discovery points; route/checkpoint activity definitions; activity selection/start/retry/completion; discovery feedback; local progress updates.

**Accept when:** the included route and discovery activities can be completed and repeated; progress saves; all real-world claims and location references are verified.

## M9 — Public MVP candidate

**Deliver:** scoped final environment and content; UI/accessibility pass; audio if licensed; performance and browser QA report; complete attribution/credits; release notes; reproducible static build and rollback plan.

**Accept when:** every gate in docs/15 and docs/16 passes, or every accepted limitation is explicitly listed and approved by the owner.

## M10 — Public MVP release

**Deliver:** owner-approved public URL/release tag; public release notes; verified static deployment; feedback channel; known limitations and support path.

**Accept when:** the production URL is tested after deployment, attribution is visible, no secret or restricted source asset is shipped, and a prior release can be restored.

## Later possibilities — not MVP commitments

On-foot exploration, pedestrian/NPC activity, traffic, business interactions, deliveries, racing/time trials, vehicle customisation, day/night, weather, larger Tiwi–Diani–Galu coverage, mobile controls, desktop packaging, multiplayer and cloud saves each require separate scope, value justification and acceptance criteria.

## Dependency rule

Do not start activity content before the world and traversal interfaces are stable. Do not polish assets for a location before its geography is validated. Do not declare public release complete because an internal preview is online.
