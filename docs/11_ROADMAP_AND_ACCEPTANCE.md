# 11 — Roadmap and Milestone Acceptance

The roadmap is deliberately geography-first. Each milestone produces a visible, reviewable result and should not be skipped because a later feature seems more exciting.

## M0 — Repository and browser shell
**Purpose:** create a clean, reproducible web project.
Deliver: private GitHub repository; Vite + JavaScript + Three.js shell; central app boot/renderer lifecycle; basic loading/error UI; setup commands and dependency versions; .gitignore for dependencies, builds, secrets and raw GIS data.
Accept when a clean checkout installs and starts the blank 3D shell, one renderer/loop exists, and no unnecessary backend/framework is introduced.

## M1 — Geographic boundary and source inventory
**Purpose:** define exactly which Diani area is reconstructed.
Deliver: proposed boundary GeoJSON; labelled map showing Tiwi, Diani Beach, Galu Beach, Ukunda; area/coverage summary; source/licence register; known gaps/inferred features.
Accept when owner approves boundary and source coverage/licences are understood.

## M2 — Diani geographic foundation
**Purpose:** produce correctly scaled base world.
Deliver: cleaned roads/junctions; footprints/attributes where available; coastline/water; DEM terrain; central transform and origin; first chunk metadata and manifest; overhead and 3D debug previews.
Accept when layers align in metric space, CRS/scale are recorded, output is comparable to source, and gaps are reported.

## M3 — First environment slice
**Purpose:** prove geographic data becomes a convincing game environment.
Deliver: selected road/coast/settlement slice; road mesh and junctions; representative buildings/landmark assets; tropical vegetation/street props; lighting/material pass; chunk loading/debug.
Accept when coherent and locally plausible, aligned, and free of obvious seams/gaps.

## M4 — Playable traversal prototype
**Purpose:** test movement/world scale.
Deliver: one simple vehicle or owner-approved traversal controller; camera rig; basic collision/reset; pause/settings/controls overlays; local single-player flow.
Accept when player traverses route with usable controls/camera/scale, reliable collision/reset and no online service.

## M5 — Visual and performance polish
**Purpose:** improve slice using measured bottlenecks/review.
Deliver: LODs/instancing; texture/model optimisation; quality controls; performance report; art/lighting improvements and selected soundscape.
Accept when low/medium paths work on documented test machine/browser without geography errors or unacceptable frame-time spikes.

## M6 — Browser preview release
**Purpose:** share controlled browser build for feedback.
Deliver: production static bundle; hosting configuration (Cloudflare Pages preferred); versioned release notes; data/asset licence review; feedback plan.
Accept when hosted URL loads, client bundle has no secrets, shipped assets/data are cleared, and limitations are stated honestly.

## Later milestones
Larger world, on-foot player, NPCs, missions, economy, traffic, weather, day/night, desktop packaging, controller support and online features require separate prioritisation and acceptance. None is automatically approved by this roadmap.
