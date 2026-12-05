# Chapter 15 — Case Study

**MASTER PROMPT: Overhead 2D Spy Hunter–Style Driving Combat on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

Target: Overhead vertical-scroll driving combat, 1920×1080 display, alternating two-player. Player vehicle is a car that transforms into a boat on water segments. Weapons: forward machine guns, stern-dropped oil slick, stern-dropped smoke screen, and a Weapons Van rendezvous that upgrades the arsenal. Enemies: cars, armored cars, limousines, motorcycle gangs, helicopters, boats.

World model: The route is a directed graph of typed segments (road, bridge, dirt, water, tunnel) with length, width function, surface grip, scenery, and spawn table. Fork nodes have two outgoing edges; the player's lateral position at the split frame selects the edge by a documented threshold with a documented tie-break. The display scrolls from the simulation's distance scalar; scroll offset is render-only and excluded from the CRC. Entities store relative Δdistance and normalized lateral in [0,1].

Phases: (1) fixed-step sim with distance, lateral, speed, input-log replay, per-frame CRC; (2) steer, throttle, brake, fire, oil, smoke — analog and smoothed keyboard; (3) route graph, fork selection, segment transitions, derived turn arrows, lookahead streaming; (4) car hull with surface-dependent grip, swept AABB collision, deterministic death and respawn with documented invulnerability window and deterministic enemy clearing; (5) machine guns with frame-counted rate and lifetime, world-space oil slick with distance lifetime and segment binding, smoke cloud that debuffs pursuing-enemy targeting, Weapons Van with documented dock distance window and lateral tolerance; (6) boat hull and the transformation state machine with exact transition frames and documented speed handling; (7) enemy catalog and a seeded spawn director keyed to distance, reading simulation state only, with rank-based escalation; (8) HUD with score event log, arrows, weapons and ammo, high score; alternating two-player state isolation; OS windowing and input; Vulkan/D3D12/Metal/WebGPU behind engine-rhi rendering identical frames.

Constraints: Right-handed Y-up, depth in [0,1]. Simulation state never reads wall-clock time, render offsets, or draw order. Spawns keyed to distance, never to scroll offset. Oil slicks and smoke persist in world space. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every route, segment, sprite, and high score loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

Output per task: Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.
