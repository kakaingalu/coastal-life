# 04 — Intended Repository Structure

This is the target structure as the project grows. It is a design contract, not a claim that every file already exists. Create directories progressively when a milestone needs them; do not generate empty boilerplate for every future subsystem on day one.

```text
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
│   ├── PROJECT_STATUS.md
│   ├── roles/                 # 9 specialist role handoffs
│   └── decisions/             # accepted architecture decision records
├── public/
│   ├── favicon.svg
│   └── assets/
│       ├── models/
│       │   ├── environment/
│       │   ├── buildings/
│       │   ├── landmarks/
│       │   └── vehicles/
│       ├── textures/
│       ├── audio/
│       └── fonts/
├── src/
│   ├── main.js
│   ├── app/                   # lifecycle, loading, error handling
│   ├── core/                  # renderer, scene, camera, input, assets, clock
│   ├── config/                # world, graphics and controls configuration
│   ├── world/                 # chunks, terrain, coast, roads, buildings, props
│   ├── physics/               # one physics world and collider factories
│   ├── player/                # player controller and camera rig
│   ├── vehicles/              # vehicle controller/config/camera
│   ├── gameplay/              # state, world entry, interactions, reset
│   ├── ui/                    # controls, pause, settings, debug panels
│   ├── audio/                 # audio lifecycle and spatial audio
│   └── styles/                # CSS layers and overlays
├── data/
│   ├── README.md
│   ├── raw/                   # ignored originals; normally not committed
│   ├── processed/             # cleaned/clipped/reprojected sources
│   ├── generated/             # reproducible runtime-ready output
│   └── manifests/             # boundary, sources, world and asset manifests
├── scripts/
│   ├── geo/                   # fetch, validate, reproject, clip, generate
│   ├── assets/                # asset validation and manifest generation
│   └── build/                 # generated-world validation
├── tests/
│   ├── unit/
│   ├── integration/
│   └── browser/
└── .github/
    └── workflows/             # add CI only when configured/approved
```

## Directory responsibilities

### Root
- index.html: semantic DOM shell and mount points only.
- package.json: runtime/dev dependencies and documented scripts.
- vite.config.js: browser dev/build config.
- AGENTS.md: mandatory cross-session instructions.
- .gitignore: dependencies, build outputs, raw GIS, caches, secrets and local editor files.

### docs/
All product, architecture, GIS, art, gameplay, QA, legal and role guidance. Update docs when implementation meaningfully changes. PROJECT_STATUS.md distinguishes planned, in progress, complete and blocked work.

### src/
Only runtime JavaScript/CSS. Do not place source datasets or large generated GLB assets here. Keep main.js small and put code in the owning subsystem.

### data/raw/
Downloaded source files in original form. Normally ignored by Git because GIS data can be large and licences may prohibit redistribution. Record exact source URL/date/licence/checksum in manifests.

### data/processed/
Cleaned, clipped and transformed vectors/rasters used by generation scripts. Commit only small, licensed outputs intentionally versioned.

### data/generated/
Derived runtime-ready geometry, chunk metadata and indexes. Outputs should be reproducible. Avoid committing large build artifacts unless deliberately required by release workflow.

### public/assets/
Runtime-ready licensed GLB/GLTF models, textures, audio and fonts. Register every shipped asset in data/manifests/assets.json.

### scripts/
Offline deterministic pipelines with explicit input/output paths, validation/dry-run where practical, and logs that state CRS and units. No browser runtime modules here.

### tests/
Focused tests for coordinate transforms, geometry generation, manifests, chunk boundaries, gameplay state and browser interactions. Add tests with systems; do not create a large framework before a feature needs it.

## File creation rule
Create a folder only when a milestone needs it. A small working repository is better than a large empty scaffold. If implementation uses a different path, update this document and explain why.
