# Chapter 8 — Roguelike Deckbuilder

**MASTER PROMPT: Roguelike Deckbuilder on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 deckbuilder, procedural runs, four classes, 200+ cards, 50+ relics, permadeath.

Phases: (1) seeded RNG, run seed display, run replay, per-turn state hashes; (2) click/drag cards, end turn, potions, relics, keyboard shortcuts; (3) energy combat, card effects, enemy intent, status stacks; (4) card art, character/enemy sprites, particles, intent icons, damage popups; (5) node-graph map, room types, rewards, relics; (6) HUD with health/energy/block/hand/piles/deck/relics/map/summary; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
