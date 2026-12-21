# Coastal Life

A geographically grounded, browser-first 3D coastal driving and discovery game set on the Diani coast of Kenya.

The repository currently contains the project handbook and AI handoff system. Do not assume the game has been implemented: check docs/PROJECT_STATUS.md and inspect the source tree.

## Start here

1. Read AGENTS.md before making any change.
2. Read the [AI Session Playbook](docs/01_AI_SESSION_PLAYBOOK.md).
3. Read the [Project Charter](docs/00_PROJECT_CHARTER.md).
4. Read the [Product and Game Design](docs/02_PRODUCT_AND_GAME_DESIGN.md).
5. Read the [Recommended Game Experience](docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md).
6. Read the [Runtime Contracts](docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md).
7. Choose the relevant guide in [docs/roles](docs/roles/README.md).
8. Check [Project Status](docs/PROJECT_STATUS.md), [Roadmap](docs/11_ROADMAP_AND_ACCEPTANCE.md) and the acceptance matrix in docs/15_TEST_PLAN_AND_ACCEPTANCE_MATRIX.md.

## Product direction

- **Working title:** Coastal Life
- **Setting:** Diani coast, Kwale County, Kenya.
- **Geographic scope:** a study corridor from Tiwi through Diani Beach to Galu Beach, with inland connections toward Ukunda. The exact game boundary is not yet approved.
- **World fidelity:** hybrid. Preserve real roads, coastline, settlement layout and selected landmarks; artistically reconstruct buildings and scenery.
- **Recommended first release:** a single-player coastal driving and discovery experience with free drive, a small set of guided routes and landmark discovery. It is not a full economic/life simulation.
- **Platform:** browser-first 3D experience.
- **Runtime:** HTML/CSS, JavaScript ES modules, Vite and Three.js/WebGL.
- **Geographic processing:** reproducible offline Python GIS scripts.
- **Hosting direction:** static hosting; Cloudflare Pages is the preferred option when the build is ready.
- **Budget:** prioritise free/open-source tools, legally usable assets, small extracts and incremental delivery.

## Documentation map

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Mandatory instructions for every AI coding agent |
| [Project Charter](docs/00_PROJECT_CHARTER.md) | Purpose, scope and settled constraints |
| [AI Session Playbook](docs/01_AI_SESSION_PLAYBOOK.md) | Session continuity, execution and handoff |
| [Product and Game Design](docs/02_PRODUCT_AND_GAME_DESIGN.md) | Product principles and release scope |
| [Technical Architecture](docs/03_TECHNICAL_ARCHITECTURE.md) | Runtime, module ownership and lifecycle |
| [Repository Structure](docs/04_REPOSITORY_STRUCTURE.md) | Intended source tree |
| [World Geography](docs/05_WORLD_GEOGRAPHY_SPEC.md) | Geographic scope, coordinates and accuracy |
| [GIS Pipeline](docs/06_GEO_DATA_PIPELINE.md) | Sources, processing and validation |
| [Art and Asset Pipeline](docs/07_ART_AND_ASSET_PIPELINE.md) | Art direction, modelling and asset provenance |
| [Gameplay Systems](docs/08_GAMEPLAY_SYSTEMS.md) | Movement, state, interaction and progression boundaries |
| [UI, Audio and Accessibility](docs/09_UI_AUDIO_AND_ACCESSIBILITY.md) | Interface, sound and usability |
| [Performance and QA](docs/10_PERFORMANCE_AND_QA.md) | Performance and quality requirements |
| [Roadmap and Acceptance](docs/11_ROADMAP_AND_ACCEPTANCE.md) | Milestones and completion criteria |
| [Data and Asset Licensing](docs/12_DATA_AND_ASSET_LICENSING.md) | Provenance, licences and attribution |
| [Gameplay Experience and Content](docs/13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md) | Recommended player loop, modes and content plan |
| [Runtime Contracts and Data Schemas](docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md) | Shared APIs, manifests, events and save formats |
| [Test Plan and Acceptance Matrix](docs/15_TEST_PLAN_AND_ACCEPTANCE_MATRIX.md) | What to test and what constitutes pass/fail |
| [Release Operations and Security](docs/16_RELEASE_OPERATIONS_AND_SECURITY.md) | Build, hosting, versioning, privacy and release |
| [Project Status](docs/PROJECT_STATUS.md) | Verified state and exact next tasks |
| [Architecture decisions](docs/decisions/) | Accepted technical decisions |
| [Role guides](docs/roles/) | Specialist ownership and handoffs |

## Important boundary

The documentation describes intended architecture and target file structure. A listed directory or module is planned until it exists in the repository. Do not claim that a feature, dataset, asset, test or deployment is implemented unless it is present and verified.

## First implementation milestone

**M0 — Browser and tooling foundation:** establish a minimal Vite + JavaScript + Three.js application shell, one lifecycle, one render loop, loading/error UI and documented scripts. In parallel, prepare but do not mass-download the proposed geographic boundary and source inventory. The owner must approve the boundary before large acquisition.

## Working principles

- Inspect the repository before editing.
- Preserve existing working code.
- Implement one verifiable milestone at a time.
- Keep source data, processed data and runtime assets separate.
- Record data and asset provenance and licence obligations.
- Keep large source datasets out of Git unless redistribution and storage are explicitly approved.
- Never commit secrets or unlicensed material.
- Do not silently change product or architecture decisions.
- Report changed files, verification performed, known limitations and the next exact task.
