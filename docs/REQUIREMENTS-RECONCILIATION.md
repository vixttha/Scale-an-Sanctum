# Provenistem requirements reconciliation — planning revision 1

## Goal and constraints

Recover existing requirements instead of redesigning the game. Preserve 32 idea identities, 30 feature identities and account for all 101 original draft acceptance criteria. Preserve historical decisions, distinguish approvals from proposals and avoid treating art standards as independent player-facing features. Do not upgrade Provenistem, implement the game, expand future multiplayer/3D work or modify canonical records without separate authorization.

Baseline: 10bf31e45e06140f7d250b008e306c7e0bf40c6b. Historical reviewed baseline: 17045072b8c3b50ae005661e086edd32f2c315d1. The newer commit adds only the contextual dossier for IDEA-000018; the prior counts remain applicable. The installed version was reported as v0.0.2.17 in the earlier review; independent upstream verification and native validator execution remain pending.

## Proposed requirements mapping

Feature references below are suffixes of FEAT-000xxx. These mappings are review proposals, not modifications or changes in lifecycle status.

| Requirement | Proposed destination |
|---|---|
| Paid desktop game, open-source code, Godot stack, one engine | IDEA-000031 / product constraints |
| Shared reusable simulation | 018, 025 |
| Revision 2, original concept, MP-01–20 | Product/art constraints and traceability; not 20 new features |
| MP-11 human appearance | 005 |
| MP-12–13 dinosaur appearance/inheritance | 008, 009 |
| MP-14 animation | Applicable presentation requirements, not separate simulation authority |
| MP-15 construction artwork | 019 |
| MP-16 elemental presentation | 014, 015, 016, 017 |
| MP-17 resource/equipment representations | 020, 021, 022 |
| MP-18 interface | Product usability and affected features |
| MP-19–20 asset compatibility/acceptance | Product constraints |
| D01 combinations | 017, 019, 021 |
| D02 capability compatibility | 003, 006, 011, 018 |
| D03 layered effectiveness | 002, 007, 018, 023 |
| D04 trade-offs | 007, 009, 024 |
| D05 hybrid development | 002, 010, 023 |
| D06 hierarchical management | 001, 012, 022 |
| D07 physical resources | 018, 020, 022 |
| D08 activity lifecycle | 018, 022, 027 |
| D09 adaptive simulation | 024, 025, 028 |
| D10 active play / no offline progression | 025 |
| D11 progressive knowledge | 023, 026, 030 |
| D12 adversity and lasting consequences | 001, 010, 024, 029 |
| Optional future 3D | Deferred direction, IDEA-000031 |
| Multiplayer battles | IDEA-000032 remains parked |

## Findings

| ID | Finding | Disposition |
|---|---|---|
| R01 | Historical free-play concept versus newer paid Steam direction | Newer commercial direction approved; retain original decision. Free compiled distribution, license and final store obligations open. |
| R02 | Human/dinosaur command, ownership, riding, taming and bonding details | Open; IDEA-000012 exploring. No invented limits. |
| R03 | Elemental interactions, eligibility and activation specifics | Open; preserve player-created combinations, dormant compatibility and human activation. No unapproved new fusion system. |
| R04 | Physical resource networks versus adaptive simulation detail | Open design detail; proposed consistent resource accounting and outcomes across detail tiers. |
| R05 | Closed-game progression | Resolved by verified frozen D10: none. Earlier summary was incomplete. Carry the existing decision forward, not another owner choice. |
| R06 | Future 3D and multiplayer versus first commercial game | Preserve defer/park status. Reuse where practical, no speculative development. |
| R07 | Art approval versus technical verification | Planning accepted; M01–M10, production artwork and Godot tests not complete. Never equate approval with qualification. |

Additional review requirements from the newer dossier: preserve D11 progressive knowledge and D12 recoverable adversity/permanent consequences. They were omitted from the earlier nine-decision summary. These are existing decisions, not new requirements.

## Release boundary proposals

Technical prototype: demonstrate rendering, movement, simulation separation and asset compatibility. First playable: small functioning human-dinosaur colony. Vertical slice: coherent representative breeding, elemental and ecosystem loop with polished artwork. Commercial release: complete balanced paid desktop game. No exact feature allocation, acceptance gates, population budgets or launch content roster approved yet.

## Plan and current status

| Step | Task | Status |
|---|---|---|
| P01 | Pin canonical catalog and inventory | Baseline pinned; indexes read; historical criteria count preserved. |
| P02 | Recover approved gameplay, product and art decisions | D01–D12 recovered from canonical dossier; MP-01–20 and product decisions from owner conversation; full source reconciliation pending. |
| P03 | Map decisions to existing records | Preliminary mapping above. |
| P04 | Resolve contradictions / record open issues | R05 resolved by existing evidence; other findings need disposition or confirmation as described. |
| P05 | Account for every original criterion | Pending full criterion-level reconciliation and review of all 32 idea records. |
| P06 | Establish release boundaries | Target stages proposed, feature assignment pending owner decisions. |
| P07 | Prepare exact proposed record changes | Pending; present traceability, preservation and gaps for approval. |
| P08 | Apply authorized catalog changes and validate/freeze | Not authorized; requires separate explicit approval, native validation and verified readback. |

Recommended next action: bounded read-only requirements reconciliation across all canonical ideas, features and criteria, incorporating the twelve frozen mechanical gameplay decisions and twenty art planning standards. Prepare exact proposed changes, then seek acceptance before editing Provenistem. Do not create more product features without demonstrated gaps and owner approval.

This documentation branch does not execute P04–P08, certify the catalog, freeze release scope or authorize architecture. No game implementation or Provenistem update.
