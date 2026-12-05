# Chapter 6 — 3D Racing Game

**MASTER PROMPT: 3D Racing Game on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 racer, eight tracks, twelve vehicles, drift, time trial and circuit, split-screen two-player.

Phases: (1) fixed-point fixed-step sim, replay, per-frame CRC; (2) analog steering/throttle/brake/handbrake/boost, gamepad and keyboard; (3) four-wheel raycast suspension, drift friction model, boost heat, wall/car collision; (4) vehicle meshes, wheel rotation, smoke, flames, skid marks, visual damage; (5) spline tracks, ordered checkpoints, elevation, scenery LOD, minimap; (6) HUD, split-screen viewports, ghost car replay; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
