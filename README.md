# Scale & Sanctum — Repository Structure

**SAS-FS-001 · Draft Revision 1 · planning only**

This branch is the dedicated human and LLM-agent reference for organizing the future `main` game source tree. It is not game code, an implementation authorization, a new gameplay catalog, or a replacement for the frozen game design.

## Start here

| Document | Use |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Agent navigation, placement and authority rules |
| [Main layout](docs/MAIN-LAYOUT.md) | Proposed tree and placement rationale, benefits, drawbacks and alternatives for every listed folder/file |
| [Architecture options](docs/OPTIONS.md) | Compare root/project/module layouts and select the recommended draft |
| [Placement and change protocol](docs/PLACEMENT.md) | Decision flow, boundaries, onboarding, acceptance checks and phased materialization |

## Branch responsibilities

| Branch | Owns | Does not own |
| --- | --- | --- |
| main | Game runtime, game assets, tools, tests and build definitions when authorized | Independent template installations |
| Provenistem | Ideas/features and accepted master design history | Runtime implementation |
| Game-Design | Product/gameplay and art planning | New conflicting canonical design decisions |
| Writing-Universe-Template | Minimal fictional setting; framework installation pending | Game mechanics, elaborate mythology |
| Repository-Structure | Main source layout rationale, alternatives, placement rules and proposed evolution | Runtime or unrelated governance systems |

## Pinned inputs

- [Frozen master design and receipt](https://github.com/vixttha/Scale-an-Sanctum/blob/67764753177def13af5f15278e9f7eef4df38d27/context/ideas/IDEA-000031.md)
- [320 accepted resolutions](https://github.com/vixttha/Scale-an-Sanctum/blob/67764753177def13af5f15278e9f7eef4df38d27/context/archive/SAS-MDR-001/scale-sanctum-master-design-resolution-reconciled-r1.json)
- [Frozen mechanical foundations](https://github.com/vixttha/Scale-an-Sanctum/blob/67764753177def13af5f15278e9f7eef4df38d27/context/ideas/IDEA-000018.md)
- [Product/technology direction](https://github.com/vixttha/Scale-an-Sanctum/blob/5001c5417d4b5b1ef8935fde988494470d8a4910/docs/PRODUCT-DIRECTION.md)
- [MP-01–MP-20](https://github.com/vixttha/Scale-an-Sanctum/blob/5001c5417d4b5b1ef8935fde988494470d8a4910/docs/MECHANICAL-ASSET-STANDARDS.md)
- [Minimal setting](https://github.com/vixttha/Scale-an-Sanctum/blob/2b7a8365b29018f0be7f667b07c47224d9ad1656/README.md)
- [Observed main baseline](https://github.com/vixttha/Scale-an-Sanctum/blob/ed9963c4c4e4ab3bc7367284f63d0ad3feb84e9e/README.md)

The current main contains only README.md. The proposed layout does not assert that any runtime folder or file exists. Accepted design constrains future architecture, but does not itself approve this layout. The owner has authorized this documentation branch, not materialization of the proposed tree.

Open issues: exact dependency versions, license and asset rights, testing setup, distribution and price, hardware targets and architectural dependency contracts. Game-Design records a paid Steam direction while the historical design catalog records freely playable open-source direction; preserve both and do not silently resolve compiled-build pricing through folder structure. The original setting remains minimal. Divine children are deferred.
