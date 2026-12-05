# Chapter 13 — Motorcycle Racing Game

**MASTER PROMPT: Motorcycle Racing Game on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

Target: 1920×1080 arcade motorcycle racer, twelve bikes, eight tracks, career mode, lean-driven handling, wheelie and stoppie, surface grip zones, split-screen two-player. Deterministic crash state with fixed animation; no ragdoll.

Phases: (1) fixed 60 Hz step, input-log replay, per-frame CRC covering lean angle and rate, contact states, speed, yaw, grip state, crash state, and race position ordering; (2) lean axis, throttle, front and rear brake, weight shift, reset; analog and smoothed keyboard; (3) single-track model: lean integration, turn radius as a function of lean and speed, grip as a function of lean and surface, longitudinal force limits, wheelie and stoppie thresholds, deterministic crash transition and duration; (4) bike lean roll, rider posture, wheel spin and steer, knee-slider sparks, wheelie/stoppie/crash animations, banked chase camera with horizon limit; (5) spline tracks, ordered checkpoints, kerb and run-off grip zones, wet-line grip, racing-line AI that leans through the same grip model; (6) HUD with speed, gear, lap, position, times, lean indicator, grip warning, wheelie/stoppie indicators, minimap, split-screen viewports, ghost car, career screen; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

Constraints: Right-handed Y-up, depth in [0,1]. No wall-clock or render-rate input in simulation; lean smoothing in simulation space. Grip evaluated as a curve on a quantized lean grid, not a floating-point table lookup. Collision hull tested across the full lean range. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every bike, track, and atlas loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

Output per task: Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.
