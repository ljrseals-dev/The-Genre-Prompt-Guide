# Chapter 14 — Arcade Architecture

**MASTER PROMPT: Arcade-Style Game with Coin-Op Shell on Engine Workspace**

Paste-ready master prompt. Replace bracketed placeholders (such as [GAME TITLE]) before use.

Role: Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

Target: [ARCADE SUBGENRE] at a fixed internal resolution, integer-scaled to the display. Coin-op shell with attract mode, credits, lives, continues, high score NVRAM, service menu, and watchdog recovery.

Phases: (1) deterministic fixed-step simulation with per-frame CRC and input-log replay; (2) input at simulation rate with a documented one-to-two-frame latency budget; (3) gameplay per subgenre (see catalog) with score as an ordered event log, combo and multiplier frame windows, and deterministic rank that reads simulation state only; (4) sprites with strict layer budget, integer scaling, and cosmetic RNG in a separate stream; (5) stages or arenas with deterministic spawns and scroll-lock boundaries; (6) shell: attract mode replaying a recorded input log with an asserted CRC sequence, coin insertion with debounce and cap, start consuming one credit, continue countdown with exact expiry frame and grace window, high score table with version tag, checksum, tie-break rule, and corruption fallback, service menu settings applied at run start and included in the run's initial CRC, watchdog recovery to attract; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi rendering identical frames.

Shell/simulation boundary: the simulation never reads credits. Continue is an explicit handshake: simulation reports exhaustion, shell answers with a continue boolean, simulation revives into a defined state or ends the run.

Constraints: Right-handed Y-up, depth in [0,1]. Rank and difficulty read simulation state only, never wall-clock or render rate. Loop counter and loop difficulty scaling are simulation state and CRC'd. NVRAM writes are shadow-buffered, checksummed, and atomic. Hostile-input tests for every loader including NVRAM: truncation, corruption, all-0xFF, all-0x00, absurd record counts. Update IMPLEMENTATION_STATUS.md only after tests pass.

Output per task: Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.
