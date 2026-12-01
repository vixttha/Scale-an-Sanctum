# Structure alternatives and trade-offs

Option E is owner-selected and finalized as the organizational baseline. A–D remain historical alternatives; none is independently approved for implementation. Layout approval is not full software architecture approval.

| Option | Arrangement | Benefits | Costs / risks |
| --- | --- | --- | --- |
| A — Godot at repository root | project.godot, runtime folders and supporting files share root | Simplest editor entry and minimal setup | Tools/tests/docs may fall into import scope; root clutter; harder to distinguish source |
| B — Nested Godot project | game/ plus tests/, tools/, docs/ at repository root | Clean scope, agent navigation, clear support boundaries; one engine | Explicit project path and references; small overhead |
| C — Pure simulation library + Godot shell | src/Simulation project plus game/ project and tests/ | Compile-time dependency boundary, headless testability, reusable core | Additional project/assembly/package management; premature interfaces |
| D — Feature vertical slices | group code/data/scenes per feature | Easy feature-local navigation and delivery | Risk of duplicated health, logistics, production; shared mechanics ownership becomes less clear |
| E — Hybrid | Option B with logical domain modules and selective feature-local presentation | Shared rules, modest initial structure, gradual evolution | Requires clear ownership when a path crosses domain boundaries |

Selected: E, to be materialized only when separately authorized, initially as B without additional C# projects unless engineering evidence supports C. Keep shared rules logically engine-independent where practical. Test the headless path before deciding that a pure .NET library is necessary. Avoid committing to many assemblies, plugins, abstractions, submodules or services up front.

## Asset layout options

| Option | Benefit | Cost |
| --- | --- | --- |
| Asset family directories | Natural MP-01–20 compatibility grouping | Cross-family references require metadata |
| Feature-local assets | Easy to find a feature's complete art | Shared assets duplicated or unclear ownership |
| External source originals + runtime imports | Controls heavy original art and build footprint | Requires provenance, retrieval and reproducible processing |
| Large-file tooling | Useful for genuinely large binary files | Quotas, costs and workflow friction; not a default requirement |

Retain family directories for runtime assets as the target layout and retain provenance; defer source-original storage and large-file tooling pending observed sizes, license and workflow constraints.

## When to revisit

Only observed problems such as excessive coupling, import cost, inability to run headless tests, unmanageable asset growth or duplicate authority justify layout changes. Preserve original decisions and document move implications; no speculative architecture rewrite or expansion of frozen gameplay.
