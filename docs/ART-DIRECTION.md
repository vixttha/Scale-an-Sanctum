# Art Direction Revision 2 — frozen planning reference

## Visual identity

Approved Option C: balanced hybrid of readable isometric pixel-art environments, expressive illustrated humans and dinosaurs, and atmospheric 2.5D effects. Inspirations include Songs of Syx for environmental readability and simulation and Don't Starve for expressive illustrations and mood; do not copy their assets or exact designs. Original visual identity: ancient, living, elemental. No dragons, medieval castles or photorealistic 3D rendering as substitutes for the approved prehistoric direction.

Six pillars: colony readability; expressive life; prehistoric rather than generic fantasy; modular without repetitive appearance; illustrated prestige moments; no AI slop.

Fixed 2:1 isometric-style projection (dimetric), 64 × 32 reference surface pixels, upper-left baseline lighting, grounded shadows, layered depth, pan and zoom. Four diagonal facing directions initially. Frame-based and modular cutout animation. Reference technical dimensions require eventual testing; no free 3D camera is required.

## Six visual families

| Family | Standard |
|---|---|
| A — Terrain and biomes | Pixel-art surface modules, readable walkable spaces, compatible edges/corners/elevation, independent vegetation and natural variation. |
| B — Buildings and civilization | Prehistoric functional handmade materials: timber, hide, rope, bone, stone, clay; visible construction, wear and progress; modular foundations, walls, roofs and openings. |
| C — Humans | Expressive stylized proportions, recognizable silhouettes and roles, compatible modular body parts/clothing/equipment, individual appearance and readable actions. |
| D — Dinosaurs | Species-specific silhouettes and believable anatomy; grounded weight; age, inherited traits, behavior and elemental manifestations visually distinguishable. |
| E — Elements and gods | Equal fundamental natural forces expressed through shape, color, motion and environment; temples use compatible architecture and elemental effects; no moral alignment from Light/Dark. |
| F — Interface | Restrained prehistoric material influence; readable typography, accessible states, scalable UI, unobstructed gameplay; no administrative web-dashboard appearance. |

Supporting families: resources/items, equipment, portraits/encyclopedia, weather and effects, promotional art. Use common palette, lighting, proportions and material language.

Illustrative biome candidates: grasslands, ancient forest, tropical jungle, wetlands, mountains, desert, volcanic, tundra, coastal. Not a committed first-release roster. Building progression examples: survival, settlement, established civilization, elemental civilization; not a technology tree. Anatomical production families: ceratopsians, sauropods, theropods, dromaeosaurs, stegosaurs, ankylosaurs, hadrosaurs; not a committed species list.

## Revision 2 reference palettes

| Material | Reference colors |
|---|---|
| Vegetation | #304A32 #4F7145 #77965A #ACBD78 #D1D5A2 |
| Wood/bone | #4B3527 #805B3D #AA8257 #CEB38C #E5D7B9 |
| Stone/mineral | #3E4546 #666E6B #929A92 #BFC5B9 #E1E2D6 |
| Earth/clay | #54382B #87543B #AE7752 #D2A26E #E6C998 |
| Atmosphere | #273C48 #506E7B #829DA2 #B6CDCC #E8E8D9 |
| Interface | #202820 #3B4638 #78694F #B6A582 #EEE3C9 |

| Element | Reference colors | Motion / form |
|---|---|---|
| Fire | #752E27 #D75029 #F4A340 #FFD78A | Embers, rising combustion |
| Water | #164C70 #287FA0 #55B9CB #BBE8E5 | Currents, ripples, mist |
| Earth | #493D2F #806044 #AE8E5E #CBB89B | Stone, dust, geological forms |
| Air | #647F96 #9AB9C6 #CDE1E7 #F2F5EF | Sweeping currents |
| Metal | #414B55 #788896 #BCC6CE #D4B374 | Facets, reflections |
| Plant | #214A38 #497B42 #86B450 #C2D995 | Roots, foliage, growth |
| Light | #A68D4D #DCC16A #F4E5A6 #FFF8DF | Radiance, patterns |
| Dark | #1C202C #35354D #64617B #9A91AE | Obscurity, negative space |

Palette references are starting standards, not an instruction to quantize every illustrated texture to a handful of colors. Natural base tones should keep rare elemental effects meaningful. Lighting, fog, time of day, weather and particles must improve atmosphere without obscuring gameplay.

## Original concept board and Revision 3 disposition

Owner accepted the first successful prehistoric concept board as overall visual direction under Option A after approving Option F (individual studies + master references + mechanical planning). The exact board is identified in [evidence](EVIDENCE-AND-CONTINUITY.md). It is not a production sprite sheet, exact game screenshot, validated animation or approved UI layout. Reject earlier medieval/dragon concept attempts and later duplicate boards as master references. Stop spending generation attempts on similar boards.

Master reference register: M01 forest terrain; M02 water/elevation; M03 human; M04 Triceratops; M05 predatory dinosaur; M06 primitive dwelling; M07 construction kit; M08 elemental sanctuary; M09 gameplay UI; M10 complete gameplay scene. All individual master references remain incomplete/deferred. The overall board is accepted as visual direction only. No replacements or new generation authorized by this snapshot.

## Asset acceptance

No raw generated asset enters the game without review/refinement. Reject incoherent anatomy, unintended limb counts, inconsistent lighting, disconnected attachments, unreadable silhouettes, noise, broken transparency, mismatched styles, unresolved usage rights and incompatible geometry. Require technical evidence and human artistic approval.

Revision 2 review rubric: originality 15%, consistency 15%, readability 15%, anatomy/structure 15%, color/lighting 10%, modularity 10%, technical quality 10%, commercial presentation 10%. Planning threshold: 90/100, each dimension at least 8/10, and no unresolved visual/anatomical defects, verified provenance and rights, technical compatibility and owner artistic approval. Numeric scores cannot override failed gates.

Production tools: image generation for concepts/illustrations, Python/Pillow for deterministic processing, optional Krita/LibreSprite/SVG for refinement and exact shapes, Godot for presentation. Supporting editors/libraries were proposed, not separately mandated. The art-direction expansion is concluded; MP-01–MP-20 are frozen. Reopen only with explicit owner decision or report a concrete feasibility conflict for review.
