# Scale & Sanctum — Game Design

Planning reference, revision 1 • 2026-11-30 (owner local calendar date)

**Current disposition: gameplay design closed and frozen.** See [SAS-GDC-001 closure receipt](docs/GAMEPLAY-CLOSURE.md) for the latest accepted baselines; historical planning documents retain their original context.

A commercial, standalone prehistoric elemental colony simulation: humans, dinosaurs, breeding, civilization and living ecosystems. The first game uses isometric pixel-art environments and illustrated 2.5D sprites in Godot 4 .NET, without required 3D models. An optional future 3D game may reuse appropriate simulation logic.

This branch is a documentation-only planning snapshot. It does not replace the canonical Provenistem catalog or authorize game implementation. It is not a playable build, technical architecture, release, or qualification receipt.

## Reading order

| Document | Scope |
|---|---|
| [Product direction](docs/PRODUCT-DIRECTION.md) | Approved game identity, technology and commercial boundaries |
| [Gameplay foundations](docs/GAMEPLAY-FOUNDATIONS.md) | Existing catalog, twelve frozen mechanical decisions, universe rules |
| [Art direction](docs/ART-DIRECTION.md) | Revision 2, accepted visual concept and quality policy |
| [Mechanical asset standards](docs/MECHANICAL-ASSET-STANDARDS.md) | Frozen MP-01–MP-20 and future validation |
| [Requirements reconciliation](docs/REQUIREMENTS-RECONCILIATION.md) | Findings, mappings, release boundaries, next authorized planning work |
| [Evidence and continuity](docs/EVIDENCE-AND-CONTINUITY.md) | Exact source pins, artwork identity, authority and limitations |

## Current state

- Product and technology direction: approved.
- Art Direction Revision 2 and original overall concept board: approved.
- Mechanical artwork planning MP-01–MP-20: frozen.
- Art-direction expansion: concluded; individual M01–M10 master references deferred and not accepted as production assets.
- Gameplay mechanical foundations SAS-MF-001 D01–D12: frozen in Provenistem.
- Requirements reconciliation: owner-approved SAS-RR-002; master design, bounded spiritual affinity amendment and mage-training design accepted and preserved. See [closure receipt](docs/GAMEPLAY-CLOSURE.md).
- Technical architecture, game implementation, production artwork and release qualification: not authorized by this snapshot.

Canonical requirements: [Provenistem at closure revision](https://github.com/vixttha/Scale-an-Sanctum/tree/fb8b31eaafd1e5fd81d2b4a3919641df93195be3). Preserve the distinction between adopted ideas and proposed, unimplemented features. No publication of a game or merge to main is authorized.

This documentation branch is intentionally constructed from a fresh file tree, with a main commit as its Git parent due to the available branch/commit interface. It contains no inherited application or Provenistem package files; it is not an orphan history.

## Current technology amendment

[Quality-First Full-Stack Language Strategy Revision 2](docs/TECHNOLOGY-STRATEGY-R2.md) — accepted technology amendment; overrides earlier C# simulation direction only.

## Accepted final technical planning

[SAS-P01-001 Revision 2 — owner acceptance and freeze](docs/technical-planning/SAS-P01-001/ACCEPTANCE.md) preserves the exact R2 package and embedded original R1, with four bounded corrections. The accepted language strategy remains controlling. Conditional dependency and runtime feasibility gates remain open; no P02 or game implementation authorized. Read the original technical plan together with the correction overlay.

## P02 feasibility approval gate

[Final proposed P02 authorization](docs/technical-planning/SAS-P01-001/P02-AUTHORIZATION.md) records completed read-only infrastructure investigation, remaining blocked qualification environments, and the exact 22-path fixture scope for separate owner approval. P02 remains unexecuted.
