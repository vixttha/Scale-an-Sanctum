# Mechanical asset planning — MP-01 through MP-20

Status: owner-approved and frozen planning standards. All are unimplemented and technically unqualified. Preserve Revision 2 and the original overall concept board. The rules below govern future asset production, not new gameplay features.

## Terrain and rendering

| ID | Frozen standard | Verification intent |
|---|---|---|
| MP-01 | 64 × 32 reference surface footprint, 2:1 projection, fixed orientation, centered surface origin; nearest-neighbor terrain baseline. | Correct footprint, seams, origin and zoom behavior. |
| MP-02 | Logical square world grid and elevation independent of pixels/rendering. | Round-trip coordinate and placement consistency. |
| MP-03 | Four logical edges and corners, explicit compatible material transitions and variants. | No seams, holes, incompatible edge/corner pairs. |
| MP-04 | Discrete heightfield, 16 px visual increment per level; explicit slopes and cliff faces; traversal determined by capabilities. | Equal height adjacency, ramp continuity, cliff occlusion and foundation compatibility. |
| MP-05 | Modular water surfaces and elevation visuals, separate from authoritative water simulation. | Shoreline continuity, bends, junctions, waterfalls and surface effects; rendering cannot create resources. |
| MP-06 | Independent vegetation modules, seeded ecology-aware placement, actual resource identities for simulated vegetation; decorative objects need not be individually simulated. | Reproducible placement, suitable ground, valid footprint, respect resource state and clearings. |
| MP-07 | Layered rendering, spatial depth sorting, separate screen-space UI. | Correct occlusion for objects, different heights and multi-tile entities. |
| MP-08 | Standardized ground, depth, attachment, interaction, animation, effect and shadow anchors where applicable. | Compatible parts align during motion and across variants. |
| MP-09 | Hybrid artistic and deterministic production, original references and repeatable processing. | Stable masks, atlas assembly, metadata and reproducible transformations. |
| MP-10 | Technical checks plus artistic acceptance; provenance and rights mandatory. | No unresolved critical defects or unsupported acceptance claims. |

Projection reference (screen origin omitted): X = 32(x − y); Y = 16(x + y) − 16z, where x,y are logical grid coordinates and z is an integer elevation level. This does not define full traversal, physics or runtime coordinate rounding. Initial heightfield excludes arbitrary overlapping traversable floors, tunnels and overhangs unless separately approved.

Terrain surfaces: grass, dirt, stone, moss, sand, water, mud, snow, ash are candidate examples. Variants share footprint and boundary rules. Interior, straight edges, inner/outer corners, narrow links, junctions, isolated patches and blends are required when applicable. A binary four-edge mask has 16 signatures before corners; not every material needs a direct transition into every other. Visual material does not determine fertility, movement, moisture or resources.

Vegetation categories: trees, ferns, cycads, grasses, bushes, fallen logs, roots, moss and flowers. Actual placement follows ecology and simulation constraints rather than arbitrary decorative generation. Water visuals include shallow/deep surfaces, shores, river bends/junctions and waterfalls; no water simulation is implemented here.

Rendering intent: base terrain; water; surface details; grounded shadows; spatially sorted world objects; local effects/atmosphere; screen-space interface. This is not an unconditional fixed Z order for all objects. Ground anchors alone may fail for multi-tile structures, tall trees, large dinosaurs or elevation; test and adapt without changing frozen intent. Pixel art and illustrated sprites may need separate filtering; validate at supported zoom.

## Remaining asset families

| ID | Frozen standard | Verification intent |
|---|---|---|
| MP-11 | Modular human sprites: compatible body families, head/hair, torso, limbs, clothing, equipment, condition and elemental overlays; four diagonal directions initially. | Attachment alignment, readable roles, age/body variations, consistent animation. |
| MP-12 | Species-compatible dinosaur anatomy, not a universal body template. Body/head/limbs/neck/tail/horns/crests/armor/skin/feathers/equipment and effects only where anatomically valid. | Correct limb count, anatomy, silhouettes, compatible growth and attachments. |
| MP-13 | Visual inheritance reflects simulation; distinguish inherited, developmental, acquired, equipped, environmental, elemental and behavioral appearance. | Correct state mapping, temporary effects not treated as genetic traits. |
| MP-14 | Hybrid 2D animation: frame sequences, cutout, overlays and procedural motion as appropriate. Family/direction/anchor/action-marker compatibility; simulation outcomes independent of visuals. | Pose continuity, weight, movement, attachment integrity, headless operation. |
| MP-15 | Modular construction: foundations, floors, walls, corners, roofs, entrances, fences, gates, furniture and decorations with compatible footprint, elevation and connectors. | Alignment, state transitions, valid assembly; visuals never grant recipe permissions. |
| MP-16 | Eight elemental visual identities using reusable particle, texture, shader, light, emitter, duration/intensity components. | Distinguishable forms and motion, readability, gameplay-authoritative effects. |
| MP-17 | Shared resource/tool/equipment identity across world, inventory, carried, stored, construction and encyclopedia representations. | Correct mapping, attachments and resource-state consistency. |
| MP-18 | Modular themed game UI: reusable panels/buttons/tabs/tooltips/icons/progress/portraits/skill-tree nodes/lists/notifications/map overlays. | Scaling, legibility, accessible non-color-only states and clear world view. |
| MP-19 | Shared applicable asset compatibility contracts: identity, family, revision, provenance; spatial, attachment, animation, material, rendering and quality metadata as needed. | No forced irrelevant fields; valid references and compatible combinations. |
| MP-20 | Bounded production and acceptance: define → create → refine → process → validate → audit → owner accept. | Reproducibility, technical evidence, artistic approval, no unresolved licensing defects. |

Human clothing follows motion; hand tools use appropriate anchors; visuals do not determine skills. Dinosaur components may be exchanged only within valid families, with distinct juvenile/adult/elder proportions as necessary. Genetic algorithms and statistics remain gameplay decisions. Animation markers communicate contact and effects but must not change authoritative resource yields or outcomes.

Construction planning examples include timber, hide, stone walls; thatch, hide, leaf roofs; earth/timber/stone foundations. These examples are not approved recipes, technologies or guaranteed combinations. Support visual planned, incomplete, completed and damaged states where relevant. Elemental manifestations may layer compatible effects, but visual composability is not gameplay permission.

## Package and tool conventions

Illustrative package: editable source, transparent PNG texture where appropriate, JSON asset metadata, preview, provenance and validation evidence. Exact directory/file schema is not architecture approval. Use Godot scenes/resources/animations/shaders, Python processing and GitHub Actions rather than a separate asset platform. Frame-based art and cutout rigs remain 2D. No mandatory 3D models.

Automate dimensions, transparency, mask and atlas boundaries, metadata completeness, attachment coordinates, palette/reference compliance and reproducible processing when practical. Runtime tests must cover sorting, animation, visual scaling, placement, terrain compatibility and mixed-filtering behavior. Artistic quality/anatomy require human judgment; no checklist or score alone guarantees acceptance.

No production sprites, atlases, game code, runtime tests, benchmarks or validation results exist as a result of this planning record. Do not claim implementation. All M01–M10 masters remain deferred; create only the assets needed by separately authorized playable scope.
