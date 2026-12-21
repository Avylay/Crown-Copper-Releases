# Changelog

This file tracks public Crown & Copper releases. Pre-release builds are intended for community testing and are not considered stable releases.

## [v0.4.3-qa.2](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.2) — 2026-12-20

**Bringing Ashwick to Life** — second public community QA pre-release.

### Added
- NPC occupations, designated workplaces, working periods and breaks.
- NPC identity information and four basic dialogue options.
- Cinematic conversations with automatic player positioning, mutual rotation and two-character framing.
- Configurable third-person and conversation cameras.
- Kingdom Clock, persistent world time and dynamic directional sunlight.

### Changed
- NPC occupational behavior resumes after combat and conversations.
- Conversation staging uses collision-aware movement and camera clearance checks.
- World time progresses during gameplay; economic day advancement remains manual.

### Fixed
- Apparent NPC teleportation caused by incorrect model positioning.
- Bandit attacks through obstacles and across excessive vertical distances.
- Crowd displacement, camera framing and running animation issues during conversations.
- Missing Terrain tree prefab reference.

### Known issues and limitations
- Direct3D12 resource warning remains under investigation.
- Full NPC daily schedules, residences, guard shifts and the menu/graphics overhaul remain in development.
- Community regression testing is ongoing.

### Download
[Windows Community QA archive (RAR)](https://github.com/Avylay/Crown-Copper-Releases/releases/download/v0.4.3-qa.2/v0.4.3-qa.2.rar) · [Development log](devlogs/2026-12-20.md)

## [v0.4.3-qa.1](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.1) — 2026-12-20

**Crime, Consequences & Combat** — first public GitHub pre-release; part of v0.4, A Living Kingdom.

### Added
- Dedicated main menu with New Game, Load Game and Quit; Save & Main Menu from gameplay.
- Individual NPC identities, independent villager navigation, organized guard patrols and intelligent bandit pursuit.
- Persistent Crime Score and daily victim reward restrictions.
- NPC retaliation, witness detection and initial guard intervention.
- Multiple simultaneous hostile NPC encounters, independent health, knockdowns and recovery.
- Custom medieval buildings, dirt roads and vegetation improvements.

### Changed
- Replaced the dedicated M-key mugging interaction with direct combat using the left mouse button.
- Eligible mugging rewards now depend on defeating the victim rather than a random success roll.
- Updated gameplay HUD and integrated criminal records into the save system.

### Fixed
- Earlier distribution issue involving the game's required DATA folder, as reported by the developer.

### Known issues and limitations
- Navigation initialization, guard patrol accessibility, missing terrain tree references and graphics resource loading require further verification.
- Combat balance and animation timing remain provisional.
- NPC occupational routines are incomplete or unverified.
- Single-slot save system; temporary combat encounters are not saved.
- Wanted levels, formal arrests, imprisonment, dynasty systems and multiplayer are planned, not included.

### Download
[Windows Community QA archive (RAR)](https://github.com/Avylay/Crown-Copper-Releases/releases/download/v0.4.3-qa.1/v0.4.3-qa.1.rar)

For installation and feedback instructions, see the [README](README.md).
