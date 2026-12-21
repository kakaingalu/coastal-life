# 07 — Art Direction and Asset Pipeline

## 1. Art objective
Create a believable, visually rich Diani coastal environment while retaining a small download and acceptable frame rate on modest hardware. Aim for polished realism through composition, lighting, materials, proportion and curated detail—not maximum polygon count everywhere.

## 2. Visual hierarchy
Build in order: (1) large landforms, coast, road corridors and settlement silhouette; (2) main building masses, beach forms and vegetation clusters; (3) road surface, walls, roofs, windows, shopfronts, fences and large props; (4) materials, decals, signs, road markings, small props and foliage variation; (5) lighting, shadows, sky, water, ambience and selective effects. Do not polish decorative props while road/terrain alignment is wrong.

## 3. Diani visual language
Use locally plausible references and forms: warm sand/earth tones, tropical vegetation, palms, coastal light, weathered concrete/render, timber, appropriate corrugated/tiled roofing, painted shopfronts, road edges and beach access. These are broad art cues, not claims about every building. Reference locations before modelling distinctive structures. Avoid a generic resort-only depiction: represent beach frontage, small businesses, local residential areas, road corridors and inland settlement.

## 4. Asset formats and budgets
- Runtime static models: GLB/GLTF.
- Textures: compressed formats supported by target browser/GPU; retain source textures separately only where permitted.
- Use LODs for repeated or large objects.
- Instance repeated trees, shrubs, rocks, lights and small street objects.
- Prefer modular kits over one enormous combined mesh.
- Establish budgets per category after profiling a representative chunk.
- Use collision proxies; visual meshes are not automatically physics colliders.

## 5. Procedural vs authored content
Procedural generation suits palms, shrubs, generic low-detail buildings and road markings. Authored assets suit recognisable landmarks, key buildings, player vehicle and close-up objects. Procedural output must follow geographic placement and remain varied. Do not create every building as the same box with a different colour.

## 6. Asset provenance
Every model, texture, audio file and font must be recorded in data/manifests/assets.json with stable ID/runtime path, creator/source, URL or purchase/library reference, licence/attribution, modifications, file size/texture dimensions, LOD/collision notes, and whether it is real-world-specific, generic, procedural or placeholder. Verify distribution/modification rights; do not ship random downloads or marketplace previews.

## 7. Blender workflow
Blender may be used for models, retopology, UVs, materials, collision meshes and LODs. Keep large authoring files outside runtime path. Export optimised GLB/GLTF into public/assets/models/; name objects predictably, apply transforms and validate scale.

## 8. Lighting and atmosphere
Use coherent sun/sky and plausible materials. Avoid expensive real-time shadows on every object. Use selective shadows, baked/static lighting where suitable, atmospheric depth and water effects appropriate to target GPU. Day/night and weather are later unless required by first slice.

## 9. Art acceptance
Key assets have correct scale/orientation; materials respond consistently; pivots and collision proxies are sensible; LOD transitions are unobtrusive; repeated assets are varied; assets are compressed and registered; the environment reads as Diani without obscuring geography.
