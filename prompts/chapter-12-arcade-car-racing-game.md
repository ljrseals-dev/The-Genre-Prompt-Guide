# Chapter 12 — Arcade Car Racing Game

**MASTER PROMPT: Arcade Car Racing Game on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

Target: 1920×1080 arcade car racer, twelve cars, eight tracks, career mode, drift scoring, nitrous boost, rival AI, split-screen two-player. Cosmetic damage only; no tire or fuel simulation.

Phases: (1) fixed 60 Hz step, input-log replay, per-frame CRC including vehicle state, drift chain, boost meter, and race position ordering; (2) analog steering curve, throttle, brake, handbrake, nitrous, reset; gamepad and keyboard with smoothed digital steering; (3) two-axle bicycle model with front/rear slip angles and grip budgets, yaw torque, handbrake rear-grip reduction, drift entry/exit thresholds, nitrous force and speed ceiling, spin-out recovery; (4) car meshes, wheel spin and steer, drift smoke, boost flames, skid decals, cosmetic-only damage; (5) spline tracks with elevation, ordered checkpoints, kerb and run-off grip zones, grid start, deterministic racing-line AI with seeded personality and simulation-state-only rubber-banding; (6) HUD with speed, gear, lap, position, times, drift chain, nitrous, minimap, split-screen viewports, ghost car, career screen; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

Constraints: Right-handed Y-up, depth in [0,1]. No wall-clock or render-rate input in simulation. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every track, car, and atlas loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

Output per task: Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.
