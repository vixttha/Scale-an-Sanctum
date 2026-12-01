# Product direction — approved baseline

## Identity

Scale & Sanctum is a single-player prehistoric elemental fantasy colony simulator. Humans and dinosaurs develop together in a living world. The home settlement is the primary play area; external regions, civilizations and expeditions extend it. Minimal narrative; gods are natural forces, not conventional humanoid moral archetypes.

The first commercial game must be a complete native desktop game people want to play, not a web UI, technical demonstration or paid test of a future 3D product. Steam is the intended commercial distribution platform. Open-source code is the approved direction; exact license, asset rights, free compiled distribution, platform support beyond PC, pricing and release obligations remain open.

## Approved technology direction

| Technology | Responsibility |
|---|---|
| Godot 4 .NET | One primary engine, native desktop presentation and integration |
| C# | Gameplay and reusable simulation logic where practical |
| GDScript | Optional presentation scripting, not another engine |
| Python | Mechanical artwork processing, generation and validation |
| Godot shaders | 2D depth, light, weather, elemental effects |
| JSON | Gameplay definitions and asset metadata |
| GitHub Actions | Automated tests and builds |
| Steamworks | Commercial distribution and appropriate platform integration |

No second engine, mandatory 3D models, required generative-AI runtime or mandatory network service for core simulation. Exact dependency versions, implementation design, Steam integration details and hardware targets are not approved yet. Public free runners and cloud-first workflows are the intended development constraint; actual availability and graphical test coverage must be verified.

## One universe, multiple possible games

Game I: commercial isometric 2D colony simulation, pixel-art environments + illustrated 2.5D presentation. Game II: optional future 3D colony simulation; deferred, not a parallel development obligation.

Preserve reusable universe definitions: history, species, elements, gods, biomes, natural resources and civilization knowledge. Keep genetics, breeding, skills, economy, ecosystem behavior, progression and applicable world events independent of rendering where practical. Navigation, world generation, combat, interfaces and animation may require adaptation. Do not promise complete code reuse. No speculative universal engine, separate art framework or infrastructure project.

## Commercial and artistic constraints

Human-directed, AI-assisted development is acceptable and should be disclosed honestly. No raw unreviewed generated assets, malformed anatomy, style drift, visual noise or inconsistent provenance. Verify distribution rights for each shipped asset and the applicable Steam disclosure requirements at release time. Do not claim that every generated asset is automatically licensed or copyright-protectable.

The older catalog records freely playable open-source distribution. The newer paid Steam direction supersedes the assumption of a free-only product; whether a free compiled edition will be distributed remains open. Preserve both decisions historically. The code license has not been chosen; artwork, audio and trademarks require separate consideration. Pricing proposals, early-access plans, Workshop, demo and cloud-save features are not commitments.

## Scope

Single-player offline core gameplay; active-play simulation with pause and speed control, stops when closed. Multiplayer remains parked. Art-direction specifications are planning requirements, not proof of feasibility. The first release scope is not frozen; the next requirements review must separate technical prototype, first playable, vertical slice and commercial release.
