# Chapter 5 — Turn-Based Tactical RPG

**MASTER PROMPT: Turn-Based Tactical RPG on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 grid tactics, 8×8–16×16, six classes, twenty enemy types, optional permadeath, height/cover/flanking.

Phases: (1) integer grid, seeded RNG, action-log replay, per-turn CRC; (2) grid cursor, selection, ability menu, end turn, mouse; (3) initiative queue, hit chance with flanking/height/cover, damage formula, status durations; (4) unit atlases, portraits, range highlights; (5) elevation 0–3, cover, animated terrain, 90° camera snap, zoom; (6) unit panel, turn order, tooltips, damage preview, victory/defeat, upgrades; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
