# Accepted Option E main tree — path-by-path rationale

Status: FINALIZED ORGANIZATIONAL BASELINE, Revision 1; no game files created. This is a target organization, not a mandate to scaffold all folders immediately. Paths labeled later may be created only when they own real authorized work. Exact file names beyond this table are not decided until implementation planning.

## Accepted target tree

```text
/
├── README.md
├── AGENTS.md
├── .gitignore
├── .gitattributes              # conditional, if text/binary policy needs it
├── LICENSE                    # only after explicit license selection
├── game/
│   ├── project.godot
│   ├── ScaleAndSanctum.csproj # proposed name
│   ├── core/
│   ├── simulation/
│   ├── mechanics/
│   │   ├── attributes/
│   │   ├── activities/
│   │   ├── resources/
│   │   ├── production/
│   │   ├── logistics/
│   │   ├── biology/
│   │   ├── progression/
│   │   ├── relationships/
│   │   ├── genetics/          # later
│   │   ├── elements/
│   │   ├── construction/
│   │   ├── combat/            # optional/later
│   │   ├── automation/
│   │   └── knowledge/
│   ├── entities/
│   │   ├── humans/
│   │   ├── dinosaurs/
│   │   ├── buildings/
│   │   ├── items/
│   │   └── vegetation/
│   ├── world/
│   ├── persistence/
│   ├── content/
│   ├── presentation/
│   ├── scenes/
│   └── assets/
├── tests/
├── tools/
├── docs/
└── .github/
```

## Root and runtime

Every row retains the positive, negative and a viable alternative. Paths are accepted organizational targets, not approved immediate files or implementation contracts. Alternatives are not approved changes. Keep main buildable and focused on the game.

| Proposed path | Why here / positive | Negative or risk | Alternative |
| --- | --- | --- | --- |
| / | One product workspace and clear repository entry | Many top-level support concerns can clutter root | Put Godot project at root |
| README.md | Human onboarding, build/run instructions and links to authoritative branches | Goes stale if copied design is embedded | Short landing page plus separate guide |
| AGENTS.md | Agent entry point and source navigation near code | May duplicate rules if copied from unrelated systems | Single README section for agents; prefer short distinct AGENTS |
| .gitignore | Shared exclusion rules for generated caches, local data and build outputs | Overbroad patterns may hide required assets/UIDs | Project-local ignore files, only if necessary |
| .gitattributes | Conditional centralized text/binary policy and consistent diffs | Incorrect attributes can change data handling; not mandatory | Rely on Git defaults until need proven |
| LICENSE | Visible controlling game code rights once chosen | One code license may not cover assets or third-party notices | Separate code/asset notices; no unapproved license |
| game/ | Isolates Godot import scope from tests, tools and docs | Build commands need explicit project path | Godot project at root |
| game/project.godot | Godot project configuration belongs at runtime root | Becomes a merge hotspot | Root-level project.godot in root-project option |
| game/ScaleAndSanctum.csproj | Engine-facing C# project adjacent to Godot project; proposed name | Engine/runtime dependencies can leak into core | Separate pure C# library after justified need |
| game/core/ | Small shared primitives and deterministic helpers, no domain dumping ground | Generic utilities can become tightly coupled | Co-locate helpers with owning system |
| game/simulation/ | Authoritative active-play clock, state transitions and detail-level orchestration | Central coordinator can grow too large | Distributed scheduling with a small coordinator |
| game/mechanics/ | Single home for reusable capability rules | Over-abstraction or circular dependencies | Co-locate related mechanics until extraction justified |
| game/entities/ | Composition of entity identities, capabilities and state | Per-entity code may duplicate shared rules | Capability-first component folders without entity hierarchy |
| game/world/ | Logical grids, territories, seeded generation, ecology and navigation integration | Overlap with simulation if world owns time | World subfolder of simulation |
| game/persistence/ | Save/load mapping, schema versioning and migration boundary | Serialization models may duplicate state | Persistence under simulation with strict boundary |
| game/content/ | Data definitions separate from rule execution and current state | Invalid or stale IDs need validation | Godot Resources for selected content when justified |
| game/presentation/ | Render/input/UI adapters from authoritative state | Risks duplicated simulation in views | Co-locate controller scripts with scenes |
| game/scenes/ | Godot composition, reusable scenes and scene entry points | Too much nesting or hidden domain logic | Feature-local scenes with clear shared assets |
| game/assets/ | Imported runtime artwork, audio and metadata organized for reuse | Large binary history, naming and licensing issues | External asset source store plus controlled imports |

## Shared mechanics

These are logical responsibilities; no requirement to implement separate assemblies. Reuse across humans/dinosaurs/buildings/environment when applicable. Natural trade-offs, physical logistics, compatible combinations and recoverable adversity remain authoritative.

| Folder under game/mechanics/ | Why here / positive | Negative or risk | Alternative |
| --- | --- | --- | --- |
| attributes/ | Common attributes and derived effectiveness | Confusing stats with condition or skills | Combine with small capabilities module |
| activities/ | Shared request-to-consequence lifecycle | Generic state machine may be overbuilt | Start with explicit activity records |
| resources/ | Identity, quantities, location and accounting | Overlap with storage and transport | Inventory-centric resource module |
| production/ | Extraction, processing, consumption and output | Hardcoded recipes or unclear resource ownership | Data-driven activity handlers |
| logistics/ | Storage, reservations, physical delivery | Deadlocks, stranded tasks | Unified task/allocation module |
| biology/ | Needs, health, growth and recovery shared where applicable | Species exceptions may become excessive | Biological submodules only when needed |
| progression/ | Skill gain, training, specialization | Mixes individual skill and shared knowledge | Skills and training alongside entity components |
| relationships/ | Trust, cooperation and bonding | Relationship graph complexity | Pair-specific records then extract shared rules |
| genetics/ | Inherited traits and natural variation; later expansion | Premature breeding complexity | Start with simple inherited data in biology |
| elements/ | Compatibility, awakening, learned and partner-dependent techniques | Can become a separate rules engine | Extend activities with elemental capability checks |
| construction/ | Assembly rules and placement eligibility | Overlap with terrain, logistics and production | Combine with structure activity handlers |
| combat/ | Reusable combat outcomes and injury interactions; optional/later | Risks scope expansion before core economy | Start with a bounded encounter activity |
| automation/ | Priorities, scheduling and allocation conflicts | Centralized planner bottlenecks | Co-locate with activities initially |
| knowledge/ | Discovered facts distinct from personal skill | Duplication of progression state | Progression subfolder with separate data ownership |

## Entity composition

| Folder under game/entities/ | Why here / positive | Negative or risk | Alternative |
| --- | --- | --- | --- |
| humans/ | Human-specific capabilities, state and composition | Hardcoded profession logic | Shared entity definitions and human data |
| dinosaurs/ | Anatomy/species-compatible composition | Duplicated biological rules | Capability composition plus species data |
| buildings/ | Structure state, footprint and capabilities | Duplicated construction recipes | Shared structure component set |
| items/ | Individual equipment and physical item state | Excess individual simulation of stackable goods | Distinguish stackable resource and unique item records |
| vegetation/ | Individual simulated plants and resource identities | Too many tracked decorative plants | Separate decorative visuals and aggregate ecology |

## Content, scenes and artwork subfolders (create only as needed)

| Path under game/ | Why here / positive | Negative or risk | Alternative |
| --- | --- | --- | --- |
| content/humans/ | Human archetype data | Confuse archetype with actual individuals | Merge into entity definitions |
| content/professions/ | Reusable role definitions | Hardcoded profession restrictions | Activity-based job profiles |
| content/skills/ | Transferable skill definitions | Overlapping skill IDs | Shared progression definitions |
| content/classes/ | Earned specializations; later | Premature class catalog | Defer until required |
| content/dinosaurs/ | Species definitions | Species-specific code hidden in data | Unified entity data registry |
| content/genetic-traits/ | Inherited trait catalog; later | Combinatorial complexity | Species-local definitions initially |
| content/elements/ | Eight element identities and compatibility data | Misread data as automatic power grant | Consolidated element table |
| content/techniques/ | Learnable ability definitions | Duplicate activity logic | Techniques as activity definitions |
| content/resources/ | Shared resource identities and properties | Duplicate item definitions | Unified item/resource taxonomy |
| content/equipment/ | Tools, harnesses and equipment properties | Data/render metadata confusion | Item definitions with equipment facets |
| content/buildings/ | Buildable structure definitions | Conflict with scene visuals | Scene reference plus authoritative JSON |
| content/recipes/ | Transformations and material inputs/outputs | Overly rigid recipe-only play | Capability-based production definitions |
| content/activities/ | Configurable requests and capability requirements | Generic schema complexity | Typed activity definitions until stable |
| content/biomes/ | Environmental settings and generation data | Duplicate world constants | World-owned data files |
| content/vegetation/ | Plant species and ecology settings | Overlap with biomes | Unified ecology definitions |
| content/civilizations/ | Settlement behavior profiles | Hardcoded faction narratives | Data-driven default profiles |
| content/progression/ | Shared knowledge and tree definitions | Mixes individual state with static data | Separate skill and knowledge definitions |
| scenes/bootstrap/ | Proposed entry/composition scene | Bootstrap may accumulate all responsibilities | One main scene initially |
| scenes/world/ | Home settlement and map composition | UI/world coupling | Smaller reusable scenes |
| scenes/entities/ | Entity visual/presentation composition | Scene scripts may become domain authority | Asset-prefab references from presentation |
| scenes/ui/ | Reusable screen/panel scenes | Duplicates UI styling | Shared theme and presentation components |
| assets/terrain/ | MP-01–05 terrain, edges, elevation, water artwork | Variant count explosion | Atlases grouped by material |
| assets/vegetation/ | Trees, plants and crops under MP-06 | Simulated/decorative identities confused | Separate metadata tags rather than folders |
| assets/humans/ | Modular body, face, hair, clothing and animation families | Incompatible parts | Species/body-family manifests |
| assets/dinosaurs/ | Species-compatible bodies, skin, anatomy and animation | Universal-rig temptation | Species-specific subfolders |
| assets/buildings/ | Foundations, walls, roofs and functional parts | Invalid visual combinations | Connector/footprint manifests |
| assets/equipment/ | Tools, weapons, armor and harness visual identity | Attachment mismatch | Group by compatible asset family |
| assets/effects/ | Elemental, environmental and combat effects | Rendering mistaken for gameplay | Reusable effects indexed by technique |
| assets/interface/ | Icons, panels, themes and fonts | Accessibility and rights issues | Shared theme resources |
| assets/audio/ | Ambience, sound effects and music | Binary sizes and rights | Separate source audio and runtime imports |

Subdivisions inside an asset family (e.g. `terrain/tiles/`, `humans/clothing/`) should be created only once distinct assets justify them. The reason is compatibility and discoverability, not prescribed counts. Keep original editable source and generated runtime imports clearly distinguished; exact source-asset storage remains a design choice. No generated raw images, private sources or unlicensed assets committed merely to fill folders.

## Development support

| Proposed path | Why here / positive | Negative or risk | Alternative |
| --- | --- | --- | --- |
| tests/ | Tests outside Godot import scope; easy to run headless where practical | Reference boundaries need care | Tests beside source |
| tests/unit/ | Small deterministic rule tests | Mock-heavy brittle tests | Co-locate tests with rule source |
| tests/integration/ | Cross-mechanic and engine adapter tests | Slower and environment-dependent | Split pure and engine cases later |
| tests/simulation/ | Tick, accounting, pause/save and headless scenarios | Long-running cases | Bounded deterministic fixture scenarios |
| tests/regression/ | Previously observed defects | Duplicate suite coverage | Tag regression tests in owning suite |
| tests/fixtures/ | Small synthetic reproducible data | Stale test data | Generate fixtures with deterministic builders |
| tools/ | Non-runtime maintenance utilities | Accidental runtime dependency | Separate tools repo only if justified |
| tools/asset-pipeline/ | Python mechanical asset processing and reproducibility | Extra dependencies; art approval still human | Minimal scripts near asset source |
| tools/content-validation/ | Validate definition references and schema | Can drift from runtime validator | Share schema/contracts rather than duplicate rules |
| tools/diagnostics/ | Inspect performance and simulation evidence | Instrumentation overhead | Built-in debug features with separate reports |
| docs/ | Technical documentation adjacent to runtime | Duplicates separate design branches | Short root docs with pinned links |
| docs/architecture/ | Accepted technical contracts once authorized | Stale descriptions | Decision records and generated docs |
| docs/development/ | Build/run/test and onboarding instructions | Stale command examples | README for initial small project |
| docs/decisions/ | Accepted technical decisions and rationale | Governance bloat | One architecture decision log |
| .github/ | Repository-native automation/configuration | Platform-specific coupling | Other CI when justified |
| .github/workflows/ | Ordinary public-runner verification and builds | Quotas, platform and graphical test limits | Local/cloud commands documented until CI is authorized |

## Excluded from source tree by default

Godot import caches, .NET build output, private local settings, user saves, credentials and transient test artifacts remain untracked. Do not invent a separate lore engine, infrastructure platform, generic universal engine or mandatory online service. Do not pre-create empty folders, solution files, test projects, schemas or workflow YAML before the architecture selects their need and owner. Exact file enumeration evolves with approved real files; every future path requires a rationale using the placement protocol.
