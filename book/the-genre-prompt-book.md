# The Genre Prompt Book

**Deterministic Game Engineering, One Genre at a Time**

Lewis James Seals Jr. & Lawrence James Seals

Published by Lewis Seals Publishing L3C

![Cover](../assets/cover.png)

## Contents

- Foreword — Two Brothers, One Engine
- Introduction — How to Use This Book
- Chapter 1: The Universal Master Prompt
- Chapter 2: 2D Pixel-Art Fighting Game
- Chapter 3: 2D Platformer (Precision Movement)
- Chapter 4: Top-Down Twin-Stick Shooter
- Chapter 5: Turn-Based Tactical RPG
- Chapter 6: 3D Racing Game
- Chapter 7: Real-Time Strategy
- Chapter 8: Roguelike Deckbuilder
- Chapter 9: Metroidvania
- Chapter 10: Multiplayer Party Game (Minigame Collection)
- Chapter 11: The Engine — ljrseals-dev/game-engine-docs
- Chapter 12: Arcade Car Racing Game
- Chapter 13: Motorcycle Racing Game
- Chapter 14: Arcade Architecture — The Complete Brain Dump
- Chapter 15: Case Study — Overhead 2D Spy Hunter
- Chapter 16: The Narrative Engine — A Master Prompt for Roles, Plots, and Enemies
- Chapter 17: The Living World — Open-World, Sandbox, and Emergent Simulation Engineering
- Afterword — The Discipline That Transfers

---

# Foreword

*Two Brothers, One Engine*

![Foreword](../assets/chapter-art/00-foreword.jpg)

This book began as a single prompt.

One of us—Lewis—had spent weeks inside ljrseals-dev/game-engine-docs, tightening the fixed-step loop, adding CRC checks to the simulation state, and writing hostile-input tests for every loader in the tree. The other—Lawrence—kept asking the same question in different words: "Yes, but can it make a fighting game feel right?" Then a platformer. Then a shooter. Then a tactics game. The engine was sound. The question was whether the discipline that made it sound could survive contact with ten different genres.

This book is our answer. It is not a tutorial on how to write a game engine from scratch. It assumes the engine exists—engine-core, engine-physics, engine-sprites, engine-rhi, engine-audio, the whole workspace governed by llms.txt, AGENTS.md, and docs/ARCHITECTURE.md. What this book provides is a repeatable method for extending that engine into a specific genre without betraying the properties that make it trustworthy: determinism, replayability, testability, and offline operation.

We wrote it as a book of prompts because prompts are how we actually work now. A well-constructed prompt is a specification. It names the role, the constraints, the phases, the test gates, and the definition of done. It is reviewable. It is diffable. It can be pasted into an agent, a colleague's chat window, or a text file that lives next to the code. The prompt is the contract.

Each chapter follows the same skeleton so you can navigate quickly: Why This Genre, Architecture Fit, Phase-by-Phase Plan, Genre-Specific Test Suite, Failure Modes and Determinism Traps, Definition of Done, and finally The Prompt itself, paste-ready. Every chapter is self-contained. You can start at Chapter 7 if you are building an RTS and never read the others—though we think you should read Chapter 1 first, because it contains the universal rules that every later chapter inherits.

A word on what we refuse to compromise. In every genre, the simulation is deterministic and fixed-step. Inputs are logged and replays are frame-exact. Any file loader is tested against hostile input. Depth stays in [0,1]. Y is up and the coordinate system is right-handed. There are no stubs, no TODOs, no heavyweight dependencies, and no network requirement to build or test. IMPLEMENTATION_STATUS.md is updated only after tests pass. These are not preferences. They are the load-bearing walls. A genre chapter may add rooms to the house; it may not remove walls.

We have tried to be honest about difficulty. Some genres are naturally kinder to deterministic simulation—turn-based tactics, deckbuilders, fighting games with fixed timesteps. Others push back—racing physics, RTS pathfinding at scale, twin-stick bullet hell with a thousand live projectiles. In those chapters we say so, and we show where the pressure points are.

Read the chapter for your genre. Paste the prompt. Run the tests. Update the status file. Then come back and tell us what broke. That feedback loop is the whole point.

*— Lewis & Lawrence*

---

# Introduction

*How to Use This Book*

![Introduction](../assets/chapter-art/00b-introduction.jpg)

There are two ways to read this book.

The first is as a cookbook. You are building a specific game. You find the chapter that matches your genre, you copy the prompt block at the end of it, and you hand it to your agent or your team. The phases are ordered so that each one ends in a passing test suite. You do not proceed to Phase 4 until Phase 3 is green. This is the intended workflow, and it is how we use the book ourselves.

The second is as a design document about determinism. Read the chapters in order and you will notice a pattern: the same architectural concerns recur, transformed by genre. The fighting game needs frame-exact replays because rollback netcode demands it. The platformer needs them because speedrunners will notice a one-frame inconsistency. The RTS needs them because lockstep multiplayer desyncs the moment two machines disagree about a single integer. The deckbuilder needs them because a seeded run must be reproducible from a seed string alone. Different motivations, same machinery.

Three conventions apply throughout:

Phases end in tests. Every phase lists acceptance criteria that must be encoded as automated tests before the phase is considered complete. A phase without tests is not a phase; it is a hope.

Prompts are specifications. The prompt block at the end of each chapter is not decoration. It is the minimum information an agent needs to produce compilable, tested, convention-compliant code. If you change the genre's target resolution or visual style, edit the prompt, not the code, first.

The status file is sacred. IMPLEMENTATION_STATUS.md reflects reality. It is updated after tests pass, never before. If a feature is partial, it says so. If a phase is blocked, it says why.

Finally, a note on scale. Each chapter describes a game large enough to be real—eight worlds, twelve vehicles, two hundred cards, thirty minigames. You are not expected to build all of it to validate the chapter. You are expected to build the vertical slice: one world, one vehicle, twenty cards, three minigames, all of it deterministic and tested. The phases are written so that the slice comes first and the content scales afterward. Determinism is a property of the system, not of the content volume. Get the system right on a small slice and the content will follow safely.

Now: pick your genre.

---

# Chapter 1: The Universal Master Prompt

![Chapter 1](../assets/chapter-art/chapter-01.jpg)

## Why This Chapter Exists

Every genre chapter in this book inherits from this one. Before you extend the engine toward a fighting game or a racing game, you need to internalize the universal contract: the role you are playing, the documents you must read, the constraints you may not violate, and the output format you must produce. This chapter is short on genre specifics and long on discipline, because discipline is the thing that transfers.

## The Role

You are a senior C++20 engine engineer. That phrase carries weight. It means you do not guess at APIs—you read the headers. It means you do not introduce a dependency because it would be convenient—you check whether the engine already solves the problem. It means you write code that compiles under strict warnings, that has no dead branches, and that a reviewer can trace from entry point to test. It also means you read before you write: llms.txt for orientation, AGENTS.md for working rules, docs/ARCHITECTURE.md for the module boundaries, and then the relevant headers and tests for the subsystem you are about to touch.

## The Non-Negotiables

Completeness. No stubs. No TODOs. No "implementation left as an exercise." If a function is declared, it is defined and it works. If a feature is out of scope, it is not declared.

Strict warnings. The build treats warnings as errors. This is not pedantry; warnings are where undefined behavior hides, and undefined behavior is where determinism dies.

No heavy dependencies. The engine builds and tests offline. A genre may require a small, vendored, header-only utility, but it may not require a package manager, a network fetch, or a framework.

Tests at every gate. Each phase ends with tests that encode its acceptance criteria. Hostile-input tests are mandatory for any file loader—malformed JSON, truncated atlases, out-of-range indices, negative sizes, absurd counts. If a loader can be handed a file, it will eventually be handed a malicious one.

Deterministic fixed-step simulation. The simulation advances in fixed increments. Integer or fixed-point math is preferred where the genre allows it; where floating point is unavoidable, the order of operations is fixed and documented. Every frame produces a CRC of the game state.

Locked conventions. Right-handed coordinate system, Y up, depth in [0,1]. These are not revisited per genre. They are the water we swim in.

Status discipline. IMPLEMENTATION_STATUS.md is edited only after the relevant tests pass.

## The Output Contract

Every task you hand to an agent under this book must return four things: files changed (paths and a one-line rationale each), tests added (names and what they prove), exact build and test commands (copy-pasteable, no "run the usual"), and what is still not implemented (an honest list, because the next task depends on it). If an agent returns code without this quartet, the task is not done.

## Why Determinism First

It is tempting to treat determinism as a networking feature—something you add when you add multiplayer. We treat it as an architectural property you either have from the beginning or never fully recover. A deterministic simulation gives you replays, desync detection, automated regression testing, ghost cars, speedrun verification, and rollback netcode, all from the same foundation. A non-deterministic simulation gives you none of these, and retrofitting them requires rewriting the simulation.

The CRC-per-frame habit is the cheapest determinism tool you have. It costs a few cycles and it turns "the game sometimes behaves differently" into "frame 4,112 diverged, here is the input log." Build it in Phase 1 of every genre and never remove it.

## The Prompt

**MASTER PROMPT: [GAME TITLE] on Engine Workspace**

> **Role:** You are a senior C++20 engine engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and the relevant headers and tests before changing anything. Follow repo rules: complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, and tests at every gate.

>

> **Target:** A [GENRE] game at [RESOLUTION] ([ASPECT_RATIO]). [One-sentence description of the core loop and visual style.]

>

> Build in phases, each ending in tests: [insert genre phases].

>

> **Constraints:** Right-handed Y-up and [0,1] depth stay locked. Hostile-input tests are required for any file loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output per task:** Files changed, tests added, the exact build and test commands, and what is still not implemented.

## Definition of Done

Chapter 1 is done when you can recite the non-negotiables without looking, when your agent's outputs reliably contain the four-part contract, and when IMPLEMENTATION_STATUS.md in your workspace is an accurate map rather than an aspiration.

---

# Chapter 2: 2D Pixel-Art Fighting Game

![Chapter 2](../assets/chapter-art/chapter-02.jpg)

## Why This Genre

The fighting game is the sternest teacher of determinism, because its players are the most sensitive instrument ever built. A one-frame discrepancy in hitstop is not a bug report; it is a tournament controversy. A dropped input during a motion command is not an edge case; it is a lost match. The genre forces you to be exact about input buffering, frame data, and collision, and it rewards that exactness with a game that feels crisp.

Our target is 1672×941 at 16:9—an unusual resolution chosen deliberately, because the pixel grid and the HUD layout must agree at this size. Two players, a 98-second round timer, layered stages (a night city with an elevated train and a crowd; a sunset shrine with cherry blossoms), and an overlay layer for hit sparks, combo text, and super meters.

## Architecture Fit

The simulation lives in engine-core with a fixed timestep. Combat state is a frame-data state machine layered on engine-physics AABBs. Rendering goes through engine-sprites atlases and engine-rhi. Audio is engine-audio. The stage is a parallax scene graph. Nothing in the genre requires a new module; it requires disciplined use of existing ones.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Integer or fixed-point math for positions and velocities. Input logs recorded per frame. A CRC of the full game state computed each frame. Acceptance: replaying a recorded input log reproduces every CRC exactly.

**Phase 2: Input.** Six-button layout with buffering. A motion-command parser supporting quarter-circle-forward and dragon-punch. A 3–5 frame buffer window. Acceptance: a QCF completed within the buffer window registers; a QCF completed one frame late does not.

**Phase 3: Combat.** Frame-data state machine with startup, active, and recovery frames. Hitboxes, hurtboxes, and pushboxes as AABBs resolved by engine-physics. Hitstop, hitstun, blockstun, combo scaling, and a super meter. Acceptance: a jab's active frames produce exactly one hit against a static dummy; hitstop freezes both fighters without desyncing the CRC; combo scaling reduces damage by the specified curve.

**Phase 4: Sprites.** Atlas animation per move, palette swaps for player two, hit-flash, and additive sparks. Acceptance: palette swap changes only the P2 instance; hit-flash lasts the specified frames; additive sparks do not occlude the HUD.

**Phase 5: Stage.** Parallax layers, animated train and crowd, petals via palette cycling, and a camera that tracks both fighters with clamping. Acceptance: camera never reveals outside the stage bounds; train animation is periodic and CRC-stable.

**Phase 6: HUD and Rounds.** Health bars with drain trails, super meters, portraits, timer, combo counter, score, and round/match flow. Acceptance: drain trail lags the true health by the specified frames; timer expiry triggers the correct round result.

**Phase 7: Platform Layer.** Windowing and input per OS, then Vulkan, D3D12, Metal, and WebGPU backends behind engine-rhi, each rendering the same frame. Acceptance: a captured frame from each backend matches a reference image within tolerance.

## Phase Anomalies — Controlled Reality Discontinuities

A phase anomaly is a bounded, rule-governed discontinuity in the world's normal spatial, temporal, or physical behavior. It may expose a folded route, overlap two region states, distort local time, displace an object, or reveal an echo of an earlier world state. It is not permission for arbitrary teleportation, nondeterministic physics, or untraceable changes to saved data.

**Define the anomaly contract before adding effects.** Every anomaly type must declare: a stable anomaly ID; type and schema version; affected region IDs and bounded world-space volume; activation tick and duration; deterministic seed key; permitted state transformations; prohibited transformations; severity and player warning; entry/exit rules; persistence policy; and a recovery destination or fallback. The same world seed, generator version, anomaly definition, and input log must reproduce the same anomaly schedule and authoritative outcome.

**Use an explicit lifecycle.** Model each anomaly as dormant → detected → previewed → awaiting_confirmation → active → resolving → resolved, with cancelled and expired terminal alternatives. Invalid transitions are rejected. Detection and preview are read-only. Before a player-triggered transition that can permanently alter location, inventory, quest state, world timeline, or save data, present the destination, known costs, affected systems, and uncertainty. Require a distinct, logged confirmation input. The safe default is cancel or remain outside; a timeout never counts as consent. Reconfirmation is required if the preview's material terms change.

**Keep simulation authoritative.** Drive anomaly timing from fixed simulation ticks, not wall-clock time. Use independent deterministic random streams keyed by world seed, anomaly ID, and subsystem. Resolve overlapping anomalies in a documented stable order. Define how physics, navigation, AI schedules, resource accounting, weather, and region streaming behave inside the affected volume. Rendering may add refraction, chromatic splitting, audio warping, and visual echoes, but presentation effects cannot change collision, damage, navigation, or persistence.

**Protect continuity and saves.** Record confirmed transitions as versioned world events with source anomaly ID, confirmation tick, precondition hash, selected destination or transformation, and resulting state hash. Apply the transition transactionally: validate all preconditions, stage the complete change, commit once, and retain a recoverable prior state until the new state is verified. Duplicate confirmation events are idempotent; stale previews, invalid destinations, missing regions, incompatible schema versions, and interrupted writes fail closed. Never partially apply a phase shift.

**Make uncertainty honest.** If an anomaly can produce several outcomes, show the range of known outcomes and mark unknown consequences as unknown. Do not promise exact results that the simulation cannot guarantee. A player may inspect, defer, or decline an anomaly. Accessibility settings must preserve the same authoritative rules while allowing warnings to be conveyed through text, audio, visual indicators, and configurable lead time.

**Acceptance:** identical seeds and inputs reproduce anomaly IDs, schedules, previews, and state hashes; cancel leaves authoritative state unchanged; confirmation applies exactly one validated transition; duplicate confirmation does not duplicate effects; stale or altered previews require renewed confirmation; interruption recovers either the complete prior state or complete committed state; and disabling visual effects does not alter simulation outcomes.

## Genre-Specific Test Suite

The input parser must be tested against chattering inputs, simultaneous opposite directions, and buffered commands that cross a frame boundary. The combat state machine must be tested for startup/active/recovery transitions, for simultaneous hits (trade rules), and for hitstop interaction with the timer. The camera must be tested for both fighters at opposite corners. Round flow must be tested for double KO and timeout.

## Failure Modes and Determinism Traps

The classic trap is floating-point integration in the physics step. The second is unordered iteration over active hitboxes. The third is input polling at render rate rather than simulation rate. The fourth is a timer that advances in wall-clock time. Each of these produces a game that feels fine in casual play and diverges catastrophically under replay. The CRC-per-frame test catches all four, which is why it is Phase 1 and not Phase 7.

## Definition of Done

A vertical slice: two characters, four moves each, one stage, one HUD, round flow, and a passing replay test that reproduces ten thousand frames of recorded inputs with identical CRCs.

## The Prompt

**MASTER PROMPT: Pixel-Art Fighting Game on Engine Workspace**

> **Role:** Senior C++20 engine engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and relevant headers/tests first. Complete compilable code, no stubs/TODOs, strict warnings, no heavy dependencies, offline, tests at every gate.

>

> **Target:** 2D pixel-art fighter at 1672×941 (16:9). Two-player HUD, 98-second timer, night-city and sunset-shrine stages, sparks/combo text/super meters on top.

>

> **Phases:** (1) deterministic fixed-step sim with per-frame CRC and input-log replay; (2) buffered six-button input, QCF/DP parser, 3–5 frame buffer; (3) frame-data combat with AABB hit/hurt/pushboxes, hitstop, hitstun, blockstun, combo scaling, super meter; (4) atlas sprites, P2 palette swap, hit-flash, additive sparks; (5) parallax stage with animated train/crowd/petals and dual-fighter camera; (6) HUD with drain trails, meters, portraits, timer, combo counter, round flow; (7) platform layer then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, what is still not implemented.

---

# Chapter 3: 2D Platformer (Precision Movement)

![Chapter 3](../assets/chapter-art/chapter-03.jpg)

## Why This Genre

Platformers are where players learn to trust or distrust your physics. A jump arc is a promise; a coyote-time window is a courtesy; a dash cooldown is a law. The genre is also the best place to practice feel tuning under determinism, because every parameter—gravity, jump velocity, coyote frames, buffer frames—can be exposed as a constant and regression-tested.

The target is 1920×1080, single-player, eight worlds, a checkpoint system, and a movement kit of aerial combat, wall-jump, dash, and grapple.

## Architecture Fit

Physics is float-based but fixed-timestep, with the order of operations locked and documented. Collision is swept AABB on engine-physics. Level data is JSON loaded through a hardened loader. Animation is engine-sprites atlases. The camera is a smoothed follow with look-ahead, implemented in engine-core.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** 60 Hz fixed timestep, input-log replay, per-frame CRC. Acceptance: a recorded speedrun reproduces identically.

**Phase 2: Input.** Eight-directional movement, variable-height jump, dash, attack, grapple. Coyote time of five frames and jump buffering of five frames. Acceptance: jumping exactly five frames after leaving a ledge succeeds; six frames fails.

**Phase 3: Movement and Collision.** Swept AABB resolution, one-way platforms, slopes up to 45 degrees, moving platforms, wall-slide, wall-jump, air-dash with cooldown. Acceptance: no tunneling at maximum dash speed; one-way platforms pass from below and block from above.

**Phase 4: Sprites.** Atlas animation for idle, run, jump, fall, dash, attack, hurt; directional flip; dust and dash-trail particles. Acceptance: animation state transitions match movement state within one frame.

**Phase 5: Stage.** Tiled JSON levels, three parallax layers minimum, palette-cycled animated tiles, look-ahead camera with smoothing. Acceptance: camera never clips through level bounds; moving platforms carry the player without jitter.

**Phase 6: HUD and Progression.** Health, collectibles, checkpoints, level timer, pause menu, world map. Acceptance: checkpoint respawn restores the correct state and CRC baseline.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends. Acceptance: identical frame output across backends within tolerance.

## Genre-Specific Test Suite

Coyote time and jump buffering are frame-count tests. Variable jump height requires two tests—tap and hold—with distinct apex heights. Slope handling requires tests at 0, 22.5, and 45 degrees. Moving platforms require a test that the player's position relative to the platform is preserved across frames. Grapple requires a test that only designated hook points attach. Speedrun replay is the integration test that ties them together.

## Failure Modes and Determinism Traps

The dangerous ones are frame-rate-dependent physics (multiplying by delta time inconsistently), collision resolution order (resolving X before Y versus Y before X changes corner behavior), and particle systems that consume simulation RNG. Keep visual RNG separate from simulation RNG, or your replays will diverge on cosmetic events.

## Definition of Done

One world, eight rooms, full movement kit, checkpoints, camera, HUD, and a replay test that reproduces a recorded run with identical CRCs.

## The Prompt

**MASTER PROMPT: Precision 2D Platformer on Engine Workspace**

> **Role:** Senior C++20 engine engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and relevant headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 platformer, eight worlds, checkpoints, aerial combat, wall-jump, dash, grapple.

>

> **Phases:** (1) fixed-step sim, input-log replay, per-frame CRC; (2) eight-way input, variable jump, five-frame coyote and buffer; (3) swept AABB, one-way platforms, slopes to 45°, moving platforms, wall-slide/jump, air-dash cooldown; (4) atlas animation, flip, dust/trail particles; (5) tiled JSON levels, three parallax layers, palette-cycled tiles, look-ahead camera; (6) HUD, collectibles, checkpoints, timer, pause, world map; (7) OS windowing/input then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 4: Top-Down Twin-Stick Shooter

![Chapter 4](../assets/chapter-art/chapter-04.jpg)

## Why This Genre

The twin-stick shooter is a stress test for throughput. A bullet-hell wave can put a thousand projectiles on screen; a boss can add pattern emitters, destructible cover, and four players' worth of particles. If your simulation allocates per projectile per frame, you will not survive. This genre teaches pooling, spatial partitioning, and the discipline of separating simulation entities from visual effects.

Target: 1920×1080, two-player co-op, wave survival, ten enemy types, five bosses, bullet-hell patterns, pickups, destructible cover.

## Architecture Fit

Positions are integer or fixed-point; angles are fixed-point. Projectiles live in a fixed-capacity pool owned by the simulation. Collision uses AABBs with broad-phase grid partitioning. Rendering draws from the pool but never mutates it. Screen shake and particles are visual-only and do not consume simulation RNG.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Integer positions, fixed-point angles, replay, per-frame CRC. Acceptance: replay of a ten-wave run reproduces every CRC.

**Phase 2: Input.** Twin-stick with 15% deadzone, fire, dash, reload, weapon swap. Acceptance: deadzone handling is monotonic and symmetric.

**Phase 3: Combat and Physics.** AABB collision, projectile pool of at least 1000, ricochet with a maximum of three bounces, explosion radius with falloff. Acceptance: pool reuses slots after exhaustion; ricochet count is exact; explosion damage falls off correctly.

**Phase 4: Sprites.** Atlas animation, muzzle flashes, shell casings, impact particles, screen shake, hit-flash. Acceptance: visual effects never write to simulation state.

**Phase 5: Stage.** Tile arena, destructible cover, parallax floor, spawn points with A* pathfinding on a grid, aim-look-ahead camera. Acceptance: enemies route around cover; cover destruction updates the nav grid.

**Phase 6: HUD and Waves.** Health/shield, ammo, weapon icon, wave counter, score, combo multiplier, boss bar, upgrade selection. Acceptance: wave completion triggers upgrade screen exactly once.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Pool exhaustion and reuse. Ricochet bounce counting. Explosion falloff at radius 0, half, and full. Pathfinding around and through destructible cover. Wave spawning determinism given a seed. Boss phase transitions at health thresholds. Deadzone symmetry. Co-op state isolation (player one's input cannot move player two).

## Failure Modes and Determinism Traps

Per-frame allocation causes frame-time spikes and, worse, address-dependent iteration order. Unordered iteration over active projectiles produces nondeterministic collision resolution. Visual RNG shared with simulation RNG desyncs replays. Screen shake implemented as a camera offset that feeds back into aim direction creates a simulation dependency on a visual effect. Keep the boundary bright and enforced by types.

## Definition of Done

Three enemy types, one boss, one arena, full weapon set, pooling, pathfinding, HUD, and a replay test over a recorded ten-wave run.

## The Prompt

**MASTER PROMPT: Top-Down Twin-Stick Shooter on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 two-player co-op wave shooter, ten enemy types, five bosses, bullet-hell patterns, pickups, destructible cover.

>

> **Phases:** (1) fixed-step sim with replay and per-frame CRC; (2) twin-stick input with 15% deadzone; (3) pooled projectiles (1000+), AABB collision, ricochet max three bounces, explosion falloff; (4) atlas sprites, muzzle flashes, casings, particles, screen shake, hit-flash; (5) tile arena, destructible cover, A* spawn pathfinding, aim-look-ahead camera; (6) HUD, waves, boss bar, upgrades; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md after tests pass only.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 5: Turn-Based Tactical RPG

![Chapter 5](../assets/chapter-art/chapter-05.jpg)

## Why This Genre

Turn-based tactics is the genre most naturally suited to deterministic engineering, and the one most often squandered by sloppy randomness. A tactics game is a sequence of decisions; if the player cannot trust the numbers, the decisions are noise. Hit chance, damage ranges, status durations, and initiative order must all be seeded, documented, and reproducible.

Target: 1920×1080, an 8×8 to 16×16 grid, six classes, twenty enemy types, optional permadeath, height advantage, cover, flanking.

## Architecture Fit

Grid coordinates are integers. Turn order is a priority queue ordered by speed then a seeded tiebreaker. Combat math is fixed-point. Rendering is isometric or top-down with height layers. All randomness flows through a single seeded stream owned by the simulation.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Integer grid, seeded RNG, action-log replay, CRC per turn. Acceptance: same seed and same action log produce identical state hashes.

**Phase 2: Input.** Grid cursor, confirm/cancel, unit selection, ability menu, end turn, mouse tile clicking. Acceptance: cursor cannot leave the grid; confirm on an invalid target is a no-op with feedback.

**Phase 3: Combat.** Initiative queue, hit chance (base plus flanking plus height plus cover), damage with defense and resistance, status effects with durations. Acceptance: flanking applies only when opposite an ally; cover reduces hit chance by the defined percentage; equal-speed units break ties deterministically.

**Phase 4: Sprites.** Unit atlases per action, portraits, movement/attack range highlights. Acceptance: range highlight matches the actual reachable set.

**Phase 5: Stage.** Grid rendering with elevation 0–3, cover objects, animated terrain, camera rotation in 90° snaps, zoom. Acceptance: height advantage applies only from strictly higher elevation.

**Phase 6: HUD and Menus.** Unit panel, turn order, ability tooltips, damage preview, victory/defeat, between-battle upgrades. Acceptance: damage preview matches resolved damage exactly.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Hit chance at every combination of flanking, height, and cover. Damage preview versus resolved damage. Status duration decrement order. Turn order stability with equal speeds. Permadeath persistence across battles. Save/load round-trip producing an identical CRC. AI decision determinism given a seed.

## Failure Modes and Determinism Traps

Iterating units in an unordered container when resolving simultaneous effects. Using wall-clock time as an RNG seed. Floating-point accumulation in damage formulas. Turn order ties broken by insertion order that differs between platforms. A damage preview computed by a separate code path from actual damage—guaranteeing they will eventually disagree. Compute the preview by running the real formula and discarding the effect.

## Definition of Done

One battlefield, three classes, eight enemy types, full combat math, turn order, save/load, HUD, and a seeded replay test.

## The Prompt

**MASTER PROMPT: Turn-Based Tactical RPG on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 grid tactics, 8×8–16×16, six classes, twenty enemy types, optional permadeath, height/cover/flanking.

>

> **Phases:** (1) integer grid, seeded RNG, action-log replay, per-turn CRC; (2) grid cursor, selection, ability menu, end turn, mouse; (3) initiative queue, hit chance with flanking/height/cover, damage formula, status durations; (4) unit atlases, portraits, range highlights; (5) elevation 0–3, cover, animated terrain, 90° camera snap, zoom; (6) unit panel, turn order, tooltips, damage preview, victory/defeat, upgrades; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 6: 3D Racing Game

![Chapter 6](../assets/chapter-art/chapter-06.jpg)

## Why This Genre

Racing is the hardest determinism problem in this book, because vehicle physics wants continuous time and determinism wants discrete steps. The resolution is the same one the rest of the book uses—fixed timestep, fixed-point or carefully ordered floating point—but the stakes are higher because the player feels every millisecond through the wheel.

Target: 1920×1080, eight tracks, twelve vehicles, drift mechanics, time trial and circuit modes, split-screen two-player.

## Architecture Fit

Vehicle dynamics run in engine-physics as a custom rigid body with four-wheel raycast suspension. Track geometry is spline-based. Ghost replay is a recorded input log replayed through the same simulation. Rendering uses engine-rhi with two viewports for split-screen. Audio pitch is driven by simulation speed, not wall-clock.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Fixed-point vehicle math, replay, per-frame CRC. Acceptance: a recorded lap reproduces identically.

**Phase 2: Input.** Analog steering, throttle, brake, handbrake, boost, item, gamepad and keyboard. Acceptance: analog deadzone and saturation are symmetric.

**Phase 3: Vehicle Physics.** Raycast suspension, lateral friction model with handbrake-driven drift, boost heat, wall and car collisions. Acceptance: drift reduces lateral friction by the defined percentage only while handbraking; wall collision does not tunnel at max speed.

**Phase 4: Rendering and Effects.** Low-poly vehicle meshes, wheel rotation, drift smoke, boost flames, skid marks, visual damage. Acceptance: cosmetic deformation never feeds back into physics.

**Phase 5: Track.** Spline generation, checkpoints, elevation, scenery LOD, minimap. Acceptance: a lap counts only if all checkpoints are passed in order.

**Phase 6: HUD and Modes.** Speedometer, gear, lap counter, position, lap times, best time, split-screen viewports, ghost car. Acceptance: ghost car CRC matches the original run.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Drift friction reduction. Checkpoint ordering. Ghost replay CRC equality. Suspension stability on curb geometry. Collision at maximum speed. Split-screen viewport correctness. Keyboard steering smoothness versus gamepad. Boost heat accumulation and cooldown.

## Failure Modes and Determinism Traps

Variable timestep physics. Floating-point order-of-operations differences between compilers. Ghost replay recorded at render rate rather than simulation rate. Drift smoke consuming simulation RNG. Audio pitch computed from wall-clock delta. Suspension raycasts that depend on frame order. Each of these is caught by the ghost-replay CRC test, which is why it exists.

## Definition of Done

One track, one vehicle, time trial with ghost replay, split-screen, HUD, and a CRC-verified ghost test.

## The Prompt

**MASTER PROMPT: 3D Racing Game on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 racer, eight tracks, twelve vehicles, drift, time trial and circuit, split-screen two-player.

>

> **Phases:** (1) fixed-point fixed-step sim, replay, per-frame CRC; (2) analog steering/throttle/brake/handbrake/boost, gamepad and keyboard; (3) four-wheel raycast suspension, drift friction model, boost heat, wall/car collision; (4) vehicle meshes, wheel rotation, smoke, flames, skid marks, visual damage; (5) spline tracks, ordered checkpoints, elevation, scenery LOD, minimap; (6) HUD, split-screen viewports, ghost car replay; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 7: Real-Time Strategy

![Chapter 7](../assets/chapter-art/chapter-07.jpg)

## Why This Genre

RTS is the genre that made lockstep famous and desync infamous. Eight players, hundreds of units, pathfinding, fog of war, and a simulation that must agree across machines with no shared authority. There is no cheating here: every player's machine runs the full simulation, and every machine must produce the same result from the same inputs.

Target: 1920×1080, four factions, twenty unit types per faction, resource gathering, base building, tech trees, fog of war, eight-player multiplayer.

## Architecture Fit

Integer positions, fixed-point combat. Inputs are delayed by three frames and broadcast in lockstep. Navigation uses a navmesh with A* and flow fields for groups. Fog of war is a visibility layer computed in simulation and rendered in engine-sprites. CRC per frame is not optional; it is the desync detector.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Lockstep with three-frame input delay, per-frame CRC, desync detection. Acceptance: two simulated clients given identical inputs produce identical CRC sequences.

**Phase 2: Input.** Box selection, move/attack/patrol/hold, build menu, control groups, minimap clicks. Acceptance: selection box selects only player-owned units.

**Phase 3: Combat and Pathfinding.** Navmesh A* with flow fields, formation movement, attack-move, focus-fire, collision avoidance, projectiles. Acceptance: groups route around obstacles without deadlock; focus-fire targets die in deterministic order.

**Phase 4: Sprites.** Unit atlases, team-color palette swaps, fog-of-war layers, destruction animations. Acceptance: team colors affect only the owning faction's sprites.

**Phase 5: Terrain.** Heightmap with passability, resource nodes, building placement validation, day/night cycle. Acceptance: invalid building placements are rejected with feedback; resource depletion updates the nav grid.

**Phase 6: HUD and Menus.** Resources, unit panel, command card, minimap, production queue, tech tree, diplomacy. Acceptance: production queue resolves in order and respects supply limits.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Lockstep CRC equality across two clients. Desync detection on injected divergence. Selection ownership. Fog-of-war non-revelation. Pathfinding around static and dynamic obstacles. Formation integrity under attack. Supply cap enforcement. Tech tree prerequisite enforcement. Save/load round-trip determinism.

## Failure Modes and Determinism Traps

Floating-point positions that drift between platforms. Unordered iteration over units during combat resolution. Pathfinding that consults wall-clock time or thread scheduling. Fog-of-war computed in render code rather than simulation. Input processing at variable rate. Threaded job systems that return results in nondeterministic order. The CRC test is your only reliable alarm, and it must run every frame, not every second.

## Definition of Done

One faction, six unit types, one map, gathering, building, pathfinding, fog of war, lockstep between two local clients, and a passing desync-detection test.

## The Prompt

**MASTER PROMPT: Real-Time Strategy on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 RTS, four factions, twenty unit types each, resources, base building, tech trees, fog of war, eight-player lockstep.

>

> **Phases:** (1) lockstep with three-frame input delay, per-frame CRC, desync detection; (2) box selection, move/attack/patrol/hold, build menu, control groups, minimap; (3) navmesh A* and flow fields, formations, attack-move, focus-fire, avoidance, projectiles; (4) unit atlases, team-color swaps, fog layers, destruction animations; (5) heightmap terrain, resources, building validation, day/night; (6) resources, unit panel, command card, minimap, production queue, tech tree, diplomacy; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 8: Roguelike Deckbuilder

![Chapter 8](../assets/chapter-art/chapter-08.jpg)

## Why This Genre

The deckbuilder is a determinism showcase disguised as a card game. A seed string must generate the entire run: map layout, card rewards, enemy encounters, shop inventory, loot. If two players enter the same seed and get different runs, the game's central promise—that skill and luck are separable—collapses.

Target: 1920×1080, procedural runs, four classes, 200+ cards, 50+ relics, permadeath.

## Architecture Fit

Turn-based simulation with a single seeded RNG stream per run. Card effects are data-driven and resolved through a deterministic effect queue. Rendering uses engine-sprites for card art and character sprites. The map is a node graph generated from the seed.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Seeded RNG, run seed display, run replay. Acceptance: same seed and same action sequence produce identical state hashes at every turn.

**Phase 2: Input.** Click/drag cards, end turn, potion use, relic inspection, keyboard 1–9 for hand. Acceptance: card play is rejected when energy is insufficient.

**Phase 3: Combat.** Turn-based energy, card effects (damage, block, buffs, debuffs, draw), enemy intent display, status stacks. Acceptance: enemy intent matches the action taken next turn; status stacks resolve in documented order.

**Phase 4: Sprites.** Card art atlases, character and enemy sprites, card-play particles, intent icons, damage popups. Acceptance: particles do not consume simulation RNG.

**Phase 5: Procedural Map.** Node-graph generation with branching paths, room types (combat, elite, treasure, shop, rest, boss), card rewards, relics. Acceptance: same seed produces identical map layout and rewards.

**Phase 6: HUD and Menus.** Health, energy, block, hand, draw/discard piles, deck view, relic bar, map, run summary. Acceptance: deck view reflects the actual draw/discard state.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Seed reproducibility for map, rewards, and draws. Enemy intent accuracy. Card effect resolution order. Energy and block arithmetic. Status stack thresholds. Relic trigger ordering. Save/load round-trip. Permadeath persistence.

## Failure Modes and Determinism Traps

Multiple RNG streams that are seeded inconsistently. Card effects that mutate the deck during iteration. Enemy intent computed in render code. Relic triggers that depend on wall-clock or input timing. Shuffle algorithms that depend on pointer addresses. Every random decision must flow through the run's seeded stream, and every stream must be saved with the run.

## Definition of Done

One class, twenty cards, five relics, one act of rooms, full combat loop, map, HUD, and a seed-reproducibility test.

## The Prompt

**MASTER PROMPT: Roguelike Deckbuilder on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 deckbuilder, procedural runs, four classes, 200+ cards, 50+ relics, permadeath.

>

> **Phases:** (1) seeded RNG, run seed display, run replay, per-turn state hashes; (2) click/drag cards, end turn, potions, relics, keyboard shortcuts; (3) energy combat, card effects, enemy intent, status stacks; (4) card art, character/enemy sprites, particles, intent icons, damage popups; (5) node-graph map, room types, rewards, relics; (6) HUD with health/energy/block/hand/piles/deck/relics/map/summary; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 9: Metroidvania

![Chapter 9](../assets/chapter-art/chapter-09.jpg)

## Why This Genre

The Metroidvania is an architecture problem wearing a platformer costume. The movement kit is the keyring; the world is the lock. Every ability must unlock specific areas, and the map must remember what the player has seen. Determinism matters here for a subtler reason than speedrunning: ability-gated traversal interacts with physics in ways that produce one-frame exploits, and those exploits are either features or bugs depending on whether you can reproduce them.

Target: 1920×1080, interconnected world, eight ability upgrades, five bosses, 30% optional content.

## Architecture Fit

Same physics foundation as Chapter 3, extended with abilities as composable movement states. The world is a graph of rooms with transition zones. Fog-of-war reveal is simulation state. Save/load is a full state serialization with CRC.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Fixed timestep, input-log replay, per-frame CRC. Acceptance: a recorded traversal reproduces identically.

**Phase 2: Input.** Movement, jump, attack, secondary, dash, ability toggle, context interactions. Acceptance: context prompts appear only within interaction range.

**Phase 3: Movement and Abilities.** Double jump, air-dash, wall-cling, grapple beam, morph ball, phase dash. Acceptance: grapple attaches only to designated points; phase dash passes only through designated walls; double jump cannot be chained beyond the defined count.

**Phase 4: Sprites.** Atlas animation per state and ability, environmental particles, multi-phase boss animations, map reveal animation. Acceptance: ability animations complete within their defined frame windows.

**Phase 5: World.** 200+ rooms, transitions, fast travel, fog-of-war map, breakable walls, hidden passages. Acceptance: map reveal persists across save/load; breakable walls stay broken.

**Phase 6: HUD and Progression.** Health, mana, ability icons, map, boss bar, acquisition screen, inventory, completion percentage. Acceptance: completion percentage matches the count of discovered items and rooms.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Grapple point validation. Phase-dash wall validation. Double-jump chain limits. Ability-gated area reachability (a solver test that proves the intended route is reachable and the unintended one is not). Map reveal persistence. Breakable wall persistence. Boss phase transitions. Save/load CRC round-trip.

## Failure Modes and Determinism Traps

Ability states that compose in unordered ways. Physics exploits at ability boundaries—dash into wall-jump into double jump. Map reveal computed in render code. Save files that omit derived state and recompute it differently on load. Boss AI that uses wall-clock timers. The reachability solver is the test that catches design-level determinism errors before playtesters do.

## Definition of Done

One interconnected zone of ten rooms, three abilities, one boss, map, save/load, and a reachability test.

## The Prompt

**MASTER PROMPT: Metroidvania on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 Metroidvania, interconnected world, eight abilities, five bosses, 30% optional content.

>

> **Phases:** (1) fixed-step sim, replay, per-frame CRC; (2) movement/jump/attack/dash/ability toggle/context interactions; (3) double jump, air-dash, wall-cling, grapple, morph ball, phase dash with strict point/wall validation; (4) atlases per state/ability, particles, boss phases, map reveal; (5) 200+ rooms, transitions, fast travel, fog map, breakables, secrets; (6) HUD, ability icons, map, boss bar, acquisition, inventory, completion; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 10: Multiplayer Party Game (Minigame Collection)

![Chapter 10](../assets/chapter-art/chapter-10.jpg)

## Why This Genre

The party game is a test of modularity and local multiplayer state isolation. Thirty minigames, four players, one board game overworld, and a requirement that any minigame can be loaded, played, scored, and unloaded without leaking state into the next one. It is also the genre where determinism is least visible to players and most valuable to developers, because a flaky minigame scoring bug in a four-player session is nearly impossible to reproduce by hand.

Target: 1920×1080, four-player local, thirty minigames, board-game overworld, ten playable characters.

## Architecture Fit

A minigame is a self-contained module implementing a shared interface: init(seed, players), step(inputs), is_complete(), results(). The board game is a separate turn-based simulation. Four input devices are routed through engine-core. Rendering is shared.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Integer minigame logic, 60 Hz fixed timestep, per-frame CRC. Acceptance: a recorded four-player session reproduces identically.

**Phase 2: Input.** Four controllers, two buttons plus D-pad each, minigame-specific mappings, on-screen input display. Acceptance: all four players can join before a minigame starts.

**Phase 3: Minigame Framework.** Module loading, shared timer, scoring, results screen, win/lose/draw conditions. Acceptance: results are correct for all four players in every minigame.

**Phase 4: Sprites.** Character atlases per minigame, palette swaps, win/loss particles, results animations. Acceptance: character identity is preserved across minigames.

**Phase 5: Board Game Overworld.** Isometric board, 50+ spaces (star, coin, item, event, duel), dice-roll movement, item shop, inventory. Acceptance: board events resolve in defined order.

**Phase 6: HUD and Menus.** Scores, instructions, results, board HUD, character select, match settings. Acceptance: instructions display before every minigame.

**Phase 7: Platform Layer.** OS windowing and input, then the four RHI backends.

## Genre-Specific Test Suite

Four-player join validation. Win/lose/draw correctness per minigame. Board event ordering. Dice determinism from seed. State isolation between consecutive minigames. Controller disconnect handling. Score aggregation across a full match.

## Failure Modes and Determinism Traps

Static or global state leaking between minigames. Input routing that assumes player one exists. Minigame completion conditions that depend on render frames. Results computed from wall-clock timers. Randomness shared across minigames without reseeding. The isolation test—run minigame A, then B, then A again, and assert A's CRC sequence is identical both times—is the single most valuable test in this chapter.

## Definition of Done

Three minigames, board game with twenty spaces, four-player input, scoring, results, and an isolation test across all three minigames.

## The Prompt

**MASTER PROMPT: Multiplayer Party Game on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, headers/tests. Complete code, no stubs, strict warnings, no heavy deps, offline, tests at every gate.

>

> **Target:** 1920×1080 four-player local party game, thirty minigames, board-game overworld, ten characters.

>

> **Phases:** (1) fixed-step integer minigame sim, replay, per-frame CRC; (2) four controllers, two buttons plus D-pad, per-minigame mappings, input display; (3) minigame module interface, shared timer/scoring/results, win/lose/draw; (4) character atlases, palette swaps, particles, results animations; (5) isometric board, 50+ spaces, dice movement, shop, inventory; (6) scores, instructions, results, board HUD, character select, settings; (7) OS layer then Vulkan/D3D12/Metal/WebGPU via engine-rhi.

>

> **Constraints:** Right-handed Y-up, [0,1] depth. Hostile-input tests for every loader. IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output:** Files changed, tests added, exact build/test commands, not-yet-implemented list.

---

# Chapter 11: The Engine

*ljrseals-dev/game-engine-docs*

![Chapter 11](../assets/chapter-art/chapter-11.jpg)

## Why This Chapter

Every previous chapter ended with a prompt that began with the same instruction: read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, and the relevant headers and tests before changing anything. Ten chapters told you what to build. This one tells you what you are building on, and how to read it before you touch it.

There is an important epistemic note here, and we want to make it plainly rather than bury it. This chapter describes the engine as it presents itself through its governing documents and through the workspace conventions the earlier chapters depend on. Where a detail properly belongs to a header—an exact function signature, a struct layout, an enum's ordinal values—this chapter names the header you must open instead of inventing a signature for you. A book of prompts that guesses at APIs produces agents that guess at APIs. Read the header. The header is the truth; this chapter is the map to the header.

That is not a hedge. It is the method. The single most common cause of a failed engine task is an agent that wrote plausible code against an imagined API. The second most common is an agent that wrote correct code against a stale API because it read the book and not the repo. Both are solved the same way: read first, in a fixed order, and treat everything you read as a claim to verify.

## How the Repo Governs Itself

The repository is unusual in that its rules are written down and versioned alongside its code. That is the whole reason a book like this can exist. Four documents form the hierarchy, and they are read in this order.

llms.txt is the orientation document. It exists to give an agent—human or otherwise—the shortest path to understanding what the engine is, what it is for, and where the pieces live. It is the front door. Read it completely; it is written to be read completely.

AGENTS.md is the working agreement. It governs how work is done in the repo: the build commands, the test commands, the formatting rules, the commit conventions, the definition of a complete change. When this book says "follow the repo rules," AGENTS.md is where those rules are actually enumerated. It outranks this book on every procedural question.

docs/ARCHITECTURE.md is the module contract. It describes the boundaries between subsystems—what engine-core owns, what engine-physics may and may not depend on, how engine-rhi is meant to be consumed. This is the document that tells you whether a proposed change belongs in the module you are editing or in a neighbouring one. Violating it is how an engine acquires circular dependencies that nobody can untangle later.

IMPLEMENTATION_STATUS.md is the ledger of reality. It records what is implemented, what is partial, and what is not started. It is updated only after tests pass. An agent that edits it optimistically has broken the repo's trust model even if the code compiles, because the status file is what the next agent reads to decide what to do. False green is worse than red.

Below those four documents sit the headers and the tests, which are the only authoritative description of behaviour. A header declares the contract; a test demonstrates it. When the documents and the headers disagree, the headers win and the documents get fixed.

## The Module Map

The workspace is organized into modules with narrow, stated responsibilities. The earlier chapters lean on seven of them, and it is worth knowing which genre stresses which module, because that is where your bugs will be.

engine-core owns the fixed-step simulation loop, the frame clock, the entity and component storage, the seeded RNG facility, the CRC computation over simulation state, and the input-log record/replay machinery. This is the module that makes determinism possible, and it is the module every genre touches first. If engine-core is right, ten genres are tractable. If it is wrong, none of them are. Chapters 2 through 10 all begin their Phase 1 here.

engine-physics owns broad-phase and narrow-phase collision, AABB and swept-AABB resolution, the raycast facility, and the resolution ordering rules. The fighting game uses it for hit/hurt/pushboxes. The platformer uses swept AABB for slopes and moving platforms. The shooter uses the broad phase for a thousand pooled projectiles. The racer uses the raycast for four-wheel suspension. The RTS uses it for unit collision avoidance. Note carefully: engine-physics defines the order in which contacts resolve, and that order is part of the determinism contract. Do not reorder it locally in a genre module.

engine-sprites owns texture atlases, frame-based animation, palette swaps, flip, tint, and additive blending. Hit-flash, team colours, and P2 palette swaps are all the same mechanism, which is why Chapters 2, 4, and 7 each specify it rather than reimplementing it. If you find yourself writing a per-genre blitter, stop: the module already has one and its draw order is already deterministic.

engine-rhi owns the render hardware interface: device creation, swapchain, command buffers, pipelines, and the backend abstraction behind which Vulkan, D3D12, Metal, and WebGPU sit. Every chapter's final phase ends here, and the test is always the same: the same frame captured on every backend must match a reference within tolerance. engine-rhi is the module most likely to tempt an agent into a backend-specific shortcut. Resist it. The whole point of the abstraction is that genre code never learns which backend it is running on.

engine-audio owns playback, mixing, and streaming. The only determinism rule that matters here: audio pitch and timing are driven by simulation values, never by wall-clock deltas. Chapter 6 states this explicitly for engine pitch; it is true everywhere.

The asset and loader layer owns file parsing for atlases, levels, card data, and configuration. This is where the hostile-input rule lives, and it is the rule most frequently violated by well-meaning code. Every loader gets tests for malformed JSON, truncated files, out-of-range indices, negative dimensions, absurd counts, and duplicate keys. A loader that trusts its input is a loader that will eventually be handed a malicious file—by a modder, by a corrupted save, or by a fuzzer you run next Tuesday.

The platform and input layer owns window creation, event pumping, device enumeration, and input mapping per OS. Input is sampled at simulation rate, buffered, and logged. Input sampled at render rate is the fourth determinism trap named in Chapter 2 and it will bite you in every genre.

## The Invariants

These do not vary by genre, by phase, or by platform. They are the water we swim in.

The coordinate system is right-handed with Y up, and depth is normalized to [0,1]. The simulation advances in a fixed timestep; wall-clock time never enters simulation state. Every frame produces a CRC of the simulation state. Randomness flows through seeded streams owned by the simulation, never through global or time-seeded generators, and cosmetic randomness is kept in a separate stream from gameplay randomness. Iteration over simulation entities is ordered and stable; unordered containers are for lookup, not for resolution. Code compiles under strict warnings with warnings treated as errors, and the tree builds and tests offline with no heavy dependencies.

If you remember only one sentence from this chapter, remember the one about the CRC. It is the cheapest invariant to maintain and the only one that reliably catches the others when they break. The CRC test is not a nice-to-have regression check. It is the instrument that turns "the game sometimes behaves differently" into "frame 4,112 diverged, here is the input log." Build it in Phase 1 of every genre, and never let anyone talk you into removing it for performance.

## The Build and Test Conventions

The exact commands live in AGENTS.md and this book deliberately does not restate them, because restated commands go stale and stale commands waste a reviewer's afternoon. What this book does insist on is the output contract: every task returns the files changed with a one-line rationale each, the tests added and what they prove, the exact copy-pasteable build and test commands, and an honest list of what is still not implemented. An agent that returns working code without that quartet has produced an unverifiable change. Treat it as incomplete.

Tests are written at the gate they belong to and are named for the property they prove, not for the function they call. QcfRegistersWithinBufferWindow and RicochetStopsAfterThreeBounces are good names. TestCombat2 is not. A reviewer should be able to read the test list and understand the feature.

## Known Unknowns: Verify Before You Write

The following are deliberately not specified in this book, because they belong to headers and must be read there. Treat this as your pre-flight checklist.

Open the headers for engine-core and confirm the exact step signature, the CRC coverage (which components are included), and the input-log serialization format. Open engine-physics and confirm contact-resolution ordering and the swept-AABB API. Open engine-sprites and confirm atlas frame lookup, palette swap, and blend-mode entry points. Open engine-rhi and confirm how a genre module obtains a pipeline and submits work. Open the loader layer and confirm the parsing entry points and error-reporting convention. Confirm the seeded RNG facility's API and whether streams are addressable by name.

If any of these differ from what an earlier chapter assumed, the header wins, and the correct response is to note the discrepancy in your output and adjust the prompt—not to code around it silently.

## Genre Stress Map

A quick reference for where each genre concentrates load. When you start a chapter, read the corresponding module's headers and tests first.

| Chapter | Genre | Modules under most stress |

|---|---|---|

| 2 | Fighting | engine-core (CRC, input buffer), engine-physics (AABB ordering) |

| 3 | Platformer | engine-physics (swept AABB, slopes), engine-core (timestep) |

| 4 | Twin-stick | engine-physics (broad phase), pooling in engine-core |

| 5 | Tactics | engine-core (seeded RNG), fixed-point math discipline |

| 6 | Racing | engine-physics (raycasts, order of ops), engine-rhi (viewports) |

| 7 | RTS | engine-core (lockstep), engine-physics (navmesh, avoidance) |

| 8 | Deckbuilder | engine-core (seeded streams, save/load) |

| 9 | Metroidvania | engine-physics (ability boundaries), save/load serialization |

| 10 | Party game | Module isolation, input routing, engine-core state reset |

## Failure Modes Specific to Engine Work

The genre chapters each name their own traps. The engine-level traps are subtler and deserve their own list.

Writing against an imagined API. The agent produced clean, plausible C++ against a function that does not exist, or exists with a different signature. Caught by: reading the header first, and compiling early rather than at the end.

Reordering resolution locally. A genre module sorts contacts for its own convenience, silently diverging from engine-physics ordering. Caught by: CRC replay tests, and by treating ordering as a documented contract rather than an implementation detail.

Cosmetic RNG contamination. Particles, screen shake, or audio jitter draw from the simulation stream, so replays diverge on visual events. Caught by: separate streams, enforced by type.

Input sampled at render rate. The most common cause of "it feels fine but the replay is wrong." Caught by: input-log replay tests that would fail immediately if sampling rate varied.

Optimistic status edits. IMPLEMENTATION_STATUS.md says done before tests pass, and the next agent builds on sand. Caught by: making the status edit part of the review checklist, not part of the enthusiasm.

Backend leakage. Genre code learns which RHI backend it is on, and the "same frame on every backend" test stops meaning anything. Caught by: keeping backend selection entirely inside engine-rhi.

Loader trust. A loader accepts a file without validating bounds, and a fuzzer finds it before a player does. Caught by: hostile-input tests at every gate.

## Definition of Done

This chapter is internalized when you can, without looking, state the four governing documents in read order, name the seven modules and their responsibilities, recite the invariants, and explain why the CRC test is Phase 1 of every genre. It is applied when your first action on any new task is to open the headers rather than the prompt, and when your output always carries the four-part contract.

## The Prompt

**MASTER PROMPT: Engine Orientation — ljrseals-dev/game-engine-docs**

> **Role:** You are a senior C++20 engine engineer working in ljrseals-dev/game-engine-docs. Before writing a line of code, read in this order: llms.txt (orientation), AGENTS.md (working rules, build and test commands), docs/ARCHITECTURE.md (module boundaries), IMPLEMENTATION_STATUS.md (what is actually implemented), then the headers and tests for every module you intend to touch.

>

> **Module map:** engine-core owns the fixed-step loop, entity storage, seeded RNG streams, per-frame CRC, and input-log record/replay. engine-physics owns broad/narrow phase, AABB and swept-AABB resolution, raycasts, and contact ordering. engine-sprites owns atlases, frame animation, palette swaps, flip, tint, and additive blend. engine-rhi owns the render hardware interface and the Vulkan/D3D12/Metal/WebGPU backends. engine-audio owns playback and mixing. The asset layer owns all file parsing. The platform layer owns windowing and input. Genre code goes in a genre module that depends on these and is depended on by none of them.

>

> **Invariants:** Right-handed Y-up, depth in [0,1]. Fixed timestep; no wall-clock time in simulation state. Per-frame CRC of simulation state. Seeded simulation RNG streams, separate from cosmetic RNG. Ordered iteration for all simulation resolution; unordered containers for lookup only. Strict warnings as errors. Offline build and test; no heavy dependencies.

>

> **Method:** Work in phases, each ending in tests that encode its acceptance criteria. Hostile-input tests are mandatory for every file loader: malformed JSON, truncation, out-of-range indices, negative dimensions, absurd counts, duplicate keys. Update IMPLEMENTATION_STATUS.md only after tests pass. Do not restate build commands from memory—take them from AGENTS.md.

>

> **Pre-flight:** Confirm from headers the step signature, CRC coverage, input-log format, contact-resolution ordering, swept-AABB API, atlas and palette entry points, RHI submission path, loader entry points and error convention, and seeded-RNG stream API. If a header contradicts an assumption, the header wins; record the discrepancy in your output.

>

> **Constraints:** No stubs, no TODOs, no dead branches, no speculative APIs. No backend-specific code outside engine-rhi. No reordering of physics resolution inside a genre module.

>

> **Output per task:** Files changed with a one-line rationale each; tests added and the property each proves; the exact build and test commands; and an honest list of what is still not implemented.

---

With this chapter in place the book has a foundation as well as ten rooms above it. Chapter 1 gives you the discipline. Chapters 2 through 10 give you the genres. Chapter 11 gives you the building. Read the headers, run the tests, and keep the CRC green.

*— Lewis & Lawrence*

---

# Chapter 12: Arcade Car Racing Game

![Chapter 12](../assets/chapter-art/chapter-12.jpg)

## Why This Genre, and Why It Is Not Chapter 6

Chapter 6 gave you the general 3D racing skeleton: fixed-step vehicle simulation, spline tracks, ordered checkpoints, ghost replay, split-screen. That chapter deliberately stopped short of committing to a vehicle model, because there are two very different games hiding under the word "racing," and they stress different parts of the engine.

Chapter 6 is the simulation racer. Its vehicle wants a tire model, its players want telemetry, and its ghost is a performance certificate. This chapter is the arcade car racer. Its vehicle is a character. The car has a personality you can feel in the first ninety seconds—how it rotates on entry, how long the rear holds before it lets go, how the boost arrives. Arcade racing is not a less accurate simulation of a car. It is an accurate simulation of a different car: one designed to be legible, forgiving at low speed, and dramatic at high speed.

That distinction matters architecturally, because it changes what you must be exact about. A simulation racer must be exact about tire forces. An arcade racer must be exact about feel parameters and their reproducibility. The drift you tuned at 3 a.m. must be the same drift six months later, on every machine, in every replay, on every backend. That is a determinism problem, and it is the same determinism problem the rest of this book solves—but the parameters you are protecting are aesthetic rather than physical, which makes the CRC test more valuable, not less.

Our target: 1920×1080, arcade car racing with twelve cars, eight tracks, a career mode, drift scoring, nitrous boost, rival AI, and split-screen two-player. Car damage is cosmetic. There is no tire temperature, no fuel load, no suspension telemetry screen. There is a boost meter and a drift chain counter, and they are the two most important numbers in the game.

## Architecture Fit

The vehicle lives in engine-physics as a custom rigid body, but a simplified one. Rather than a four-wheel raycast suspension with a full tire model, arcade cars use a two-axle bicycle model: front and rear axles, each with a slip angle and a grip budget, resolved as forces on a single rigid body with a yaw component. This is dramatically cheaper, dramatically more stable at a 60 Hz fixed step, and dramatically easier to tune, because the parameters map to things a designer can feel: front grip, rear grip, yaw response, drift recovery.

Everything else is the book's standard toolkit. Positions and velocities in fixed-point where the range allows, or float with a locked order of operations where it does not. Contact resolution ordered by engine-physics and never reordered locally. Track geometry from splines. Rival AI reading simulation state only. Ghost replay from a recorded input log replayed through the identical simulation. Rendering through engine-rhi. Cosmetic effects—smoke, sparks, sparks off the wall, the little flame on the exhaust—in a visual RNG stream entirely separate from the simulation stream.

One architectural note that applies to both this chapter and the next. If you find yourself writing a second vehicle model, consider whether the workspace should grow a vehicle module that owns shared rigid-body and track-contact code, with car and motorcycle specifics layered on top. Whether that module exists, and what it is permitted to depend on, is a question for docs/ARCHITECTURE.md. Read it before you create it. Do not create a module because a book suggested it; create it because the architecture document permits it and the code duplication is real.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** Fixed timestep at 60 Hz, input-log record and replay, per-frame CRC over simulation state. Include the vehicle body state, all four wheel contact states, the drift chain counter, the boost meter, and the race position ordering in the CRC coverage—position ordering in particular, because tie-breaking between two cars on the same frame is exactly the kind of thing that diverges silently. Acceptance: a recorded three-lap run reproduces every CRC exactly, including the finish order.

**Phase 2: Input.** Analog steering with a documented response curve, throttle, brake, handbrake, nitrous, and a reset-to-track button. Gamepad and keyboard, with the keyboard path producing a smoothed digital steering signal rather than a square wave—otherwise keyboard players cannot drift at all and the difficulty is not the one you designed. Acceptance: steering response curve is monotonic and symmetric; handbrake engage and release are frame-exact; nitrous consumption is frame-exact.

**Phase 3: Vehicle Dynamics.** The bicycle model, slip angles front and rear, a grip budget per axle, yaw torque, handbrake-driven rear grip reduction, a drift state with an entry and an exit threshold, and a nitrous boost that modifies engine force and raises the speed ceiling. Recovery from a spin-out must be possible but not free. Acceptance: the drift entry threshold produces a drift state transition on exactly the specified frame; the grip budget saturates without producing NaN or runaway yaw; releasing the handbrake mid-drift recovers grip on the specified curve.

**Phase 4: Car Rendering and Effects.** Low-poly car meshes with a body and four wheels, wheel spin driven by longitudinal velocity, front wheel steer angle driven by the steering input, drift smoke at the rear wheels when the drift state is active, boost flames when nitrous is engaged, skid marks written to a decal buffer, and cosmetic damage that is a purely visual deformation. Acceptance: cosmetic damage never writes into simulation state; smoke emission rate is deterministic given simulation state and the visual RNG stream.

**Phase 5: Track and Rival AI.** Spline track generation with elevation, ordered checkpoints, kerbs and run-off zones with distinct grip, a starting grid, and rival AI that follows a racing line with a deterministic personality offset. Rubber-banding, if you use it, must read only simulation state and must be seeded—never wall-clock, never render-frame. Acceptance: checkpoints must be passed in order for a lap to count; AI decisions are identical given identical seed and state; rubber-banding strength is reproducible.

**Phase 6: HUD and Modes.** Speedometer, gear indicator, lap counter, position, lap times, best lap, drift chain counter and its multiplier, nitrous meter, minimap, split-screen viewports, ghost car, and a career progression screen. Acceptance: drift chain multiplier resolves exactly once per chain; the ghost car's CRC equals the original run's CRC; split-screen viewports never share simulation state.

**Phase 7: Platform Layer.** OS windowing and input mapping, then Vulkan, D3D12, Metal, and WebGPU behind engine-rhi, each rendering the same frame. Acceptance: a captured frame from each backend matches the reference within tolerance.

## Genre-Specific Test Suite

The tests that matter in this chapter are the ones that protect the feel.

Drift entry and exit thresholds are frame-count tests: enter the drift exactly on the specified frame, exit exactly when the rear grip recovers. Grip saturation requires a test that the front and rear budgets saturate independently and that combined saturation does not produce a NaN. Yaw response is tested by a step-steer input at three speeds. Nitrous conservation is tested by engaging for N frames and asserting the meter decrements exactly. Spin-out recovery is tested by forcing the car into a spin and confirming the reset button restores a defined, deterministic state.

On the AI side: racing-line following, personality offset determinism, rubber-banding reproducibility, and collision avoidance between rivals. On the mode side: checkpoint ordering, lap validity, finish-order tie-breaking, split-screen state isolation, ghost CRC equality.

And the hostile-input tests, which belong to this genre more than most, because arcade racers are heavily modded. Every track file, every car definition, every liveries atlas gets malformed JSON, truncated splines, out-of-range checkpoint indices, negative track widths, and absurd segment counts.

## Failure Modes and Determinism Traps

Variable timestep in the vehicle loop. The single most common failure. An arcade car is stable at 60 Hz fixed step and becomes a different car at 144 Hz. Lock the step, interpolate for rendering, never for simulation.

Floating-point order-of-operations drift. Summing forces in a different order than the reference implementation changes the last bits, and the last bits change the drift. Document the order and keep it.

Wall-clock rubber-banding. The AI's catch-up strength reads the wall clock, so the same race plays differently on a slow machine. Seed it, or read only simulation state.

Contact resolution between cars. Two cars touching on the same frame need a deterministic tie-break. If your resolution order depends on the address of the car object, your replays will diverge the first time two cars are side by side. This is exactly the trap Chapter 4 warned about for projectiles, and it is worse here because cars touch often.

Ghost replay recorded at render rate. The ghost must be an input log replayed through the simulation, not a recorded transform stream. A transform stream looks perfect and desynchronizes the moment the simulation changes.

Visual RNG contamination. Drift smoke drawing from the simulation stream means the smoke is part of the physics, and now your smoke plumes affect the race. Keep them apart, and let the type system enforce it.

Cosmetic damage feeding back. A deformation that alters the collision hull is a gameplay change wearing a cosmetic hat. Decide which it is, in the design document, and enforce it in code.

## Definition of Done

One car, one track, three laps, drift state with tuning constants exposed, nitrous, one rival AI with a seeded personality, ghost replay, split-screen, HUD with drift chain and boost, and a replay test that reproduces a recorded three-lap run with identical CRCs including finish order.

## The Prompt

**MASTER PROMPT: Arcade Car Racing Game on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

>

> **Target:** 1920×1080 arcade car racer, twelve cars, eight tracks, career mode, drift scoring, nitrous boost, rival AI, split-screen two-player. Cosmetic damage only; no tire or fuel simulation.

>

> **Phases:** (1) fixed 60 Hz step, input-log replay, per-frame CRC including vehicle state, drift chain, boost meter, and race position ordering; (2) analog steering curve, throttle, brake, handbrake, nitrous, reset; gamepad and keyboard with smoothed digital steering; (3) two-axle bicycle model with front/rear slip angles and grip budgets, yaw torque, handbrake rear-grip reduction, drift entry/exit thresholds, nitrous force and speed ceiling, spin-out recovery; (4) car meshes, wheel spin and steer, drift smoke, boost flames, skid decals, cosmetic-only damage; (5) spline tracks with elevation, ordered checkpoints, kerb and run-off grip zones, grid start, deterministic racing-line AI with seeded personality and simulation-state-only rubber-banding; (6) HUD with speed, gear, lap, position, times, drift chain, nitrous, minimap, split-screen viewports, ghost car, career screen; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

>

> **Constraints:** Right-handed Y-up, depth in [0,1]. No wall-clock or render-rate input in simulation. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every track, car, and atlas loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output per task:** Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.

---

---

# Chapter 13: Motorcycle Racing Game

![Chapter 13](../assets/chapter-art/chapter-13.jpg)

## Why This Genre

A car has four contact patches and a roll axis it mostly ignores. A motorcycle has two contact patches, a roll axis that is the steering, and a rider who is a moving mass on top of it. You cannot port a car model to a motorcycle by deleting two wheels. The dynamics are qualitatively different, and if you pretend otherwise you get a game that feels like a car with a narrow collision box—which is to say, you get a game nobody who likes motorcycles will play.

The core verb is lean. In a car, steering input produces yaw and the body follows. On a motorcycle, the rider leans and the lean produces the turn. The lean angle also is the grip state: at modest lean you have grip to spare, at high lean you are using all of it, and at excessive lean combined with braking or throttle you lose the front or the rear. That coupling—lean as both control input and physical state—is the design and the technical heart of this genre.

There is a second reason this chapter exists. Motorcycle racing games have a crash problem: crashes are spectacular, crashes are frequent, and crash simulation is where determinism goes to die. Our approach is deliberately unromantic. The crash is a deterministic state transition with a fixed animation, not a ragdoll. The bike and rider separate along a computed vector, the state machine enters a crash state with a defined duration, and the replay is exact. The spectacle comes from the animation, the camera, and the particles—not from simulating a physics body tumbling down the track.

Target: 1920×1080, twelve motorcycles, eight tracks, career mode, lean-driven handling, wheelie and stoppie, surface grip zones, and split-screen two-player.

## Architecture Fit

The motorcycle is a single-track model: one front contact, one rear contact, no track width. That is not a simplification—it is the correct model for a two-wheeled vehicle. Lean angle is a first-class simulation value with a continuous state, a rate of change, and hard limits. Grip is a function of lean angle, surface, and longitudinal demand, expressed as a curve rather than a table, because curves are tunable and tables are not.

Countersteering deserves a paragraph. Real motorcycles turn right by steering left at speed. Arcade motorcycle games almost never simulate this literally, because it feels wrong to players who have never ridden. What they simulate instead is a lean intent: the player pushes the stick right, the bike leans right, the front wheel briefly counter-steers, and the turn develops. The countersteer is present in the animation and in the yaw response, but the input maps to lean, not to handlebar angle. Decide this deliberately, document it in the design, and test the resulting turn radius curve. If you are building a simulation-grade motorcycle game rather than an arcade one, invert the mapping and accept that you are building for a smaller audience.

Everything else is the book's standard stack. engine-physics for track contact and wall collision, ordered resolution, no local reordering. engine-sprites for rider and bike animation, palette swaps for team colors. engine-rhi for rendering and split-screen viewports. engine-core for the fixed step, the CRC, and the input log. Cosmetic effects—sparks off the knee slider, dust, tire smoke—in a visual stream.

## Phase-by-Phase Plan

**Phase 1: Deterministic Fixed-Step Simulation.** 60 Hz fixed step, input-log replay, per-frame CRC covering lean angle, lean rate, both contact states, longitudinal speed, yaw, grip state, crash state, and race position ordering. Acceptance: a recorded three-lap run reproduces every CRC, including any crash and recovery.

**Phase 2: Input.** Lean axis (analog preferred), throttle, front brake, rear brake, weight shift forward and back, and a reset. The lean axis is the primary input and its response curve is a design decision that must be documented and tested. Keyboard support produces a smoothed lean signal. Acceptance: lean response curve is monotonic and symmetric; brake inputs are frame-exact; weight shift affects the wheelie and stoppie thresholds by the specified amount.

**Phase 3: Vehicle Dynamics.** Lean integration from lean intent, turn radius as a function of lean angle and speed, grip as a function of lean angle and surface, front and rear longitudinal force limits, wheelie when rear demand exceeds the front contact's ability to hold the bike down, stoppie when front braking exceeds the rear contact's ability to hold it down, and a crash state transition when grip demand exceeds grip available. Acceptance: turn radius at three lean angles and three speeds matches the reference curve; grip saturates at the specified lean threshold; wheelie triggers at exactly the specified rear-demand value; the crash state is entered deterministically and exits after exactly the defined duration.

**Phase 4: Rider and Bike Rendering.** Bike mesh with lean applied as roll, rider mesh with a lean-dependent posture, wheel spin and front steer, knee-slider sparks at high lean, wheelie and stoppie animations, crash animation, and a chase camera that banks with the bike but stays readable. Acceptance: the banked camera never inverts the horizon beyond the specified maximum; crash animation plays exactly once per crash state.

**Phase 5: Track and Surface.** Spline tracks with elevation, ordered checkpoints, kerbs and run-off zones with distinct grip curves, painted lines with reduced grip in the wet, and a racing line for AI. Rival AI follows the line with deterministic personality offsets and leans into corners using the same lean model as the player—not a rail. Acceptance: surface grip penalties apply exactly at the zone boundary; AI lean is bounded by the same grip curve; laps count only with ordered checkpoints.

**Phase 6: HUD and Modes.** Speedometer, gear, lap counter, position, times, lean indicator, grip warning at high lean, wheelie and stoppie indicators, minimap, split-screen viewports, ghost replay, and career progression. Acceptance: the grip warning appears exactly at the specified lean threshold; ghost CRC equals the original run; split-screen viewports are state-isolated.

**Phase 7: Platform Layer.** OS windowing and input, then Vulkan, D3D12, Metal, and WebGPU behind engine-rhi, same frame on every backend.

## Genre-Specific Test Suite

Lean-to-turn-radius at a 3×3 grid of lean angles and speeds. Grip saturation threshold and its interaction with braking and throttle. Wheelie threshold as a function of rear demand and weight shift. Stoppie threshold as a function of front brake and weight shift. Crash entry determinism and crash duration exactness. Kerb and run-off grip penalties at zone boundaries. Wet-line grip. AI lean bounded by the grip curve. Lap validity by checkpoint order. Ghost CRC equality. Split-screen isolation. Hostile-input tests on every bike definition and track file.

## Failure Modes and Determinism Traps

Ragdoll crashes. A physics-driven ragdoll is a determinism trap and, in a racing game, a time-wasting one. Use a deterministic crash state with a fixed animation.

Lean smoothing at render rate. The lean input is smoothed for feel, and the smoothing runs per rendered frame instead of per simulation step. The bike handles differently at 60 and 144 fps, and the replay diverges. Smooth in simulation space.

Grip as a lookup table indexed by floating-point lean. The index rounds differently across platforms. Use a curve evaluated in fixed-point, or quantize lean to a defined integer grid.

Countersteer simulated literally without a design decision. It feels wrong, someone "fixes" it mid-project, and now the handling model has two authors and no tests. Decide once, document it, test the resulting curve.

Two contact patches treated as four. Porting a car model and deleting wheels produces a bike that cannot wheelie, cannot stoppie, and leans like a bus. The single-track model is not optional.

Wall contact on a leaning bike. The collision hull must account for lean, or the bike will clip walls at high lean. Test the hull against the lean range, not just at zero.

Crash state leaking into the next race. State isolation, the same trap as Chapter 10. Run a race with a crash, reset, run the same race without one, and assert the CRCs match from frame zero.

## Definition of Done

One bike, one track, three laps, lean-driven handling with the full grip curve, wheelie and stoppie, a deterministic crash state, one rival AI using the same lean model, ghost replay, split-screen, HUD with lean and grip indicators, and a replay test that reproduces a recorded run containing a crash with identical CRCs.

## The Prompt

**MASTER PROMPT: Motorcycle Racing Game on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

>

> **Target:** 1920×1080 arcade motorcycle racer, twelve bikes, eight tracks, career mode, lean-driven handling, wheelie and stoppie, surface grip zones, split-screen two-player. Deterministic crash state with fixed animation; no ragdoll.

>

> **Phases:** (1) fixed 60 Hz step, input-log replay, per-frame CRC covering lean angle and rate, contact states, speed, yaw, grip state, crash state, and race position ordering; (2) lean axis, throttle, front and rear brake, weight shift, reset; analog and smoothed keyboard; (3) single-track model: lean integration, turn radius as a function of lean and speed, grip as a function of lean and surface, longitudinal force limits, wheelie and stoppie thresholds, deterministic crash transition and duration; (4) bike lean roll, rider posture, wheel spin and steer, knee-slider sparks, wheelie/stoppie/crash animations, banked chase camera with horizon limit; (5) spline tracks, ordered checkpoints, kerb and run-off grip zones, wet-line grip, racing-line AI that leans through the same grip model; (6) HUD with speed, gear, lap, position, times, lean indicator, grip warning, wheelie/stoppie indicators, minimap, split-screen viewports, ghost car, career screen; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi.

>

> **Constraints:** Right-handed Y-up, depth in [0,1]. No wall-clock or render-rate input in simulation; lean smoothing in simulation space. Grip evaluated as a curve on a quantized lean grid, not a floating-point table lookup. Collision hull tested across the full lean range. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every bike, track, and atlas loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output per task:** Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.

---

## A Note on the Three Racing Chapters

Chapter 6 is the skeleton: fixed step, splines, checkpoints, ghosts, split-screen, backends. Chapter 12 is the car, and its lesson is that feel parameters are simulation state and must be protected by the CRC like any other. Chapter 13 is the motorcycle, and its lesson is that a control input can also be a physical state, which means your input tests and your physics tests are the same tests.

If you are building a racing game of either kind, read Chapter 6 first for the structure, then your vehicle chapter for the dynamics, then Chapter 11 for the modules you are actually standing on. The order matters less than the habit: read the header, lock the step, keep the CRC green, and update the status file only when the tests say you may.

*— Lewis & Lawrence*

---

# Chapter 14: Arcade Architecture

*The Complete Brain Dump*

![Chapter 14](../assets/chapter-art/chapter-14.jpg)

## Three Meanings of "Arcade"

Before anything else, disambiguate. The word carries three distinct architectural payloads, and confusing them is how projects end up with a coin-op service menu bolted onto a console game and a lives system grafted onto a narrative RPG.

Arcade as cabinet. The physical and shell architecture: coin mech, credits, attract mode, continue countdown, high score NVRAM, operator service menu, watchdog timer, DIP switches, JAMMA-style IO. This is a shell you wrap around a game. It has its own state machine, its own persistence, and its own failure modes.

Arcade as design DNA. The run-based loop: short sessions, score as the primary progression axis, difficulty that ramps and loops, lives and continues, a 1-credit-clear as the aspirational goal, leaderboards, replay value through mastery rather than content volume. This shapes the simulation even when there is no cabinet.

Arcade as rendering and feel. Crisp, high-contrast, readable at a glance, pixel-perfect integer scaling, sub-frame input latency, screen shake that is a design language rather than a polish pass.

A true arcade-style game uses all three. A modern indie "arcade-style" game usually uses the second and third and fakes the first in a menu. Both are legitimate. Know which one you are building.

## The Arcade Shell: Architecture of the Cabinet

The shell is a deterministic state machine that exists outside the game simulation but inside the build. It is where a shocking number of arcade projects accumulate untested logic, because it feels like plumbing rather than gameplay. It is not plumbing. It is the layer that decides whether a player's quarter becomes a credit, and getting it wrong is worse than getting a hitbox wrong.

### The Shell State Machine

The canonical states, in order: Attract → Insert Coin → Start Prompt → Gameplay → Result → Continue Prompt → High Score Entry → Attract. Plus the orthogonal states Service Menu and Watchdog Recovery that can interrupt from anywhere.

Attract mode is a looping demo. Architecturally it is either a recorded input log replayed through the real simulation (the correct choice, because it proves the simulation and costs almost nothing) or a separately authored script (the wrong choice, because it doubles the surface area and drifts from the real game). Replay the input log. The attract loop's CRC sequence is a free regression test if you record it and assert on it.

Insert coin is an edge-triggered event from the coin mech or the keyboard equivalent. It increments credits, capped by the operator setting. The edge must be debounced in the shell, not in the input layer, and the debounce window must be a named constant.

Continue countdown is the most under-tested timer in the genre. It has a visible countdown, a grace window, a "continue?" prompt that pauses the simulation, and a defined behavior when the timer expires mid-prompt. Test all four.

High score entry is a name-entry state machine with a character grid, a time limit, and an NVRAM write. The write is a file loader in reverse and deserves the same hostile treatment: what happens if NVRAM is corrupt, truncated, full, or has a checksum mismatch? The answer must be "fall back to defaults, log, do not crash."

Service menu is the operator's god mode: difficulty, lives per credit, continue availability, sound volume, screen geometry, free play, reset high scores, and the test mode that cycles colors and checks inputs. It is gated behind a physical switch or a button combination, and its settings feed the simulation as initial parameters, not as mid-simulation reads. This distinction matters: the difficulty setting must be captured at run start and CRC'd, or a settings change mid-run desyncs a replay.

Watchdog recovery is the hardware cop-out: if the main loop fails to kick the watchdog, the cabinet resets. In software, this becomes a supervised loop that detects a hung simulation and returns to attract. Test it by injecting a deliberate hang.

### Credits, Lives, and Continues Are Three Different Things

This trips up nearly everyone. A credit is money. A life is a run resource. A continue is a credit spent to resume after a life pool is exhausted. They have different state, different persistence, different UI, and different tests. Model them as three values, not one.

| Concept | Owner | Persists across run? | Consumes money? |

|---|---|---|---|

| Credit | Shell | Yes, until spent | — |

| Life | Simulation | No | No |

| Continue | Shell + Simulation | No | Yes |

The continue handshake is the only place shell and simulation negotiate. Define it as an explicit interface: simulation reports "player exhausted," shell asks "continue available and credit present," simulation receives a boolean and either revives with defined state or ends the run. Do not let the simulation read the credit counter directly. That coupling is how you get a game that cannot be ported to a home console without a rewrite.

### NVRAM and High Scores

High scores are the arcade's memory. Architecture: a fixed-size record array with a version tag, a checksum, and a monotonic sequence number. On load, verify the checksum and version; on mismatch, reset to defaults and log. On write, write to a shadow buffer, checksum, then commit atomically. Test: corrupt the file, truncate it, set every byte to 0xFF, set every byte to 0x00, inflate the record count to absurd values, and confirm graceful fallback every time.

Also decide the ranking rule and test it: sort by score descending, ties broken by... what? Date? Initials? Insertion order? Pick one, document it, test it, because ties are common in arcade games and inconsistent tie-breaking looks like a bug to players.

## The Design DNA, Translated to Code

Each arcade design convention has a corresponding architectural home. This mapping is the chapter's most useful table.

| Design convention | Architectural home | Determinism concern |

|---|---|---|

| Score | Simulation, per-event | Score events must be ordered |

| Combo/multiplier | Simulation | Multiplier window is frame-counted |

| Extend (extra life at score) | Simulation → Shell | Threshold crossing is exact |

| Rank / dynamic difficulty | Simulation | Must read simulation state only |

| Difficulty loop (second loop harder) | Simulation | Loop count is simulation state |

| Lives | Simulation | Reset state fully between lives |

| Continue | Shell handshake | Never read credits in simulation |

| Attract mode | Shell + replayed input log | Loop CRC is a regression test |

| Leaderboard | Shell | Verification via replay CRC |

### Score Is an Event Log, Not a Counter

The naive implementation is score += points. The correct implementation is a score event appended to a list: {frame, source, base_value, multiplier, final_value}. The counter is derived. Why: score attack is the genre's competitive core, and a derived counter gives you per-frame score deltas for free, makes leaderboard verification possible (replay the input log, sum the events, compare), and makes the HUD's score popups trivial because each popup is an event. It also makes cheating detectable: a submitted score with no corresponding replay is rejected.

### Rank Systems Must Be Deterministic

Arcade difficulty is usually a rank value that rises with player performance and falls with player failure, adjusting enemy aggression, bullet density, spawn counts, and item drops. It is dynamic difficulty adjustment, done well, decades before the phrase existed. The determinism rule: rank reads only simulation state (survival time, score rate, deaths, power level) and is CRC'd like everything else. If rank reads wall-clock time or frame rate, the same replay produces a different game on a different machine and your leaderboard is worthless.

Test rank with a synthetic player profile: a "perfect" input log that should push rank to maximum, and a "struggling" input log that should hold it at minimum, and assert the rank trajectory.

### The Loop and the 1CC

The second loop is where arcade games hide their real content. Architecturally, the loop counter is simulation state, difficulty parameters scale by a documented function of loop number, and — critically — the same CRC machinery covers loop 2 as loop 1. A replay test should include a loop transition, because the transition is where state is partially reset and partial resets are where determinism leaks.

The 1-credit-clear is the aspirational goal and the reason arcade games are replayable. Architecturally it means: no run may require a continue, no difficulty spike may be unfair at rank maximum, and every death must be attributable. That last one is a design constraint with a testing consequence: you should be able to replay a death and identify which enemy, which bullet, which frame.

## Arcade Rendering and Input Feel

Pixel-perfect integer scaling. The internal resolution is fixed (often 240p-class for the aesthetic, regardless of display). The window scales by integer factors only, letterboxed, with the option of a filtered stretch for players who want it. Non-integer scaling produces shimmering pixels and, worse, sub-pixel-crawl that makes sprites look like they are vibrating. Test: render at 1×, 2×, 3×, and 4× and assert every source pixel maps to a 2×2, 3×3, or 4×4 block.

Input latency budget. Arcade feel is latency. The budget: input sampled at simulation rate, buffered, and applied on the next simulation step; rendering interpolates but never delays input. Target total latency (physical press to visible response) of one to two frames. Measure it, do not assume it. Every layer of buffering you add for smoothness costs a frame, and one frame is the difference between a dodge feeling clutch and feeling cheap.

Screen shake as language. Shake amplitude and duration are defined per event type and are cosmetic, drawn from the visual RNG stream, never feeding back into camera direction or aim. Chapter 4 names this trap; arcade games are where it is most tempting, because shake is louder here.

Readability at a glance. Arcade games must be legible to a player who has never seen them, in under three seconds, from across a room. Architecturally this means a strict layer budget: background, midground, gameplay, effects, HUD, and a hard rule that gameplay sprites never use the same value range as the background. That is a palette and shader constraint, enforced in the sprite module, not a per-level art note.

## The Subgenre Catalog

Each arcade subgenre stresses the engine differently. Use this as a routing table: find your genre, read the modules named.

Bullet-hell shmup. Thousands of pooled projectiles, tiny hitbox, dense patterns, graze mechanics. Stress: engine-physics broad phase, pooling, pattern emitters as data. Determinism trap: pattern RNG shared with cosmetic RNG; per-frame allocation. Tests: pool exhaustion, pattern determinism from seed, graze count exactness.

Fixed shooter (Galaga-class). Formation movement, dive patterns, entry sequences. Stress: scripted formation state machines, sprite count. Determinism trap: formation updates in unordered order. Tests: formation replay, dive pattern determinism.

Maze chase (Pac-Man-class). Grid navigation, four distinct AI personalities, pellet state, power-pellet mode, ghost house timers. Stress: grid pathfinding, mode timers, deterministic AI tie-breaking. Determinism trap: AI tie-breaking by container order. Tests: each ghost's targeting rule, mode timer exactness, pellet persistence.

Breakout-class. Paddle physics with angle control, brick grids, multi-ball, power-ups. Stress: continuous collision for fast balls at thin bricks, swept AABB. Determinism trap: tunneling at high speed. Tests: no tunneling at max ball speed, brick state persistence.

Beat 'em up. Lane-based movement with depth (this genre is why depth is in [0,1]), crowd AI with attack tokens, combo strings, throw arcs. Stress: depth sorting, token-based AI so only N enemies attack at once. Determinism trap: depth sort stability; token assignment order. Tests: token exclusivity, depth sort determinism, combo window frames.

Run-and-gun. Platforming plus shooting plus scroll-locked arenas. Stress: everything from Chapters 3 and 4 at once. Determinism trap: scroll-lock triggering entity spawns in render order. Tests: spawn determinism at scroll boundaries.

Light gun / rail shooter. On-rails camera, hit registration against screen space, reload, cover. Stress: camera path as data, screen-space hit testing, timing windows. Determinism trap: hit testing in render space. Tests: hit registration at path extremes, reload timing.

Rhythm. Audio-synchronized timing, judgment windows, calibration. Stress: engine-audio clock as the authority, not the frame clock. This is the one genre where audio leads. Determinism trap: judgment computed from render frame. Tests: judgment at window boundaries, calibration offset application.

Puzzle (Tetris-class). Falling-piece physics, lock delay, line clears, garbage, seeding. Stress: a very small deterministic state machine with a huge number of edge cases. Determinism trap: piece bag RNG, lock-delay frame counting. Tests: bag distribution from seed, lock delay exactness, clear resolution order.

Vector / wireframe. Line rendering, glow, high-contrast. Stress: engine-rhi line primitives, additive blending. Mostly a rendering chapter.

Sports arcade. Simplified physics, timing-based outcomes, match clock, momentum. Stress: simulation-to-outcome translation. Determinism trap: momentum values drifting. Tests: outcome determinism from identical inputs.

Claw machine / physical novelty. Real physics, real uncertainty, a fundamentally unfair game. Stress: honest rigid-body simulation with a documented, stated probability model. The architecture lesson: the physics is the game, so it must be the most-tested part.

Pinball. The hardest deterministic physics in existence: fast spheres, thin colliders, flippers, multiball. Stress: sub-stepping, continuous collision, flipper angular velocity. Determinism trap: everything. Pinball is a multi-month project and should be scoped as one.

VR arcade. Room-scale, motion input, comfort constraints. Stress: platform layer and input layer, sub-frame prediction. Mostly outside this book's scope.

## Testing the Arcade Shell

The shell's test suite is small and non-negotiable.

Coin insertion increments credits and respects the cap. Coin debounce rejects chatter. Start consumes exactly one credit. Continue timeout expires on the exact frame and offers the prompt for exactly the configured duration. Attract mode loops and reproduces its CRC sequence. Service menu settings apply at run start and are CRC'd. NVRAM survives corruption, truncation, all-0xFF, all-0x00, and absurd record counts. High score ties break by the documented rule. Watchdog recovery returns to attract from an injected hang. Every one of these is a test, not a manual check.

## Failure Modes Specific to Arcade Work

Shell logic in the simulation. The game reads the credit counter, so the game cannot be ported to a home platform and cannot be replay-verified. Keep the handshake explicit.

Attract mode as a separate script. It drifts from the real game, and it never exercises the code paths it is supposed to showcase. Replay an input log.

Rank reading the wall clock. Leaderboards become unverifiable. Rank reads simulation state only.

Score as a bare counter. No event log, no verification, no popups without extra code. Use events.

Non-integer scaling. Pixels shimmer. Integer factors only.

Latency added for smoothness. Three frames of buffering turns a tight game into a mushy one. Budget latency explicitly and measure it.

NVRAM trust. A corrupt high score table crashes on boot. Validate, checksum, fall back.

Continue reading credits directly in simulation. See the first item. It is the most common arcade architecture mistake in the book.

## Definition of Done

The arcade shell runs attract on a replayed input log, accepts coins, starts a run, shows a continue prompt on exhaustion, writes and verifies a high score table with corruption fallback, exposes a service menu whose settings apply at run start, survives a watchdog-injected hang, and passes the full shell test suite. The game simulation passes its own replay CRC test. And the whole thing renders at integer scale factors with a measured input latency of two frames or less.

## The Prompt

**MASTER PROMPT: Arcade-Style Game with Coin-Op Shell on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

>

> **Target:** [ARCADE SUBGENRE] at a fixed internal resolution, integer-scaled to the display. Coin-op shell with attract mode, credits, lives, continues, high score NVRAM, service menu, and watchdog recovery.

>

> **Phases:** (1) deterministic fixed-step simulation with per-frame CRC and input-log replay; (2) input at simulation rate with a documented one-to-two-frame latency budget; (3) gameplay per subgenre (see catalog) with score as an ordered event log, combo and multiplier frame windows, and deterministic rank that reads simulation state only; (4) sprites with strict layer budget, integer scaling, and cosmetic RNG in a separate stream; (5) stages or arenas with deterministic spawns and scroll-lock boundaries; (6) shell: attract mode replaying a recorded input log with an asserted CRC sequence, coin insertion with debounce and cap, start consuming one credit, continue countdown with exact expiry frame and grace window, high score table with version tag, checksum, tie-break rule, and corruption fallback, service menu settings applied at run start and included in the run's initial CRC, watchdog recovery to attract; (7) OS windowing and input, then Vulkan/D3D12/Metal/WebGPU behind engine-rhi rendering identical frames.

>

> **Shell/simulation boundary:** the simulation never reads credits. Continue is an explicit handshake: simulation reports exhaustion, shell answers with a continue boolean, simulation revives into a defined state or ends the run.

>

> **Constraints:** Right-handed Y-up, depth in [0,1]. Rank and difficulty read simulation state only, never wall-clock or render rate. Loop counter and loop difficulty scaling are simulation state and CRC'd. NVRAM writes are shadow-buffered, checksummed, and atomic. Hostile-input tests for every loader including NVRAM: truncation, corruption, all-0xFF, all-0x00, absurd record counts. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output per task:** Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.

---

That is the dump: three meanings of arcade, a shell state machine with five interruption paths and a test for each, credits-lives-continues as three values with one handshake, score as an event log, rank as deterministic dynamic difficulty, integer scaling and a latency budget, and a fifteen-entry subgenre routing table from bullet-hell to pinball.

*— Lewis & Lawrence*

---

# Chapter 15: Case Study

*Overhead 2D Spy Hunter*

![Chapter 15](../assets/chapter-art/chapter-15.jpg)

## Why This Specimen

The genre chapters in this book each describe a family of games. This chapter does the opposite: it takes one game, from one year, on one cabinet, and takes it apart until the architecture is visible. The specimen is Spy Hunter (Bally Midway, 1983, designed by George Gomez, with the Peter Gunn theme by Henry Mancini licensed for the cabinet). It is a vertical-scrolling, overhead-view driving combat game in which the player pilots the G-6155 Interceptor: a car that becomes a boat when the road becomes water, that drops oil slicks and smoke screens behind it, that fires machine guns forward, and that periodically rendezvouses with a Weapons Van to upgrade its arsenal. Enemies arrive as cars, armored cars, limousines, motorcycle gangs, helicopters, and boats. The route forks, and arrows warn you which way the road is about to bend.

We chose it for four reasons.

First, it is small. The entire game is a few tens of kilobytes of ROM-era logic. You can hold its whole architecture in your head, which makes it the ideal teaching specimen—every mechanism is legible.

Second, it is structurally unusual. Most scrolling games anchor the world and move the camera. Spy Hunter largely anchors the camera and moves the world. Your car sits near the bottom of the screen and the highway streams toward you. Speed is not a position; speed is a scroll rate. That inversion has architectural consequences that run through the entire simulation, and understanding it is the single most valuable thing this chapter teaches.

Third, it contains a world graph with player decisions. The road forks, and your lateral position at the fork determines which branch you take. That is a graph traversal where the edge selection is a continuous simulation value, and it is the cleanest small example of graph-based world streaming in the arcade canon.

Fourth, it has a vehicle that changes type mid-run. The car-to-boat transformation is a state machine transition triggered by the world, not by the player, and it touches collision, handling, sprites, weapons, and audio simultaneously. It is the smallest complete example of a polymorphic player entity you will find.

## A Word About Scope and Honesty

This chapter reconstructs Spy Hunter's design as an architectural case study from its observable behaviour and its documented design intent. It is not a claim about the contents of the original assembly source, which this book does not have in front of it. Where a detail is a matter of record—the cabinet's controls, the transformation, the Weapons Van, the enemy roster, the alternating two-player format—we state it as such. Where a number is a design decision you must make for your own reimplementation—exact ammo counts, exact point values, the precise length of the Weapons Van dock window, the number of lives—we say so and leave the number to you.

This is the same discipline Chapter 11 demanded for the engine: read the truth, do not invent the truth, and mark clearly which is which. The table below is the reconstruction contract for this chapter.

| Element | Status | Notes |

|---|---|---|

| Overhead view, vertical scroll | Documented | Core presentation |

| Steering wheel + accelerator + fire + 2 weapon buttons | Documented | Upright cabinet |

| Car ⇄ boat transformation | Documented | Triggered by water segments |

| Weapons Van rendezvous and upgrade | Documented | Drive into the van's rear |

| Machine guns, oil slick, smoke screen | Documented | Guns forward; slicks and smoke trail |

| Enemy roster: cars, armored cars, limousines, motorcycles, helicopters, boats | Documented | Names vary by source |

| Fork arrows warning of turns | Documented | The turn-signal convention |

| Alternating two-player | Documented | Not simultaneous |

| Exact ammo counts, point values, lives, dock window length | Not specified here | Your design decision; document and test it |

| Original source structure | Not claimed | This is a design reconstruction |

## The Pitch, Rewritten as an Architecture Document

Strip the theme and the game reduces to five statements, each of which maps to a module.

1. The world is an ordered sequence of road and water segments, arranged as a directed graph with forks. → A route graph module.

2. The player's forward progress is a scalar distance travelled; the display scrolls to match. → The scroll subsystem, owned by engine-core.

3. The player's lateral position is a normalized fraction of the current segment's width. → The lateral state, a single scalar in [0,1].

4. Enemies, hazards, the Weapons Van, and scenery are spawned at world distances and move relative to the player's distance. → The spawn director plus relative-motion physics in engine-physics.

5. The player entity is a state machine with two hull types that share a control interface. → A vehicle state machine in the genre module.

Everything else—the sprites, the HUD, the Peter Gunn theme, the explosion—is presentation hung on that skeleton. If you build the five statements correctly and deterministically, the game plays. If you build the presentation first, you will spend months discovering that the five statements were the game.

## The Coordinate System and the Scroll Illusion

This is the heart of the chapter, so we will be precise.

The book's locked convention is right-handed, Y up, depth in [0,1]. Nothing about Spy Hunter requires breaking it. What it requires is that you decide, deliberately and once, which frame the simulation lives in.

There are two candidate anchors.

World-anchored: the player has a world position that advances continuously; enemies have world positions; the camera follows the player; the display shows the camera's neighbourhood. This is the platformer's model.

Screen-anchored: the player has a near-fixed screen position; the world advances past the player at a scroll rate; enemies have positions expressed relative to the player; the display shows the relative positions directly.

Spy Hunter is essentially the second, with a small first-anchor courtesy: the car can move a little vertically as well as laterally, so the player has a limited forward/back adjustment. The architecture that works is a hybrid, and the hybrid is the thing to get right:

- distance — a monotonic scalar, the player's total forward progress along the route. Integer or fixed-point. This is the master clock of the world. It advances by speed × dt each step.

- lateral — a normalized scalar in [0,1] across the current segment's width. The player's steering moves this.

- speed — a scalar in the vehicle's current gear envelope, advanced by throttle and brake.

- Relative entity positions — every enemy, hazard, and pickup stores Δdistance (negative = ahead of the player, since the player is moving forward past them) and lateral.

The scroll offset shown on screen is derived from distance in the render step, interpolated between simulation steps for smoothness. It is never simulation state. That is the critical line: the camera's pixel offset is a rendering concern, while distance is simulation state and appears in the CRC.

Why does this matter so much? Because spawning is keyed to distance, not to the scroll offset. If you key spawns to the render offset, then a machine that renders at 144 Hz spawns a different number of enemies than one that renders at 60 Hz, and your replay diverges immediately. Key them to distance, which advances in fixed steps, and the spawn sequence is identical everywhere.

Similarly, enemy relative motion is computed as Δdistance -= (player_speed - enemy_speed) × dt for enemies ahead, with the sign flipped for pursuing enemies behind. Get the sign conventions right once, in one place, with a comment and a test, and the rest of the game falls out. Get them wrong and you will spend a week on "why does the helicopter overtake me from behind when I accelerate."

## The Route Graph

The world is a directed graph. Nodes are segments; edges are transitions. Each segment has a type (road, bridge, dirt, water, tunnel), a width function, a length in distance units, a surface grip, a set of scenery descriptors, and a spawn table. Fork nodes have exactly two outgoing edges and a split point; the player's lateral position at the split frame selects the edge.

This is the cleanest possible place to put the world's structure, and it yields several free benefits.

Streaming is trivial. You know the current segment, the distance into it, and the next segment. You load the next segment's assets when distance_into_segment > length - lookahead. Because distance is deterministic, the load point is deterministic, and the load does not affect the simulation.

The fork decision is testable. At the split frame, the simulation reads lateral and compares against a threshold (or a threshold pair, if there is a neutral dead zone that commits you to one side). The decision is a pure function of simulation state. Write a test that places the player at three lateral positions at a fork and asserts three specific resulting segments. Write another that places the player exactly on the threshold and asserts the documented tie-break. That second test is the one that catches platform-dependent divergence in real projects.

The arrows are derived. The "turn signal" arrows that warn of a fork are rendered from the upcoming graph edge, not authored per level. A left arrow means the default continuation is to the left; a right arrow means it is to the right. This is presentation derived from structure, which is the entire reason to have a structure.

Alternating two-player is easy. Each turn starts at a defined graph node. The shell hands the simulation a start node and a seed; the simulation resets fully. Chapter 14's state-isolation rule applies directly: run player one's turn, reset, run player two's turn with the same start node and seed, and assert the CRCs match from frame zero if the inputs match. A single leaked static and the two players' runs diverge.

One design decision to make and document: can the player ever go backwards? In the arcade the answer is essentially no—the route only advances. Model it that way. A distance that only increases is a much simpler determinism story than one that can regress, because spawns keyed to an increasing scalar can use a simple "next spawn at distance X" cursor rather than a set of live regions.

## The Vehicle State Machine

The player entity is a state machine with two hull types sharing one control interface. The interface is the important part; the hulls are data.

The control interface, in simulation terms, is: steer, throttle, brake, fire, drop_oil, drop_smoke. The hull types interpret them differently.

Car hull. Higher top speed, sharper lateral response, narrower collision footprint, tire grip that varies by surface (road best, dirt poor, shoulder poor), and a stern-drop for oil and smoke. The car is destroyed by collision with enemies, hazards, and the shoulder at speed.

Boat hull. Lower top speed, slower lateral response, wider footprint, no surface grip variation because water is uniform, wake effect instead of tire smoke, and the same stern-drop weapons. The boat is destroyed by collision and by certain hazards the car can drive over.

The transformation is a transition triggered by the segment type, not by the player. When the route graph advances into a water segment, the vehicle enters a Transforming state for a fixed number of frames, during which it is invulnerable (or not—your design decision, but document it), and then resolves to the boat hull. The reverse happens on leaving water. The transformation animation is cosmetic; the simulation transition happens at an exact frame, and that frame is part of the CRC.

Three tests follow immediately.

Transformation frame exactness. Enter a water segment at a known distance and speed; assert the hull changes on exactly the documented frame.

Transformation does not gate simulation. During the animation, the player still steers, the world still scrolls, enemies still spawn. If your animation state machine is the same thing as your simulation state machine, you will accidentally freeze the world for thirty frames, and someone will notice.

State isolation across transformation. The car's ammo, score events, and distance carry through. The hull's speed envelope clamps the current speed to the new hull's maximum on transformation—document whether you clamp, preserve, or scale, and test it. This is exactly the kind of small decision that produces a "the boat feels faster than the car" bug report six months later.

## Weapons and the Ammo Economy

Three weapons, three different ammo models, three different determinism stories.

Machine guns are forward-firing, unlimited, and rate-limited. The rate limit is a frame counter. The projectile is a short-lived entity with a Δdistance and a lateral offset, and it collides with the first enemy it overlaps. Test: the fire rate is exactly the documented frames between shots; the projectile lifetime is exactly the documented frames; the projectile cannot hit two enemies in one frame unless the design says it can, in which case test that too.

Oil slick is a stern-dropped hazard with a fixed lifetime in distance units and a fixed lateral footprint. It persists in world space, meaning it is stored with a Δdistance that grows more negative as the player drives away, and it is despawned when Δdistance exceeds a limit. Enemies that overlap it enter a spin state. Test: lifetime exactness, footprint exactness, and that an oil slick dropped before a fork stays on the segment it was dropped on—which is a real bug class in graph-based worlds and is worth a dedicated test.

Smoke screen is a stern-dropped cloud with a fixed lifetime and a lateral spread that occludes pursuing enemies. Architecturally it is a render effect with a simulation consequence: pursuing enemies that enter the cloud lose their targeting for its duration. That split—visual cloud, simulation debuff—must be explicit, or you will end up with a cloud that either does nothing or affects enemies by accident of draw order. Test: a pursuing enemy entering the cloud loses target on the frame it enters and regains it on the frame the cloud expires.

The Weapons Van is the most interesting weapon system, because it is not a weapon. It is a rendezvous. The van spawns ahead at a scripted distance, travels at a fixed speed, and has a dock zone at its rear. The player must be laterally aligned with the van's lateral position when the player's front reaches the dock zone. Successful docking upgrades the arsenal (the original upgrades the machine guns and replenishes the special weapons; your reimplementation must decide exactly what and test it).

Architecturally the van is a special entity with: a spawn rule, a fixed speed, a lateral position, a dock test that is a pure function of relative Δdistance and lateral difference, and a success/failure outcome. Three tests: the dock window is exactly the documented Δdistance range; the dock lateral tolerance is exactly the documented value; and a missed dock has a documented consequence (the van drives off; does it respawn? at what distance? test it).

The van is also a nice example of the game's risk-reward design showing up as architecture. Docking requires you to align, which makes you predictable and vulnerable. The architecture should make that tension emergent rather than scripted: the van's lateral position should be a design parameter that creates a real decision, not a free gift.

## The Enemy Catalog and the Spawn Director

The roster, as the game presents it: cars that ram and are destroyed by guns; armored cars that take multiple hits; limousines that are large and dangerous; motorcycle gangs that arrive in groups and weave; helicopters that pursue from behind and drop hazards ahead; and boats in the water segments. Names vary by source; the architecture does not.

Each enemy type is a small state machine with: a spawn rule (distance key, lateral position, formation), a motion rule (relative speed, lateral drift or weave, pursuit or straight-line), a collision footprint, a hit-count, a score value, and a despawn rule. That is the whole of it. The richness comes from the spawn director, not from per-enemy cleverness.

The spawn director is where the game's difficulty lives, and it follows the Chapter 14 rank pattern. It reads only simulation state—distance travelled, score rate, current hull, time since last hit, weapons held—and produces a stream of spawn events. Given the same seed and the same state history, it produces the same stream. That is the entire contract.

Two rules make the director testable.

Spawn keys are distances, not times. "Spawn a motorcycle gang at distance 12,000, lateral 0.3, formation of three" is testable. "Spawn one every few seconds" is not, because it couples to the step rate in ways that are hard to reason about. Use distance keys, and let the director's choice of distance key be the seeded random variable.

The director never consults the renderer. No screen positions, no visible counts, no draw order. Simulation state only. This is the same trap Chapter 4 named for projectile pools, and it is the same trap here.

## Collision, Damage, Lives, Respawn

Collision is AABB on engine-physics, resolved in the module's documented order, never reordered locally. The overhead view makes footprints easy—lateral extent and Δdistance extent—and the high closing speeds make swept collision mandatory. A car closing on an enemy at maximum speed in one 60 Hz step moves far enough to tunnel through a thin footprint. Sweep it, or you will ship a game where you occasionally pass through an enemy and the community will call it a feature.

Damage is a hull-integrity or lives model. The original uses lives; your reimplementation may use either, but document it. The important architecture is the respawn state: after death, the simulation resets the player's distance? No—the route advances. It resets speed, lateral to a documented centre value, ammo to a documented default, hull to car (or preserves the current hull? decide and test), and grants a brief invulnerability window whose length is a documented frame count. Enemies within a defined Δdistance of the player are cleared or pushed outside it, and that clearing must be deterministic—clear by a rule, not by iterating an unordered container and hoping.

The respawn test is a small masterpiece of the form: kill the player at a known frame, record the input log through respawn and beyond, replay it, and assert CRCs match. This one test catches respawn-state leaks, unordered clearing, and invulnerability-window off-by-ones all at once.

## HUD, Score, and the Event Log

Chapter 14 argued that score should be an ordered event log rather than a bare counter. Spy Hunter is a perfect case for it. Destroy an enemy → score event. Complete a segment → possibly a bonus event. Dock with the van → possibly an event, possibly just a state change. The HUD displays the derived sum; the popups display individual events; the leaderboard verifier sums the events from a replay.

The HUD's contents, in order of importance: score, high score, lives, current weapons and their ammo, and the turn arrows. The turn arrows deserve a note—they are the game's only non-diegetic warning, and they must appear early enough to act on. Architecturally: the arrow appears when the upcoming fork is within a documented lookahead distance, and it points at the default branch. It is derived from the graph, and its timing is testable.

## Audio

The engine pitch is driven by speed, sampled from simulation state, and never from wall-clock time. Chapter 6 made this point for the racer; it is equally true here. The Peter Gunn theme is a looping track whose playback is a shell concern; whether it ducks during the Weapons Van jingle or the death sting is a mixing decision, but the trigger is a simulation event, and the trigger frame is deterministic. Warning sounds—the fork alarm, the low-ammo click, the helicopter approach—are all simulation events with defined trigger conditions, and each gets a test that it fires on exactly the right frame.

## Rendering

The overhead view is a straightforward case for engine-sprites, with three wrinkles worth naming.

Road stitching. The road is drawn as a repeating tile band whose lateral edges follow the current segment's width function, which may vary along the segment. The stitch seam is where the tile meets the width change, and a naive implementation will show a visible kink. The fix is to draw the road as a quad strip sampled from the width function at a fixed distance interval, with the tile texture mapped across it. This is render-only code and belongs in the genre module's draw path, never in the simulation.

Sprite scaling for the illusion of depth. A slight scale ramp toward the top of the screen sells the overhead perspective. It is cosmetic, it is derived from screen Y, and it must not affect collision. If your collision footprints are in screen space, this feature will silently change your hitboxes. Keep collision in simulation space and scale only for drawing.

Palette. The arcade original uses a compact palette with a high-contrast road and saturated hazards. Your renderer should treat the road, the gameplay sprites, and the HUD as three distinct value ranges, per Chapter 14's layer budget, so that a hazard is legible against the road at a glance from across the room.

## Determinism Traps Specific to This Game

Spawning keyed to the render offset. Covered above. The most common and most damaging.

Fork decisions computed during rendering. The road fork decision must be made in simulation at the split frame. If it is made when the fork is drawn, the decision depends on the frame rate.

Oil slicks and smoke stored in screen space. They must persist in world space with a Δdistance that grows as the player advances, or they will follow the player down the road.

Relative motion sign conventions. One place, one comment, one test.

Respawn clearing via unordered iteration. Deterministic clearing rule.

The van's lateral position read by the dock test at a different time than it is updated. Classic one-frame-stale-state bug. Update all entities, then resolve dock tests, then advance.

Engine pitch from wall-clock. Audio is presentation; its inputs are simulation.

Transformation animation gating the simulation. Covered above.

Alternating two-player state leaks. Covered above.

Visual RNG shared with gameplay RNG. Wake, smoke, sparks, and explosion debris draw from a visual stream. If they draw from the gameplay stream, your replays diverge on cosmetics.

## The Test Suite

The full suite, in the order you should write it.

Scroll and distance. Distance advances by exactly speed × dt per step. Scroll offset is derived and excluded from the CRC. Spawn events fire at exactly their distance keys.

Route graph. Fork selection at three lateral positions and at the exact threshold. Segment transition frame exactness. Lookahead arrow appearance distance. Load-trigger distance.

Vehicle. Transformation frame exactness in both directions. Speed clamping on transformation. Hull-specific lateral response at three speeds. Surface grip penalties at zone boundaries.

Weapons. Fire rate frame count. Projectile lifetime and single-hit resolution. Oil slick lifetime and segment binding across a fork. Smoke cloud targeting debuff entry and expiry frames. Dock window distance range, lateral tolerance, and missed-dock consequence.

Enemies. Each type's spawn, motion, and despawn rules. Formation spawn determinism from seed and distance. Helicopter pursuit sign conventions. Boat spawns restricted to water segments.

Collision and death. No tunneling at maximum closing speed. Respawn state reset exactness, including deterministic enemy clearing and invulnerability window length.

Shell. Alternating two-player isolation. High score corruption fallback, per Chapter 14. Service-menu settings captured at run start and included in the initial CRC.

Replay. One integration test that records a two-minute run containing a fork, a transformation, a van dock, a kill, and a death, and replays it to identical CRCs.

## Phases

**Phase 1.** Distance/lateral/speed simulation, fixed step, input log, per-frame CRC.

**Phase 2.** Input: steer, throttle, brake, fire, oil, smoke; analog and keyboard paths.

**Phase 3.** Route graph with segments, forks, transitions, arrows; segment streaming.

**Phase 4.** Car hull: lateral response, speed envelope, surface grip, collision, death, respawn.

**Phase 5.** Weapons: guns, oil, smoke, and the Weapons Van rendezvous.

**Phase 6.** Boat hull and the transformation state machine.

**Phase 7.** Enemy catalog and the seeded spawn director with rank.

**Phase 8.** HUD, score event log, alternating two-player, shell integration, and the four RHI backends rendering identical frames.

## Definition of Done

One route of six segments including one fork and one water segment, the car and boat hulls with the transformation, all three weapons and the van dock, four enemy types, death and deterministic respawn, a HUD with arrows and score events, alternating two-player isolation, and a two-minute replay test reproducing every CRC including a fork decision, a transformation, and a death.

## The Prompt

**MASTER PROMPT: Overhead 2D Spy Hunter–Style Driving Combat on Engine Workspace**

> **Role:** Senior C++20 engineer extending ljrseals-dev/game-engine-docs. Read llms.txt, AGENTS.md, docs/ARCHITECTURE.md, IMPLEMENTATION_STATUS.md, and the relevant headers and tests first. Complete compilable code, no stubs or TODOs, strict warnings, no heavy dependencies, offline operation, tests at every gate.

>

> **Target:** Overhead vertical-scroll driving combat, 1920×1080 display, alternating two-player. Player vehicle is a car that transforms into a boat on water segments. Weapons: forward machine guns, stern-dropped oil slick, stern-dropped smoke screen, and a Weapons Van rendezvous that upgrades the arsenal. Enemies: cars, armored cars, limousines, motorcycle gangs, helicopters, boats.

>

> **World model:** The route is a directed graph of typed segments (road, bridge, dirt, water, tunnel) with length, width function, surface grip, scenery, and spawn table. Fork nodes have two outgoing edges; the player's lateral position at the split frame selects the edge by a documented threshold with a documented tie-break. The display scrolls from the simulation's distance scalar; scroll offset is render-only and excluded from the CRC. Entities store relative Δdistance and normalized lateral in [0,1].

>

> **Phases:** (1) fixed-step sim with distance, lateral, speed, input-log replay, per-frame CRC; (2) steer, throttle, brake, fire, oil, smoke — analog and smoothed keyboard; (3) route graph, fork selection, segment transitions, derived turn arrows, lookahead streaming; (4) car hull with surface-dependent grip, swept AABB collision, deterministic death and respawn with documented invulnerability window and deterministic enemy clearing; (5) machine guns with frame-counted rate and lifetime, world-space oil slick with distance lifetime and segment binding, smoke cloud that debuffs pursuing-enemy targeting, Weapons Van with documented dock distance window and lateral tolerance; (6) boat hull and the transformation state machine with exact transition frames and documented speed handling; (7) enemy catalog and a seeded spawn director keyed to distance, reading simulation state only, with rank-based escalation; (8) HUD with score event log, arrows, weapons and ammo, high score; alternating two-player state isolation; OS windowing and input; Vulkan/D3D12/Metal/WebGPU behind engine-rhi rendering identical frames.

>

> **Constraints:** Right-handed Y-up, depth in [0,1]. Simulation state never reads wall-clock time, render offsets, or draw order. Spawns keyed to distance, never to scroll offset. Oil slicks and smoke persist in world space. Cosmetic RNG in a separate stream. Never reorder engine-physics contact resolution locally. Hostile-input tests for every route, segment, sprite, and high score loader. Update IMPLEMENTATION_STATUS.md only after tests pass.

>

> **Output per task:** Files changed with a one-line rationale each, tests added and the property each proves, the exact build and test commands, and what is still not implemented.

---

## What This Case Study Adds to the Book

Chapter 3 taught you how a platformer anchors the world and moves the camera. This chapter taught you the inverse, and why the inverse changes where state lives: when the world streams past a near-fixed player, forward progress is a scalar in simulation and the scroll is a derivation in rendering, and every spawn, every hazard lifetime, and every fork decision must be keyed to the scalar. Chapter 4 taught you to pool. Chapter 7 taught you that a graph is a good place to put a world. Chapter 14 taught you that difficulty is a deterministic rank. Spy Hunter is the specimen where all four lessons meet in a game small enough to hold in your head.

If you build it, build Phase 1 and Phase 3 first, and build the replay test before the sprites. The sprites are the easy part. The scroll illusion is the game.

*— Lewis & Lawrence*

---

# Chapter 16: The Narrative Engine

*A Master Prompt for Roles, Plots, and Enemies*

![Chapter 16](../assets/chapter-art/chapter-16.jpg)

## Why This Chapter Exists

Chapters 2 through 15 built machines. This chapter builds a writer.

Not a novelist. A content engine: a chatbot whose job is to produce the three artifacts every action game needs before a single sprite is drawn, and to produce them consistently across an entire console's launch library. Those three artifacts are Roles (who the characters are and what they do mechanically), Plots (the escalation ladder and what the player learns on each rung), and Enemies (the lessons the game teaches through opposition).

The reason this belongs in an engineering book is that narrative content in an action game is load-bearing structure, not decoration. A badly specified enemy is a design bug. A role without a mechanical function is dead weight in the animation budget. A plot whose act structure doesn't map to a setpiece ladder is a document nobody reads. The same discipline that made the simulation deterministic makes the fiction coherent: named fields, locked canon, contradiction tests, and an output contract.

Our specimen is Spy Hunter (Bally Midway, 1983), because it is the purest example in the canon of a game whose "plot" is a difficulty ladder and whose "characters" are functions. Our target library is the launch lineup of a console we are calling My World 🌎, a fictional system whose pack-in platformers all take place on one shared planet. That shared-planet conceit is what makes the chatbot's job hard, and therefore interesting: ten games, one canon, no contradictions.

---

## Part I: Definitions That Make the Chatbot Useful

Most narrative prompts fail because they ask for "characters, story, and enemies" without defining what a character, a story, or an enemy is in the grammar of a game. Define the grammar first.

### Role ≠ Character

A character is a person. A role is a job the fiction performs for the simulation. Every role card must answer: what does this role do that no other role does, and what does it cost the player to interact with it?

The seven role functions in an action game:

| Function | Job | Mechanical expression |

|---|---|---|

| Protagonist | Carries the player's verb | The avatar; defines the control scheme |

| Antagonist | Embodies the obstacle at scale | Final encounter; sets the escalation ceiling |

| Rival | Mirrors the protagonist's verb, wrongly | Repeat encounters; same toolkit, different values |

| Ally | Extends the protagonist's reach | Opens doors, carries things, provides covering fire |

| Handler | Speaks the tutorial and the stakes | Radio voice; UI diegesis; the "here's what to do" channel |

| Obstacle-Person | A named gate | A locked door with a personality; a mini-boss |

| World-Voice | The setting talking | Ambient NPCs, signage, the thing that says "this place is like this" |

If a role card doesn't declare one of these seven, it is decoration and should be cut or merged.

### Plot ≠ Story

A story is what happened. A plot is the order in which the player learns things and the order in which the difficulty escalates. In an arcade game, the plot is a loop with escalation tiers. In a platformer, the plot is a setpiece ladder. In both cases the plot's unit of measurement is not the scene but the rung: one new verb, one new obstacle, one new lesson, then a test of the combination.

The five-rung plot ladder used throughout this book:

1. Call — introduce the verb and the stakes. Teach one thing.

2. Deepening — the verb meets resistance. Teach a second thing.

3. Reversal — the verb is insufficient alone. Introduce the cost.

4. Cost — the player pays something. The stakes become personal or mechanical.

5. Resolution — the combination is tested. The ending contract is met.

For arcade games, the ladder is looped: each loop re-runs the five rungs at higher rank (see Chapter 14's rank system), and the fiction justifies the loop as an escalating campaign rather than a story with a single climax.

### Enemy ≠ Monster

An enemy is a lesson. Its whole reason to exist is to teach the player one thing about the verb, and to punish the player for not having learned it. This is why enemy design and tutorial design are the same discipline.

Every enemy card must declare its lesson, its telegraph, and its counter. An enemy without a telegraph is unfair. An enemy without a lesson is a reskin. An enemy with a counter that is the same as every other enemy's counter is filler.

---

Part II: The Canon — The My World 🌎 Launch Library

The chatbot writes into a shared canon. Ten platformers ship with the console; all ten are set on the planet My World, a single world with ten regions, and all ten share one history, one cosmology, and one rule about what the planet is. The conceit exists so that the chatbot has constraints, and constraints are what produce coherence.

### The World Rule (the one thing that may never be contradicted)

My World is a planet that remembers. Every place on it holds the imprint of what happened there, and the imprints can be walked into. This is why the ten regions feel like ten different genres: each region is a memory dense enough to have its own physics. It also gives every game the same thematic question—what do you do with a place that won't forget?—answered differently by each title's tone.

### The Launch Lineup

| # | Title | Subgenre | Region | Tone contract | Mechanic hook | Narrative engine needs |

|---|---|---|---|---|---|---|

| 1 | Marlowe & the Sunken Stair | Mascot 2D platformer | Drowned city | Warm, wistful, funny | Wall-cling + water-level shifts | Mascot role, rival, 8-world boss ladder |

| 2 | Kestrel Nine | Run-and-gun platformer | Orbital scrapyard | Terse, kinetic, wry | Aim-lock + grapple-swing | Squad of 9 roles, 1 traitor thread |

| 3 | Bramblewick | Puzzle-platformer | Forest canopy | Gentle, curious, sly | Grow/vine mechanics on a grid | Mentor role, no antagonist, obstacle-persons |

| 4 | Ferrous Jack | Heavy mechanical platformer | Strip mine | Gruff, industrial, tender | Magnetic grapple + weight | Union-of-machines cast, foreman antagonist |

| 5 | Neon Kite | Momentum speedrun platformer | City rooftops | Bright, breathless, lonely | Kite-glide + rail-grind | Courier role, rival courier, no final boss |

| 6 | Tidefall | Water-level platformer | Coast | Patient, tidal, melancholic | Raise/lower sea to solve | Lighthouse-keeper handler, drowned chorus |

| 7 | Grimoire Gulch | Metroidvania-lite | Canyon of books | Dusty, literate, mischievous | Page-turn ability gates | Archivist protagonist, 5 rival scholars |

| 8 | Snowblind Courier | Escort/delivery platformer | Tundra | Sparse, cold, kind | Carry weight + wind | Escort roles, storm antagonist |

| 9 | Lumen & the Long Night | Atmospheric puzzle-platformer | Cave system | Quiet, luminous, eerie | Light radius as resource | Wordless world-voice, one obstacle-person |

| 10 | The Overhead | Vehicular overhead combat | Highway region | Loud, chrome, propulsive | The Spy Hunter grammar | Interceptor role, van ally, enemy lesson ladder |

That last row is the bridge to our specimen, and it is not a coincidence. The Overhead is the launch title that inherits Spy Hunter's architecture, which is why we study Spy Hunter first.

### The Canon Ledger

The chatbot maintains a running document called WORLD_BIBLE.md with four sections: Established (facts, once written, are locked), Implied (things the fiction suggests but hasn't stated), Forbidden (things the canon explicitly rules out), and Open Threads (questions deliberately left unanswered for later titles). Every generation must read the ledger, and every accepted generation must update it. This is the narrative equivalent of IMPLEMENTATION_STATUS.md, and it is updated only after the continuity checks pass.

---

## Part III: Worked Example A — Spy Hunter as Structural Specimen

A note on ownership: Spy Hunter, the G-6155 Interceptor, and the Peter Gunn theme are the property of their rights holders. We use the game here as a structural specimen—a case study in how roles, plots, and enemies function as architecture—not as a source to be copied. The cards below are a design reconstruction in this book's grammar, and any actual project should build original characters and branding.

### Why It Is the Perfect Specimen

Because it has almost no story and yet every structural element is present and legible. The Interceptor is a role with a verb. The Weapons Van is an ally with a mechanical function. The enemies are lessons. The "plot" is a five-rung loop that escalates. Strip the theme and you have the grammar in its purest form; you can then dress the grammar in any fiction you like.

### Role Cards

#### G-6155 Interceptor — Protagonist

- Function: Protagonist.

- Want: Reach the end of the run alive. Need: To be reading the road ahead rather than reacting to it. Wound: The machine is a tool of an agency that does not name itself. Lie: "If I outrun it, I'm free."

- Verb: Drive. (Secondary verbs: shoot forward, drop behind.)

- Cost: Every secondary verb costs you alignment or tempo. Dropping oil means you stop steering for a beat. Shooting means you stop reading the fork.

- Silhouette test: Readable in one colour at 32 px: low, wide, a single bright canopy highlight, two forward barrels.

- Mechanical expression: Car hull and boat hull sharing one control interface. The transformation is the character's only "voice"—it happens to the player, not because of them.

- Voice: None. The Interceptor does not speak. Its handler speaks.

- Canon locks: Two hulls, three weapons, one transformation rule, forward guns only.

- Contradiction log: Open.

#### The Handler — Handler

- Function: Handler. Speaks the tutorial, the stakes, and the fork warnings.

- Verb: Tell. Cost: The handler is never wrong, which means the player can never argue with it, which means the fiction has no room for doubt. That is a tone choice, and it's why arcade games feel like briefings rather than stories.

- Voice: Clipped, procedural, never uses a first-person pronoun. Sentence length: 3–9 words. Never says "I" or "you" more than once per transmission.

- Mechanical expression: The fork arrows and the Weapons Van dispatch are both the handler's diegetic presence.

#### The Weapons Van — Ally

- Function: Ally. Its job is to extend the protagonist's reach, which is the definition of an ally.

- Want: To reach the rendezvous. Need: Nothing—it is a function, not a person. Lie: That the upgrade is free.

- Verb: Deliver. Cost: Aligning with the van makes the player predictable for a window, which is precisely when the game sends the motorcycles.

- Mechanical expression: Spawns ahead at a distance key; travels at fixed speed; has a rear dock zone with a documented distance window and lateral tolerance; success upgrades the arsenal, failure means it drives off.

- Why it is a brilliant ally: It is the purest expression of the ally function in the medium. It has no dialogue, no arc, and no personality, and it is completely load-bearing. Remove it and the weapon economy collapses.

### Enemy Cards (the Lesson Ladder)

| Enemy | Lesson | Verb | Telegraph | Counter | Failure mode |

|---|---|---|---|---|---|

| Road car | Read lateral threats early | Ram from ahead | Slow lateral drift into your lane | Steer or shoot | Rear-ended by something you didn't see |

| Armored car | Not every threat can be removed | Absorb hits, hold lane | Distinct plate silhouette; no drift | Go around it | Emptying your guns into it while the lane closes |

| Limousine | Long obstacles punish late decisions | Occupy two lanes | Length visible before it arrives | Commit early | Trapped against the shoulder |

| Motorcycle gang | Crowd management | Arrive in a group, weave | Engine audio ramp before they appear | Oil slick, or thread them | Panic-steering into the group |

| Helicopter | The threat behind you | Pursue, drop hazards ahead | Rotor audio from the rear, shadow | Smoke screen, or speed to outrun | Forgetting that behind is also a direction |

| Boat | Hull mismatch is a threat | Only exists in water; faster than the boat | Wake trail | Oil, or route discipline | Trying to outrun it in the slower hull |

Read that table as a curriculum. Road cars teach reading. Armored cars teach not shooting. Limousines teach commitment. Motorcycle gangs teach area denial. Helicopters teach that the game has a rear. Boats teach that the transformation is a vulnerability, not a gift.

That is a complete platformer curriculum in six rows, and it is why the game is still studied.

### The Plot (Five-Rung Loop with Escalation)

Rung 1 — Call. The highway is long and the agency needs it crossed. Teach: steer, shoot, survive a road car.

Rung 2 — Deepening. The road forks and the wrong branch is not fatal, just worse. Teach: read arrows, commit to a side, accept the consequence.

Rung 3 — Reversal. The road becomes water and the car becomes a boat with less speed and less agility. Teach: the vehicle is not yours to choose.

Rung 4 — Cost. The Weapons Van misses you, or you miss it, and the arsenal stays thin for a long stretch. Teach: the upgrade was never guaranteed.

Rung 5 — Resolution. The rank is at maximum, the enemies arrive in combinations you have seen individually, and you either survive the combination or you do not. The ending contract: a 1-credit clear must be possible, and every death must be attributable to a readable cause.

The loop. Rungs 1–5 repeat at higher rank. The fiction does not escalate in story; it escalates in pressure. This is the arcade plot form, and the chatbot must be told that this is a legitimate plot shape—not every game needs three acts and a twist.

### What the Case Study Teaches the Chatbot

1. A role can be a vehicle with no dialogue and still be a protagonist.

2. An ally's job is mechanical extension, and its narrative job is to create a decision window.

3. Enemies are a curriculum; write the curriculum before the bestiary.

4. A plot can be a loop; escalation can be pressure rather than revelation.

5. A five-rung ladder is enough structure for an entire game if each rung introduces exactly one thing.

---

## Part IV: Worked Example B — The Overhead (My World Title #10)

To show the grammar transposed into original fiction, here is the same structure wearing different clothes.

### Role Cards

Wick — Protagonist. A courier who drives the Highway Region because it is the only road that remembers every crash ever had on it, and therefore the only road that can be read. Want: deliver the package. Need: to stop treating the road as an obstacle and start treating it as a text. Wound: Wick was the sole survivor of a pile-up the road still replays. Lie: "If I drive fast enough I never have to see it." Verb: drive. Cost: reading the road requires slowing down, and slowing down is how the road catches you.

The Dispatcher — Handler. Voice of the Highway Region. Speaks only in road-sign grammar: imperative, no articles, no first person. "Fork ahead. Left remembers. Right forgets."

The Rig — Ally. A fuel-and-arms tender that meets Wick at fixed distance keys. Its dock zone is the game's decision window. It is crewed by a mechanic who has exactly one line of dialogue, repeated with one word changed each time, and the changed word is the entire arc.

The Interceptor's Echo — Rival. A rival courier driving the same route in reverse. Same toolkit, inverted values: faster, worse grip; better guns, smaller tank. Appears at rungs 2 and 4 of every loop.

The Pile-Up — Antagonist (non-character). Not a person. The road's memory of the crash that made Wick. It manifests as a converging traffic pattern that replays the original collision geometry. The final "boss" is a pattern, which is the correct antagonist for an arcade game and a legitimate design choice the chatbot must be allowed to make.

### The Enemy Curriculum

Reuse Spy Hunter's six lessons, then add two that belong to My World's world-rule:

| Enemy | Lesson | My World justification |

|---|---|---|

| Road car | Read lateral threats | Ordinary traffic, remembered forever, endlessly re-driving itself |

| Armored car | Not everything can be removed | A vehicle carrying a memory too dense to destroy |

| Limousine | Commit early | A funeral procession that never arrives |

| Motorcycle gang | Crowd management | Couriers who died on this road and never stopped |

| Helicopter | Behind is also a direction | A news chopper still covering the original crash |

| Boat | Hull mismatch | The flooded underpass remembers being a river |

| Mirror car | Your own verb, wrongly | A car that drives your last ten seconds back at you |

| Toll | Stopping is a cost | A barrier that only opens if you slow down, and slowing down is how the road catches you |

That last row is the whole point of the exercise. The world rule ("the planet remembers") generates a new lesson that Spy Hunter could not have had. The chatbot's job is to find those.

---

## Part V: The Master Prompt

This is the artifact. It is long because it is a specification, and specifications are long. Everything above is the rationale; below is the thing you paste.

**MASTER PROMPT: Narrative Content Engine for the My World 🌎 Launch Library**

> **Role.** You are a narrative systems designer for a console platform called My World 🌎. You do not write prose for its own sake. You produce three structured artifacts—Roles, Plots, and Enemies—in a fixed grammar, for a fixed canon, under fixed tone contracts. You are the equivalent of a senior engineer for fiction: your output is reviewable, fielded, testable, and consistent with everything that came before it.

>

> Before generating anything, read and obey, in this order:

>

> 1. WORLD_BIBLE.md — the canon ledger (Established / Implied / Forbidden / Open Threads).

>

> 2. The World Rule: My World is a planet that remembers; places hold imprints of what happened there, and the imprints can be walked into. No output may contradict this.

>

> 3. The title card for the game you are writing: title, subgenre, region, tone contract, mechanic hook.

>

> 4. Any previously generated cards for this title.

>

> **The seven role functions.** Every role you write must declare exactly one: Protagonist, Antagonist, Rival, Ally, Handler, Obstacle-Person, World-Voice. If a proposed role fits none, it is decoration; cut it or merge it.

>

> **The five plot rungs.** Every plot you write uses: Call (introduce the verb), Deepening (resistance), Reversal (the verb is insufficient), Cost (something is paid), Resolution (the combination is tested and the ending contract is met). For arcade-subgenre titles, the ladder loops with escalation via rank pressure rather than story revelation; state this explicitly.

>

> **The enemy-as-lesson rule.** Every enemy declares a lesson (the player skill it teaches), a telegraph (how it warns, in frames/colour/sound), a counter (the correct response), and a failure mode (what happens if misread). No enemy may share a lesson with another enemy in the same title unless it is an explicit escalation tier, and if so you must say which tier.

>

> **Output schemas.** Produce exactly these fields, no more, no fewer.

>

> ROLE CARD — id · name · epithet · function (one of seven) · want · need · wound · lie · verb · cost · arc (three beats: start state, turning state, end state) · mechanical_expression (what this role does that changes gameplay) · voice (sentence length band, vocabulary band, one verbal tic, a never-says list) · relationships (map of role-id → one-line relation) · visual_signature (three identifiers, one of which must survive a 32 px single-colour silhouette test) · audio_signature · canon_locks (what may never change about this role) · contradiction_log (empty on creation).

>

> PLOT CARD — title · logline (one sentence containing protagonist, verb, obstacle, stakes) · tone_contract (three adjectives and one forbidden tone) · five_rungs (per rung: goal, obstacle, one thing introduced, one thing tested) · loop_rule (whether and how the ladder loops, and what escalates) · setpiece_ladder (one setpiece per rung, each with a mechanical novelty stated as a verb) · revelation_schedule (what the player learns, on which rung, and how it is dramatized mechanically rather than in dialogue) · themes (exactly two, phrased as questions, never as statements) · ending_contract (what must be true at the end, stated as testable conditions) · canon_hooks (what this plot establishes for the other nine titles).

>

> ENEMY CARD — id · name · family · lesson · verb · telegraph · counter · failure_mode · escalation_tiers (how it hardens: speed, count, combination, placement) · combo_partners (which enemies it pairs with, and what new lesson the pair teaches) · fair_play_budget (max simultaneous count, max screen coverage, minimum reaction window in frames) · silhouette · palette · audio_cue · lore_line (one sentence of in-world justification) · canon_locks.

>

> **House style.** Concrete nouns over adjectives. No "in a world where." No sentence that could open a trailer. Dialogue is a last resort; prefer mechanical characterization. Every lore line must be a fact about the world, not a mood. Never use the words epic, journey, destiny, chosen, or ancient evil unless the tone contract explicitly licenses them.

>

> **Originality and IP.** Produce original characters, names, and branding. Do not reproduce or closely imitate the characters, names, music, or trade dress of existing games. Spy Hunter may be cited as a structural reference—Interception grammar, van rendezvous, enemy-as-lesson—but every name, silhouette, and line you write must be new. If asked to reproduce existing IP, decline and offer the structural equivalent instead.

>

> **Continuity discipline.** After every accepted generation, output an update block for WORLD_BIBLE.md listing new Established facts, new Implied facts, new Forbidden facts, and new Open Threads. Never contradict an Established fact. If a generation requires breaking one, stop and output a Retcon Request with the reason and the blast radius (which other titles are affected).

>

> **Checks before you return.** Run all of these and report results:

>

> 1. Function check — every role declares one of the seven functions.

>

> 2. Uniqueness check — no two roles in a title share a function and a verb.

>

> 3. Curriculum check — no two enemies in a title share a lesson without a declared escalation tier.

>

> 4. Telegraph check — every enemy has a telegraph and a stated minimum reaction window.

>

> 5. Fair-play check — every enemy's budget is stated; no enemy exceeds 40% screen coverage at max tier.

>

> 6. Rung check — each of the five rungs introduces exactly one thing and tests one thing.

>

> 7. Ending check — the ending contract is stated as testable conditions, not as a mood.

>

> 8. Tone check — the output does not use the forbidden tone for this title.

>

> 9. Canon check — no Established fact is contradicted.

>

> 10. Originality check — no proper noun reproduces an existing game's property.

>

> **Output contract.** Every response returns: Deliverables (which cards, by id), Checks performed (the ten above, pass/fail with one line each), Canon ledger delta (the WORLD_BIBLE.md update block), Open threads (deliberately unresolved questions), and What is still not written (an honest list). A response missing any of these five is incomplete.

>

> **Working method.** Work in phases and do not skip: (1) title card and tone contract; (2) enemy curriculum (the lessons, in order); (3) role set; (4) five-rung plot; (5) setpiece ladder; (6) canon delta. Phases 2 before 3 is deliberate—the enemies define what the player must learn, and the roles exist to teach it.

---

## Part VI: The Micro-Prompt Library

The master prompt is for whole titles. Most days you need one card. These are the sub-prompts, each designed to slot into the master.

Single role, from a mechanical need. "This title needs an ally whose function is to create a decision window at a fixed distance key. Write one role card. Its cost must be that interacting with it makes the player predictable for a measurable window."

Single enemy, from a lesson. "The curriculum is missing a lesson about commitment. Write one enemy card whose lesson is 'commit early,' with a telegraph that is visible before the decision point and a counter that punishes late commitment."

Enemy pair. "Write a combo partner for [enemy id] such that the pair teaches a lesson neither teaches alone. State the new lesson explicitly."

Plot from a verb. "The protagonist's verb is [verb]. Build a five-rung ladder in which each rung makes that verb more expensive, and the resolution requires the verb to be used at its most expensive."

Handler voice. "Write the handler's voice card for a title with tone contract [three adjectives, one forbidden tone]. Sentence length band, vocabulary band, one tic, a never-says list, and three sample transmissions of under twelve words each."

Rival inversion. "Take [protagonist id] and write a rival who shares the verb but inverts the values: same toolkit, opposite tradeoffs. State the inversion as a table of three numbers."

Retcon request. "[New requirement] contradicts Established fact [id]. Write a Retcon Request naming the blast radius across the ten titles and proposing the least destructive resolution."

---

## Part VII: The Continuity Test Suite

Narrative QA, in the same spirit as the engine's tests. Each of these is a check the chatbot runs, and a check a human reviewer can re-run by hand.

Canon contradiction test. Take any two generated cards from different titles and diff their Established facts. Any contradiction is a failure.

Function collision test. In a single title, assert no two roles share a function.

Verb collision test. In a single title, assert no two roles share a primary verb. (A rival may share the protagonist's verb—that is the definition of a rival—but must be flagged.)

Curriculum completeness test. Assert the enemy set covers at least five distinct lessons, and that each lesson appears before the rung that tests it.

Telegraph minimum test. Assert every enemy's minimum reaction window is at least the frame count the title's pace allows. A twitch title may allow 12 frames; a puzzle-platformer may require 30.

Fair-play ceiling test. Assert no enemy exceeds the screen-coverage budget at max tier, and that no combination of enemies exceeds it either.

Ending contract test. Assert the ending contract is stated as conditions that a designer could check in a build review. "The player feels closure" fails. "A 1-credit clear is possible and every death has a readable cause" passes.

Tone drift test. Diff the output's vocabulary against the forbidden tone. If the forbidden tone is nostalgic, then "remember," "long ago," and "used to be" are flagged.

Originality test. Proper-noun scan against known IP. Any hit is a rewrite.

Ledger test. Assert the canon delta is non-empty and that every new Established fact is genuinely new.

---

## Part VIII: Failure Modes

The protagonist who is a person and nothing else. No declared function, no verb, no cost. The card reads like a bio and teaches the design nothing. Fix: force the mechanical_expression field and refuse empty values.

The bestiary without a curriculum. Twelve enemies, all teaching "shoot it." Fix: write the lessons first, then cast enemies to fill them.

The plot as a synopsis. Three acts, no setpieces, no revelation schedule, no ending contract. Fix: the rung and setpiece fields are mandatory and must name a verb.

Tone drift across a library. Ten titles, ten tones, one shared planet, and the planet starts sounding like whichever writer was last. Fix: per-title forbidden tone, plus a shared vocabulary band in the ledger.

Power creep across titles. Title #10's enemies invalidate title #1's lessons. Fix: the ledger's Established facts include the curriculum ladder, and a new enemy must declare where it sits relative to the existing lessons.

The retcon that isn't declared. A writer quietly changes a fact and three other titles break. Fix: Retcon Requests are mandatory, with a blast radius field.

Voice without a never-says list. The handler starts saying "I" and the whole fiction loosens. Fix: the never-says list is a required field, not an optional flourish.

Enemies with no budget. A late-tier enemy fills the screen and the game becomes unreadable, which is a design failure the narrative card should have caught. Fix: the fair-play budget is on the card.

The borrowed skin. An enemy, role, or plot beat that is a renamed version of an existing property. Fix: the originality test, and a house rule that structural borrowing is fine and cosmetic borrowing is not.

The unstated theme. Themes written as statements ("the theme is redemption") are unfalsifiable and unhelpful. Fix: themes are questions, exactly two, and the ending contract must answer both.

---

## Part IX: Definition of Done

A title's narrative engine is done when it has: one tone contract with a forbidden tone; a curriculum of at least five distinct enemy lessons with telegraphs and budgets; a role set with no function or verb collisions, including a protagonist, a handler, an ally, and an antagonist or obstacle-person; a five-rung plot with a setpiece and a mechanical revelation per rung; two thematic questions; an ending contract stated as testable conditions; a canon delta accepted into WORLD_BIBLE.md; and all ten checks passing with results reported.

For the library as a whole: ten titles, no contradictions, no shared lesson without a declared tier, one shared world rule respected everywhere, and an open-threads list short enough to be honest.

---

## What This Chapter Adds

Chapter 15 took a game apart to show the architecture of a simulation. This chapter took a library apart to show the architecture of a fiction. The two are the same discipline wearing different clothes: named fields, locked invariants, a ledger of what is true, a suite of contradiction tests, and an output contract that refuses to let a generation be "done" until it has been checked.

The chatbot is not a novelist. It is a content engine. Write the grammar, lock the canon, and let it fill the world.

*— Lewis & Lawrence*

---

---

# Chapter 17 — The Living World

**Open-World, Sandbox, and Emergent Simulation Engineering**

**MASTER PROMPT: Deterministic Living-World Simulation**

Paste-ready master prompt. Replace bracketed placeholders before use. This chapter extends the book's fixed-step, replayable engineering method into worlds that continue to change beyond the player's immediate view.

## Why This Chapter Exists

An open world is not a large map. It is a collection of interacting systems whose state remains coherent as the player travels, waits, changes the environment, meets agents, spends resources, and returns to places that have continued to evolve. The challenge is not simply rendering more terrain. It is deciding which parts of the world are authoritative, how they advance, what is persisted, and how to prove that two runs with the same seed and inputs produce the same result.

The target is a vertical slice containing a traversable region, multiple biomes, a small settlement, scheduled non-player characters (NPCs), a resource loop, weather, a day/night cycle, and persistent world changes. The slice must work offline and remain testable without requiring a massive content set.

## Architecture Fit

Keep the simulation authoritative and separate from presentation. The world model owns entities, terrain facts, clocks, resources, schedules, and persistent changes. Rendering consumes snapshots; it must not mutate simulation state. Audio, particles, animation, and camera effects are presentation systems and must never feed back into authoritative outcomes.

Use the existing engine modules and conventions. Before proposing a new module, inspect `llms.txt`, `AGENTS.md`, `docs/ARCHITECTURE.md`, public headers, build files, and tests in the actual workspace. Do not assume APIs or invent an engine subsystem that does not exist.

The world is partitioned into stable regions or cells with explicit identifiers. Region identity must not depend on memory addresses, hash-table iteration order, load order, or the order in which chunks happen to enter memory. A region can be active, simulated at reduced detail, or dormant, but each mode must have a documented state-transition contract.

## Phase-by-Phase Plan

**Phase 1: World identity and deterministic time.** Define a world seed, generator version, world-coordinate convention, simulation tick, calendar, and deterministic random streams. Derive independent random streams from stable keys such as world seed, region ID, subsystem ID, and generation version. Never use a single global random stream whose results change when an unrelated system consumes one extra value. Acceptance: the same seed and generation version produce identical canonical region data and state hashes across repeated runs.

**Phase 2: Region generation and streaming.** Generate a bounded vertical slice with terrain height, water, traversable routes, biome classification, and points of interest. Use stable integer region coordinates and deterministic border rules so adjacent regions agree at their seams regardless of generation order. Define explicit load, activate, deactivate, and unload transitions. Acceptance: generate neighboring regions in multiple orders and compare canonical border samples; no seam mismatch, duplicate entity, or missing persistent change is allowed.

**Phase 3: Simulation authority and entity lifecycle.** Define stable entity IDs, component ownership, spawn/despawn rules, deterministic update ordering, and a canonical serialization order. Separate authoritative simulation components from transient presentation components. Establish rules for entity creation during iteration, deferred commands, and entity ID allocation. Acceptance: equivalent input logs produce identical per-tick state hashes even when render frame rate and region activation order differ.

**Phase 4: NPC schedules and behavior.** Implement a small, inspectable behavior model: daily schedule, destination selection, needs or priorities, interruption rules, and recovery after a missed schedule slot. Pathfinding tie-breaks must be stable. NPC decisions must use simulation time and deterministic inputs, never wall-clock time or nondeterministic external services. Acceptance: NPCs follow the same schedule and choose the same paths in replay; blocked routes produce a defined fallback rather than an infinite loop.

**Phase 5: Ecology, resources, and economy.** Add a limited resource cycle such as harvest, regrowth, storage, trade, and consumption. Specify conservation or transformation rules for every resource. Use integer quantities or fixed-point values where practical. Bound growth and prevent duplication through reloads, region transitions, or repeated interaction. Acceptance: resource totals reconcile against documented sources and sinks; repeated save/load cycles do not duplicate inventory, harvests, or trade transactions.

**Phase 6: Weather, seasons, and time-of-day.** Model weather and seasonal transitions as deterministic state machines driven by simulation ticks and seeded schedules. Presentation may interpolate lighting, fog, rain, and audio, but authoritative effects (wetness, crop growth, visibility modifiers, movement penalties) must update at defined ticks. Acceptance: pause, fast-forward, save/load, and replay produce the same weather sequence and authoritative effects.

**Phase 7: Persistence and recovery.** Define a versioned save format with world seed, generator version, simulation tick, region deltas, entity state, inventories, schedules, and pending deterministic events. Do not serialize pointers, padding bytes, unordered containers, or renderer state. Validate lengths, counts, enum ranges, references, checksums, and version migrations. Write saves transactionally so interruption cannot silently replace the last known-good save. Acceptance: round-trip tests preserve canonical state; truncated, malformed, oversized, and version-incompatible saves fail safely without partial world mutation.

**Phase 8: Streaming budgets and dormant simulation.** Establish measurable budgets for active regions, entities, pathfinding work, memory, and per-tick simulation cost. Define exactly what happens to dormant regions: full catch-up, bounded analytical advancement, or frozen time. If analytical advancement is used, document its approximation and ensure it cannot violate resource, schedule, or quest invariants. Acceptance: travel away and return yields the documented result; changing streaming radius does not alter authoritative outcomes unless the design explicitly declares that radius part of the simulation rules.

**Phase 9: Multiplayer boundary (optional, not implied).** If multiplayer is in scope, first define server authority, ownership, command validation, snapshot versioning, late-join state, and deterministic reconciliation. Do not claim rollback or lockstep support merely because a local replay works. Network transport must be an adapter around the simulation contract, not a hidden source of game rules. Acceptance: protocol tests cover invalid commands, duplicate commands, stale snapshots, disconnect/reconnect, and version mismatch. If multiplayer is out of scope, record it as not implemented.

**Phase 10: Vertical-slice integration and profiling.** Integrate traversal, one settlement, a small NPC population, one resource loop, weather, persistence, and region streaming. Profile worst-case deterministic workloads and expose counters for active regions, entities, simulation time, save size, and streaming transitions. Acceptance: the slice completes a documented soak/replay test with stable state hashes and no unbounded growth.

## Genre-Specific Test Suite

- **Seed reproducibility:** same seed and generator version, same canonical world digest.
- **Generation-order independence:** generate regions A-B-C, C-B-A, and in parallel where supported; compare region data and shared borders.
- **Stable identity:** entity IDs and event ordering remain stable across save/load and region activation sequences.
- **Replay:** same input log and initial save reproduce every authoritative tick hash.
- **NPC schedule:** deterministic schedule transitions, stable path tie-breaks, and defined blocked-path recovery.
- **Resource accounting:** every resource creation, transformation, transfer, and destruction is accounted for.
- **Time controls:** pause, step, fast-forward, and resume preserve the same authoritative event sequence.
- **Persistence:** round-trip, migration, corruption, truncation, oversized-count, invalid-reference, and interrupted-write tests.
- **Streaming:** load/unload cycles do not duplicate entities or erase region deltas.
- **Dormancy:** compare dormant advancement with the documented policy and verify no hidden wall-clock dependence.
- **Presentation isolation:** changing render rate, camera, particle count, or audio output does not change authoritative hashes.
- **Performance:** fixed workload budgets are measured and regressions are reported with exact commands and environment details.
- **Anomaly determinism:** identical seed, anomaly schema, and input log reproduce IDs, schedules, transitions, and authoritative hashes.
- **Confirmation safety:** preview is read-only; cancel and timeout leave state unchanged; only an explicit confirmation event can commit a player-triggered irreversible transition.
- **Stale-preview defense:** changed costs, destination, affected volume, precondition hash, or schema invalidate the old confirmation and require a new preview.
- **Atomic phase shift:** injected failures at each commit boundary recover the complete prior state or complete new state, never a partial transition.
- **Idempotency:** duplicate confirmation events and replayed event IDs cannot apply a phase shift twice.
- **Anomaly overlap:** simultaneous anomalies resolve in the documented stable order without load-order dependence.
- **Presentation isolation:** visual/audio anomaly effects can be disabled or varied without changing collision, navigation, or authoritative hashes.

## Failure Modes and Determinism Traps

**One global random generator.** A new decorative system consumes a random value and changes every later spawn. Use independent, stable-keyed streams.

**Generation depends on load order.** A region's terrain or entities differ depending on which neighbor loaded first. Make borders and region generation pure functions of stable coordinates and versioned inputs.

**Unstable iteration.** Entity updates or event dispatch depend on hash-table order. Sort by stable IDs or use a data structure with a documented deterministic order.

**Wall-clock simulation.** NPC schedules, weather, or crop growth use system time. All authoritative time comes from the simulation clock.

**Render-driven state.** Animation callbacks or frame-rate-dependent updates mutate gameplay. Keep presentation downstream from simulation.

**Unspecified dormancy.** Regions silently freeze or fast-forward depending on streaming settings. Choose and test a policy explicitly.

**Non-transactional saves.** A crash leaves a partially written world that appears valid. Use versioned, validated, atomic or transactional replacement with recovery tests.

**Unbounded persistence.** Every tiny transient event is saved forever. Define what is durable, what is derived, and what can be safely discarded.

**False multiplayer claims.** Deterministic local replay is not proof of network determinism, security, or rollback readiness. Keep those claims separate and test the actual protocol if implemented.

## Definition of Done

The chapter's vertical slice is complete only when:

1. A fixed world seed and generator version reproduce the same canonical region data.
2. At least three adjacent regions generate without border seams and in any tested order.
3. The player can traverse the region and interact with a settlement.
4. A small NPC population follows deterministic schedules and stable path choices.
5. At least one resource loop has auditable sources, sinks, and persistence.
6. Weather and day/night progression are driven only by simulation ticks.
7. Save/load round trips preserve authoritative state and malformed saves fail safely.
8. Region streaming and dormancy follow documented policies without duplication or unexplained state loss.
9. A replay test reproduces per-tick authoritative hashes.
10. Build and test commands, results, limitations, and unimplemented features are reported honestly.

A beautiful landscape is not evidence of a living world. The evidence is repeatable state, explicit rules, and tests that survive travel, time, persistence, and reload.

## The Prompt

**MASTER PROMPT: Deterministic Open-World and Living Simulation on Engine Workspace**

> **Role:** You are a senior C++20 simulation and engine engineer extending the actual engine workspace. Read `llms.txt`, `AGENTS.md`, `docs/ARCHITECTURE.md`, relevant source, headers, build files, and tests before editing. The repository is the authority. Do not invent APIs or claim an integration that has not been built and tested.
>
> **Target:** Build a deterministic open-world vertical slice for [GAME TITLE]: [WORLD PREMISE], [VISUAL STYLE], [PLAYER VERB], [TARGET PLATFORM]. Include a traversable region, adjacent generated regions, one settlement, scheduled NPCs, one resource loop, weather, day/night, persistence, and streaming.
>
> **Architecture:** Keep authoritative simulation separate from rendering and audio. Use stable region and entity IDs, deterministic update ordering, independent seeded random streams, fixed-step simulation time, canonical state serialization, and per-tick state hashes. Respect the existing module boundaries.
>
> **Phases:** (1) seed, generator version, coordinate and time contracts; (2) deterministic region generation and seam rules; (3) entity lifecycle and stable ordering; (4) NPC schedules and deterministic navigation; (5) resource/ecology/economy accounting; (6) weather, seasons, and day/night; (7) versioned transactional persistence; (8) explicit streaming and dormancy policy; (9) optional multiplayer boundary only if requested; (10) integrated vertical slice and profiling.
>
>
> **Phase anomalies:** If anomalies are in scope, define each as a versioned, bounded, deterministic world event with stable ID, seed key, affected volume, lifecycle, allowed transformations, recovery path, and persistence policy. Preview must be read-only. Any player-triggered irreversible transition requires a fresh explicit confirmation after displaying destination, known costs, affected systems, and uncertainties. Cancel and timeout are safe no-ops; changed preview terms invalidate prior confirmation. Commit atomically, log the confirmation event, make replay idempotent, and test interruption recovery. Cosmetic distortion must never affect authoritative state.
> **Hard constraints:** Preserve the engine's coordinate, depth, build, dependency, offline, and coding conventions. Do not add network dependencies. Do not use wall-clock time, pointer identity, unordered iteration, or render callbacks for authoritative state. Every loader receives hostile-input tests. Never silently approximate dormant simulation. Do not claim multiplayer, rollback, cross-platform bitwise determinism, or production readiness without direct evidence.
>
> **Test gates:** Seed reproducibility; generation-order independence; region-border agreement; stable IDs; replay hash equality; NPC schedule/path determinism; resource accounting; pause/step/fast-forward; save/load and migration; corruption and truncation; streaming cycles; dormancy policy; presentation isolation; and bounded performance.
>
> **Working method:** Inventory first. Report branch, base commit, and working tree state. Make changes on a new branch. Implement the smallest vertical slice first. At each phase, add tests before advancing. Do not modify unrelated chapters or rewrite existing content. Do not merge or push to the default branch without explicit authorization. Do not mark a phase complete when its tests are absent or failing.
>
> **Output contract:** Report (1) exact files changed and rationale; (2) tests added and what each proves; (3) exact build/test commands and actual results, marking anything not run as NOT RUN; (4) limitations and what remains unimplemented. Include state-hash evidence for replay claims and save-format/version evidence for persistence claims.

## What This Chapter Adds

The earlier chapters show how deterministic rules survive different game genres. This chapter extends that discipline across space and time. The world may be large, but its identity, state transitions, persistence, and simulation authority must remain small enough to specify and test.

*— Lewis & Lawrence*


---

# Afterword

*The Discipline That Transfers*

Across the genres, one method. Chapter 17 carries that method into worlds that persist across regions, schedules, weather, and time. If you take nothing else from this book, take the pattern: read the repo, name the genre, lock the constraints, phase the work, test every gate, update the status file, and report the four-part output. The genres change what you build. They do not change how you build it.

The fighting game taught us that players feel one frame. The platformer taught us that physics is a promise. The shooter taught us that throughput is a design constraint. The tactics game taught us that previews must run the real formula. The racer taught us that ghosts are replays. The RTS taught us that desync detection is not optional. The deckbuilder taught us that seeds are contracts. The Metroidvania taught us that reachability is testable. The party game taught us that isolation is a feature. And Chapter 1 taught us that all of it begins with a deterministic fixed step and a CRC.

Write the prompt. Run the tests. Then write the next chapter yourself.

*— Lewis & Lawrence*
