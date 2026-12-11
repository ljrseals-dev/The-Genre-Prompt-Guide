<p align="center"><img src="assets/cover.png" alt="The Genre Prompt Book cover" width="420"></p>

# The Genre Prompt Book

**Deterministic Game Engineering, One Genre at a Time**

By **Lewis James Seals Jr.** and **Lawrence James Seals**
Published by **Lewis Seals Publishing L3C**

A book of paste-ready engineering prompts for extending the [`ljrseals-dev/game-engine-docs`](https://github.com/ljrseals-dev/game-engine-docs) engine workspace into ten-plus game genres without giving up determinism, replayability, testability, or offline operation. The bonus Chapter 17 extends the method to deterministic open worlds, region streaming, NPC schedules, ecology, weather, persistent simulation, and deterministic phase anomalies with explicit player confirmation and transactional recovery. Every chapter follows one skeleton: why this genre, architecture fit, phase-by-phase plan, genre-specific tests, failure modes and determinism traps, definition of done, and the prompt itself.

## What is in this repo

| Path | What it is |
|---|---|
| [`book/The-Genre-Prompt-Book.pdf`](book/The-Genre-Prompt-Book.pdf) | Existing typeset book (6x9 in); PDF has not yet been regenerated for Chapter 17 |
| [`book/the-genre-prompt-book.md`](book/the-genre-prompt-book.md) | Full text in Markdown, with chapter art |
| [`book/the-genre-prompt-book.txt`](book/the-genre-prompt-book.txt) | Full text in plain text |
| [`prompts/`](prompts/) | Every master prompt as its own file, plus `ALL_PROMPTS.txt` |
| [`assets/`](assets/) | Cover and chapter art |

## Chapters and prompts

| Ch | Title | Prompt |
|---|---|---|
| 1 | The Universal Master Prompt | [prompt](prompts/chapter-01-the-universal-master-prompt.md) |
| 2 | 2D Pixel-Art Fighting Game | [prompt](prompts/chapter-02-2d-pixel-art-fighting-game.md) |
| 3 | 2D Platformer (Precision Movement) | [prompt](prompts/chapter-03-2d-platformer-precision-movement.md) |
| 4 | Top-Down Twin-Stick Shooter | [prompt](prompts/chapter-04-top-down-twin-stick-shooter.md) |
| 5 | Turn-Based Tactical RPG | [prompt](prompts/chapter-05-turn-based-tactical-rpg.md) |
| 6 | 3D Racing Game | [prompt](prompts/chapter-06-3d-racing-game.md) |
| 7 | Real-Time Strategy | [prompt](prompts/chapter-07-real-time-strategy.md) |
| 8 | Roguelike Deckbuilder | [prompt](prompts/chapter-08-roguelike-deckbuilder.md) |
| 9 | Metroidvania | [prompt](prompts/chapter-09-metroidvania.md) |
| 10 | Multiplayer Party Game (Minigame Collection) | [prompt](prompts/chapter-10-multiplayer-party-game-minigame-collection.md) |
| 11 | The Engine — ljrseals-dev/game-engine-docs | [prompt](prompts/chapter-11-the-engine.md) |
| 12 | Arcade Car Racing Game | [prompt](prompts/chapter-12-arcade-car-racing-game.md) |
| 13 | Motorcycle Racing Game | [prompt](prompts/chapter-13-motorcycle-racing-game.md) |
| 14 | Arcade Architecture — The Complete Brain Dump | [prompt](prompts/chapter-14-arcade-architecture.md) |
| 15 | Case Study — Overhead 2D Spy Hunter | [prompt](prompts/chapter-15-spy-hunter-case-study.md) |
| 16 | The Narrative Engine — A Master Prompt for Roles, Plots, and Enemies | [prompt](prompts/chapter-16-the-narrative-engine.md) |
| 17 | The Living World — Open-World, Sandbox, and Emergent Simulation Engineering | [prompt](prompts/chapter-17-the-living-world.md) |

## The method in one paragraph

Read the repo, name the genre, lock the constraints, phase the work, test every gate, update the status file, and report the four-part output: files changed, tests added, exact build and test commands, and what is still not implemented. Right-handed Y-up, depth in [0,1], fixed-step simulation, a CRC every frame, hostile-input tests for every loader, and `IMPLEMENTATION_STATUS.md` updated only after tests pass.

## Copyright

Copyright (c) 2026 Lewis James Seals Jr. and Lawrence James Seals. All rights reserved. Published by Lewis Seals Publishing L3C. Spy Hunter, the G-6155 Interceptor and the Peter Gunn theme discussed in Chapters 15 and 16 belong to their rights holders and are used only as structural case-study references.
