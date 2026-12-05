# Chapter 3 — 2D Platformer (Precision Movement)

**MASTER PROMPT: Precision 2D Platformer on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engine engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and relevant headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 platformer, eight worlds, checkpoints, aerial combat, wall-jump, dash, grapple.

Phases: (1) fixed-step sim, input-log replay, per-frame CRC; (2) eight-way input, variable jump, five-frame coyote and buffer; (3) swept AABB, one-way platforms, slopes to 45°, moving platforms, wall-slide/jump, air-dash cooldown; (4) atlas animation, flip, dust/trail particles; (5) tiled JSON levels, three parallax layers, palette-cycled tiles, look-ahead camera; (6) HUD, collectibles, checkpoints, timer, pause, world map; (7) OS windowing/input then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
