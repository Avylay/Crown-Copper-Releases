# The Commoner's Legacy

**Formerly Crown & Copper — official identity adopted December 26, 2026.**

The same project, development history, roadmap and public QA releases continue under the new name. Existing builds may still display Crown & Copper or use the original executable name. See the [official rebranding announcement](devlogs/2026-12-26.md).

> **“You are born a commoner. What you become is entirely your decision.”**

The Commoner's Legacy is an independently developed medieval economic simulation and third-person RPG centered on freedom of choice, agriculture, commerce, social progression and the ambition of a living kingdom shaped by independent citizens, political authority, military service and generational legacy.

## Download & play

**[⬇ Download The Commoner's Legacy v0.4.3-qa.3 for Windows](https://github.com/Avylay/Crown-Copper-Releases/releases/download/v0.4.3-qa.3/v0.4.3-qa.3.rar)**

| Currently published build | Details |
| --- | --- |
| Version | v0.4.3-qa.3 — The Daily Lives of Ashwick |
| Release channel | Pre-alpha / Community QA |
| Platform | Windows 64-bit |
| Archive | RAR, approximately 138.48 MB |
| Published | December 24, 2026 |

[Release page](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.3) · [All releases](https://github.com/Avylay/Crown-Copper-Releases/releases) · [Changelog](CHANGELOG.md) · [Latest development log](devlogs/2026-12-26.md) · [Development roadmap](ROADMAP.md)

Previous builds for regression testing: [v0.4.3-qa.2 — Bringing Ashwick to Life](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.2) · [v0.4.3-qa.1](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.1).

### Installation

1. Download the game archive using the link above. GitHub's automatically generated source-code archives do not contain the playable game.
2. Extract the entire RAR archive using a compatible archive utility.
3. Open the extracted folder and launch `C&A.exe` (or the game executable supplied with the build).
4. Select New Game or Load Game.

Keep the executable, its matching DATA folder and all accompanying runtime files together. Unity is not required to play the compiled game. Back up any important saves before testing a new build.

## Current community QA build — v0.4.3-qa.3

**The Daily Lives of Ashwick** — December 24, 2026

| Build details | Information |
| --- | --- |
| Version tag | `v0.4.3-qa.3` |
| Release channel | Pre-alpha / Community QA |
| Platform | Windows 64-bit |
| Archive | `v0.4.3-qa.3.rar` (approximately 138.48 MB) |
| Status | Published pre-release |

### What's new in QA.3

- Occupation-specific routines, residential destinations, breaks and leisure activities for employed citizens.
- Morning, meal, town-visit, wandering and residential routines for unemployed citizens.
- Morning, afternoon and overnight guard shifts, with off-duty residences.
- NPC activity labels and routine recovery after combat and cinematic conversations.
- Four wheat growth stages and individual collectible bundles in configured fields; partially collected harvests persist on save/load.
- Interactive Copperwind Mill: hold E to turn or Q to reverse; a complete net turn converts six wheat into twelve bread.
- Farming and milling script consolidation, Unity compatibility fixes and integration regression testing.

Phase 7 is accepted according to developer testing (all eight automated suites and 48 final manual checks passed). Community QA is open. Economic day advancement remains manual; dedicated activity animations, separate flour production and the UI/graphics overhaul are planned.

### QA.3 testing priorities

- Observe citizen schedules, residential navigation, guard shifts and overnight patrols.
- Test combat and conversations, including recovery of NPC routines and restoration of player controls.
- Grow, harvest and collect wheat bundles; save and reload a partially collected harvest.
- Check Copperwind production, including incomplete turns, insufficient wheat and interrupted interactions.
- Test business finances, land leases, save/load, building collision, performance and graphics stability.

See the [December 24 development log](devlogs/2026-12-24.md) and [changelog](CHANGELOG.md) for details. Report the exact build tag with every issue.

## Explore Ashwick

- **Business and economy:** purchase businesses, trade products, manage stock and build wealth.
- **Agriculture and land:** grow crops, collect harvested wheat bundles, operate Copperwind Mill, compete for monthly land leases and develop your holdings.
- **A living kingdom:** discover a growing settlement with individual NPC identities, scheduled citizen routines, rotating guard shifts and hostile bandits.
- **Combat and crime:** fight, block, encounter NPC retaliation, and experience the consequences of criminal actions through witnesses and guard intervention.

The current build is an early playtest. Some mechanics and assets are incomplete or subject to change. Known areas under investigation include NPC navigation, guard patrols, vegetation, graphics resource loading and combat balance.

## Controls

| Action | Input |
| --- | --- |
| Move | W / A / S / D |
| Camera | Mouse |
| Sprint | Left Shift |
| Jump | Space |
| Attack / mugging | Left mouse button |
| Block | R |
| Interact / collect wheat | F |
| Turn mill crank | Hold E |
| Reverse mill crank | Hold Q |
| Ledger | Tab |

## Community testing

If you play, and want to participate in the playtest. 
Use the [Official Player QA Form](https://forms.gle/YpqoURytXAsktKRk6).

Help shape the game by sharing bugs, balancing concerns and suggestions through the Discord Forums. Include your game version, steps to reproduce, expected and actual behavior, and screenshots or logs when available.

## Development direction

The original v0.4 — A Living Kingdom milestone has reached internal developer acceptance. Development has moved into **v0.4.4 — The King's Justice**, with two of eight phases accepted. The current assignment is KJ-03 — Offenses, Witnesses & Evidence, following project recovery and regression verification. Community QA remains open for v0.4.3-qa.3.

### The future of The Commoner's Legacy

- **Commoner life and economic freedom:** survival, wage labor, professions, production, property and business ownership.
- **Independent NPCs:** personal memories, beliefs, ambitions, relationships and earned loyalty.
- **Noble command and politics:** territorial authority, delegated responsibilities, rival houses and independent political interests.
- **Military careers and persistent warfare:** recruitment, service-based advancement, military leadership, territorial conflicts and their economic consequences.
- **Justice and criminal progression:** faction-specific reputation, legal consequences and alternative careers.
- **Living Menu System:** a real-time menu reflecting the player's character and circumstances, with seamless Continue where safe.
- **Dynasty and legacy:** family, inheritance, succession and generational progression.
- **Optional multiplayer:** planned after the singleplayer foundations are sufficiently stable.

These are development objectives, not features currently available in QA.3 or promises of release dates. Planned command sizes, implementation stages and release assignments remain subject to balancing, performance and technical acceptance.

Read the [updated master development roadmap](ROADMAP.md) and the [Christmas community devlog — A Kingdom That Lives Without You](devlogs/2026-12-25.md) for the expanded vision.

See [community contribution guidelines](CONTRIBUTING.md), [release continuity](docs/RELEASES.md) and [licensing and branding notes](docs/LICENSING.md).

This repository is the public distribution hub for The Commoner's Legacy. It is not the Unity development source repository.

**Your fortune. Your choices. Your legacy.**
