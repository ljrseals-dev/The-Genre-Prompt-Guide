# Chapter 4 — Top-Down Twin-Stick Shooter

**MASTER PROMPT: Top-Down Twin-Stick Shooter on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

Target: 1920×1080 two-player co-op wave shooter, ten enemy types, five bosses, bullet-hell patterns, pickups, destructible cover.

Phases: (1) fixed-step sim with replay and per-frame CRC; (2) twin-stick input with 15% deadzone; (3) pooled projectiles (1000+), AABB collision, ricochet max three bounces, explosion falloff; (4) atlas sprites, muzzle flashes, casings, particles, screen shake, hit-flash; (5) tile arena, destructible cover, A* spawn pathfinding, aim-look-ahead camera; (6) HUD, waves, boss bar, upgrades; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

Constraints: Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md after tests pass only.

Output: Files changed, tests added, exact build/test commands, not-yet-implemented list.
