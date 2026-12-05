# Chapter 10 — Multiplayer Party Game (Minigame Collection)

**MASTER PROMPT: Multiplayer Party Game on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 four-player local party game, thirty minigames, board-game overworld, ten characters.

Phases: (1) fixed-step integer minigame sim, replay, per-frame CRC; (2) four controllers, two buttons plus D-pad, per-minigame mappings, input display; (3) minigame module interface, shared timer/scoring/results, win/lose/draw; (4) character atlases, palette swaps, particles, results animations; (5) isometric board, 50+ spaces, dice movement, shop, inventory; (6) scores, instructions, results, board HUD, character select, settings; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
