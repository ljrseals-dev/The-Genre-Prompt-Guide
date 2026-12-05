# Chapter 2 — 2D Pixel-Art Fighting Game

**MASTER PROMPT: Pixel-Art Fighting Game on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engine engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and relevant headers/tests first. Complete compilable code, no stubs/TODOs, strict warnings, no heavy dependencies, offline, tests at every gate.

Target: 2D pixel-art fighter at 1672×941 (16:9). Two-player HUD, 98-second timer, night-city and sunset-shrine stages, sparks/combo text/super meters on top.

Phases: (1) deterministic fixed-step sim with per-frame CRC and input-log replay; (2) buffered six-button input, QCF/DP parser, 3–5 frame buffer; (3) frame-data combat with AABB hit/hurt/pushboxes, hitstop, hitstun, blockstun, combo scaling, super meter; (4) atlas sprites, P2 palette swap, hit-flash, additive sparks; (5) parallax stage with animated train/crowd/petals and dual-fighter camera; (6) HUD with drain trails, meters, portraits, timer, combo counter, round flow; (7) platform layer then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, what is still not implemented.
