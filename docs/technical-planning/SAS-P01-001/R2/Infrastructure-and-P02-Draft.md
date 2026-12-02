# Preliminary infrastructure investigation and P02 authorization draft

**Not accepted, not executed.** Formal D and E are held by the A finding/owner acceptance gate; this preliminary research is included for review, not a claim of their completion. Preserve existing P01 PF/RL targets.

## Verification infrastructure

As of 2026-12-02, standard public GitHub-hosted Linux/Windows x64 runners provide 4 advertised CPU units, 16 GB RAM and 14 GB SSD storage; fresh VMs, no six-physical-core guarantee and no reference desktop GPU guarantee. Standard compute is free on public repositories, subject to service limits; artifact/cache storage policy still applies. Maximum hosted job time is six hours. Self-hosted jobs may run five days but are outside owner-approved public-hosted-only scope; larger/GPU runners are outside the free-standard constraint. Sources: https://docs.github.com/en/actions/reference/runners/github-hosted-runners ; https://docs.github.com/en/actions/reference/limits ; https://docs.github.com/en/billing/concepts/product-billing/github-actions .

| Requirement | Feasible within current scope? | Disposition |
|---|---|---|
| Windows/Linux build, Rust and managed ordinary tests | Documented standard runner capability; exact project feasibility unexecuted | P02 scoped job matrix ubuntu-24.04/windows-2025 proposed; capture runner image version and toolchain/artifact checksums; no required local install |
| Native packaging and headless Godot export smoke | Candidate only | P02 actual clean import/export/reload, trusted native loader, actual .NET runtime and matching templates |
| Dependency/advisory/notice verification | Candidate only | P02 lock graph, pinned registries, exact artifact checksums and sources, licenses, exceptions; no automatic upgrades; recheck advisory database date |
| RL-11 uninterrupted 24h stress | No compliant environment identified under current rules | Six-hour hosted cap is a hard blocker for this protocol; checkpoint-linked jobs separate evidence only; request separate owner decision on feasible environment later |
| PF-11 six physical cores vs one | Standard four CPU runner specification insufficient | Test 1/2/4 workers for correctness only; no six-core pass; reference environment remains blocked |
| PF-01 integrated 1080p/60 FPS | No characterized consumer GPU environment verified | Headless output and software render smoke are not this benchmark; hold definitive PF-01 |
| PF-02–12 absolute budgets | Some relative/regression metrics feasible; reference environment unverified | Record actual hardware and raw timings; no relaxation, no consumer performance claim |
| RL-12 one million ticks | Potential on unpaced headless process if runtime fits cap | 1,000,000/100 = 10,000 s (~2.78h) excludes setup; no guarantee, separately approved advanced execution |
| RL-14 100k malformed cases, Miri/Loom/fuzz | Feasibility depends on actual toolchains and budgets | Advanced qualification separately authorized; bounded ordinary negative cases first |

No infrastructure created, no paid or local runner recommended as an already-authorized solution. Do not use background services or chained hosted jobs to evade the six-hour limit. An alternative environment must be explicitly approved with real evidence that its continuous runtime/hardware/cost/security/terms satisfy the requirement. No promise that a free alternative exists.

## Proposed P02 exact authorization envelope (draft; requires separate owner approval after R2 acceptance and preservation)

Proposed identity: SAS-P02-NIF-001 R1, `development/sas-p02-native-feasibility` from exact current main `ed9963c4c4e4ab3bc7367284f63d0ad3feb84e9e` (recheck at gate). Do not create branch now. All paths below proposed additions; no changes to README, main, installed tool branches or product source. Isolated fixture under `feasibility/p02/` intentionally not production scaffold. Future disposition/removal or migration requires separate approval. Reconcile any current Version-Issues-Hub native planning obligations with the owner before initiating any VIB claim; do not assume its installation or mutate it.

Proposed exact 19-path envelope (only materialize files necessary for this fixture; if additional generated *tracked* file required, stop and request bounded revision):

1. `feasibility/p02/README.md`
2. `feasibility/p02/rust/rust-toolchain.toml`
3. `feasibility/p02/rust/Cargo.toml`
4. `feasibility/p02/rust/Cargo.lock`
5. `feasibility/p02/rust/src/lib.rs`
6. `feasibility/p02/rust/tests/fixture.rs`
7. `feasibility/p02/rust/cbindgen.toml`
8. `feasibility/p02/include/sas_abi.h`
9. `feasibility/p02/fixtures/vectors.json`
10. `feasibility/p02/managed/global.json`
11. `feasibility/p02/managed/P02.Interop.csproj`
12. `feasibility/p02/managed/NativeAdapter.cs`
13. `feasibility/p02/managed/Program.cs`
14. `feasibility/p02/godot/project.godot`
15. `feasibility/p02/godot/P02.Godot.csproj`
16. `feasibility/p02/godot/Smoke.cs`
17. `feasibility/p02/godot/Smoke.tscn`
18. `feasibility/p02/godot/export_presets.cfg`
19. `.github/workflows/sas-p02-native-feasibility.yml`

Build outputs, lock/metadata/audit reports not listed as tracked paths, Godot import caches/sidecars, C# bin/obj, generated temporary dependency evaluation manifests, artifact packages and logs remain untracked runner artifacts. If Godot requires committed UID sidecars, NuGet lockfile/config or additional fixture project files, stop and return exact revised envelope rather than silently add them. In particular, do not treat the proposed 19 paths as proof it can build/export; exact managed shared adapter compile references and pinned NuGet restore evidence must be verified. Cargo runtime production dependency graph is not created by a counter fixture; use an isolated temporary evaluation manifest (generated from the R1 matrix, exact choices recorded in retained output) to resolve planned selected dependency features if authorized, and distinguish it from the minimal fixture graph. Actual later production feature graph requires renewed DG-01. Python tooling only evaluated statically here, actual wheels/lock at P05. No production installation.

### Proposed execution gates (not authorized)

P02.1 Reconfirm accepted R2 manifest, source refs and branch permissions; pin official Rust 1.100.1, Godot 4.7.2 mono + matching templates, Godot.NET.Sdk 4.7.2, .NET SDK 10.0.404/runtime 10.0.15 and x64 platform tools/artifact digests. Resolve only necessary fixture and evaluation dependency graph; exact pin and feature choices from R1 matrix; cargo metadata/tree, Cargo.lock, managed restore graph/hash, direct/transitive licenses and RustSec/other applicable advisory data, actual linked SQLite if evaluated. Verify official support evidence plus actual .NET 10 export; unsupported combination stops, no implicit patch/engine switch. Freeze runner workflow action SHAs before write. No blanket approval for every listed library.

P02.2 Test-only Rust cdylib with paused counter and clock, generated header and original V01–V04 codec fixtures; apply R2 `sas_control_status` and bounded destroy contract only after R2 acceptance. No game-specific data or SQLite gameplay persistence. P02.3 managed console test and native test, exact encoders/decoders and actual round-trip on both platforms, bounds/truncated/version/stale token/nonces, pause/resume/speed/stop request IDs, busy/stale query, failure/poison and safe ownership; no invalid forged pointers. P02.4 minimal Godot scene smoke and staged export package actual library load on both targets, repeat clean import, matching x64, inspect dynamic deps/exported symbols and trusted package-relative loading; no actual gameplay/art. P02.5 retain exact candidate revision and CI job/command/toolchain logs, lock/notice/advisory reports, raw fixture outputs, artifact hashes, timing samples labeled regression only, unresolved gaps and proposed corrections; return for owner acceptance, no merge.

Workflow proposed push on exact development branch/path scope; no cron, automation scheduling, main writes or deployment; `contents: read`, no secrets, no artifact publish beyond normal scoped run output. Confirm actual permitted trigger and app behavior before creating workflow; stop if dispatch/trigger unavailable. Each job capped well below 6h, standard public runners only; no advanced campaigns, no 24-hour soak, no six-core/GPU qualification. Ordinary integration checks only. CI must execute at exact candidate, never rely on historical green run. Save/restore and performance protocols remain P03/P06, not fixture completion claims.

G02-01 resolved actual fixture graph and evaluation graph review for authorized scope, no unresolved relevant unacceptable vulnerabilities/rights/compatibility; explicit owner exception required. G02-02 actual supported .NET/Godot pairing and export/loader on Windows/Linux. G02-03 codec/header and control acknowledgement parity. G02-04 lifecycle/error/timeout ownership and pause/stop/no further ticks. G02-05 actual staged package load and no frontend mutation. Stop on branch drift, path expansion, unsupported dependency, policy conflict, failing qualification, missing evidence, unsafe native behavior or any unexpected scope change. Do not correct material findings without explicit owner authorization. P03–P06 not authorized.

### Post-R2 acceptance proposed next decision

First preserve approved exact R2 and R1 history through bounded planning-only changes and append Issue #1 receipt (no edits yet); confirm branch and permitted paths. Then finish formal D/E review, present final exact P02 envelope including verified trigger/dependency policy, and request separate approval. Do not treat acceptance of this draft as authorization to execute P02.
