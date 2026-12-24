# Crown & Copper — Development Roadmap

> **“You are born a commoner. What you become is entirely your decision.”**

**Official motto | Roadmap revision: December 24, 2026**

Crown & Copper is an independently developed medieval economic simulation and third-person RPG built around freedom of choice, personal survival, employment, commerce, property, crime, politics and generational legacy.

The player is not required to become wealthy, noble or powerful. A life as a commoner, farmer, craftsman, merchant, landlord, criminal or political figure is intended to be a valid choice. These paths can overlap as the player develops skills, relationships and opportunities.

> [!NOTE]
> This roadmap describes the intended development direction, not a list of features already available in the playable game. Version assignments, balancing, scope and release order may evolve. No release dates are promised.

## Current development status

| Item | Status |
| --- | --- |
| Development stage | Pre-alpha |
| Current public build | [v0.4.3-qa.3 — The Daily Lives of Ashwick](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.3) |
| Current local milestone | v0.4.3 — Crime, Consequences & Combat |
| Latest accepted phase | Phase 7 — Daily Routines (11/11 major objectives accepted; all eight automated suites and 48 final manual checks reported passed) |
| Current assignment | Phase 8 — Final Stabilization; formal closure pending, then Phase 8.1 |
| Primary platform | Windows, single-player |
| Future multiplayer | Planned, subject to single-player stability and technical feasibility |

[Download current QA build](https://github.com/Avylay/Crown-Copper-Releases/releases/download/v0.4.3-qa.3/v0.4.3-qa.3.rar) · [Changelog](CHANGELOG.md) · [Development log](devlogs/2026-12-24.md) · [Official Player QA Form](https://forms.gle/YpqoURytXAsktKRk6)

## Historical milestones

| Version | Milestone | Status |
| --- | --- | --- |
| v0.1 | Original Prototype | Complete |
| v0.2 | Foundations of Ashwick | Complete |
| v0.3 | Land, Labor & Prosperity | Complete |
| v0.3.1 | Blood & Steel | Complete |
| v0.4 | A Living Kingdom | In development |
| v0.4.1 | The Criminal Underworld | Implemented; regression testing continues |
| v0.4.2 | Actions & Consequences | Implemented; regression testing continues |
| v0.4.3 | Crime, Consequences & Combat | Current milestone |

Existing farming, economy, land leasing, combat, NPC identities, navigation, crime, saves and menu systems will be preserved and extended. Historical acceptance does not imply that every future regression test has passed.

## Remaining version roadmap

| Version | Milestone | Main focus |
| --- | --- | --- |
| v0.4.3 | Crime, Consequences & Combat | NPC daily routines and stabilization |
| v0.4.4 | The King's Justice | Factions, reputation, law enforcement and justice |
| v0.4.5 | Citizens of Ashwick | Survival, commoner life and wage labor |
| v0.4.6 | The Kingdom Refined | Inventory, residential property and persistence |
| v0.5 | Masters of Industry | Professions, skills, resources and production |
| v0.6.1 | Enterprise & Commercial Property | Business ownership, employees and logistics |
| v0.6.2 | Estates, Landlords & Slumlords | Rental property, tenants and housing conditions |
| v0.6.3 | Shadows of Ashwick | Thievery, criminal recruitment and fictional contracts |
| v0.6.4 | The Underworld Empire | Organized crime and competing organizations |
| v0.7.1 | The Nobility | Titles and social advancement |
| v0.7.2 | Politics & Governance | Political offices, institutions and policies |
| v0.7.3 | A Kingdom Divided | Abstract political instability |
| v0.7.4 | Legacy of Blood | Family, aging, inheritance and succession |
| v0.8 | A Kingdom Together | Optional multiplayer integration |
| v0.9 | The Great Refinement | Content, accessibility, optimization and balance |
| v1.0 | Crown & Copper | Full release following final acceptance |

## v0.4.3 — Crime, Consequences & Combat

**Status: In development.** Finish the original v0.4 roadmap before beginning additional major gameplay systems.

| Phase | Objective | Status |
| --- | --- | --- |
| 1 | NPC Navigation | Complete |
| 2 | Intelligent Bandits | Complete |
| 3 | Town Guards | Complete |
| 4 | NPC Identities | Complete |
| 5 | NPC Occupations | Complete |
| 6 | Cinematic NPC Interactions | Complete |
| 7A–B | Kingdom Clock and Day/Night Lighting | Complete |
| 7C | Employed Citizen Daily Routines | Accepted |
| 7D | Unemployed Citizen Daily Routines | Accepted (31/31) |
| 7E | Guard Shift Schedules | Accepted (31/31) |
| 7F | Full NPC Routine Integration and Regression | Accepted (48/48 manual; 8/8 automated suites) |
| 8 | Final Stabilization | In progress; formal closure pending |
| 8.1 | UI and Graphics Improvements | Planned |

Phase 7 was accepted on December 24, 2026. The daily routines, guard rotations and integration work are complete according to developer testing. Physical wheat growth, manual bundle collection and interactive Copperwind milling were also integrated and accepted through Phase 7F. Seven of the original eight v0.4 phases are accepted (87.5% of that roadmap). Remaining work includes formal Phase 8 stabilization closure and Phase 8.1 improvements to the main menu, options, HUD and ledger. Monitor Direct3D12 and shader issues if they recur.

**Developer acceptance:** Schedule boundaries, navigation ownership, interruption recovery, saved-time behavior, economy regression, standalone launch and graphics diagnostics.

**Community QA:** Believability of NPC routines, interaction usability, camera behavior, combat balance, nighttime visibility and performance.

**Published QA build:** [v0.4.3-qa.3 — The Daily Lives of Ashwick](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.3) (December 24, 2026). Developer acceptance has been reported; community QA remains open. Prior releases remain available.

## v0.4.4 — The King's Justice

Build a persistent justice and faction framework before adding advanced criminal or political gameplay.

- Separate general reputation from faction-specific relationships; initial categories may include citizens, laborers, merchants, property owners, guards, the underworld, nobility and the Crown.
- Expand existing crime records with offenses, witnesses, evidence and wanted status.
- Introduce warrants, jurisdiction, guard recognition, pursuit, reinforcements and surrender.
- Implement arrests, fines, imprisonment, confiscation, release and restitution.
- Support reputation recovery and different reactions from different factions.

**Developer acceptance:** Independent faction values, valid crime and arrest transitions, persistent warrants, correct penalties, no duplicate punishments and regression of existing combat/crime systems.

**Community QA:** Fairness of recognition, pursuit and punishment; clarity of legal consequences; reputation feedback and balance.

## v0.4.5 — Citizens of Ashwick

Establish a viable commoner life without requiring business ownership. The current business-owning start is retained as a legacy/development scenario while the intended commoner start is developed.

- Introduce a minimal personal-item and consumable foundation before survival needs.
- Add hunger, thirst, fatigue, health, rest and shelter; balance them to support the economy rather than dominate gameplay.
- Provide basic food, water, lodging and affordable living expenses.
- Introduce commoner wage labor: farmhands, general laborers, shop assistants and resource-gathering workers.
- Add employment contracts, work attendance, completed tasks, wages, termination and compatible multiple jobs.
- Provide basic rental/accommodation records and a path to saving for independent housing.

**Developer acceptance:** Bounded needs, correct time progression, consumable accounting, payment exactly once, employment and schedule validation, housing records and save compatibility.

**Community QA:** Affordability of necessities, enjoyable work, understandable contracts, reasonable progression and survival balance.

## v0.4.6 — The Kingdom Refined

Extend the personal inventory and housing foundations introduced in v0.4.5.

- Personal inventory, equipment, tools, storage and item ownership distinct from business stock.
- Residential property registry, ownership transfers and personal home purchases.
- Tenancy and accommodation records, personal financial ledger and recurring expenses.
- Preserve existing commercial property and agricultural lease systems while distinguishing their legal and economic rules.
- Versioned save migration, interface integration and performance refinement.

**Developer acceptance:** Unique identities, validated transactions, ownership integrity, inventory separation, persistence and migration from supported older saves.

**Community QA:** Housing purchases, rental arrangements, storage, inventory management and ledger usability.

## v0.5 — Masters of Industry

Create reusable profession, skill, task, tool and production systems. Start with agriculture, then expand to forestry, mining and metalworking before broadening the profession roster.

| Industry | Proposed professions |
| --- | --- |
| Agriculture | Farmhand, farmer, livestock keeper |
| Forestry | Woodcutter, forester, sawyer |
| Mining | Miner, quarry worker |
| Metalworking | Blacksmith, armorer, weaponsmith |
| Manufacturing | Carpenter, tailor, leatherworker |
| Food production | Miller, baker, butcher, brewer |
| Commerce and transport | Shopkeeper, merchant, trader, porter, courier, cart driver |
| Hospitality and security | Innkeeper, tavern worker, guard, mercenary |
| Later specialist roles | Property manager, administrator and criminal professions, as supporting systems arrive |

Players may learn several professions. Wage labor, self-employment and eventual ownership will share common production rules. Resource gathering feeds processing, finished goods, storage, transport, trade and consumption.

**Developer acceptance:** Resource conservation, valid recipes, tool and skill checks, production capacity, wages, persistent skill state and duplication prevention.

**Community QA:** Enjoyment of each profession, accessibility of resources, progression pace, profitability and market balance.

## v0.6 — The Merchant's Fortune

### v0.6.1 — Enterprise & Commercial Property

- Commercial property purchases and leases; independent business registration.
- Business-specific inventory, production, sales, pricing and bookkeeping.
- Employee recruitment, contracts, shifts, payroll and management.
- Warehouses, transportation, supply chains, competitor simulation, loans, taxation and expansion.

**Developer acceptance:** Validated transactions, separate inventories, payroll and contract integrity, financial conservation, ownership transfers and persistent logistics.

**Community QA:** Management usability, profitability, staffing balance, competition and expansion opportunities.

### v0.6.2 — Estates, Landlords & Slumlords

Develop property ownership as a career in its own right. Both responsible landlords and exploitative slumlords use the same simulated housing rules.

- Residential portfolios, rental contracts, rent collection and arrears.
- Tenant income, satisfaction, housing needs and property condition.
- Maintenance, repairs, improvements, disputes, evictions and legal oversight.
- Reputation and legal consequences for neglected housing or unfair treatment.
- Potential connections to fictional criminal factions through relevant relationships and circumstances, without making exploitation an automatically superior strategy.

**Developer acceptance:** Ownership, tenancy and rent integrity; maintenance accounting; legal dispute transitions; persistent tenant and faction states.

**Community QA:** Housing affordability, tenant behavior, management depth, trade-offs and consequences of different landlord approaches.

### v0.6.3 — Shadows of Ashwick

Extend existing mugging, witnesses, retaliation and justice into additional fictional criminal careers.

- Thievery and stolen-item ownership, abstract suspicion, witnesses and evidence.
- Underworld faction reputation and recruitment of eligible, willing criminal associates.
- Fictional criminal contracts, including assassination contracts involving in-game NPCs, using quest and combat mechanics.
- Contract conditions, rewards, failure, warrants and other fictional legal consequences.
- Abstract illicit income and costs, integrated with the existing economy.

**Developer acceptance:** Item ownership, recruitment eligibility, persistent crime records, valid contracts, single reward settlement and justice integration.

**Community QA:** Progression, clarity of consequences, risk/reward balance, fictional contract variety and fairness.

### v0.6.4 — The Underworld Empire

- Persistent fictional criminal organizations with membership, ranks and loyalty.
- Abstract organizational operations, finances, rival organizations and territorial influence.
- Law enforcement pressure, faction consequences and organizational progression.
- Reuse the business, employment, contract and reputation foundations where appropriate.

**Developer acceptance:** Membership and leadership consistency, valid operation outcomes, financial integrity, faction persistence and law enforcement regression.

**Community QA:** Organization management, rival interactions, progression, balance and replayability.

## v0.7 — Power, Nobility & Dynasty

### v0.7.1 — The Nobility

Preserve the existing title progression: Commoner → Freeman → Citizen → Patrician → Knight → Baron → Count → Duke. Expand eligibility to account for property, wealth, reputation, legal standing, influence and institutional relationships. Nobility remains optional.

**Developer acceptance:** Title eligibility, fees, privilege checks and persistent rank state.

**Community QA:** Progression fairness, meaningful titles and viability of non-noble careers.

### v0.7.2 — Politics & Governance

- Town councils, political offices, elections or appointments under fictional kingdom laws.
- Political alliances, faction support, rivalries, public opinion and Crown relations.
- Taxation, legislation, privileges, duties and policy effects on the economy and citizens.

**Developer acceptance:** Office eligibility, policy authority, economic calculations, valid transitions and persistent political state.

**Community QA:** Political progression, understandable institutions, meaningful decisions and policy consequences.

### v0.7.3 — A Kingdom Divided

Introduce abstract political instability based on fictional economic and social conditions, including food insecurity, unemployment, housing dissatisfaction, crime pressure and public trust. Possible outcomes include economic disruption, faction tensions, emergency policies and governance changes. The system is a kingdom-level simulation, not a real-world operational model.

**Developer acceptance:** Bounded stability values, valid event transitions, recoverable conditions and consistent economic/political effects.

**Community QA:** Believability of consequences, balance, recovery opportunities and interesting political choices.

### v0.7.4 — Legacy of Blood

- Character aging, relationships, marriage, children, family records and eligible heirs.
- Education, inheritance preparation, family businesses and estates.
- Wills, succession, transfer of eligible assets and continuation of player control through an heir.
- Permanent character death: if the player dies and no eligible heir exists, the game ends.
- Family history and generational progression for commoners, merchants, nobles and other careers alike.

**Developer acceptance:** Family relationships, heir eligibility, death and succession state, ownership transfer, save/load compatibility and game-over logic.

**Community QA:** Long-term progression, family attachment, inheritance fairness and difficulty across generations.

## v0.8 — A Kingdom Together

Optional multiplayer is planned after the single-player simulation is stable. Continue using stable entity identities and centralized authority during earlier development to preserve the option.

- Shared world state, synchronized time and authoritative transactions.
- Multiple player identities, separate ownership and shared economic simulation.
- Networking, reconnects, persistence, permissions and multiplayer balance.

**Developer acceptance:** Authority, synchronization, transaction consistency, reconnect recovery and single-player regression.

**Community QA:** Multiplayer usability, connection quality, shared-world balance and cooperative or competitive experiences.

## v0.9 — The Great Refinement

Expand and refine content without destabilizing accepted systems. Focus on world detail, NPC variety, animation, audio, accessibility, controls, interface polish, performance and economy/combat balance. Resolve outstanding critical and major issues.

**Developer acceptance:** Performance profiling, compatibility, extended regression runs, save migration, crash investigation and release packaging.

**Community QA:** Long-duration playthroughs, accessibility, performance across supported hardware, overall balance and quality of life.

## v1.0 — Full Release

The full release is targeted only after the agreed scope and release criteria are met. Features not ready for launch may be deferred rather than shipped in an unstable state.

- Complete the agreed single-player scope and validate the supported release configuration.
- Close release-blocking defects, verify installation and supported save behavior.
- Complete onboarding, controls, documentation and distribution preparation.
- Review community feedback and confirm final developer acceptance.

## Testing and release policy

Developer technical acceptance and community gameplay testing are separate responsibilities. Routine gameplay can be delegated, but major system changes and technical release gates remain the developer's responsibility.

| Developer technical acceptance | Community gameplay testing |
| --- | --- |
| Compilation and automated logic checks | Routine gameplay and exploration |
| State, economy and ownership integrity | Enjoyment, balance and progression |
| Navigation and system integration | Reproducible gameplay bugs |
| Save/load and migration checks | Usability, controls and accessibility |
| Major gameplay changes | Visual issues and observed performance |
| Standalone build and release validation | Long-term gameplay experience |

Release workflow: implement → developer acceptance → standalone verification → versioned QA release → community feedback → regression fixes → milestone acceptance.

Test outcomes remain pending until verified. A released build is not automatically a passed test. Previous QA builds remain available for regression comparison where practical. Please include the exact build tag, reproduction steps, expected and actual behavior, and relevant screenshots/logs when reporting issues.

**[Official Player QA Form](https://forms.gle/YpqoURytXAsktKRk6)**

## Immediate priorities

- [x] Formally accept Phase 7D — Unemployed Citizen Daily Routines.
- [x] Complete Phase 7E — Guard Shift Schedules.
- [x] Complete Phase 7F — Full Integration and Regression.
- [x] Verify a standalone build and publish QA.3.
- [ ] Gather QA.3 community feedback and address release-blocking regressions.
- [ ] Complete Phase 8 — Final Stabilization.
- [ ] Complete Phase 8.1 — UI and Graphics Improvements.
- [ ] Begin v0.4.4 — The King's Justice only after the current milestone is accepted.

---

Crown & Copper is intended to be a living kingdom shaped by individual choices, economic opportunity, social relationships and the consequences of the player's actions. Wealth, rank and dynasty are possibilities, not obligations.

**“You are born a commoner. What you become is entirely your decision.”**

— Crown & Copper Development
