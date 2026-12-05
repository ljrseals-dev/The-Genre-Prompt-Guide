# Chapter 9 — Metroidvania

**MASTER PROMPT: Metroidvania on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 Metroidvania, interconnected world, eight abilities, five bosses, 30% optional content.

Phases: (1) fixed-step sim, replay, per-frame CRC; (2) movement/jump/attack/dash/ability toggle/context interactions; (3) double jump, air-dash, wall-cling, grapple, morph ball, phase dash with strict point/wall validation; (4) atlases per state/ability, particles, boss phases, map reveal; (5) 200+ rooms, transitions, fast travel, fog map, breakables, secrets; (6) HUD, ability icons, map, boss bar, acquisition, inventory, completion; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
