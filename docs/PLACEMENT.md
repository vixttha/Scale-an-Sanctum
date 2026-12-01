# Placement, ownership and change protocol

## One authoritative owner per responsibility

| Question | Accepted organizational owner |
| --- | --- |
| What is a capability or valid gameplay outcome? | mechanics/ |
| Who has that capability or persistent state? | entities/ |
| When does state advance or transition simulation depth? | simulation/ |
| Where is an entity or resource in the world? | world/ with resource accounting in mechanics/resources/ |
| What are static species/recipe/element definitions? | content/ |
| How is state saved/reloaded? | persistence/ |
| How is state displayed or controlled? | presentation/ and scenes/ |
| What is imported artwork/audio? | assets/ |
| How do we verify a rule or reproduce an issue? | tests/ |
| What supports development without runtime dependence? | tools/ |
| Why was a technical choice made? | docs/ |

The following responsibility boundaries are accepted for placement, but detailed dependency contracts remain proposed and unimplemented: content definitions feed authoritative rules; entities compose capabilities; simulation orchestrates state; world supplies spatial/environment context; presentation reads state and submits commands; persistence snapshots/restores authoritative state. Do not treat this as a strict one-way import graph until architectural contracts are separately approved. Presentation must not independently grant resources, unlock skills, resolve combat or progress time. Physics/animation/UI adapters must not become a second authority.

## Placement decision flow

1. Read the relevant pinned baseline; state the exact authorized task.
2. Classify the proposed file by its single primary responsibility.
3. Choose an existing folder if it fits. If uncertain, compare two alternatives against coupling, discoverability, testing, asset imports and maintenance.
4. Avoid new empty folders and premature generalization; a folder earns its existence through real files.
5. Record path, purpose, owner, dependencies, data/source-of-truth, positive and negative consequences, alternative and verification plan. Keep docs and implementation synchronized in the authorized branch.
6. Review before changing contracts or moving established files. Check imports, resource references, IDs, save compatibility, license/provenance and CI paths.
7. Verify exact diff and actual tests, then report any limitations. Do not claim main changed before readback.

## Example placement records (illustrative, not approved source files)

| Proposed file | Purpose / reason | Positive | Negative | Alternative |
| --- | --- | --- | --- | --- |
| game/mechanics/activities/ActivityState.cs | Shared lifecycle, near activity authority | Reuse across tasks | State machine might overgeneralize | One local activity record initially |
| game/content/dinosaurs/triceratops.json | Initial candidate species definition separated from code | Editable data | Requires schema/reference validation | Typed data resource |
| game/presentation/ColonyView.cs | Presentation adapter, not simulation owner | Render separation | Adapter maintenance | Script co-located with colony scene |
| tests/simulation/ResourceAccountingTests.cs | Cross-tier accounting regression scenario | Reproducible evidence | Requires stable fixtures | Integration suite case |
| tools/asset-pipeline/validate_tiles.py | Offline processing helper for MP geometry | Repeatable checks | Python dependency | Smaller manual check until automation justified |

These example paths do not authorize file creation or establish exact class names.

## First-playable materialization sequence (proposal only)

Phase 1: layout is accepted; owner separately approves architecture/contracts, selects exact supported toolchain and license policy before creating appropriate source/config files. Phase 2: establish minimal clock/state/activities/resources and tests, then home settlement and core economy. Phase 3: compatible Triceratops, trust taming, training and dinosaur-assisted work. Phase 4: bounded Plant cultivation, neighboring headless settlement and persistence/continuity scenarios as specified by RE-Q02. Add presentation and assets alongside each playable increment. Optional features remain optional; no multiplayer, advanced lore, spiritual blessing implementation or divine-child birth mechanics. Preserve frozen MT-01–11; reuse activities, elements, progression, knowledge and relationships rather than create a separate mage engine. No release or main merge is implied.

## Placement refinements for Option E

- Use one initial engine-facing C# project. An additional assembly is a future evidenced decision, not a default. Keep shared rules logically independent of presentation; exact reference direction, namespaces, interfaces, data ownership contracts and build tooling belong to technical architecture.
- For paths under game/, retain existing domain responsibilities. Training rules belong to mechanics/activities/, mechanics/elements/ and mechanics/progression/ according to primary responsibility; technique definitions belong to content/techniques/, state to entities/, recorded knowledge to the knowledge responsibility. This is a placement guide, not a mandate for duplicated files or new modules.
- Persistent runtime identity and save state are distinct from source definitions and generated artifacts. Real user saves never belong in the source tree. Tests use synthetic fixtures and evidence is distinguished from generated caches.
- For any newly needed path, record owner, reason, positive and negative consequences and at least one viable alternative. Prefer existing folders and update the placement rationale before moving established responsibilities. Do not add placeholder folders merely to match the target.

## Acceptance checklist for later changes

- Explain every added/moved file and directory; no unrelated changes.
- Verify approved baseline links, code/content/presentation ownership, file/scene/asset references and path case.
- Preserve 64×32 logical projection standards, elevation and anchors as applicable; verify rather than infer art compatibility.
- Verify no duplicate resource or repeated consequences on simulation transitions, no offline progression, no indefinite blocked reservation without resolution/explanation.
- Run authorized ordinary tests/builds when files exist; report unexecuted checks. Public free runners only; no paid/required advanced qualification.
- Preserve separate template branches, frozen design and historical evidence. No license or distribution change by layout approval.
- Maintain human-readable docs, exact paths, small scoped context and owner approval boundaries for agents.

Current verification is documentation-only: tree integrity and cross-reference checks do not establish runtime correctness.
