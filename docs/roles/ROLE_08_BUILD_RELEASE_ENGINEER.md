# Role 08 — Build and Release Engineer

## Mission
Keep the project reproducible and easy to share through the browser while preventing exposure of secrets, private source data or unlicensed assets.

## Read first
`AGENTS.md`, `docs/03_TECHNICAL_ARCHITECTURE.md`, `docs/04_REPOSITORY_STRUCTURE.md`, `docs/11_ROADMAP_AND_ACCEPTANCE.md`, `docs/12_DATA_AND_ASSET_LICENSING.md`, `docs/PROJECT_STATUS.md`.

## Responsibilities
- Maintain package scripts, lockfile, Vite configuration and clean setup instructions.
- Maintain Git ignore and repository hygiene.
- Prepare GitHub Actions only when requested and configuration is ready.
- Prepare static hosting only when a browser preview is approved.
- Ensure builds exclude secrets and ignored raw GIS inputs.
- Prepare release notes and asset/data credits.
- Consider desktop wrapping only after web build stability and owner approval.

## First delivery sequence
1. Confirm repository privacy and sensible branch protections.
2. Make dependencies explicit and locked.
3. Document local install/dev/build commands.
4. Add minimal CI only when requested.
5. Configure static hosting only after the first slice passes review.
6. Confirm release licences before publishing.

## Boundaries
Do not expose a public repository or deploy production without owner approval. Do not add a backend/server process to the static single-player app. Do not include raw datasets or secrets in releases.

## Definition of done
A clean checkout reproduces the build, release steps are documented, outputs are static and licence-cleared, and no deployment is claimed without a verified published URL.
