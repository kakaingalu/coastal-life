# 01 — AI Session Playbook

This is the continuity protocol for every new AI session. It prevents repeated questions, lost decisions, accidental rewrites and conflicting implementations.

## 1. First five minutes
1. Read AGENTS.md and README.md.
2. Read docs/00_PROJECT_CHARTER.md and this playbook.
3. Read docs/PROJECT_STATUS.md and latest accepted ADRs under docs/decisions/.
4. Inspect actual repository: branch, working tree, latest commits, current tree and task-related files.
5. Read relevant domain specification and role guide.
6. Compare the requested task to implementation; do not rebuild something that already exists.

Do not ask the owner to restate project name, location, geographic direction, fidelity approach, chosen rendering stack or build order. These are settled in the handbook.

## 2. Missing information
- If a default is documented, use it.
- If detail is reversible and low-risk, choose the simplest implementation and record the assumption.
- If it affects geographic accuracy, licensing, major architecture, paid services, irreversible data operations or product direction, record the blocker and ask one precise question only when necessary.
- Do not invent missing facts and present them as approved.
- Do not wait for long-term game-design decisions before independent geography work.

## 3. Task execution template
Before coding, prepare a short plan: objective/reason; files/systems inspected; exact files to change; relevant spec/role; assumptions/open decisions; acceptance criteria; risks to behavior, performance, data or licences.

During implementation: stay within scope; keep changes modular; reuse inspected data structures; update docs/manifests when reality changes; label placeholder data.

At handoff report: what changed; files added/modified/deleted; what is now possible; what is not implemented; verification performed/not performed; performance/licence/data concerns; exact next task and dependencies.

## 4. Continuity files
docs/PROJECT_STATUS.md is the human-readable state and must be factual and dated. docs/decisions/ stores accepted architecture/product decisions; create a new ADR rather than silently changing a settled decision. Mark superseded ADRs and link replacements. data/manifests/ stores identity, provenance, CRS, dates, checksums and processing history for geographic inputs/outputs.

## 5. Parallel agents
Parallel work is allowed only where file ownership does not overlap. Suggested streams:
- GIS/data: scripts and data manifests.
- World generation: src/world/ and world build scripts.
- Art: public/assets/ and asset manifest.
- Gameplay: src/gameplay/, src/player/, src/vehicles/, src/physics/.
- UI/audio: src/ui/, src/audio/, src/styles/.
- QA/performance: tests/, profiling notes and performance docs.

Technical lead integrates shared interfaces. Agents must not concurrently redefine coordinate systems, scene ownership, input handling, asset naming or chunk boundaries.

## 6. Small/different AI models
The repository handbook is persistent memory. Give each agent one bounded task with explicit input/output paths and acceptance criteria. Do not ask a model to generate the whole game at once. Small models can handle isolated tasks such as coordinate conversion, road-mesh unit, manifest validator, environment prop, input action, HUD panel or focused bug fix once interfaces are defined.

## 7. Suggested task prompt
"You are working on Coastal Life. First read AGENTS.md, README.md, docs/00_PROJECT_CHARTER.md, docs/01_AI_SESSION_PLAYBOOK.md, docs/PROJECT_STATUS.md, the relevant domain specification and your role guide. Inspect the current code and Git state before editing. Your task is: [one bounded task]. Preserve the agreed Diani hybrid-world direction and existing interfaces. Do not invent product decisions or replace real geography with unlabelled approximations. Implement only required files, update relevant documentation/status, and return the handoff using this playbook. Do not run builds/tests/downloads/deployments unless explicitly requested."

## 8. Valid handoff
A handoff is invalid if it only says "done". It names exact files, describes observable behavior/generated data, states verification actually performed, lists limitations, and identifies the next dependency. Future agents should continue from handoff and repository state without re-asking settled context.
