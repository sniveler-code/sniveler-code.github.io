# 👋 BurstNav Free — ECS Pathfinding for Unity DOTS

**BurstNav Free** is a zero-allocation navigation package for Unity DOTS: a baked polygon graph feeds a **parallel** flat A* search, the search pulls the corridor through a funnel once and stores the smoothed `float2` waypoints in a **ping-pong arena**, and a steering chain turns that corridor into velocity with smooth acceleration, rotation and spatial-hash separation. Every stage is a Burst-compiled job reading chunk arrays — no `NavMeshAgent`, no MonoBehaviours, no per-frame allocations.

> 💡 **Why not `NavMeshAgent`?**
> `NavMeshAgent` is an object-oriented wrapper around a managed navigation world. One agent per MonoBehaviour means one transform sync, one callback and one managed object per unit. BurstNav keeps the whole agent state in ECS components and resolves paths and velocity inside Burst jobs, so thousands of agents cost chunk iteration instead of main-thread calls.

***

#### ✨ Core Features

* 🧊 **Static polygon graph in a blob asset** — one immutable `BlobAssetReference<BnMeshGraphBlob>` shared by every job. Bake it from a grid (`BnMeshAuthoring`) or from an arbitrary triangle mesh (`BnNavMeshAuthoring`). No graph copies, no per-agent topology.
* ⚡ **Parallel flat A\*** — `BnPathfindingSystem` runs `BnPathfindJob` with `ScheduleParallel`; every worker thread gets its own scratchpad from `BnPathScratchpadPool` via `[NativeSetThreadIndex]`. Steady-state allocation is exactly zero.
* 📦 **External path storage** — `BnPathStorageSystem` keeps all corridors in one lock-free `BnPathArena` of `float2` waypoints with atomic allocation and Burst compaction. `BnAgentPath` is a slot (start index + count), not a per-agent buffer.
* 🎯 **Funnel + smooth steering** — `BnFunnel.StringPull` (SSFA) runs once per path during pathfinding; `BnFunnel.Solve` follows the smoothed corners, then `BnAvoidanceSteeringJob` applies acceleration- and rotation-limited steering plus spatial-hash Boids separation.
* 🧩 **One dominant agent archetype** — `BnAgentSteering`, `BnAgentPath`, `BnAgentPathRequest`, a shared `BnAgentSettings` and two enableable toggles. Position lives in `LocalTransform`. One archetype means dense chunks.
* ⏸️ **Deferred, allocation-free command buffers** — request and steering toggles flip enable bits through `EndSimulationEntityCommandBufferSystem`; nothing completes a job on the main thread.
* 🧪 **EditMode and PlayMode tests** — the package ships a NUnit suite under `Tests` plus three runnable samples.

***

#### 🧭 How the pipeline fits together

```text
BnBlobMeshGraph (singleton)
  -> BnMeshGraphBlob (blob asset, from BnMeshAuthoring or BnNavMeshAuthoring)
  -> BnPathfindingSystem / BnPathfindJob (parallel)
       BnAStar.FindPath over a per-thread BnPathScratchpad
       BnFunnel.StringPull (SSFA once per path)
  -> BnPathStorageSystem arena (float2 waypoints) + BnAgentPath slot
  -> BnSteeringSystem
       BnFunnelJob            -> BnAgentSteering.DesiredVelocity
       BnBuildSpatialHashJob + BnAvoidanceSteeringJob
                              -> separation + smooth accel/rotation -> BnAgentSteering.Velocity
       IntegrateJob           -> LocalTransform.Position
```

Read [How It Works](3.-how-it-works.md) for the data passing through each arrow, or jump to [Quick Start](2.-quick-start.md) to get one agent moving.

***

#### 📦 Package Facts

| Property | Value |
|---|---|
| Package name | `sniveler-code.dev.burstnav-ecs` |
| Display name | BurstNav Free |
| Version | 1.2.0 |
| Minimum Unity | 2022.3 |
| Runtime assembly | `SnivelerCode.BurstNav.Runtime` (root namespace `BurstNav`) |
| Namespaces | `BurstNav.Core`, `BurstNav.Systems`, `BurstNav.Authoring` |
| Dependencies | `com.unity.entities` 1.2.4, `com.unity.burst` 1.8.12, `com.unity.collections` 2.4.0, `com.unity.mathematics` 1.3.1 |
| Verified host | Unity 6000.5.2f1 with `com.unity.entities` 6.5.0 |
| License | MIT |
| Editor tooling | None — no windows, no define symbols, no project settings |

***

#### 🚀 What ships in the box

| Layer | Implementation | Main types |
|---|---|---|
| Navigation graph | Static polygon graph in a blob asset | `BnMeshGraphBlob`, `BnPolygon`, `BnLinkData` |
| Graph owner | Singleton component pointing at the blob | `BnBlobMeshGraph` |
| Graph baking | Grid or arbitrary triangle mesh | `BnMeshAuthoring`, `BnNavMeshAuthoring` |
| Search | Parallel flat A* with a per-thread scratchpad pool | `BnAStar`, `BnPathScratchpad`, `BnPathScratchpadPool`, `BnLinkFilter` |
| Path storage | Ping-pong external arena of `float2` waypoints | `BnPathStorageSystem`, `BnPathArena`, `BnAgentPath` |
| Steering | Funnel over smoothed corners, then smooth accel/rotation | `BnFunnel`, `BnFunnelJob`, `BnAvoidanceSteeringJob` |
| Separation | Spatial-hash Boids separation between neighbours | `BnSpatialHash`, `BnAvoidanceSteeringJob` |
| Integration | Position advanced by velocity and delta time | `IntegrateJob` |
| Agent settings | Shared component: speed, acceleration, turn rate, radius | `BnAgentSettings` |
| Agent authoring | One dominant agent archetype | `BnAgentAuthoring` |

Three samples are included: **Hello Navmesh** (one agent patrolling a 4 × 4 grid), **Funnel Steering** (four agents crossing a 6 × 6 grid on diagonals) and **Stress Test** (10 000 agents through a 160 × 48 metre field). All are imported from the Package Manager **Samples** tab.

***

#### ⚠️ What Free deliberately does not do

Free is a static-level steering pipeline with lightweight crowd separation. It has **no full local-avoidance solver** (no RVO/ORCA velocity obstacles), **no dynamic obstacles** and **no door/area gating in the bundled systems** — the separation stage nudges neighbours apart but does not regulate queueing or doorway throughput. If a level needs crowds that queue at doors, obstacles that move, or per-agent access control, read [Limitations & Scope](5.-limitations-and-scope.md) before you commit to the package.

***

#### 📚 How this documentation is organised

* **Getting Started** — install the package, bake a graph, spawn an agent and issue the first request.
* **Core** — the frame-by-frame pipeline and the full runtime API for requests, search and steering.
* **Reference** — every component, job and system, the blob memory layout, and the tuning knobs that actually exist.
* **Handbook** — the exact scope of Free and a symptom-to-cause troubleshooting table.

Core types live in `BurstNav.Core`, systems in `BurstNav.Systems` and authoring in `BurstNav.Authoring`; every code snippet on these pages compiles against `SnivelerCode.BurstNav.Runtime`.