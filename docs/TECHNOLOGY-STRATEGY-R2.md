# Quality-First Full-Stack Language Strategy — Revision 2

**Owner-approved and locked, 2026-12-01.** Authority: [Issue #1](https://github.com/vixttha/Scale-an-Sanctum/issues/1). This is a bounded technology amendment to PRODUCT-DIRECTION.md, whose historical content remains unchanged. Rust replaces C# only as authoritative backend; all approved gameplay, art, first-playable and distribution boundaries remain intact. Quality, reliability, correctness and performance take precedence over ease of implementation.

| Decision (language strategy) | Accepted | Responsibility |
|---|---|---|
| D01 | B+D | Godot 4 .NET C# frontend, specialized GDScript, shaders, conditional native extensions |
| D02 | D | Rust-controlled hybrid SQLite, versioned binary snapshots and validated JSON content |
| D03 | E+A | Independent Rust simulation core; replaceable integration adapter, C ABI first |
| D04 | D | Evidence-backed C/C++ specialization; no second authoritative backend |
| D05 | A | Python and Rust tools; C#/GDScript editor tools; SQL verification; Bash/PowerShell; YAML/TOML/XML configuration |
| D06 | F+E | Data-driven content now; future sandboxed WebAssembly reserved, executable modding deferred |
| D07 | A | Go for future independent services; Rust authoritative simulation; all online work deferred |

Godot presents snapshots and submits commands, never independently mutating canonical gameplay state. Preserve headless verification, offline single-player, pause and closed-game semantics. No mandatory GPU, network or background service for simulation. Hybrid persistence must avoid duplicate truth and demonstrate consistency and recovery. Exact ABI, schema, serialization, scheduling, crate choices, versions and performance budgets are pending technical acceptance. Native extensions and dependencies require evidence and separate approval. No game implementation, licensing or release change.

Preserve [gameplay closure](GAMEPLAY-CLOSURE.md), Art Direction Revision 2, MP-01–MP-20, original concept board, SAS-RR-002, SAS-MDR-001, spiritual-affinity amendment and SAS-MTD-001. Issue #1 holds the accepted language choices and proposed PF/RL/B/S workloads. Prior technology wording is historical; this amendment controls conflicting backend language references.
