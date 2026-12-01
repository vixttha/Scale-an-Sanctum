# Code Stack · Scale-an-Sanctum

Source commit `ed9963c4c4e4ab3bc7367284f63d0ad3feb84e9e` · package v0.0.3.2 · inherited engine v0.0.3

## Observed stack

**Languages**

- None classified

**Formats**

- Markdown · 1 tracked files

- **game/presentation** · no classified sources
- **game/simulation** · no classified sources
- **tools/asset-pipeline** · no classified sources
- CI definitions observed · 0
- Files requiring classification review · 0

## Language recommendations

| Component and role | Language | Verdict | Why | Benefit | Cost or validation needed |
| --- | --- | --- | --- | --- | --- |
| game/presentation · .NET component | [C#](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/) | **adopt** | Candidate for the stated requirement. Confirm runtime, deployment and compatibility in a small pilot. Goal · Owner-approved Godot 4 .NET C# frontend and managed native adapter; specialized GDScript and shaders permitted; no authoritative gameplay. https://github.com/vixttha/Scale-an-Sanctum/issues/1 | Fits projects already using .NET libraries and tooling. | Introducing .NET adds another runtime or publishing surface where the project does not use it. |
| game/simulation · Native library or measured CPU kernel | [C++](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-locked Rust authoritative, headless-capable simulation core. Deterministic state, memory safety, resource conservation and measured latency; C ABI first. https://github.com/vixttha/Scale-an-Sanctum/issues/1 | Can integrate existing native libraries through a compiled toolchain. | Native builds, memory ownership and platform-specific distribution add maintenance. |
| game/simulation · Native library or measured CPU kernel | [Cython](https://docs.cython.org/en/latest/src/quickstart/overview.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-locked Rust authoritative, headless-capable simulation core. Deterministic state, memory safety, resource conservation and measured latency; C ABI first. https://github.com/vixttha/Scale-an-Sanctum/issues/1 | Can compile a narrow Python-compatible kernel with optional static types. | Adds compiled artifacts and platform-specific distribution. Profile before adopting. |
| game/simulation · Native library or measured CPU kernel | [Rust](https://doc.rust-lang.org/cargo/reference/manifest.html) | **defer** | Profile the end-to-end workload and verify packaging on supported platforms before adopting a native toolchain. Goal · Owner-locked Rust authoritative, headless-capable simulation core. Deterministic state, memory safety, resource conservation and measured latency; C ABI first. https://github.com/vixttha/Scale-an-Sanctum/issues/1 | Cargo provides a standard build and package workflow for native tools and libraries. | Native interop adds ABI, packaging and platform testing work. End-to-end speedup depends on the measured workload. |
| tools/asset-pipeline · Python package | [Python](https://docs.python.org/3/tutorial/) | **adopt** | Candidate for the stated requirement. Confirm runtime, deployment and compatibility in a small pilot. Goal · Owner-approved Python asset processing, validation and development automation. https://github.com/vixttha/Scale-an-Sanctum/issues/1 | A standard library and an existing Python codebase can cover scripting, CLIs and services without another toolchain. | Deployments need a compatible interpreter and dependency environment. Measure CPU-heavy work on the target workload. |

Profiles screened out by component role · Go, Java, JavaScript, Kotlin, PHP, Ruby, Swift, TypeScript

## Refresh and owner decisions

Comparison · initial
Changed tracked paths · 0
Recommendations to revisit · 0

- game/presentation · C# · adopt · current · Owner approved Godot C# frontend, language strategy D01 in Issue #1; planning only.
- game/simulation · Rust · adopt · current · Owner locked authoritative Rust simulation backend in Issue #1, https://github.com/vixttha/Scale-an-Sanctum/issues/1; planning only.
- tools/asset-pipeline · Python · adopt · current · Owner approved Python asset tooling, language strategy D05 in Issue #1; planning only.

## Technology discovery

Static findings; installed and runtime versions are unknown.

| Technology | Category | Component | Scope | Evidence |
| --- | --- | --- | --- | --- |
| format:markdown | data&#95;format | . | not applicable | observed · README.md · inherited-formats |

### Coverage

- programming&#95;language · supported · inventory
- framework · supported · python, javascript, rust, go
- runtime · supported · python, javascript, rust, go
- library · supported · python, javascript, rust, go
- database · reserved · no detector
- application&#95;engine · supported · godot, unity, blender
- data&#95;format · supported · inventory
- build&#95;system · supported · manifest, python, javascript, rust, go, tooling
- communication&#95;protocol · reserved · no detector
- development&#95;tooling · supported · python, javascript, rust, go, ci, tooling
- deployment&#95;technology · supported · tooling

### Diagnostics

- None reported within supported scope

### Discovery limitations

- Static pinned source signals only; runtime and installed versions unknown.
- Direct supported declarations only; no transitive or lockfile resolution.
- Unmatched packages have unknown classification; reserved categories have no detectors.
- Inherited ownership and component conventions are bounded; presence is not proof of use.
- Names and version constraints use bounded grammar; do not place secrets in names or paths.
- Limits: 256 KiB per manifest, 32 levels, 16384 nodes, 2048 manifests, 16384 observations, 2048 diagnostics.

## Evidence limits

This report uses tracked source, manifest signals and a bundled comparison catalog. A CI definition shows intended coverage. Runtime, performance and platform claims require separate validation.
The linked primary documentation is catalog evidence. This run did not fetch the links or execute target code.
