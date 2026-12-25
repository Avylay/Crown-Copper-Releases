# Crown & Copper — Master Development Roadmap

**Revision: December 25, 2026**

> **“You are born a commoner. What you become is entirely your decision.”**

## Development Vision

Crown & Copper is an independently developed medieval economic simulation and third-person role-playing game centered on freedom of choice, economic opportunity, personal survival, independent NPCs, military service, political authority and generational legacy.

The player enters a kingdom that exists independently of them. Citizens have responsibilities, merchants pursue prosperity, criminals pursue opportunities, nobles compete for influence and kingdoms face internal conflicts.

Players are not required to become wealthy, powerful or noble. Every supported profession and social position should provide a meaningful gameplay experience.

This roadmap represents intended development direction. Planned functionality, release assignments and implementation phases remain subject to technical feasibility, balancing and acceptance testing.

## 1. Current Development Status

| Category | Status |
|---|---|
| Development stage | Pre-Alpha |
| Original v0.4 milestone | Accepted |
| Public release | v0.4.3-qa.3 |
| Current local milestone | v0.4.4 — The King's Justice |
| Justice phases accepted | 2/8 |
| Current assignment | KJ-03 — Offenses, Witnesses & Evidence |
| Primary platform | Windows |
| Primary game mode | Singleplayer |
| Future multiplayer | Planned |

The original v0.4 development milestone and Phase 8 stabilization have reached internal developer acceptance.

The user interface overhaul and Living Menu System have been deferred to a later development cycle and are not prerequisites for closing v0.4.

Project recovery and regression verification remain immediate priorities before further major implementation.

## 2. Fundamental Development Principles

### Freedom of Choice

Players may pursue legitimate employment, business ownership, criminal activity, military service, nobility, politics or an ordinary commoner life.

### An Independent World

The kingdom will continue to develop independently of the player's ambitions. NPCs will eventually possess individual motivations, relationships, memories and responsibilities.

### Consequential Actions

Economic decisions, criminal behavior, political affiliations, military service and personal relationships will influence future opportunities.

### Earned Loyalty

Authority will grant the ability to issue commands, but will not guarantee obedience.

### Persistent Progression

Property, relationships, reputation, professional skills and family history will contribute to long-term character development.

### Shared Systems

New gameplay features must reuse established economic, inventory, identity, reputation, ownership and persistence foundations whenever practical.

## 3. Historical Development Milestones

| Version | Milestone | Status |
|---|---|---|
| v0.1 | Original Prototype | Complete |
| v0.2 | Foundations of Ashwick | Complete |
| v0.3 | Land, Labor & Prosperity | Complete |
| v0.3.1 | Blood & Steel | Complete |
| v0.4 | A Living Kingdom | Accepted |
| v0.4.1 | The Criminal Underworld | Implemented |
| v0.4.2 | Actions & Consequences | Implemented |
| v0.4.3 | Crime, Consequences & Combat | Accepted milestone |

Historical acceptance remains subject to regression testing following subsequent gameplay changes.

## 4. v0.4.4 — The King's Justice

**Status: Active Development — 25% Accepted**

Establish the kingdom's legal framework and persistent faction relationships.

### Development objectives

- General reputation and faction-specific reputation.
- Criminal offense classification.
- Witness identification.
- Evidence records.
- Wanted status.
- Warrants and jurisdiction.
- Guard recognition and pursuit.
- Surrender and arrest.
- Fines and imprisonment.
- Confiscation and restitution.
- Reputation recovery.
- Persistent legal consequences.

### Current phase status

| Phase | Status |
|---|---|
| KJ-01 — Justice Foundations | Accepted |
| KJ-02 — Faction Reputation | Accepted |
| KJ-03 — Offenses, Witnesses & Evidence | Package prepared; acceptance pending |
| KJ-04–KJ-08 | Pending |

KJ-01 and KJ-02 have each passed 24 of 24 developer acceptance checks.

### Developer acceptance

Verify persistent legal records, valid state transitions, independent faction values, offense identifiers, witness association, penalties and existing combat compatibility.

### Community QA

Evaluate fairness, clarity, criminal consequences, guard reactions and reputation progression.

## 5. v0.4.5 — Citizens of Ashwick

Establish the intended commoner starting experience and expand the lives of individual citizens.

### Survival

- Hunger.
- Thirst.
- Energy and fatigue.
- Health.
- Food and water consumption.
- Sleeping and resting.
- Shelter.
- Personal living expenses.

### Employment

- NPC employers.
- Farmhand employment.
- General labor.
- Shop assistance.
- Resource gathering.
- Employment contracts.
- Wages.
- Work schedules.
- Employment termination.
- Multiple compatible jobs.

### NPC autonomy foundations

Introduce reusable systems supporting:

- Individual identities.
- Personality characteristics.
- Personal goals.
- Relationships.
- Memories.
- Trust.
- Personal opinions.
- Individual experiences.

These foundations will support later military, political, family and criminal gameplay.

Full autonomous political and military decision-making is not a requirement for this version.

### Developer acceptance

Validate survival calculations, wages, employment contracts, schedule behavior, relationship persistence and compatibility with existing NPC routines.

### Community QA

Evaluate commoner progression, affordability, enjoyable employment and the believability of NPC relationships.

## 6. v0.4.6 — The Kingdom Refined

Expand personal possessions, residential ownership and persistence.

### Development objectives

- Personal inventory.
- Equipment and clothing.
- Tools.
- Personal storage.
- Item ownership.
- Residential property registration.
- Home purchases.
- Rental accommodation.
- Personal financial records.
- Recurring expenses.
- Save migration.
- Interface integration.

Personal inventory, commercial inventory and agricultural resources must remain clearly distinguished.

### Developer acceptance

Verify transaction integrity, ownership, item persistence, inventory separation and supported save migration.

## 7. v0.5 — Masters of Industry

Introduce reusable production, profession and skill systems.

### Planned professions

| Industry | Professions |
|---|---|
| Agriculture | Farmhand, farmer, livestock keeper |
| Forestry | Woodcutter, forester, sawyer |
| Mining | Miner, quarry worker |
| Metalworking | Blacksmith, armorer, weaponsmith |
| Manufacturing | Carpenter, tailor, leatherworker |
| Food production | Miller, baker, butcher, brewer |
| Commerce | Shopkeeper, merchant, trader |
| Transportation | Porter, courier, cart driver |
| Hospitality | Innkeeper, tavern worker |
| Security | Guard, mercenary |

Players may learn multiple professions and transition between wage employment, self-employment and business ownership.

Production chains will connect raw resources, processing, manufacturing, transportation, storage and consumption.

Military equipment and provisioning should reuse these economic systems rather than operate through an entirely separate economy.

### Developer acceptance

Verify resource conservation, production recipes, tool requirements, skill progression, wages, ownership and duplication prevention.

## 8. v0.6 — The Merchant's Fortune

### v0.6.1 — Enterprise & Commercial Property

- Commercial property purchases and leases.
- Independent business registration.
- Employee recruitment.
- Employee contracts.
- Work schedules and payroll.
- Production management.
- Pricing and bookkeeping.
- Warehouses.
- Transportation and logistics.
- Competitor businesses.
- Supply and demand.
- Loans and taxation.

### v0.6.2 — Estates, Landlords & Slumlords

- Residential property portfolios.
- Tenant relationships.
- Rental agreements.
- Rent collection.
- Housing conditions.
- Maintenance and repairs.
- Property improvements.
- Legal disputes.
- Evictions.
- Housing reputation.
- Responsible and exploitative landlord careers.

### v0.6.3 — Shadows of Ashwick

- Fictional criminal careers.
- Thievery.
- Stolen-item ownership.
- Underground contacts.
- Criminal recruitment.
- Fictional criminal contracts.
- Assassination quests involving in-game NPCs.
- Criminal rewards and penalties.
- Expanded legal consequences.

### v0.6.4 — The Underworld Empire

- Criminal organizations.
- Membership and organizational ranks.
- Loyalty and internal relationships.
- Rival organizations.
- Abstract territorial influence.
- Organizational finances.
- Law enforcement pressure.
- Criminal faction progression.

### Developer acceptance

Verify financial integrity, ownership, contracts, organizational membership, reputation, persistence and justice integration.

### Community QA

Evaluate profitability, career freedom, management usability, balance and the consequences of different playstyles.

## 9. v0.7 — Power, Nobility & Dynasty

This development era introduces expanded social hierarchy, political authority, military careers and territorial conflict.

### v0.7.1 — The Nobility

Preserve the existing social title progression:

Commoner → Freeman → Citizen → Patrician → Knight → Baron → Count → Duke.

Expand noble gameplay through:

- Title eligibility.
- Property and territorial ownership.
- Noble privileges.
- Political relationships.
- Institutional influence.
- Noble responsibilities.
- Knights and subordinate officers.
- Personal allegiance.
- Delegated responsibilities.
- Territorial management.
- Military career foundations.

Titles and military ranks will be treated as separate progression records where appropriate.

A successful military career may create opportunities to earn nobility, but military promotion will not automatically guarantee a noble title.

### v0.7.2 — Politics & Governance

Introduce governing institutions and political decision-making.

- Town councils.
- Political offices.
- Elections or appointments under fictional kingdom laws.
- Noble houses.
- Political relationships.
- Rivalries and alliances.
- Territorial claims.
- Crown relationships.
- Taxation.
- Legislation.
- Institutional duties.
- Public opinion.
- Political legitimacy.
- Diplomatic negotiations.
- Delegated territorial responsibilities.

Nobles and political figures will pursue their own interests independently of the player.

Political disputes may develop into territorial conflicts.

### v0.7.3 — A Kingdom Divided

Expand the existing political instability milestone to incorporate persistent noble rivalries, military service and territorial warfare.

#### Persistent noble conflicts

- Competing territorial claims.
- Disputes between noble houses.
- Political rivalry.
- Declarations of conflict.
- Persistent and recurring wars.
- Changing territorial control.
- Peace agreements.
- Ceasefires.
- Political consequences of victory and defeat.

Conflicts may begin, continue and conclude without the player's involvement.

The design intends warfare to remain a recurring presence in the kingdom while allowing periods of peace, recovery and economic activity.

#### Military recruitment

- Recruitment notices displayed at town halls.
- Opportunities for commoners to enter military service.
- Recruitment through noble houses and governing institutions.
- Service-based reputation.
- Military career progression.
- Opportunities to earn recognition and authority.

#### Military career progression

| Career stage | Proposed command responsibility |
|---|---|
| Commoner / Recruit | Individual service |
| Guard Sergeant | 4 personnel |
| Knight Captain | 20 personnel |
| Knight Commander | 100 personnel |
| Noble | Territorial authority |

The command sizes represent proposed design targets and remain subject to performance testing and gameplay balancing.

#### Military leadership

- Training and drills.
- Personnel assignments.
- Guard responsibilities.
- Military organization.
- Delegation to subordinate officers.
- Territorial security.
- Strategic commands.
- Reports from subordinates.
- NPC morale and loyalty.

Large military groups may be simulated abstractly when outside the active gameplay area.

#### Battlefield relationships

NPCs may remember the player's conduct during military service.

Helping allies, protecting fellow soldiers and demonstrating leadership may strengthen relationships with surviving NPCs.

Poor leadership, neglect and broken trust may damage those relationships.

Battlefield experiences will contribute to long-term personal histories rather than being discarded when a conflict ends.

#### Economic consequences

Warfare will interact with the existing kingdom economy through:

- Military expenditure.
- Equipment demand.
- Resource availability.
- Trade disruption.
- Labor shortages.
- Property damage.
- Territorial ownership changes.
- Recovery and reconstruction.

#### Developer acceptance

Verify territorial ownership, conflict transitions, military rank eligibility, personnel assignment integrity, persistent relationships, bounded simulation costs, save/load behavior and economic consistency.

#### Community QA

Evaluate military progression, conflict frequency, leadership gameplay, NPC loyalty, fairness and the viability of peaceful careers.

### v0.7.4 — Legacy of Blood

Introduce family development and generational progression.

- Character aging.
- Marriage.
- Children.
- Family relationships.
- Family history.
- Education.
- Inheritance.
- Family businesses.
- Estate succession.
- Eligible heirs.
- Generational reputation.
- Permanent character death.

If the player's character dies without an eligible heir, the playthrough ends.

Family legacy will support commoners, merchants, military figures, nobles and other professions equally.

## 10. Cross-Version Development Program — NPC Autonomy & Noble Command

**Design status: Approved.**

NPCs will eventually possess their own independent personalities, beliefs, opinions, ambitions and personal grievances.

The objective is not to create characters that automatically obey the player.

### Proposed implementation phases

| Phase | Objective |
|---|---|
| NA-01 | Individual Identity & Memory |
| NA-02 | Agency & Relationships |
| NA-03 | Authority & Allegiance |
| NA-04 | Delegated Orders |
| NA-05 | Reports & Personal Agendas |
| NA-06 | Integration & Balancing |

### Individual NPC decision-making

NPCs may evaluate commands using:

- Personal relationships.
- Familiarity with the player.
- Historical treatment.
- Trust.
- Loyalty.
- Fear.
- Personal beliefs.
- Individual interests.
- Competing responsibilities.

NPCs may obey, refuse, delay, reinterpret or independently reprioritize orders.

Some may provide dishonest reports or act against the interests of their superior.

Long-standing relationships and demonstrated shared values should help establish stronger loyalty.

### Noble command capabilities

Players with appropriate authority may delegate responsibilities to knights and subordinate officers.

These may include territorial security, border patrols, investigating criminal activity and exploring areas affected by bandits.

Authority establishes the right to issue a command. It does not guarantee its execution.

### Proposed implementation placement

- v0.4.5: Identity, memories and relationship foundations.
- v0.7.1: Authority, allegiance and noble command.
- v0.7.2: Political relationships and delegated governance.
- v0.7.3: Military command and conflict integration.

## 11. Cross-Version Development Program — Persistent Warfare & Military Command

**Design status: New direction; technical phase breakdown proposed.**

This program integrates military careers, recurring territorial conflicts and independent NPC command.

| Proposed phase | Objective |
|---|---|
| PWMC-01 | Military Recruitment & Service Records |
| PWMC-02 | Military Ranks & Personnel Assignments |
| PWMC-03 | Training, Drills & Readiness |
| PWMC-04 | Noble Houses & Territorial Claims |
| PWMC-05 | Military Command & Delegation |
| PWMC-06 | Persistent Conflicts & Territorial Changes |
| PWMC-07 | Battlefield Memories & Military Reputation |
| PWMC-08 | Economic Integration, Performance & Balancing |

This program depends on previously established identity, relationship, combat, property, justice, economic and political systems.

Foundational components may be introduced earlier where they can be reused safely.

Full implementation is proposed for the v0.7 development era.

Final phase numbering and release assignments remain subject to developer approval.

## 12. Cross-Version Development Program — Living Menu System

**Design status: Approved — Full implementation deferred.**

The main menu will eventually become a real-time representation of the player's current circumstances.

### Main menu options

- Continue.
- New Game.
- Load Game.
- Multiplayer.
- Settings.
- Credits.
- Exit Game.

### Living environments

Players without a saved character will be presented with Ashwick's living marketplace.

Players with existing characters will eventually see environments reflecting their actual circumstances, including residences, businesses, agricultural holdings and noble estates.

### Saved character representation

- Actual player character.
- Equipped clothing.
- Equipped items.
- Personal circumstances.
- Property and residential surroundings.
- Ambient NPC activity.
- Cinematic camera presentation.

### Seamless Continue

Where safe, players will transition directly from the living menu into gameplay using the displayed character and current menu position.

Unsafe or combat-related saves must preserve the authoritative saved gameplay state through protected fallback behavior.

### Simulation protection

The menu must not cause unintended:

- Time advancement.
- Hunger or thirst depletion.
- Financial transactions.
- Combat damage.
- Criminal consequences.
- Autosaving.

### Approved implementation stages

| Stage | Objective |
|---|---|
| MM-01 | Visual Identity & Menu Foundation |
| MM-02 | Menu Navigation |
| MM-03 | Save & Load Management |
| MM-04 | New Game Configuration |
| MM-05 | Difficulty & Settings |
| MM-06 | Character Creation |
| MM-07 | Living Menu Environment |
| MM-08 | Progression-Based Presentation & Seamless Continue |
| MM-09 | Future Multiplayer Integration |

The interface overhaul remains a cross-version development program rather than a requirement of the completed v0.4 milestone.

## 13. v0.8 — A Kingdom Together

Introduce optional multiplayer after the core singleplayer simulation has reached sufficient stability.

- Shared kingdom simulation.
- Multiple player identities.
- Separate player ownership.
- Shared economy.
- Authoritative transactions.
- World synchronization.
- Player permissions.
- Multiplayer persistence.
- Reconnection.
- Multiplayer balance.

Potential cooperative and competitive experiences will depend on technical feasibility.

Singleplayer remains the primary development priority.

## 14. v0.9 — The Great Refinement

Prepare the game for its intended full-release quality standards.

- World expansion.
- Additional settlements where feasible.
- Environmental improvements.
- Character variety.
- Animation expansion.
- Audio development.
- Interface refinement.
- Accessibility.
- Performance optimization.
- Economic balancing.
- Combat balancing.
- Military simulation balancing.
- NPC autonomy refinement.
- Extended gameplay regression testing.
- Supported save migration.
- Release preparation.

The Living Menu System and other deferred presentation work should be scheduled before release where feasible and appropriate.

## 15. v1.0 — Crown & Copper

Full release will occur only after the agreed release scope and technical acceptance criteria have been met.

### Release requirements

- Stable singleplayer gameplay.
- Accepted core gameplay systems.
- Persistent progression.
- Functional save and load systems.
- Balanced career opportunities.
- Clear onboarding and controls.
- Supported installation and distribution.
- No unresolved release-blocking defects.
- Final developer acceptance.
- Review of community QA feedback.

Features that cannot meet release quality requirements may be deferred rather than released in an unstable condition.

## 16. Coordinated Development Workspaces

| Workspace | Responsibility |
|---|---|
| Unity Development | Gameplay systems and programming |
| Blender Development | Characters, equipment, buildings and environments |
| Animation Development | Character movement, occupations, combat and animation |
| Game Design & Expansion | Mechanics, progression and creative direction |
| GitHub & Community Management | Documentation, releases, marketing and community QA |

Military and noble gameplay will require coordinated asset development, including modular armor, uniforms, equipment, banners, recruitment notices, training environments, fortifications and noble residences.

Asset development must remain aligned with scheduled Unity implementation milestones.

## 17. Quality Assurance Policy

Developer acceptance and community testing will remain separate.

### Developer acceptance

- Major gameplay system testing.
- Compilation and automated checks.
- State and ownership validation.
- Financial and resource integrity.
- NPC decision-making validation.
- Save/load compatibility.
- Performance profiling.
- Standalone build verification.
- Critical regression testing.

### Community QA

- Routine gameplay verification.
- Gameplay enjoyment.
- Career progression.
- Usability.
- NPC believability.
- Economic balance.
- Combat balance.
- Military gameplay feedback.
- Reproducible bug reports.

Official Player QA Form:
https://forms.gle/YpqoURytXAsktKRk6

## 18. Immediate Development Priorities

- [x] Complete the original v0.4 milestone.
- [x] Publish v0.4.3-qa.3.
- [x] Accept KJ-01.
- [x] Accept KJ-02.
- [ ] Complete project recovery verification.
- [ ] Re-run relevant regression tests.
- [ ] Install and accept KJ-03.
- [ ] Complete remaining justice phases.
- [ ] Establish the commoner survival and employment foundations.
- [ ] Introduce reusable NPC memory and relationship systems.
- [ ] Maintain coordinated asset and animation roadmaps.
- [ ] Schedule the approved Living Menu System.
- [ ] Refine military and territorial conflict specifications.
- [ ] Continue community QA.

## Closing Statement

Crown & Copper is not intended to be a kingdom that exists solely for the player.

It is intended to be a kingdom filled with individuals pursuing their own ambitions, interests, responsibilities and relationships.

The player may rise through commerce, military service, political influence, criminal activity or honest labor. They may earn wealth, authority, respect or loyalty. They may establish a family whose legacy continues for generations.

Or they may choose to live a peaceful and ordinary life.

**You are born a commoner. What you become is entirely your decision.**

— Crown & Copper Development
