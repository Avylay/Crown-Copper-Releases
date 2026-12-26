# Changelog

This file tracks public The Commoner's Legacy releases, including historical releases published as Crown & Copper. Pre-release builds are intended for community testing and are not considered stable releases.

## Project identity update — 2026-12-26

- Crown & Copper is now officially The Commoner's Legacy. The official motto, existing development history, roadmap scope, version sequence and QA policy remain unchanged.
- This is a documentation and branding transition, not a new playable build or gameplay patch. Earlier release titles, tags, archives and executable names remain as originally published.
- Read the [official announcement](devlogs/2026-12-26.md) and [release continuity notes](docs/RELEASES.md).

## [v0.4.3-qa.3](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.3) — 2026-12-24

**The Daily Lives of Ashwick** — third public community QA pre-release.

### Added
- Occupation-specific daily schedules, residential destinations and leisure for employed citizens.
- Structured unemployed citizen routines, including morning activities, exploration, meals, town visits and home.
- Morning, afternoon and overnight guard rotations with off-duty residences.
- Four wheat growth stages and manually collectible harvest bundles in configured fields.
- Persistent partially collected harvests.
- Interactive Copperwind Mill with forward and reverse crank controls.

### Changed
- NPC routines follow the Kingdom Clock and resume after conversations or combat.
- Conversation activity labels reflect scheduled behavior.
- Milling uses physical operation of the handwheel: six wheat into twelve bread per complete net turn. The instant ledger shortcut is replaced by the physical mill interaction.
- Manual wheat collection uses F and the existing economy; monthly field leasing and land auctions are preserved.

### Fixed
- Duplicate farming and milling script definitions and missing wheat bundle interaction integration.
- Deprecated Unity object-search calls and main-menu lifecycle declaration.
- Guard shift configuration and residential navigation issues identified during developer testing.

### Developer verification
- Phase 7C: 24/24; Phase 7D: 31/31; Phase 7E: 31/31; Phase 7F manual: 48/48; automated regression suites: 8/8, all reported passed by the developer.
- Phase 7 officially accepted; standalone regression verification reported passed.
- Community testing remains open. Formal Phase 8 closure is pending.

### Known limitations
- Economic day advancement remains manual; travel times affect NPC arrival.
- Dedicated occupational, eating and sleeping animations are planned.
- Harvest bundles are pre-positioned scene objects; separate flour and bakery production are future work.
- The UI/graphics overhaul remains planned; report recurring graphics, Direct3D12, shader or navigation issues if encountered.
- Survival, expanded employment, advanced justice, dynasty and multiplayer remain planned.

### Download
[Windows Community QA archive (RAR)](https://github.com/Avylay/Crown-Copper-Releases/releases/download/v0.4.3-qa.3/v0.4.3-qa.3.rar) · [Development log](devlogs/2026-12-24.md) · [Official Player QA Form](https://forms.gle/YpqoURytXAsktKRk6)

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
