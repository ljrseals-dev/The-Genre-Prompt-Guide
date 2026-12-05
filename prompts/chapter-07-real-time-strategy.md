# Chapter 7 — Real-Time Strategy

**MASTER PROMPT: Real-Time Strategy on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 RTS, four factions, twenty unit types each, resources, base building, tech trees, fog of war, eight-player lockstep.

Phases: (1) lockstep with three-frame input delay, per-frame CRC, desync detection; (2) box selection, move/attack/patrol/hold, build menu, control groups, minimap; (3) navmesh A* and flow fields, formations, attack-move, focus-fire, avoidance, projectiles; (4) unit atlases, team-color swaps, fog layers, destruction animations; (5) heightmap terrain, resources, building validation, day/night; (6) resources, unit panel, command card, minimap, production queue, tech tree, diplomacy; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
