# 04 — Intended Repository Structure

This is the target structure, not a claim that every file already exists. Create folders progressively as milestones require them; avoid empty boilerplate.

    coastal-life/
    ├── AGENTS.md
    ├── README.md
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── vite.config.js
    ├── .gitignore
    ├── .gitattributes
    ├── docs/
    │   ├── 00_PROJECT_CHARTER.md
    │   ├── 01_AI_SESSION_PLAYBOOK.md
    │   ├── 02_PRODUCT_AND_GAME_DESIGN.md
    │   ├── 03_TECHNICAL_ARCHITECTURE.md
    │   ├── 04_REPOSITORY_STRUCTURE.md
    │   ├── 05_WORLD_GEOGRAPHY_SPEC.md
    │   ├── 06_GEO_DATA_PIPELINE.md
    │   ├── 07_ART_AND_ASSET_PIPELINE.md
    │   ├── 08_GAMEPLAY_SYSTEMS.md
    │   ├── 09_UI_AUDIO_AND_ACCESSIBILITY.md
    │   ├── 10_PERFORMANCE_AND_QA.md
    │   ├── 11_ROADMAP_AND_ACCEPTANCE.md
    │   ├── 12_DATA_AND_ASSET_LICENSING.md
    │   ├── 13_GAMEPLAY_EXPERIENCE_AND_CONTENT.md
    │   ├── 14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md
    │   ├── 15_TEST_PLAN_AND_ACCEPTANCE_MATRIX.md
    │   ├── 16_RELEASE_OPERATIONS_AND_SECURITY.md
    │   ├── PROJECT_STATUS.md
    │   ├── decisions/
    │   └── roles/
    ├── public/
    │   ├── favicon.svg
    │   └── assets/
    │       ├── models/environment/
    │       ├── models/buildings/
    │       ├── models/landmarks/
    │       ├── models/vehicles/
    │       ├── textures/
    │       ├── audio/
    │       └── fonts/
    ├── src/
    │   ├── main.js
    │   ├── app/
    │   ├── core/
    │   ├── config/
    │   ├── world/
    │   ├── physics/
    │   ├── player/
    │   ├── vehicles/
    │   ├── gameplay/
    │   │   ├── activities/
    │   │   ├── discovery/
    │   │   └── save/
    │   ├── ui/
    │   ├── audio/
    │   └── styles/
    ├── data/
    │   ├── README.md
    │   ├── raw/              # ignored originals; normally not committed
    │   ├── processed/
    │   ├── generated/
    │   └── manifests/
    ├── scripts/
    │   ├── geo/
    │   ├── assets/
    │   └── build/
    ├── tests/
    │   ├── unit/
    │   ├── integration/
    │   ├── browser/
    │   └── fixtures/
    └── .github/
        └── workflows/

## Directory responsibilities

### Root
index.html is the semantic document and application mount point. package.json defines dependencies and scripts; package-lock.json locks dependency resolution. vite.config.js defines the browser build. .gitignore excludes dependencies, build output, local secrets, caches and restricted/raw GIS data.

### docs/
The product, architecture, geography, GIS, art, gameplay, UI, QA, licensing, release and role source of truth. Keep status factual and update it when implementation changes.

### src/
Runtime JavaScript and CSS only. Do not put raw GIS files or authoring project files in src/. Keep main.js small and delegate by subsystem.

### data/raw/
Original acquired source data. Normally ignored by Git because it may be large or restricted. Preserve original filenames and record provenance/checksums in manifests.

### data/processed/
Clipped, cleaned, transformed data used by generation scripts. Keep reproducible processing steps.

### data/generated/
Runtime-ready world/chunk files and derived indexes. Store only approved generated outputs; do not commit large redundant builds.

### public/assets/
Runtime-ready, licensed models, textures, audio and fonts. Register every shipped item in data/manifests/assets.json.

### scripts/
Offline GIS/asset/build validation. Scripts must state inputs, outputs, CRS and units, fail clearly and avoid undocumented manual steps.

### tests/
Unit tests for transforms/configuration/state; integration tests for world loading and activities; browser tests for user flows; fixtures small and synthetic or openly licensed.

## Runtime file ownership

- app/main owns app startup and disposal.
- core owns global renderer, update loop, input manager and asset registry.
- world owns chunk instances and scene layers.
- physics owns the single physics world.
- vehicle/player owns controller state, not DOM or world-source files.
- gameplay owns activity and save state.
- UI owns DOM and accessibility state, not simulation state.
- audio owns audio resources and volume routing.

These boundaries are defined in detail in docs/14_RUNTIME_CONTRACTS_AND_DATA_SCHEMAS.md.

## File creation rule

Create a folder only when a milestone needs it. A small functioning repository is better than an empty scaffold. If implementation chooses a different path, update this document and explain the reason.
