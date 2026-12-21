# Coastal Life

A geographically grounded, web-first 3D life and exploration game set along the Diani coast of Kenya.

This repository begins with the project's authoritative documentation and AI handoff system. The game itself has not yet been implemented.

## Start here

1. Read [AGENTS.md](AGENTS.md) before making any change.
2. Read the [AI Session Playbook](docs/01_AI_SESSION_PLAYBOOK.md).
3. Read the [Project Charter](docs/00_PROJECT_CHARTER.md).
4. Choose the relevant specialist guide in [docs/roles](docs/roles/README.md).
5. Check [Project Status](docs/PROJECT_STATUS.md) and [Roadmap and Acceptance](docs/11_ROADMAP_AND_ACCEPTANCE.md).

## Project direction

- **Working title:** Coastal Life
- **Setting:** Diani coast, Kwale County, Kenya
- **Geographic scope:** Coast-wide study area from Tiwi through Diani to Galu, with inland connections toward Ukunda. The final boundary must be validated before data extraction.
- **Geographic fidelity:** Hybrid — retain real road alignments, junctions, coastline and selected landmarks; reconstruct and enhance building appearance and environmental detail.
- **Initial platform:** Browser-first 3D experience.
- **Initial rendering stack:** Three.js, JavaScript modules, HTML/CSS for the application shell and interface.
- **Initial development priority:** Establish and verify the geographic foundation before expanding gameplay.
- **Budget constraint:** Prefer free/open-source tools, legally usable assets, small reproducible data extracts and incremental delivery.

## Documentation map

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Mandatory instructions for every AI coding agent |
| [Project Charter](docs/00_PROJECT_CHARTER.md) | Product purpose, scope and settled constraints |
| [AI Session Playbook](docs/01_AI_SESSION_PLAYBOOK.md) | How to start, continue, hand off and report work |
| [Product and Game Design](docs/02_PRODUCT_AND_GAME_DESIGN.md) | Player experience and product principles |
| [Technical Architecture](docs/03_TECHNICAL_ARCHITECTURE.md) | Runtime, modules and system boundaries |
| [Repository Structure](docs/04_REPOSITORY_STRUCTURE.md) | Canonical intended source tree |
| [World Geography](docs/05_WORLD_GEOGRAPHY_SPEC.md) | Geographic scope, coordinates and accuracy targets |
| [Geo Data Pipeline](docs/06_GEO_DATA_PIPELINE.md) | Source data, processing and validation |
| [Art and Asset Pipeline](docs/07_ART_AND_ASSET_PIPELINE.md) | Visual standards, modelling and asset integration |
| [Gameplay Systems](docs/08_GAMEPLAY_SYSTEMS.md) | Player, vehicle, world interaction and progression |
| [UI, Audio and Accessibility](docs/09_UI_AUDIO_AND_ACCESSIBILITY.md) | Interface, sound and usability |
| [Performance and QA](docs/10_PERFORMANCE_AND_QA.md) | Performance budgets and quality gates |
| [Roadmap and Acceptance](docs/11_ROADMAP_AND_ACCEPTANCE.md) | Milestones and completion criteria |
| [Data and Asset Licensing](docs/12_DATA_AND_ASSET_LICENSING.md) | Provenance, licence records and compliance |
| [Architecture decisions](docs/decisions/) | Recorded technical decisions |
| [Role guides](docs/roles/) | Specialist responsibilities and handoffs |
| [Project Status](docs/PROJECT_STATUS.md) | Current state and next verified work |

## Important boundary

The documentation describes the intended architecture and target file structure. A folder or module listed in the structure document is a planned location until it actually exists in the repository. Do not claim that a feature, dataset, asset or system is implemented unless it is present and verified.

## First implementation milestone

**Diani Geographic Foundation:** establish a browser project shell, define and validate the study boundary, acquire a small legally usable geographic extract, generate a first terrain/road/building preview, and compare it against authoritative reference data. Do not begin by building a large open world or adding many gameplay systems.

## Working principles

- Inspect the repository before editing.
- Preserve existing working code.
- Implement one verifiable milestone at a time.
- Keep geographic source data, processed data and runtime assets separate.
- Record dataset and asset provenance and licence obligations.
- Keep large source datasets out of Git; commit scripts, manifests and small derived samples only.
- Do not add secrets, credentials or unlicensed copyrighted assets.
- Do not silently change established architecture or product decisions.
- Report changed files, verification performed, known limitations and the next exact task.
