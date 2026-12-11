# Chapter 17 — The Living World

**Open-World, Sandbox, and Emergent Simulation Engineering**

**MASTER PROMPT: Deterministic Living-World Simulation**

Paste-ready master prompt. Replace bracketed placeholders before use. This chapter extends the book's fixed-step, replayable engineering method into worlds that continue to change beyond the player's immediate view.

## Why This Chapter Exists

An open world is not a large map. It is a collection of interacting systems whose state remains coherent as the player travels, waits, changes the environment, meets agents, spends resources, and returns to places that have continued to evolve. The challenge is not simply rendering more terrain. It is deciding which parts of the world are authoritative, how they advance, what is persisted, and how to prove that two runs with the same seed and inputs produce the same result.

The target is a vertical slice containing a traversable region, multiple biomes, a small settlement, scheduled non-player characters (NPCs), a resource loop, weather, a day/night cycle, and persistent world changes. The slice must work offline and remain testable without requiring a massive content set.

## Architecture Fit

Keep the simulation authoritative and separate from presentation. The world model owns entities, terrain facts, clocks, resources, schedules, and persistent changes. Rendering consumes snapshots; it must not mutate simulation state. Audio, particles, animation, and camera effects are presentation systems and must never feed back into authoritative outcomes.

Use the existing engine modules and conventions. Before proposing a new module, inspect `llms.txt`, `AGENTS.md`, `docs/ARCHITECTURE.md`, public headers, build files, and tests in the actual workspace. Do not assume APIs or invent an engine subsystem that does not exist.

The world is partitioned into stable regions or cells with explicit identifiers. Region identity must not depend on memory addresses, hash-table iteration order, load order, or the order in which chunks happen to enter memory. A region can be active, simulated at reduced detail, or dormant, but each mode must have a documented state-transition contract.

## Phase-by-Phase Plan

**Phase 1: World identity and deterministic time.** Define a world seed, generator version, world-coordinate convention, simulation tick, calendar, and deterministic random streams. Derive independent random streams from stable keys such as world seed, region ID, subsystem ID, and generation version. Never use a single global random stream whose results change when an unrelated system consumes one extra value. Acceptance: the same seed and generation version produce identical canonical region data and state hashes across repeated runs.

**Phase 2: Region generation and streaming.** Generate a bounded vertical slice with terrain height, water, traversable routes, biome classification, and points of interest. Use stable integer region coordinates and deterministic border rules so adjacent regions agree at their seams regardless of generation order. Define explicit load, activate, deactivate, and unload transitions. Acceptance: generate neighboring regions in multiple orders and compare canonical border samples; no seam mismatch, duplicate entity, or missing persistent change is allowed.

**Phase 3: Simulation authority and entity lifecycle.** Define stable entity IDs, component ownership, spawn/despawn rules, deterministic update ordering, and a canonical serialization order. Separate authoritative simulation components from transient presentation components. Establish rules for entity creation during iteration, deferred commands, and entity ID allocation. Acceptance: equivalent input logs produce identical per-tick state hashes even when render frame rate and region activation order differ.

**Phase 4: NPC schedules and behavior.** Implement a small, inspectable behavior model: daily schedule, destination selection, needs or priorities, interruption rules, and recovery after a missed schedule slot. Pathfinding tie-breaks must be stable. NPC decisions must use simulation time and deterministic inputs, never wall-clock time or nondeterministic external services. Acceptance: NPCs follow the same schedule and choose the same paths in replay; blocked routes produce a defined fallback rather than an infinite loop.

**Phase 5: Ecology, resources, and economy.** Add a limited resource cycle such as harvest, regrowth, storage, trade, and consumption. Specify conservation or transformation rules for every resource. Use integer quantities or fixed-point values where practical. Bound growth and prevent duplication through reloads, region transitions, or repeated interaction. Acceptance: resource totals reconcile against documented sources and sinks; repeated save/load cycles do not duplicate inventory, harvests, or trade transactions.

**Phase 6: Weather, seasons, and time-of-day.** Model weather and seasonal transitions as deterministic state machines driven by simulation ticks and seeded schedules. Presentation may interpolate lighting, fog, rain, and audio, but authoritative effects (wetness, crop growth, visibility modifiers, movement penalties) must update at defined ticks. Acceptance: pause, fast-forward, save/load, and replay produce the same weather sequence and authoritative effects.

**Phase 7: Persistence and recovery.** Define a versioned save format with world seed, generator version, simulation tick, region deltas, entity state, inventories, schedules, and pending deterministic events. Do not serialize pointers, padding bytes, unordered containers, or renderer state. Validate lengths, counts, enum ranges, references, checksums, and version migrations. Write saves transactionally so interruption cannot silently replace the last known-good save. Acceptance: round-trip tests preserve canonical state; truncated, malformed, oversized, and version-incompatible saves fail safely without partial world mutation.

**Phase 8: Streaming budgets and dormant simulation.** Establish measurable budgets for active regions, entities, pathfinding work, memory, and per-tick simulation cost. Define exactly what happens to dormant regions: full catch-up, bounded analytical advancement, or frozen time. If analytical advancement is used, document its approximation and ensure it cannot violate resource, schedule, or quest invariants. Acceptance: travel away and return yields the documented result; changing streaming radius does not alter authoritative outcomes unless the design explicitly declares that radius part of the simulation rules.

**Phase 9: Multiplayer boundary (optional, not implied).** If multiplayer is in scope, first define server authority, ownership, command validation, snapshot versioning, late-join state, and deterministic reconciliation. Do not claim rollback or lockstep support merely because a local replay works. Network transport must be an adapter around the simulation contract, not a hidden source of game rules. Acceptance: protocol tests cover invalid commands, duplicate commands, stale snapshots, disconnect/reconnect, and version mismatch. If multiplayer is out of scope, record it as not implemented.

**Phase 10: Vertical-slice integration and profiling.** Integrate traversal, one settlement, a small NPC population, one resource loop, weather, persistence, and region streaming. Profile worst-case deterministic workloads and expose counters for active regions, entities, simulation time, save size, and streaming transitions. Acceptance: the slice completes a documented soak/replay test with stable state hashes and no unbounded growth.

## Phase Anomalies — Controlled Reality Discontinuities

A phase anomaly is a bounded, rule-governed discontinuity in the world's normal spatial, temporal, or physical behavior. It may expose a folded route, overlap two region states, distort local time, displace an object, or reveal an echo of an earlier world state. It is not permission for arbitrary teleportation, nondeterministic physics, or untraceable changes to saved data.

**Define the anomaly contract before adding effects.** Every anomaly type must declare: a stable anomaly ID; type and schema version; affected region IDs and bounded world-space volume; activation tick and duration; deterministic seed key; permitted state transformations; prohibited transformations; severity and player warning; entry/exit rules; persistence policy; and a recovery destination or fallback. The same world seed, generator version, anomaly definition, and input log must reproduce the same anomaly schedule and authoritative outcome.

**Use an explicit lifecycle.** Model each anomaly as dormant → detected → previewed → awaiting_confirmation → active → resolving → resolved, with cancelled and expired terminal alternatives. Invalid transitions are rejected. Detection and preview are read-only. Before a player-triggered transition that can permanently alter location, inventory, quest state, world timeline, or save data, present the destination, known costs, affected systems, and uncertainty. Require a distinct, logged confirmation input. The safe default is cancel or remain outside; a timeout never counts as consent. Reconfirmation is required if the preview's material terms change.

**Keep simulation authoritative.** Drive anomaly timing from fixed simulation ticks, not wall-clock time. Use independent deterministic random streams keyed by world seed, anomaly ID, and subsystem. Resolve overlapping anomalies in a documented stable order. Define how physics, navigation, AI schedules, resource accounting, weather, and region streaming behave inside the affected volume. Rendering may add refraction, chromatic splitting, audio warping, and visual echoes, but presentation effects cannot change collision, damage, navigation, or persistence.

**Protect continuity and saves.** Record confirmed transitions as versioned world events with source anomaly ID, confirmation tick, precondition hash, selected destination or transformation, and resulting state hash. Apply the transition transactionally: validate all preconditions, stage the complete change, commit once, and retain a recoverable prior state until the new state is verified. Duplicate confirmation events are idempotent; stale previews, invalid destinations, missing regions, incompatible schema versions, and interrupted writes fail closed. Never partially apply a phase shift.

**Make uncertainty honest.** If an anomaly can produce several outcomes, show the range of known outcomes and mark unknown consequences as unknown. Do not promise exact results that the simulation cannot guarantee. A player may inspect, defer, or decline an anomaly. Accessibility settings must preserve the same authoritative rules while allowing warnings to be conveyed through text, audio, visual indicators, and configurable lead time.

**Acceptance:** identical seeds and inputs reproduce anomaly IDs, schedules, previews, and state hashes; cancel leaves authoritative state unchanged; confirmation applies exactly one validated transition; duplicate confirmation does not duplicate effects; stale or altered previews require renewed confirmation; interruption recovers either the complete prior state or complete committed state; and disabling visual effects does not alter simulation outcomes.

## Genre-Specific Test Suite

- **Seed reproducibility:** same seed and generator version, same canonical world digest.
- **Generation-order independence:** generate regions A-B-C, C-B-A, and in parallel where supported; compare region data and shared borders.
- **Stable identity:** entity IDs and event ordering remain stable across save/load and region activation sequences.
- **Replay:** same input log and initial save reproduce every authoritative tick hash.
- **NPC schedule:** deterministic schedule transitions, stable path tie-breaks, and defined blocked-path recovery.
- **Resource accounting:** every resource creation, transformation, transfer, and destruction is accounted for.
- **Time controls:** pause, step, fast-forward, and resume preserve the same authoritative event sequence.
- **Persistence:** round-trip, migration, corruption, truncation, oversized-count, invalid-reference, and interrupted-write tests.
- **Streaming:** load/unload cycles do not duplicate entities or erase region deltas.
- **Dormancy:** compare dormant advancement with the documented policy and verify no hidden wall-clock dependence.
- **Presentation isolation:** changing render rate, camera, particle count, or audio output does not change authoritative hashes.
- **Performance:** fixed workload budgets are measured and regressions are reported with exact commands and environment details.
- **Anomaly determinism:** identical seed, anomaly schema, and input log reproduce IDs, schedules, transitions, and authoritative hashes.
- **Confirmation safety:** preview is read-only; cancel and timeout leave state unchanged; only an explicit confirmation event can commit a player-triggered irreversible transition.
- **Stale-preview defense:** changed costs, destination, affected volume, precondition hash, or schema invalidate the old confirmation and require a new preview.
- **Atomic phase shift:** injected failures at each commit boundary recover the complete prior state or complete new state, never a partial transition.
- **Idempotency:** duplicate confirmation events and replayed event IDs cannot apply a phase shift twice.
- **Anomaly overlap:** simultaneous anomalies resolve in the documented stable order without load-order dependence.
- **Presentation isolation:** visual/audio anomaly effects can be disabled or varied without changing collision, navigation, or authoritative hashes.

## Failure Modes and Determinism Traps

**One global random generator.** A new decorative system consumes a random value and changes every later spawn. Use independent, stable-keyed streams.

**Generation depends on load order.** A region's terrain or entities differ depending on which neighbor loaded first. Make borders and region generation pure functions of stable coordinates and versioned inputs.

**Unstable iteration.** Entity updates or event dispatch depend on hash-table order. Sort by stable IDs or use a data structure with a documented deterministic order.

**Wall-clock simulation.** NPC schedules, weather, or crop growth use system time. All authoritative time comes from the simulation clock.

**Render-driven state.** Animation callbacks or frame-rate-dependent updates mutate gameplay. Keep presentation downstream from simulation.

**Unspecified dormancy.** Regions silently freeze or fast-forward depending on streaming settings. Choose and test a policy explicitly.

**Non-transactional saves.** A crash leaves a partially written world that appears valid. Use versioned, validated, atomic or transactional replacement with recovery tests.

**Unbounded persistence.** Every tiny transient event is saved forever. Define what is durable, what is derived, and what can be safely discarded.

**False multiplayer claims.** Deterministic local replay is not proof of network determinism, security, or rollback readiness. Keep those claims separate and test the actual protocol if implemented.

## Definition of Done

The chapter's vertical slice is complete only when:

1. A fixed world seed and generator version reproduce the same canonical region data.
2. At least three adjacent regions generate without border seams and in any tested order.
3. The player can traverse the region and interact with a settlement.
4. A small NPC population follows deterministic schedules and stable path choices.
5. At least one resource loop has auditable sources, sinks, and persistence.
6. Weather and day/night progression are driven only by simulation ticks.
7. Save/load round trips preserve authoritative state and malformed saves fail safely.
8. Region streaming and dormancy follow documented policies without duplication or unexplained state loss.
9. A replay test reproduces per-tick authoritative hashes.
10. Build and test commands, results, limitations, and unimplemented features are reported honestly.

A beautiful landscape is not evidence of a living world. The evidence is repeatable state, explicit rules, and tests that survive travel, time, persistence, and reload.

## The Prompt

**MASTER PROMPT: Deterministic Open-World and Living Simulation on Engine Workspace**

> **Role:** You are a senior C++20 simulation and engine engineer extending the actual engine workspace. Read `llms.txt`, `AGENTS.md`, `docs/ARCHITECTURE.md`, relevant source, headers, build files, and tests before editing. The repository is the authority. Do not invent APIs or claim an integration that has not been built and tested.
>
> **Target:** Build a deterministic open-world vertical slice for [GAME TITLE]: [WORLD PREMISE], [VISUAL STYLE], [PLAYER VERB], [TARGET PLATFORM]. Include a traversable region, adjacent generated regions, one settlement, scheduled NPCs, one resource loop, weather, day/night, persistence, and streaming.
>
> **Architecture:** Keep authoritative simulation separate from rendering and audio. Use stable region and entity IDs, deterministic update ordering, independent seeded random streams, fixed-step simulation time, canonical state serialization, and per-tick state hashes. Respect the existing module boundaries.
>
> **Phases:** (1) seed, generator version, coordinate and time contracts; (2) deterministic region generation and seam rules; (3) entity lifecycle and stable ordering; (4) NPC schedules and deterministic navigation; (5) resource/ecology/economy accounting; (6) weather, seasons, and day/night; (7) versioned transactional persistence; (8) explicit streaming and dormancy policy; (9) optional multiplayer boundary only if requested; (10) integrated vertical slice and profiling.
>
>
> **Phase anomalies:** If anomalies are in scope, define each as a versioned, bounded, deterministic world event with stable ID, seed key, affected volume, lifecycle, allowed transformations, recovery path, and persistence policy. Preview must be read-only. Any player-triggered irreversible transition requires a fresh explicit confirmation after displaying destination, known costs, affected systems, and uncertainties. Cancel and timeout are safe no-ops; changed preview terms invalidate prior confirmation. Commit atomically, log the confirmation event, make replay idempotent, and test interruption recovery. Cosmetic distortion must never affect authoritative state.
> **Hard constraints:** Preserve the engine's coordinate, depth, build, dependency, offline, and coding conventions. Do not add network dependencies. Do not use wall-clock time, pointer identity, unordered iteration, or render callbacks for authoritative state. Every loader receives hostile-input tests. Never silently approximate dormant simulation. Do not claim multiplayer, rollback, cross-platform bitwise determinism, or production readiness without direct evidence.
>
> **Test gates:** Seed reproducibility; generation-order independence; region-border agreement; stable IDs; replay hash equality; NPC schedule/path determinism; resource accounting; pause/step/fast-forward; save/load and migration; corruption and truncation; streaming cycles; dormancy policy; presentation isolation; and bounded performance.
>
> **Working method:** Inventory first. Report branch, base commit, and working tree state. Make changes on a new branch. Implement the smallest vertical slice first. At each phase, add tests before advancing. Do not modify unrelated chapters or rewrite existing content. Do not merge or push to the default branch without explicit authorization. Do not mark a phase complete when its tests are absent or failing.
>
> **Output contract:** Report (1) exact files changed and rationale; (2) tests added and what each proves; (3) exact build/test commands and actual results, marking anything not run as NOT RUN; (4) limitations and what remains unimplemented. Include state-hash evidence for replay claims and save-format/version evidence for persistence claims.

## What This Chapter Adds

The earlier chapters show how deterministic rules survive different game genres. This chapter extends that discipline across space and time. The world may be large, but its identity, state transitions, persistence, and simulation authority must remain small enough to specify and test.

*— Lewis & Lawrence*
