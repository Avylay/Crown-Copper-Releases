# The Commoner's Legacy — Master Roadmap to v1.0

**Formerly Crown & Copper.** The official project identity changed on December 26, 2026; all existing design scope, phase IDs, historical acceptance and release numbering remain intact.

**Design baseline:** December 25, 2026  
**Branding revision:** December 26, 2026  
**Revision:** Integrated Unity, Blender and Animation roadmap — developer-approved for publication  
**Current stage:** Pre-alpha  
**Release target:** v1.0 — The Commoner's Legacy (date not announced)

> **“You are born a commoner. What you become is entirely your decision.”**

## Contents

- [Vision and release direction](#1-vision-and-release-direction)
- [Current development baseline](#2-current-development-baseline)
- [Integrated version roadmap](#3-integrated-version-roadmap)
- [Proposed v1.0 scope and acceptance gates](#4-proposed-v10-release-scope-and-acceptance-gates)
- [Design register and reconciliation](#5-design-register-and-reconciliation)
- [Shared engineering and cross-workspace contracts](#6-shared-engineering-and-cross-workspace-contracts)
- [Career design and integrated production register](#7-career-design-and-integrated-production-register)
- [Survival and Commoner Life System](#8-survival--commoner-life-system-scls)
- [Multiplayer-Ready Architecture](#9-multiplayer-ready-architecture-mra)
- [Living Menu and presentation](#10-living-menu-and-presentation)
- [Technical acceptance and community QA](#11-technical-acceptance-and-community-qa)
- [Open design dependencies and immediate next work](#12-open-design-dependencies-and-immediate-next-work)
- [Source and publication record](#13-source-and-publication-record)

## 1. Vision and release direction

The Commoner's Legacy is a medieval sandbox RPG and living kingdom simulation centered on individual freedom, survival, economic opportunity, independent NPCs, military service, political authority and generational legacy. The kingdom is intended to exist independently of the player: citizens work and form relationships, merchants compete, resources circulate, nobles pursue their own interests and conflicts can unfold without player participation.

Every new campaign is intended to begin with a homeless, unemployed commoner who owns no residence, land or business. Players may camp, seek work, learn professions, trade, own property, serve in the military, pursue political authority or enter the fictional underworld. Progression is voluntary; a peaceful commoner life is a valid outcome. Existing campaigns and the legacy development starting scenario must be preserved through migration.

The goal for v1.0 is a coherent, stable, playable kingdom rather than a collection of disconnected career systems. This roadmap retains the full approved design scope but does **not** promise that every advanced phase, content variant or multiplayer feature will ship in v1.0. Release scope, balancing and scheduling remain subject to developer approval and demonstrated feasibility. No release dates are assigned.

## 2. Current development baseline

| Milestone | Status |
|---|---|
| v0.1 — Original Prototype | Historically complete |
| v0.2 — Foundations of Ashwick | Historically complete |
| v0.3 — Land, Labor & Prosperity | Historically complete |
| v0.3.1 — Blood & Steel | Historically complete |
| v0.4 — A Living Kingdom | Historically accepted |
| v0.4.1 — The Criminal Underworld | Implemented; regression testing continues |
| v0.4.2 — Actions & Consequences | Implemented; regression testing continues |
| v0.4.3 — Crime, Consequences & Combat | Accepted milestone; community QA open |
| Current known public build | [v0.4.3-qa.3 — The Daily Lives of Ashwick](https://github.com/Avylay/Crown-Copper-Releases/releases/tag/v0.4.3-qa.3) |
| v0.4.4 — The King's Justice | KJ-01 and KJ-02 historically accepted; KJ-03 prepared, not yet installed in recovered baseline |
| Phase 8.1 / Living Menu | Deferred; foundation reported installed, full implementation not accepted |

Historical developer evidence: Phase 7C 24/24, 7D 31/31, 7E 31/31, 7F 48/48 and eight regression suites, Phase 8 30/30; KJ-01 and KJ-02 each 24/24. These are separate historical check groups, not a current live audit or a total project completion measure. The latest public build is not evidence of passing community QA.

**Immediate priority:** protect the existing game, complete recovery and verify baseline functionality before installing KJ-03; then finish KJ-04–08. Preserve existing farming, five plots and exclusive monthly bidding, Copperwind Mill, combat, economy, NPC routines and saves. Audit existing character rigs, assets and clips; continue compatible commoner/guard and marketplace work as appropriate without interrupting justice. No new career implementation before this gate.

## 3. Integrated version roadmap

Version anchors are retained from the existing public roadmap. Gate labels C0–C8 and art waves are planning aids, not additional approved phases. Scope may span multiple versions; the table is a proposed sequence, not a fixed release commitment. Exact warfare release placement and Living Menu scheduling remain open.

| Version / gate | Unity gameplay and systems | Blender assets | Animation | Delivery evidence |
|---|---|---|---|---|
| v0.4.4 — The King's Justice (C0) | Recovery; KJ-03–08; audit MRA-01 | Audit guard/civic props, existing scene and rigs; deliver only required justice kit | Existing movement/combat/audio regression; warning, surrender, escort as KJ requires | Verified backup, compile, navigation, save/load, standalone regression; justice acceptance |
| Between justice and survival (C1) | MRA-01–06: shared authority, identity, clock, inventory, transactions and migration | Representative import, modular scale/pivot and interaction anchors | One verified rig and interaction contract | No-business save works, no duplicate transactions, existing behavior preserved; early two-client proof before C3 architecture locks, subject to feasibility |
| v0.4.5 — Citizens of Ashwick (C2) | SCLS initial homeless survival loop; SC-01–10 foundations with minimal SC-06/07 services early; NA-01/02 foundations; AG farmhand | B1: commoner/guard, bedroll, lean-to, fire, food, containers, gathering tools, basic lodging, farm and market kit | A1: eat, drink, rest/outdoor sleep, carry, gather, build basic shelter, voluntary farm work | Earn, spend, eat/drink, rest, camp or rent, save and reload; legitimate work viable |
| v0.4.6 — The Kingdom Refined (C2 extension) | Full personal inventory, equipment, property registry, accommodation, persistence and ownership | B1–B2: modular rooms, doors, furniture, clothing, storage | A1–A2: equip, carry/place, door, bed and storage interactions | Clear personal/business inventories; permission and migration checks |
| v0.5 — Masters of Industry (C3) | AELM farming expansion, CIPS blacksmithing first full craft slice, NRFMS forestry/quarry/mine starter, HSSES first functional tavern, METN local market | B2: staged crops/trees, resource nodes, forge/anvil, workshop, tavern, shop, shared tools and cargo | A2–A3: farm/log/mine, forge, cooking, serving; animal and transport prototypes as needed | Gather → process → sell → consume/use with actual inventory and wages; January/July resource events verified |
| v0.6.1 — Enterprise & Commercial Property (C4) | METN trade, logistics and finance; AG/CF/FM/HS workforce and management; enterprise ownership | B2–B3: stores, warehouses, carts, wagons, workshop upgrades | A2–A3: stock, deliveries, tools, mentoring and management | Profitable or failing autonomous businesses; contracts, payroll, cargo and ownership integrity |
| v0.6.2 — Estates, Landlords & Slumlords (C4) | PDEMS tenancy, maintenance, property valuation, welfare and authorized development | B2–B3: rooms, repair variants, furniture and construction modules | A2–A3: rent interaction, repair, furnishing, construction and relief | Tenancy, room access, material/labor accounting and fair disputes; basic tenancy before large settlement growth |
| v0.6.3 — Shadows of Ashwick (C5) | CEUS/ORS fictional criminal careers, recruitment, provenance, legal outcomes and welfare | B2–B3: shared goods, storage, civic and meeting spaces | A2–A3: shared interactions, dialogue, approved combat/justice and relief | Actual offenses, accusations, evidence, sanctions and restitution distinct; no duplicated goods |
| v0.6.4 — The Underworld Empire (C5) | CEUS organizations, hierarchy, rivalries and persistent simulation | B3: organization venues, insignia and shared storage | A3: delegation, reports and management | Autonomous groups, permissions, legitimate career transitions and persistence |
| v0.7.1 — The Nobility (C5) | NP status/title foundations; NA authority, allegiance and delegated orders; early military career foundations where ready | B2–B3: noble clothing, seals, guard posts, title/territory props | A3: formal greetings, oath, rank recognition, reports | Title, rank, property, jurisdiction and office remain separate |
| v0.7.2 — Politics & Governance (C5) | NGPAS local Ashwick administration first; councils, laws, budgets, diplomacy, legitimacy | B3–B4: civic/council, court and administrative modules | A3–A4: petitions, deliberation, reports and treaties | Lawful authority, separate public/private treasuries, independent NPC choices |
| v0.7.3 — A Kingdom Divided (C5 anchor) | Political instability and candidate warfare integration; MW-01–14 extend NA/NP, gated by claims, supply, politics and performance | B3–B4: training grounds, barracks, fortifications, banners, scalable equipment and crowd variants | A3–A4: recruit, patrol, spar, drill, command, scalable combat | Persistent disputes, conflict transitions, memories, casualties, real supplies and measured performance; final warfare release unassigned |
| v0.7.4 — Legacy of Blood (C6) | Family/dynasty, succession; advanced regional markets, settlement growth and ecology by readiness | B4: estates, heirlooms, ceremony kit; age rigs after detailed design | A4: ceremonies, family interactions, age-compatible clips | Eligible heir continuation; no heir ends singleplayer campaign; asset/liability transfer, separate office/skill inheritance |
| v0.8 — A Kingdom Together (C7) | MRA-07–16 full multiplayer integration target, after authority and singleplayer proof | Shared assets, optimized networked world presentation | State synchronization, paired interactions, reconnect and animation LOD | Actual multiplayer concurrency, permission/security, reconnect, local parity and performance; stack/player limit not chosen |
| v0.9 — The Great Refinement (C8) | Cross-system balance, accessibility, onboarding, save migration, performance, content refinement | Consistent art, materials, LODs, colliders, variety and licensed export inventory | Clip variety, retargeting, transitions, sounds, crowds and accessibility | Extended playthroughs, repeatable standalone tests, release-blocking defects closed |
| v1.0 — The Commoner's Legacy (C8) | Release only agreed, accepted scope | Final integrated, licensed and optimized assets | Final integrated, licensed and verified clips | Developer sign-off, community QA review, distribution/installation and support readiness |
| Cross-version: Living Menu (MM-01–09) | Approved, deferred; safe Continue and actual saved character, character creation, settings, future multiplayer | Reuse living marketplace, character wardrobe and progression environments | Idle/walk/turn/vendor, safe camera and transition presentation | Menu never changes authoritative gameplay or grants immunity/teleportation; unsafe saves preserve danger |

## 4. Proposed v1.0 release scope and acceptance gates

The following is a **release planning recommendation**, not a new design approval. All 275 registered entries remain in the master plan even if some are delivered after launch. A scope freeze must explicitly identify each phase as required for launch, optional if ready, or deferred; a shared system may satisfy multiple phase references only with scope-specific evidence.

| Proposed launch baseline | Minimum player-facing outcome |
|---|---|
| Survival and commoner origin | Start without a home/job/business, obtain food and water, camp or rent, rest, work, recover from hardship |
| Connected economic society | Meaningful entry-level and advancing careers using real goods, wages, production, trade and property; no compulsory wealth or title path |
| NPC life and justice | Persistent identities, schedules, relationships and meaningful legal consequences; NPC agency distinct from faction standing |
| Progression and legacy | Functional career progression, social ranks and ownership; succession/no-heir rule if dynasty is included in agreed launch scope |
| Cohesive presentation | Usable character creation, controls, UI, models and animations appropriate to each shipped feature; approved Living Menu subject to release scope |
| Stable singleplayer | Reliable saves/migration, no destructive regressions, understandable onboarding, measured performance, accessible settings |

Advanced regional/foreign trade, large-scale warfare, sovereign gameplay, dynamic settlement expansion, detailed family/population systems and full multiplayer are retained approved directions or open design areas as applicable. Their full release readiness must be decided at scope freeze rather than assumed from this roadmap. Multiplayer is optional and not a reason to destabilize the singleplayer launch.

### Release gates (proposed)

- [ ] **Scope freeze:** agree supported modes/platforms, required phase IDs, deferred scope and acceptance criteria; no date promise.
- [ ] **Feature complete:** all required gameplay slices integrated with Blender and animation; placeholders replaced or explicitly approved; no unverified phase marked complete.
- [ ] **Alpha exit:** whole-game progression, economy, survival, combat, NPC and save regressions pass; major issues resolved.
- [ ] **Beta / QA:** repeatable developer technical acceptance, accessibility and performance tests; community playthroughs and feedback triaged by severity and build tag.
- [ ] **Release candidate:** clean install/launch, supported save migration, backups/rollback, final licensing and distribution review, documentation, reproducible build and zero unresolved release-blocking defects.
- [ ] **v1.0 authorization:** developer approves scope and exact build, release notes and public announcement. Verify live download after publication; maintain post-launch bug triage.

## 5. Design register and reconciliation

| Register | IDs | Count | Status |
|---|---|---:|---|
| PWMC | MW-01–MW-14 | 14 | Approved future |
| AELM | AG-01–AG-18 | 18 | Approved future; existing farming preserved |
| METN | MT-01–MT-20 | 20 | Approved future; existing economy preserved |
| CIPS | CF-01–CF-22 | 22 | Approved future; blacksmithing first |
| CEUS/ORS | CR-01–CR-30 | 30 | Approved future; existing justice preserved |
| PDEMS | PM-01–PM-26 | 26 | Approved future; basics before settlement expansion |
| NGPAS | NP-01–NP-32 | 32 | Approved future; local administration first |
| HSSES | HS-01–HS-26 | 26 | Approved future; one functioning tavern first |
| NRFMS | FM-01–FM-28 | 28 | Approved future; one forestry camp/quarry/mine first |
| MRA | MRA-01–MRA-16 | 16 | Approved cross-cutting |
| SCLS | SC-01–SC-20 | 20 | Approved future; homeless start |
| NA | NA-01–NA-06 | 6 | Approved direction; original provisional phases |
| MM | MM-01–MM-09 | 9 | Approved; foundation installed, expansion deferred |
| KJ | KJ-01–KJ-08 | 8 | 2 historically accepted; recovery gate |
| Total | | 275 | Not independent engineering tasks or percent completion |

The 216 career entries + 16 MRA entries = 232; adding SC 20, NA 6, MM 9 and KJ 8 gives **275 distinct registered phase IDs across 14 registers**. The earlier 189 count is a partial historical count, not an additional register. Historical v0.4 phases, Blender A01–A10, production waves, PI proposals and legacy PWMC aliases are excluded. This is not a number of unique engineering tasks, assets or clips, nor a percentage of completion. Only KJ-01/02 have historical acceptance within this register; implementation status of earlier existing systems is tracked separately.

### Approved rule precedence and unresolved decisions

| Item | Resolution / required review |
|---|---|
| Homeless start vs generic commoner slice | SCLS approval governs: new campaigns homeless, unemployed, no residence, land or business. C2 includes outdoor sleep and buildable temporary camp BEFORE rented room/home. Legacy saves and development start remain intact. No forced profession or homeownership. Starting supplies/costs tunable. |
| Currency conflict (verified in archive) | The earlier archive audit reports 1/10/100/1000/10000/100000 for C/B/S/LS/G/P; existing format checks expect 111111 = 1P 1G 1LS 1S 1B 1C. Handoff says 1/10/100/10000/100000/1000000; with these, 111111 = 1G 1LS 11S 1B 1C (no P). Do NOT change money, format or tests until developer resolves intended units. Account in integer copper; existing raw balances must not be scaled casually. |
| Mineral exhaustion | FM-12 is final approved revision: January/July refresh to normal capacity exactly once per boundary, no carry-over reserve, no load/reconnect/restart/ownership refresh. Temporary depletion allowed; no permanent mineral exhaustion. Forests use biological maturation/replanting. Preserve actual 30-day calendar unless reviewed; Year1 Month1 initial availability distinct from refresh event. Calendar catch-up and ordering TBD. |
| Offline and preview time | Singleplayer pause/menu/closed campaign cannot advance authoritative world. Multiplayer shared calendar/server rules, individual sleep does not advance entire world, authorized offline operations only. Menu preview pose is safe validated handoff, not a teleport or immunity exploit. |
| Dynasty vs current defeat recovery | Existing rescue/health mechanics preserved until permanent death and heir system implemented/accepted. No eligible heir ends singleplayer campaign; multiplayer affects that character/player not shared world. Family/education/eligibility detailed design needed; assets and obligations may transfer, skills, offices, loyalty and jurisdiction do not automatically transfer. |
| Rank vs authority | Current title ladder preserved: Commoner → Freeman → Citizen → Patrician → Knight → Baron → Count → Duke. NP extends with separate social status, offices, jurisdiction, property and private/public finances. Military rank != noble title; no wealth-only command rights or automatic transfer of office. |
| Military scale | 4/20/100 and 2v2/10v10/50v50 are approved design targets; officer inclusion, active rendering, simulation budgets and battle detail unresolved. Profile progressively; use shared identity/army state. |
| New resource proposal terminology | Canonical expansion is NRFMS FM-01–FM-28, not a new NRES register. Hunting/fishing mentioned in earlier brainstorm, not included as detailed approved phases here. Basic gathering for SCLS can reuse FM foundations. Do not invent phase IDs. |
| Interface/combat scope | MM approved but deferred; PI-01–PI-10 proposed only. Combat stamina/parry/dodge/injury/armor/surrender candidates must be reconciled with existing roadmap; KJ06 surrender/arrest remains planned. No assumption all candidate combat features approved. |
| CIPS vs existing mill | Blacksmithing first fully developed crafting profession; farming and Copperwind remain functional, basic food/tavern slice may reuse minimal production primitives. Existing 6 wheat ->12 bread retained until validated phased migration to flour/bakery chains. |
| Basic shelter vs modular building | SC-07 minimal approved placement/material/permission service shared with PM-01/02/12/13; no dependency on complete PM-19 settlement growth. Dynamic settlement gated by stable tenancy, construction, navigation and performance. |
| Multiplayer timing | Singleplayer first; early two-client proof before locking architecture, not full networking before justice or SCLS. v0.8 remains full integration target subject to feasibility. Current code's four-player cap is not an approved server limit. No stack/host/player count selected. |

The currency row above is a review issue, not a proposed denomination change. The six-month mineral refresh is an approved rule: January and July restore normal availability once per cycle, no unused reserve accumulation, no refresh on load, restart, reconnect or ownership transfer; trees mature and regrow biologically. Preserve the existing 6 wheat → 12 bread mill conversion until a validated migration to expanded flour/bakery chains.

### Existing justice, autonomy and menu registers

| ID | Phase | Status |
|---|---|---|
| KJ-01 | Justice Foundation | Historically accepted 24/24 |
| KJ-02 | Faction Reputation | Historically accepted 24/24 |
| KJ-03 | Offenses, Witnesses & Evidence | Prepared, pending installation and acceptance |
| KJ-04 | Warrants & Wanted Status | Pending |
| KJ-05 | Advanced Guard Response | Pending |
| KJ-06 | Surrender & Arrest | Pending |
| KJ-07 | Punishment & Rehabilitation | Pending |
| KJ-08 | Integration & Stabilization | Pending |

### Original NPC Autonomy foundation (provisional phase titles preserved)

| ID | Phase | Scope |
|---|---|---|
| NA-01 | Individual identity and memory | Stable NPC IDs; persistent personal relationships, relevant memories, opinions, traits, knowledge and goals. Avoid omniscient knowledge of player actions. |
| NA-02 | Agency and relationships | Evaluate choices using personality, individual trust, shared values, relationship history, promises, personal interests, fear, and obligations. Keep individual feelings separate from faction standing and general Renown. NPCs pursue their own goals and can change relationships through experience. |
| NA-03 | Authority and allegiance | Model titles, territorial permissions, sworn allegiance, chain of command, duty, and competing relationships. A title grants authority to issue legitimate orders, not guaranteed obedience. |
| NA-04 | Delegated orders | Represent objectives, issuer, assignee, territory, priority, and state; support border security, exploration and reported criminal activity in the fictional kingdom. Let NPCs accept, negotiate, delay, decline, abandon, or complete orders. Integrate existing daily routines and justice records without overriding basic needs or duplicating offenses. |
| NA-05 | Reports and personal agendas | Distinguish verified world events from an NPC's knowledge and statements. Allow truthful, incomplete, mistaken or intentionally false reports, grudges, conflicting duties, private decisions and disagreements. Enable consequences and ways to discover discrepancies through in-game evidence and dialogue. |
| NA-06 | Integration and balancing | Integrate property, economy, NPC schedules, justice, reputation, territorial jurisdiction, noble progression and later politics/dynasty. Persist decisions and pending orders across saves; avoid excessive simulation cost. |

Preserve independent goals, trust, positive shared history and competing loyalties. PWMC and NGPAS extend NA, never replace it. NA acceptance: independent state, legitimate command boundaries, meaningful refusals, imperfect reports distinct from evidence, persistence and regression; community assesses believable relationships, fair decisions and enjoyable delegation.

### Living Menu register (exact handoff labels, deferred)

| ID | Phase | Status |
|---|---|---|
| MM-01 | visual identity/layout | Foundation installed, not fully accepted |
| MM-02 | navigation | Pending |
| MM-03 | save/load | Pending |
| MM-04 | new game | Pending |
| MM-05 | difficulty/settings | Pending |
| MM-06 | character creation | Pending |
| MM-07 | living environment | Pending |
| MM-08 | dynamic progression/seamless Continue | Pending |
| MM-09 | multiplayer future | Pending |

### Legacy public warfare labels (reference only)

| Legacy public label | Original objective | Shared design link |
|---|---|---|
| PWMC-01 | Military Recruitment & Service Records | MW recruitment/service; NA identity |
| PWMC-02 | Military Ranks & Personnel Assignments | MW progression; NA authority/assignments |
| PWMC-03 | Training, Drills & Readiness | MW training/drill scope |
| PWMC-04 | Noble Houses & Territorial Claims | NP and MW territorial disputes |
| PWMC-05 | Military Command & Delegation | NA-03–05 and MW command |
| PWMC-06 | Persistent Conflicts & Territorial Changes | MW conflict lifecycle and NP diplomacy |
| PWMC-07 | Battlefield Memories & Military Reputation | MW service memory; NA-01/02; KJ faction standing distinct |
| PWMC-08 | Economic Integration, Performance & Balancing | MW logistics; NA-06; MRA-16 |

MW-01–MW-14 is the canonical military register; the eight earlier public PWMC labels remain thematic cross-references, not replacement phases or extra work. NA-01–06 remain original provisional implementation labels under the approved autonomy direction. PI-01–10 remain proposals only; no mandatory art/animation or combat changes are implied.

## 6. Shared engineering and cross-workspace contracts

Use one shared economy, authority, identity, employment, property, production, logistics, justice, welfare and persistence model rather than nine competing career implementations. Coding owns validated world mutations; Blender supplies reusable geometry and presentation; Animation supplies actor presentation and interaction timing. Neither asset nor clip owns damage, money, wages, yields, time, rights or completion.

Singleplayer uses local authority; later multiplayer uses the same validated command model with an authoritative host/server. Stable entity IDs, permission checks, retry-safe atomic/recoverable transactions, independent possessions, one simulation owner per entity and persistent checkpoints apply throughout. Local physical detail, regional simulation and kingdom aggregates reconcile to the same authoritative state. Menu/pause/closed singleplayer freezes the world; multiplayer uses the shared calendar, voluntary player participation and configurable offline/conflict protection. In-game authority never confers server administration.

| Shared work package | Primary deliverable | Traceability examples |
|---|---|---|
| Authority / transaction core | Local/server command validation, idempotency, permissions, atomic/recoverable ledger | MRA-01–06, MT-01/15, SC-06/09, PM-04/06/15, NP-09–11, CR-25–27 |
| Identity / persistence / clock | Stable IDs, migrations, single scheduler, checkpoint/restore and scene bridge | MRA-03/04/13, SC-01/20, AG-07, FM-12/26, NA-01, MW-04, all integration phases |
| Inventory / provenance | Item definitions, batch or unique instance, legal title vs custody/access, reservations, quality, spoilage, weight/volume | SC-06, MT-01/10/11, CF-06/07/17, AG-14, CR-25, FM-01, HS-06 |
| Needs / health / services | Shared personal conditions, nutrition, sleep, service capacity, medical state, comfort | SC-01–05/07/11–14/17–18, PM-02, HS-01/04–13/17, FM-16, MW-12 |
| Employment / proficiency / delegation | Contracts, wages, skills, one assignment, mentoring, roles and reporting | SC-08–10, AG-02/03/12/13, MT-02/03/09, CF-02/03/12–14, HS-02/03/18, FM-02/03/17/18, MW-03/07–11, CR-04/09–11/15, PM-16/17, NA-02–05 |
| Land / property / permissions | Registry, title shares, lease, occupancy, jurisdiction, construction placement and permissions | PM-01–17/25, AG-04/05/11, MT-06/07, CF-10/11, FM-13/14, SC-07, NP-02/03/06, MW-01, MRA-11 |
| Production / extraction | Shared recipe/job/capacity/reservation framework, physical and simplified interactions; domain-specific crops, livestock, mining and blacksmithing | AG-01/06–11/15, CF-01/04–09/14–16, HS-06/07, FM-04–15/22, SC-11 |
| Markets / logistics / finance | Real supply/demand, stock/cargo, contracts/credit, accounting, delivery, competition | MT-04–05/08/10–15/18, AG-14–16, CF-15/16/20, FM-19–21, MW-12, HS-08/19/24, NP-09–11/18, PM-05/15 |
| NPC agency / knowledge | Individual motives, loyalties, memories, voluntary decisions, imperfect reports, local/distant actor reconciliation | NA-01–06, MW-04/06/07, CR-02/03/08/15/16/28, NP-15/16, HS-15/16/17, MRA-09 |
| Justice / welfare / governance | One offense/evidence/outcome framework, independent legal standing/trust, shared charity, lawful jurisdiction, public accounts | KJ-01–08, CR-01–03/13/18–20/25–29, PM-20/21, MT-17, CF-19, HS-22, FM-23, SC-15/16, NP-01–23/29–31, MW-01/02/05 |
| Dynasty / population / world growth | Households, family, migration, construction, territorial growth, succession and resource ecology | NP-24–29, AG-17, MT-19, CF-21, CR-21/22, PM-18–24, HS-20/23/24, FM-22/25/26, MW-13, SC-17/18 |
| Presentation / network integration / acceptance | Accessible input/animation, menu preview, local parity, early two-client proof and later full network features, security and performance | MM-01–09, MRA-07–16, SC-19/20, CR-23/24/30, NP-30–32, PM-25/26, HS-25/26, FM-27/28, AG-18, MT-20, CF-22, MW-14 |

### Concrete overlap resolutions

- AG-02/12 + SC-08/09/10 + MT-02/09 + CF-02/12 + HS-02/18 + FM-02/17 + MW-03/12 + CR-04/10 + PM-16: one employment/payroll service, distinct tasks/roles/permissions. No double assignments or pay. Skill and mentorship reuse same progression service.
- PM-01/04/08 + AG-04/05 + FM-13 + MT-07 + CF-10 + NP-02/03 + MW-01: one registry, distinct leases, extraction concessions, legal ownership, political jurisdiction, occupancy and permission. Existing agricultural exclusivity remains.
- AG-14/15 + MT-10–13 + CF-01/08/14/15 + HS-06/07 + FM-15/19/20: one production, stock and cargo accounting model; specialized recipes and capacity. Preserve mill conversion until accepted replacement.
- SC-02/03/04/05/07/11/12 + PM-02 + HS-04–13: one need and consumption state, housing/room capacity and shared recipe service. One tavern/inn vertical slice supports meals and lodging. No duplicate housing or medical simulations.
- CR-26–29 + SC-15/16 + PM-20 + HS-22 + NP-11: one welfare service that transfers actual resources to eligible households, updates personal memories and separate public standing, never erases crime.
- NA-03–05 + MW-01–11 + NP-02/06/07/13/15/19/20 + CR-08/10–12 + AG-13 + PM-17: one permission/delegation framework with different organizational rules, voluntary participation and independent NPC decisions. In-game authority never confers admin privileges.
- AG-17 + MT-19 + CF-21 + CR-21 + PM-24 + NP-24–29 + HS-23 + FM-25 + MW-13: shared family/inheritance and liability transfer, separate office/skill/allegiance rules. Do not implement nine independent inheritance engines.
- Integration phase IDs remain distinct evidence links even where regression suites are reused. Each phase needs scope-specific acceptance; shared implementation is not automatic phase closure.

### Blender workstreams and production order

B1–B4 are proposed delivery waves, not official phase identifiers or release commitments. Asset ownership stays in A01–A10; multiple systems may reference one asset. Dependencies can justify a small earlier representative asset without accelerating the whole later wave.

| Existing phase | Reconciled delivery scope | Waves |
|---|---|---|
| A01 Residential infrastructure | Existing cottage, market environment, doors, shared basic camp shell, lodging and furniture | B1–B2 |
| A02 Commoner survival | Bedroll, containers, food, campfire, lean-to, cookware, gathering resources | B1–B2 |
| A03 Employment | Farmhand tools first; reusable gathering, crafting, construction and service workstations | B1–B3 |
| A04 Modular characters | Commoner and guard first; shared human rig, occupation clothing, material/appearance variants | B1–B4 |
| A05 Property | Accommodation and basic tenancy before repair, renovation, construction and settlement expansion | B1–B4 |
| A06 Commerce | Market kit, portable goods, shop/workshop, tavern, shared cargo and logistics assets | B1–B3 |
| A07 Criminal environments | Reuse ordinary goods, housing, storage and meeting spaces; neglected variants and relief props | B2–B3 |
| A08 Justice | Existing guard kit, Town Hall and civic props; later court/holding cell | Current work, B2–B3 |
| A09 Social progression | Civic and noble variants, government/estate modules, settlement and military infrastructure | B2–B4 |
| A10 Dynasty | Estate/heirloom/ceremony assets; age-specific rigs only after detailed family design | B4 |

### Delivery order (dependency gates, not release promises)

- **Existing work / audit:** inventory source .blend, exports, Unity prefab use, rig, UV/materials, licenses; retain working assets. Test a representative import before batch work.
- **B1:** finish current commoner/guard work as needed; bedroll, lean-to, fire, water containers, food, sticks/rope/logs, basic campsite storage; existing cottage, market stall/crate/chair, farmhand tools/plots, notices and shared ledger. Basic rented room and tavern props as needed. Homeless start is not forced home ownership.
- **B2:** one local supply chain with crop/tree growth, extraction states, forge, workshop, tavern, shop, shared guard kit, condition variations and basic tenancy interiors. Begin small animal/rig prototype only when needed.
- **B3:** shared construction and repair modules, larger storage/transport, animal kits, industry, inns, civic/military facilities and advanced service venues. Basic camping and tenancy must already work; no full settlement editor prerequisite.
- **B4:** scalable estates, larger settlements, government, warfare and dynasty representations; production gated by performance and shared-system design. No guarantee of simultaneous active NPC counts.

### Shared reusable asset families

| Family | Minimum reusable kit | Reused by |
|---|---|---|
| Characters and clothing | Existing human body/rig compatibility; commoner, farmer, merchant, craftsman, guard, service worker, noble clothing variants; accessories and material palettes | All careers, character creation, living menu |
| Interaction props | Coin purse/coins, ledger, parchment, notices, contracts, seals, baskets, sacks, crates, food/drink, tools | All careers, menu and UI presentation |
| Construction kit | Walls, beams, floors, foundations, roofs, doors, windows, stairs, corners, trim, damage/repair variants | PM, shops, tavern, homes, workshops, government, camps |
| Furniture/fixtures | Beds, tables, chairs/benches, chests, shelving, counters, fireplaces, kitchen props, lighting | Survival, PM, MT, HS, NP |
| Workstations | Farm equipment, forge/anvil, cooking/baking/brewing, sawmill/smelting, stoneworking and shared input/output anchors | AG, CF, HS, FM |
| Natural resources | Tree species/age/stump variants, crops/growth, ore/stone/clay nodes and depletion variants, vegetation LODs | FM, AG, PM |
| Transport/storage | Handcart, wagon, pack-animal tack, cargo crates, bags, warehouse racks, stable/barn | MT, AG, FM, MW, HS, CR |
| Civic/military | Town Hall, guard post, barracks, training grounds, court, holding cell, banners and ceremonial props | MW, CR, NP, PM |

- Establish consistent meter scale, transforms, pivot placement, grid increments and export orientation with Unity test imports. Confirm character height and grip dimensions with animation workspace; preserve existing Starter Assets/player/NPC compatibility.
- Export modular buildings as separately placeable parts with aligned seam/pivot conventions, predictable collision proxies, navmesh-friendly floor/door/stair geometry, room/door/interaction anchors and construction/damage variants. Avoid permanently baking furnishings into walls if interiors need customization.
- Keep visible meshes separate from gameplay collision, resource/ownership state and interactable identity. Coding owns IDs, occupancy, yields, permissions and authoritative state; mesh variants only display it.
- Use reusable materials/trim sheets, UVs and texture atlases where appropriate, consistent scale/texel density, correct normals/tangents, clean topology, sensible material slots, LODs and instancing. Check mirrored transforms and skin weights. Inspect Unity imports, not only Blender viewport.
- Provide separate carry/grip, work surface, input/output, seat/bed, door, cargo, equip and animation contact anchors as agreed with Coding/Animation. Supply reference dimensions and object origins; test hand placement, clip alignment and collision in Unity.
- Resource states: trees sapling/young/mature/old/stump, crops staged growth, ore/stone/clay full/partial/temporarily empty. The approved six-month refresh changes the deposit state on January/July; the mine shell persists. No time-based permanent mine-removal mesh logic. Reuse variants across node types where practical.
- Characters: avoid one unique model per NPC identity; use modular wardrobe and material/appearance variants. Rigs should accommodate common locomotion and occupation interactions. Check clothing deformation, armor/accessory clipping, hand/foot contact, and LOD skinning. Age/child assets require separate rig/scale decisions in future Family & Dynasty design; do not assume adult rigs simply scale safely.
- Record source file, exported file, texture/material dependencies, license/provenance, phase IDs, scale, variants, intended rig, anchors, collision/LOD notes, known issues and integration status. Do not redistribute source assets without valid licensing.

### Animation production order and reusable state families

| Wave | Focus | First usable milestone |
|---|---|---|
| A1 — Core character/commoner | Locomotion, idle, turn, sit, rest, eat/drink, pick up/carry/place, basic farm and shop interactions | Reliable existing player/NPC locomotion and first commoner work loop. |
| A2 — Shared interactions/combat | Existing attack/hit/death regression, block and future approved combat states; workstations, logging/mining, tavern service, guard patrol and paired interactions | One consistent interaction grammar across local careers, with validated events. |
| A3 — Professional/industrial | Specialized tools, animal locomotion/care, carts, crafting/repair/construction, mentoring, service and administrative gestures | Employee delegation and connected local supply-chain actions. |
| A4 — Advanced society | Group drills/crowds, ceremonies, festivals, family/royal interactions, advanced LOD/synchronization | Scaled political, military, social and dynastic presentation after foundation verification. |

Waves are suggested animation dependencies, not new phase IDs, fixed versions or a mandate to interrupt current coding/recovery. Start by checking existing player, bandit and villager animations and the current Unity controller/rig configuration.

### Shared animation library (recommended)

| Family | Reusable states and clips | Key dependencies |
|---|---|---|
| Locomotion | Idle, walk, run, start/stop, turn, carrying locomotion, crouch/stealth if implemented, seated/standing transitions | Existing rig/controller, nav and input conventions |
| Survival/household | Eat, drink, sleep/rest, stand/sit, hygiene, open door, interact chest | Props, bed/chair anchors, health/needs logic |
| Generic interaction | Reach, pick up, hold, place, give/receive, inspect, point, read, write, sign, stamp, pay | Hand sockets, object anchors, authoritative transaction |
| Work/tool loop | Raise tool, repeated work, stop, collect output, inspect, repair, clean, lift/carry | Station and tool offsets, job progress, accessibility |
| Agriculture/resource | Plant, water, hoe, harvest, chop, mine, gather, haul, replant | Farm/resource state, staged props and yield event |
| Service/social | Greet, talk, serve, cook, clean, prepare room, applaud, celebrate, fictional patient care | Service capacity, customer/consent state, paired positions |
| Combat/guards | Existing attacks, hit reactions, death, planned block; later approved parry/dodge/sparring, surrender, arrest/escort, patrol, salute | Combat authority, hit windows, stamina/health, current roadmap |
| Animals/transport | Walk/run/idle/rest/eat/drink, feed/groom, cart/wagon interactions, mount states only when corresponding gameplay ready | Animal rigs, transport systems, props and attachment anchors |
| Leadership/ceremony | Report, command, train/mentor, petition, formal greet, oath, council gestures, coronation, wedding | NPC agency, optional player participation, authority and social context |

Use these as recommendations until checked against actual Unity/Blender conventions. Do not replace working Animator Controllers, Starter Assets scripts or existing animation events without an agreed migration.

- Confirm skeleton/Avatar, root orientation, scale, humanoid retargeting and animation import settings. Preserve consistent source rig, bone naming and export transforms. Document root motion vs in-place per clip; match CharacterController/NavMesh movement without double movement or model/capsule separation.
- Agree on parameter/state names with Coding. Use state-machine transitions, blend trees, appropriate layers/masks and interruption paths (combat, cancellation, death, movement, disconnection). Avoid rigid clip-only sequencing that traps NPCs or players.
- Each interaction should have an agreed target anchor, prop socket, start/loop/end behavior, contact markers, interrupt/cancel rules, and authoritative gameplay action ID. On rejected/cancelled action, return to a valid state without duplicate item transfer or work completion.
- Gameplay event timing must be validated in code; animation events may signal intended contacts, sounds or presentation. Do not mint money/resources, finalize damage or duplicate reward directly from events. Ensure retries, blends, loops and repeated network packets cannot double-commit actions.
- Synchronize paired actions (handoff, sparring, service, ceremony, fictional care) via authoritative interaction state and participant positions, not merely local clip time. Real-player consent/permission comes from gameplay. Support interrupted interactions and late join/reconnect at a coherent state.
- Make manual work animations optional or shorten/simplify through accessibility settings when approved; avoid forcing long repeated animations for professional tasks. Delegated/offscreen labor advances from authoritative simulation, not by running hidden full-resolution clips.
- Use animation LOD/update rate and instancing-friendly rigs for crowds, group drills and busy inns. 2v2/10v10/50v50 drill targets use composable actors and scalable simulation, not unique baked group clips. Full 100-person visible training is a performance target to validate, not a guarantee.
- Test audio event names and receivers (especially `OnFootstep` and `OnLand`) against existing CharacterAudio/Starter Assets code. Prior footstep receiver and death vertical-lift issues warrant regression checks. Do not add duplicate NavMeshAgent or movement components to armatures.
- SlimeVR/Blender motion capture is an available user workflow to investigate, not verified as configured. Capture/retarget/clean clips only after checking rig mapping, calibration and relevant recording/asset licensing. Do not assume recorded human motion fits a medieval prop or animal rig without cleanup.
- Track clip source/license, rig, import settings, duration, loop, root motion, contact/event timings, props/anchors, state transitions, phase references, Unity test evidence and blockers. Use original/licensed animation and audio only.

### Handoff and readiness

- Verify existing source assets, exports, rigs, controllers and licenses before replacing working content. Test one humanoid and prop/station in Unity before producing variants. Do not add movement components to render meshes; preserve Starter Assets compatibility, footstep/landing receivers, root motion and death displacement behavior.
- SlimeVR motion capture remains a proposed workflow, not a verified pipeline. Validate calibration, tracker coverage, Blender/BVH recording, retargeting, prop alignment and licensing before scaling clip production.
- Track each asset and clip once; associate multiple phase references. Separate modeling/export/import/technical acceptance/community QA from design approval. For each phase, record verified build/source, dependencies, gameplay evidence, asset/clip IDs, tests and blockers. No new completion is claimed.

## 7. Career design and integrated production register

The following exact phase titles and scopes come from the consolidated coding roadmap. Blender and animation ranges are preserved in a single joint production table per career; when ranges differ they are shown on separate overlapping rows to avoid inventing a per-phase asset or clip requirement. All career rows are approved future design, not implemented or accepted. Asset/animation waves are proposed dependencies, not scheduled release promises.

### Military & Warfare — PWMC (14 phases)

Persistent Warfare & Military Command extends the existing NPC Autonomy & Noble Command (NA) foundation, never replaces it. NPC nobles independently pursue territorial claims, succession disputes, rivalries, alliances and wars; conflicts progress through dispute, negotiation, mobilization, active conflict, settlement/treaty and recovery. Conflicts persist without player participation while authoritative gameplay advances; not every region is at war simultaneously. Recruitment notices at Town Halls, voluntary enlistment, contracts, wages, provisions and persistent soldiers with families, equipment, experience and assignments. Career: volunteer → professional soldier → Guard Sergeant (4, 2v2 drills) → Knight Captain (20, 10v10) → Knight Commander (100, 50v50) → optional nobility. Numbers are approved design targets for force size; officer inclusion and achievable active rendering remain to be resolved. Promotion depends on demonstrated service, survival, support of comrades, skills, leadership, endorsements and vacancies; NPCs compete. Sparring/mentoring, veterans training rookies, delegation through officers, patrol/security and investigation assignments; individual loyalty, refusal, dishonesty, reports and memories. Veterans may reenter civilian life; relationships survive service and succession. Military rank is not noble title. Warfare affects labor, trade, supply, migration, property, prices, public trust and dynasties; supplies are real shared resources. Layered active/regional/kingdom simulation, actual casualties and outcomes persist; no simulation while singleplayer paused/closed/menu. Multiplayer authority, voluntary player service, validated combat and conflict rules.

| ID | Phase | Scope |
|---|---|---|
| MW-01 | Territorial authority and claims | Noble ownership, borders, competing claims and territorial records. |
| MW-02 | Political disputes | Rivalries, negotiations, alliances, declarations and treaties. |
| MW-03 | Recruitment system | Town Hall posters, military contracts, wages and independent NPC enlistment. |
| MW-04 | Military NPC identities | Persistent soldiers, assignments, equipment, skills and service records. |
| MW-05 | Persistent warfare simulation | NPC-driven conflicts, campaigns, outcomes, casualties and regional updates. |
| MW-06 | Battlefield memories | Personal experiences, shared service, trust, recognition and lasting relationships. |
| MW-07 | Military progression | Professional soldiers, commendations, reputation, promotion and appointments. |
| MW-08 | Guard Sergeant gameplay | Four-person units, village security and 2 vs 2 training. |
| MW-09 | Sparring and mentorship | Combat training, experienced instructors and proficiency development. |
| MW-10 | Knight Captain gameplay | Twenty-person forces, delegated assignments and 10 vs 10 training. |
| MW-11 | Knight Commander gameplay | One-hundred-person forces, city security, officer management and 50 vs 50 training. |
| MW-12 | Military economy | Wages, provisions, equipment, recruitment costs and civilian economic effects. |
| MW-13 | Military path to nobility | Recognition, land grants, appointments, estates and dynasty integration. |
| MW-14 | Integration and optimization | Persistence, balancing, AI performance, accessibility and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| MW-01–03 | Recruitment board, removable notices, territorial markers, generic seals and treaty props. (B1) | See overlapping range. |
| MW-01–04 | See overlapping range. | Read/post notice, enlistment gesture, equipment carry, soldier idle/walk/patrol; shared interaction clips. (A1–A2) |
| MW-04–07 | Shared soldier/guard body and clothing kit, rank insignia variants, equipment and provisions; no separate mesh per NPC identity. (B2) | See overlapping range. |
| MW-05–07 | See overlapping range. | Reuse combat, hit, block, surrender, death and recovery states; aid-comrade, greeting, recognition and salute. Memories are code, not clips. (A2) |
| MW-08–11 | Guard posts, barracks, training grounds, practice equipment, modular fortifications, banners; reusable layouts for 4/20/100 personnel targets. (B2–B3) | Sparring, training attack/defend, paired practice, instructor gestures, command/report gestures; group drills composed from reusable actors rather than 100-person baked clips. (A2–A3) |
| MW-12–14 | Supply crates, camp furniture, noble appointment props, LOD/crowd variants; test assets at scaled density. (B3–B4) | Supply handoff, command ceremony, rank recognition; locomotion and crowd animation LOD verification. (A3–A4) |

### Agriculture & Farming — AELM (18 phases)

Commoner wage work → farmhand → experienced worker → independent renter/bidder → established farmer, overseer, landowner or magnate → optional landed nobility. Overseer may be employee without land. Start with existing five plots and monthly exclusive bidding; expand rental, sharecropping, ownership and inheritance with autonomous NPC bidders. Work: soil preparation, planting, watering, weeds, harvest, animal care, repair, hauling; actual time, tools and needs. Crops such as wheat, barley, oats, rye, vegetables, peas, flax, hemp, grapes and apples vary by region, season and growth. Weather, fertility, irrigation, rotation, manure, pests and winter provision; livestock persistent identities, age, health, feed, reproduction and outputs (chickens, sheep, cattle, pigs, goats, horses, oxen, geese, bees proposed). Equipment evolves from hand tools to animal assistance and wells, barns, granaries, irrigation, mills; workers, overseers, mentorship, delegation and autonomy. Real storage, transport, spoilage and production chains (grain → mill → bakery; wool → tailor; barley → brewery). Military contracts, wartime shortages, honest or exploitative employment, land and family inheritance; transferable assets and obligations, not automatic skill/title inheritance. Multiplayer field leases, exclusive plot claims, concurrent harvests, animal ownership and transactions use shared authority.

| ID | Phase | Scope |
|---|---|---|
| AG-01 | Agricultural foundations | Expand existing farming mechanics and persistent field records. |
| AG-02 | Farmhand employment | Employment contracts, work assignments, schedules and wages. |
| AG-03 | Agricultural skills | Proficiency, experience and occupation-based progression. |
| AG-04 | Field bidding and rental | NPC competition, monthly bidding and rental agreements. |
| AG-05 | Agricultural ownership | Purchasing, transferring and inheriting agricultural land. |
| AG-06 | Crop diversification | Multiple crops, growth cycles and individual requirements. |
| AG-07 | Seasons and weather | Seasonal planting, environmental conditions and harvest risks. |
| AG-08 | Soil management | Fertility, irrigation, crop rotation and fertilizers. |
| AG-09 | Livestock foundations | Animal ownership, feeding, health and production. |
| AG-10 | Animal husbandry | Breeding, aging, livestock specialization and trade. |
| AG-11 | Equipment and infrastructure | Tools, plows, barns, wells, granaries and maintenance. |
| AG-12 | Agricultural employees | Hiring, scheduling, wages and autonomous workers. |
| AG-13 | Overseers and mentorship | Delegated management, training and employee relationships. |
| AG-14 | Storage and transportation | Warehouses, carts, spoilage and distribution. |
| AG-15 | Agricultural production chains | Mills, bakeries, breweries and commercial integration. |
| AG-16 | Military and government contracts | Provisioning, wartime demand and noble recognition. |
| AG-17 | Agricultural influence and dynasty | Large estates, political opportunities and inheritance. |
| AG-18 | Integration and optimization | Persistence, balancing, performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| AG-01–05 | Reusable field modules/markers, seed sacks, watering can, hoe, harvest containers and bidding/deed props. Preserve existing plot workflow until replacement tested. (B1) | Plant, water, harvest, hoe, carry tools/sacks, basic wage-work interactions; read bid/deed reuse. (A1) |
| AG-06–08 | Crop meshes by species and growth stage, soil and seasonal material variants, irrigation/well modules, fertilizer containers. (B1–B2) | Reuse farming loops with tool offsets; water, spread fertilizer, weed; weather effects not separate clips unless needed. (A1–A2) |
| AG-09–10 | Livestock models and age/condition variants with animation-compatible rigs, feeders, fences, shelters. Start small species set. (B2–B3) | Animal locomotion, idle, eat/drink, rest, age-compatible variants; human feed/groom/milk/collect interactions. (A3) |
| AG-11–15 | Plows, tools, barn/granary kit, carts, sacks, storage, mills, bakery/brewery shared stations. (B2–B3) | Plow, haul, lift/load, operate mill/workstations; overseer/mentor gestures and shared cart interactions. (A2–A3) |
| AG-16–18 | Estate modules, provision crates, optimized vegetation, livestock and equipment LODs. Contracts/dynasty logic code-only. (B3–B4) | Reuse delivery, document, handoff and ceremonial clips; verify animation LODs. (A4) |

### Merchant & Trading — METN (20 phases)

Merchant assistant → travelling peddler → stall trader → shopkeeper → established merchant → optional guildmaster/magnate/commercial aristocrat. Wage/commission jobs, direct trading, sales, appraisal, negotiation, accounting, stock and cargo. No property required for independent peddling. Regional supply/demand based on real production, needs, wealth, seasons, warfare and transport; timestamped reports, imperfect knowledge, agents. Actual customers with budgets, preferences, memory; business hours, assortment, quality, security, storage, spoilage and pricing. Personal carry → handcart → pack animal → wagon → caravan → network; persistent cargo identity, physical nearby and simulated remotely. Warehousing, wholesale, competition, contracts, deadlines, penalties, finance (loans, collateral, credit, partners, insolvency), guild membership/elections/real vacancies, professional skills, autonomous staff and delegation. Legitimate vs fraudulent trade and justice, separate reputation/notoriety. Government/military contracts, future international trade dependent on geography. Inheritance transfers assets and obligations, not skills or offices. Multiplayer player trades, shops, shared ownership, contracts and transactions must be validated atomically.

| ID | Phase | Scope |
|---|---|---|
| MT-01 | Commercial foundations | Commodity definitions, currencies, inventory and transaction records. |
| MT-02 | Merchant employment | Merchant assistants, wages, sales commissions and work assignments. |
| MT-03 | Commercial proficiency | Negotiation, salesmanship, appraisal, accounting and experience. |
| MT-04 | Independent trading | Peddling, personal merchandise and direct commercial transactions. |
| MT-05 | Regional market economy | Local supply, demand, price changes and NPC consumption. |
| MT-06 | Market stalls | Rentable market spaces, customer interactions and trading permissions. |
| MT-07 | Commercial property | Shop ownership, leasing, maintenance and property location effects. |
| MT-08 | Retail management | Pricing, product assortment, opening hours and customer behavior. |
| MT-09 | Commercial workforce | Hiring, schedules, employee skills, wages and mentorship. |
| MT-10 | Warehousing and wholesale | Bulk inventory, storage facilities, spoilage and business supply. |
| MT-11 | Transportation | Handcarts, pack animals, wagons and cargo management. |
| MT-12 | Caravan networks | Persistent routes, caravan masters, security and deliveries. |
| MT-13 | Commercial contracts | Supply agreements, partnerships, deadlines and contractual consequences. |
| MT-14 | Autonomous competitors | NPC businesses, market share, expansion and commercial failure. |
| MT-15 | Commercial finance | Loans, credit, liabilities, partnerships and financial records. |
| MT-16 | Merchant guilds | Membership, guild regulations, elections and Guildmaster gameplay. |
| MT-17 | Commercial justice | Fraud, prohibited trade, monopolies and regulatory consequences. |
| MT-18 | Political and international commerce | Trade privileges, tariffs, treaties and future foreign markets. |
| MT-19 | Commercial dynasty and nobility | Inheritance, family companies, political influence and noble opportunities. |
| MT-20 | Integration and optimization | Persistent economy, balancing, performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| MT-01–06 | Coins/purse, merchandise kit, scales, baskets, crates, modular stalls/canopies, portable peddler pack. (B1) | Browse, inspect goods, coin exchange, item handoff, bargaining gestures, stall idle and packing. (A1) |
| MT-07–10 | Modular shops, counters, shelves, storage racks, warehouses, signage, spoilage material variants. (B2) | Restock shelves, open/close doors, lift/place crates, ledger interaction, staff coaching. (A2) |
| MT-11–12 | Handcarts, pack-animal equipment, wagons, cargo anchor points and caravan camp props. (B3) | Push/pull cart, load/unload, pack animal and wagon mount/driver states; caravan locomotion reuse. (A3) |
| MT-13–20 | Ledger/contract/guild seal props, guildhall modules, commercial sign variants, LODs. Finance, market prices and competition are code/data. (B3–B4) | Sign/stamp contract, meeting/council gestures; no special clips for pricing, finance or competition. Optimize reuse. (A3–A4) |

### Blacksmith & Craftsman — CIPS (22 phases)

Apprentice → journeyman → independent craftsman → workshop owner → master → multi-workshop manager/magnate → optional royal service. Blacksmith is initial full vertical slice; reusable recipe/workstation/material framework extends to carpentry, tailoring, leatherwork, masonry, pottery, jewelry, cobbling, bowyer, cooper and other trades. Manual crafting with accessible simplified mode and delegated production, actual inputs/fuel/worktime, material quality, proficiency, equipment, finishing and inspection. Quality classes defective/poor/standard/fine/superior/masterwork; durability, maintenance, repair and recycling. Maker marks and persistent history for significant individual items, batches for ordinary goods. Workshop rental/ownership, real workstation capacity, orders/commissions, deadlines, worker mentoring and guild examinations optional, managers/foremen/independent competitors. Resource supply chains, accounting, reputation, fraud/justice, royal procurement and family succession. Shared manufacturing authority prevents duplicate inputs/outputs and overlapping assignments. Exact technology era/recipes/quality formulas remain provisional.

| ID | Phase | Scope |
|---|---|---|
| CF-01 | Craftsmanship foundations | Shared recipes, materials, workstations and manufacturing records. |
| CF-02 | Apprenticeship and employment | Contracts, wages, instruction and work assignments. |
| CF-03 | Professional proficiency | Crafting experience, education, specialization and skill development. |
| CF-04 | Blacksmithing foundations | Forge interactions, basic manufacturing and workshop activities. |
| CF-05 | Interactive craftsmanship | Manual crafting, simplified production and accessibility options. |
| CF-06 | Product quality | Material quality, workmanship, inspection and defective products. |
| CF-07 | Equipment durability and repair | Wear, maintenance, repairs, recycling and replacement. |
| CF-08 | Material processing | Raw resource conversion, fuel and industrial supply requirements. |
| CF-09 | Crafting profession expansion | Carpentry, tailoring, leatherworking and additional trades. |
| CF-10 | Workshop ownership | Renting workstations, purchasing workshops and commercial premises. |
| CF-11 | Equipment and infrastructure | Specialized workstations, workshop upgrades and maintenance. |
| CF-12 | Craftsmanship workforce | Hiring, worker schedules, wages and autonomous production. |
| CF-13 | Mentorship and mastery | Apprentices, journeymen, master examinations and professional education. |
| CF-14 | Manufacturing management | Production queues, supervisors, order assignments and capacity planning. |
| CF-15 | Industrial supply chains | Agricultural, mining, forestry and merchant integration. |
| CF-16 | Custom commissions | Personalized products, contracts, deadlines and customer requirements. |
| CF-17 | Maker's marks and item history | Persistent creators, individual equipment identities and heirlooms. |
| CF-18 | Craftsmanship guilds | Membership, professional regulations and guild leadership. |
| CF-19 | Industrial reputation and justice | Product reputation, fraud, disputes and regulatory consequences. |
| CF-20 | Military and royal craftsmanship | Government procurement, military supply and royal patronage. |
| CF-21 | Industrial dynasties and nobility | Family workshops, inheritance, political influence and land grants. |
| CF-22 | Integration and optimization | Persistent simulation, economic balancing, performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| CF-01–05 | Forge/anvil/bellows, tongs, hammer, stock and finished tool meshes, station anchors and staged workpieces. (B1–B2) | Forge workstation loop, manipulate workpiece, stylized hammering, bellows, inspect, collect output; align hand and prop sockets. (A2) |
| CF-06–09 | Quality/wear material variations, repair bench, fuel/ore stock, carpentry/tailoring/leatherwork station kits. (B2–B3) | Inspect, repair, recycle/handle stock; sawing, carpentry, sewing and leatherwork loops; share base gestures. (A2–A3) |
| CF-10–15 | Modular workshop shell, storage, shared production stations, upgrade modules, supply crates. (B2–B3) | Station transitions, teach/apprentice demonstration, supervision, material hauling and queue interactions. (A3) |
| CF-16–22 | Custom item variants, maker-mark decal/material channels, heirloom props, guild/royal workshop decoration, optimized meshes. (B3–B4) | Maker-mark gesture, present commission, document sign, award ceremony; quality/history/finance code-only. (A3–A4) |

### Criminal & Underworld — CEUS + ORS (30 phases)

Independent criminal, organization leader or People's Outlaw; careers may overlap or be abandoned. Negative reputation and hardship/relationships may trigger slumlord/underworld contact; invitations voluntary. Fictional illicit contracts, theft/ownership records, illicit commerce, enforcers and NPC assassination quest abstraction; political destabilization represented as abstract faction events, not real-world instructions. Public standing, notoriety, suspicion, fear, underworld trust and actual memories independent. Persistent autonomous organizations, crew/lieutenant/crime lord/kingpin hierarchies, shared finances, authority, rivalry, loyalty, mentorship, resignation, betrayal and succession. Proposed 4/20/50/100+ personnel examples are not fixed. Slumlord gameplay uses shared property/tenancy, affordability and welfare; inexpensive housing alone is not crime. District influence distinct from legal ownership. Justice distinguishes actual offense, accusation, evidence and adjudication; reporting, investigation, arrest/summons, judgment, sanctions, restitution, pardon and redemption. NPCs may be mistaken or corrupt; actual player abuse not excused by roleplay. ORS: acquired goods remain inventory with provenance, may be retained, stored, used, sold, returned, supplied to organization or redistributed across settlements, with transport/capacity/spoilage. Actual household poverty/needs drive welfare impact; food, clothing, tools, materials, fuel and medicine. Charitable distribution reusable by all careers. Recipient memories, informal outlaw recognition, faction-specific public approval and legal standing independent; donations never erase crimes. Political legitimacy, welfare responses and generational memories. Multiplayer configurable conflict, theft, offline protections and justice; validated transfers, voluntary membership, shared asset permissions; no automatic new crimes by disconnected player without explicit authorization. NPC-only/opt-in fictional player conflict rules, no unauthorized seizure or harassment.

| ID | Phase | Scope |
|---|---|---|
| CR-01 | Criminal foundations | Offense categories, persistent crime records and legal jurisdictions. |
| CR-02 | Criminal reputation | Public standing, notoriety, suspicion, fear and underworld relationships. |
| CR-03 | Underworld recruitment | Slumlord contacts, invitations and independent NPC recruitment. |
| CR-04 | Criminal employment | Illicit contracts, compensation and professional assignments. |
| CR-05 | Thievery gameplay | Fictional stealth challenges, ownership and stolen-item records. |
| CR-06 | Illicit commerce | Black market transactions, prohibited goods and economic consequences. |
| CR-07 | Criminal combat encounters | Enforcement encounters, fictional assassination quests and combat integration. |
| CR-08 | Criminal organizations | Membership, leadership, shared finances and organizational identity. |
| CR-09 | Criminal professional progression | Skills, notoriety, responsibilities and competitive appointments. |
| CR-10 | Crew management | Small organizations, personnel assignments and compensation. |
| CR-11 | Lieutenants and delegation | Multiple crews, subordinate leadership and reporting. |
| CR-12 | Crime Lord gameplay | Organizational management, enterprises and regional influence. |
| CR-13 | Slumlord gameplay | Rental properties, tenant conditions and exploitative ownership consequences. |
| CR-14 | Criminal enterprises | Illicit businesses, financial records and resource management. |
| CR-15 | Loyalty and mentorship | Persistent memories, relationships, training, resignation and betrayal. |
| CR-16 | Rival organizations | Independent criminal factions, disputes and leadership competition. |
| CR-17 | Territorial influence | District-level influence, faction relationships and regional consequences. |
| CR-18 | Justice integration | Reporting, investigations, arrests, trials and criminal penalties. |
| CR-19 | Political corruption and instability | Fictional political events, public unrest and authority misconduct. |
| CR-20 | Redemption and career transitions | Leaving organizations, rehabilitation and legitimate employment. |
| CR-21 | Underworld dynasty | Inheritance, organizational succession and generational reputation. |
| CR-22 | Persistent underworld simulation | Regional and kingdom-level organization activity. |
| CR-23 | Multiplayer crime and justice | Player organizations, permissions, conflict configuration and shared legal systems. |
| CR-24 | Integration and optimization | Persistence, balancing, security, performance and acceptance testing. |
| CR-25 | Persistent acquired goods | Inventory, storage, provenance and ownership records. |
| CR-26 | Community welfare | Household poverty, regional shortages and essential needs. |
| CR-27 | Resource redistribution | Donations, transportation and actual resource allocation. |
| CR-28 | Outlaw recognition | Public support, informal titles and persistent memories. |
| CR-29 | Political and social consequences | Public legitimacy, welfare policies, pardons and faction relationships. |
| CR-30 | Multiplayer and integration testing | Shared welfare, validated transfers, persistence and economic balancing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| CR-01–07 | Guard/justice props, neutral contracts, lockable containers, clothing variants, reusable inventory goods. (B1–B2) | Dialogue, read contract, generic stealth locomotion, item interaction, existing combat/block/hit/death states. (A1–A2) |
| CR-08–17 | Generic meeting rooms, enterprise interiors, low-cost housing and deterioration variants, organization insignia and storage. (B2–B3) | Meeting, report, negotiation, instruction, ordinary workforce and handoff loops; reuse landlord/service clips. (A2–A3) |
| CR-18–24 | Court, holding cell/prison kit, official seals, shared justice and political props. Reputation, law, permissions and simulation code-only. (B2–B4) | Guard approach, surrender, arrest interaction, escort, hearing/court gestures, restitution handoff; consent/server validation remains code. (A2–A4) |
| CR-25–30 | Reuse food/clothing/tools/materials/fuel crates and carts; community relief stations, distressed/healthy housing variants, distribution ledger props. (B2–B4) | Load/unload relief goods, offer/receive supplies, gratitude, public announcement; no distinct animation for moral alignment, law or faction score. (A2–A4) |

### Landlord & Property — PDEMS (26 phases)

Homeless/shared/employer lodging → rented or owned home → landlord/developer/manager/magnate → optional nobility. Housing affects sleep, storage, exposure, security, family and wellbeing. Residential/commercial/industrial/agricultural/luxury/public assets, registered persistent property/plot/building/room identities; ownership distinct from political jurisdiction, access and occupancy. Purchase, auction, rental, lease, mortgage, inheritance, partnership, land grants and construction. Dynamic valuations from demand, condition, location, security and economy. Actual autonomous tenant households and commercial tenants; contracts, rent/deposits, maintenance, arrears, lawful disputes and foreclosure. Component deterioration, repair, interior customization, furniture, storage and workstations. Start predefined modular buildings and designated plots; construction consumes real materials/labor through stages, permissions and inspection; renovation/conversion, navigation and collision updates, no unrestricted terrain/building editor initially. Neighborhood demand/migration, infrastructure and development, welfare vs exploitative slumlord with CEUS, wartime damage and reconstruction. Estate managers, joint ownership, separate equity/vote/management/access/storage/construction rights, legal transfers and anti-duplication. Dynasty inherits assets/obligations not jurisdiction automatically. NPCs use same rules. Multiplayer offline operations configurable and authoritative.

| ID | Phase | Scope |
|---|---|---|
| PM-01 | Property foundations | Persistent property identities, classifications and building records. |
| PM-02 | Personal accommodation | Homelessness, shared lodging, rented rooms and housing needs. |
| PM-03 | Residential ownership | Purchasing homes, occupancy and household integration. |
| PM-04 | Land registry and deeds | Ownership records, property rights and legal transfers. |
| PM-05 | Property markets | Valuation, sales, auctions and autonomous NPC investors. |
| PM-06 | Residential tenancy | Rental contracts, household occupants and rent collection. |
| PM-07 | Commercial property | Business premises, commercial leases and location effects. |
| PM-08 | Industrial and agricultural property | Workshop facilities, agricultural estates and specialized infrastructure. |
| PM-09 | Property condition | Deterioration, component damage and occupancy suitability. |
| PM-10 | Maintenance and repairs | Craftsmen, repair contracts, costs and maintenance schedules. |
| PM-11 | Interior customization | Furniture, household facilities, storage and decorations. |
| PM-12 | Land development | Purchasable plots, boundaries and development permissions. |
| PM-13 | Building construction | Modular buildings, materials, labor and construction progression. |
| PM-14 | Renovation and conversion | Building improvements, extensions and compatible usage changes. |
| PM-15 | Property finance | Mortgages, collateral, arrears and foreclosure. |
| PM-16 | Property management workforce | Managers, maintenance workers and autonomous employees. |
| PM-17 | Estate management | Regional portfolios, delegated authority and financial reporting. |
| PM-18 | Neighborhood simulation | Housing demand, migration, prosperity and living conditions. |
| PM-19 | Settlement development | New districts, economic growth and infrastructure investment. |
| PM-20 | Community housing and slumlords | Affordable accommodation, welfare and CEUS integration. |
| PM-21 | Property justice and security | Disputes, access rights, legal proceedings and protections. |
| PM-22 | Warfare and reconstruction | Damage, displacement, regional recovery and rebuilding. |
| PM-23 | Estate reputation and political influence | Public recognition, development charters and noble opportunities. |
| PM-24 | Property dynasties | Inheritance, family estates, succession and generational records. |
| PM-25 | Multiplayer property management | Joint ownership, permissions, shared development and player tenancy. |
| PM-26 | Integration and optimization | Persistence, navigation, rendering, balancing and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| PM-01–08 | Modular cottage, shared lodging, simple shop/workshop shell, room doors, signage and plot markers; deed props. (B1–B2) | Sleep/rest, open/close doors, sit, household interactions, rent/document exchange and inspection gestures. (A1–A2) |
| PM-09–11 | Replaceable roof/wall/floor/door/window components, wear/damage materials, beds, chairs, tables, fireplace, chests and furnishing anchors. (B2) | Repair, sweep, place/adjust furniture, interact with containers, light/fireplace contextual gestures. (A2) |
| PM-12–14 | Grid-compatible modular walls/foundations/roof pieces, scaffolding, staged build variants, renovation and compatible conversion kits. (B3) | Carry materials, build/hammer/saw, staged construction worker loops, repair and renovation interactions. (A3) |
| PM-15–19 | Estate/office props, public road/well/bridge modules, modular district layouts; economic data code-only. (B3–B4) | Ledger, inspection, manager and worker delegation gestures; no special clip for property value or finance. (A3) |
| PM-20–26 | Affordable/deteriorated and restored building variants, reconstruction, manor kits, LODs and collision/navmesh-friendly interiors. Rights and succession code-only. (B3–B4) | Repair/reconstruction reuse, tenant assistance, court/estate interactions; multiplayer property rules are code. (A3–A4) |

### Noble & Political — NGPAS (32 phases)

Separate social status, political office, territorial jurisdiction and private wealth. Commoner may become distinguished citizen, official, minor noble, Baron, Count, Duke or King via recognition, appointments, inheritance or eligible political processes; Emperor is future/world-dependent. Titles and exact institutions provisional; no compulsory advancement or automatic authority through wealth. Hierarchical territorial records, vassal agreements, formal appointments, petitions, councils and delegated offices (Chancellor, Marshal, Treasurer, Chief Justice, Steward, Envoy, advisors). Public treasuries separate from private assets; lawful taxation, duties, wages, public services, welfare and budgets. Persistent laws with effective dates, jurisdiction and authority; NPCs and players subject to same applicable gameplay rules. Diplomacy, alliances, treaties and claims integrate MW and NA. Independent NPC nobles possess ambitions, values, memories, loyalties, refusal and rivalry; political legitimacy, public approval, fear, noble/military support, economic confidence and institutional stability separate. Abstract faction unrest, civil conflict, reform and government transitions. Political appointments/elections where applicable, royal family and marriage agency, education, succession and competing claims; inherit private assets separately from office; lose Crown without automatic campaign end. Singleplayer death with no eligible playable heir remains planned game-over condition. Multiplayer king is not server admin; voluntary participation, protected private assets, validated treasury/voting/laws, regency with limited authority, offline rules and anti-abuse. Begin local Ashwick administration before advanced kingdom-scale government.

| ID | Phase | Scope |
|---|---|---|
| NP-01 | Social and noble foundations | Social classes, recognized titles and noble identities. |
| NP-02 | Political authority | Jurisdictions, offices, permissions and authority boundaries. |
| NP-03 | Territorial hierarchy | Kingdoms, duchies, counties, baronies and settlements. |
| NP-04 | Political recognition | Professional achievements, patronage and entry into upper society. |
| NP-05 | Noble appointments | Title grants, ceremonies, obligations and formal recognition. |
| NP-06 | Vassal relationships | Allegiance, agreements and subordinate territorial responsibilities. |
| NP-07 | Political administration | Government offices, officials and administrative responsibilities. |
| NP-08 | Territorial governance | Regional management and public service administration. |
| NP-09 | Government treasuries | Public finances separated from private ownership. |
| NP-10 | Taxation and revenue | Tax policies, commercial duties and lawful contributions. |
| NP-11 | Government expenditure | Public budgets, infrastructure, military funding and welfare. |
| NP-12 | Laws and decrees | Persistent legislation, jurisdiction and policy enforcement. |
| NP-13 | Political councils | Advisors, voting, deliberation and delegated decisions. |
| NP-14 | Royal courts and petitions | Audiences, citizen grievances and government responses. |
| NP-15 | Political NPC autonomy | Independent ambitions, memories, loyalties and opposition. |
| NP-16 | Political reputation and legitimacy | Public approval, noble support and institutional confidence. |
| NP-17 | Diplomatic relations | Envoys, negotiations and independent diplomatic relationships. |
| NP-18 | Treaties and alliances | Commercial agreements, peace treaties and mutual obligations. |
| NP-19 | Territorial claims and disputes | Integration with approved military and land ownership systems. |
| NP-20 | War governance | Mobilization authority, military budgets and political conflict resolution. |
| NP-21 | Public unrest and opposition | Grievances, reforms and abstract faction instability. |
| NP-22 | Civil conflict and regime changes | Competing authorities, rebellions and government transitions. |
| NP-23 | Political elections | Eligible voters, candidates, appointments and institutional recognition. |
| NP-24 | Noble families | Family identities, relationships, marriage and dynastic alliances. |
| NP-25 | Heirs and education | Preparing successors and independent family aspirations. |
| NP-26 | Royal succession | Inheritance laws, recognized claims and transfers of authority. |
| NP-27 | Succession crises | Contested claims, abdication and political resolution. |
| NP-28 | Sovereign gameplay | Royal responsibilities, kingdom management and loss of the Crown. |
| NP-29 | Regency and temporary authority | Authorized substitutes, succession safeguards and absence management. |
| NP-30 | Multiplayer governance | Player-controlled offices, territories, councils and shared institutions. |
| NP-31 | Political security and permissions | Authoritative transactions, anti-abuse safeguards and administrative separation. |
| NP-32 | Integration and optimization | Persistence, balancing, simulation performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| NP-01–06 | Modular noble clothing/insignia, seals, heraldry, title charter and territorial markers; reuse town hall. (B2) | Formal greetings, bow/kneel, oath, title presentation, document exchange, insignia/equipment reuse. (A3) |
| NP-07–14 | Administrative desk, treasury chest, document props, council room, petition area and court modules. (B2–B3) | Desk writing, read decree, seated council, petition presentation, audience response, approval/denial gestures. (A2–A3) |
| NP-15–23 | Shared banners, envoy equipment, treaty props, voting/announcement props and public meeting areas; abstract politics code-only. (B3) | Negotiation, disagreement, voting gesture, treaty signing, formal announcements; political decisions code-only. (A3–A4) |
| NP-24–29 | Family portrait frames/heirlooms, ceremonial clothing, crowns, throne, royal chamber and estate variants; age-compatible characters. (B4) | Voluntary wedding/ceremony, mentorship, coronation, abdication and regency handover; age/rig compatibility. (A4) |
| NP-30–32 | Reuse same assets in player/NPC offices; crowd/LOD tests and scalable interiors; permission rules code-only. (B4) | Multiplayer synchronized ceremony states, interruption handling and crowd animation LODs; no authority encoded in clips. (A4) |

### Hospitality & Services — HSSES (26 phases)

Service worker → specialist/proprietor → innkeeper/manager/magnate → optional royal service; independent musicians, cooks, brewers, bakers, healers, stablekeepers, barbers and event organizers. Start one functional Ashwick tavern with employees, real inventory, customers, payments and persistent relationships. Physical greeting/order/preparation/delivery/payment/cleanup with simplified/delegated work. Menus, quality/freshness, customer budgets/preferences/memory, seating and room capacity, reservation integrity, room classes, luggage and access rights; stable accommodation, feed, care and animal identity. Shared crafting supports cooking, baking, brewing. Hygiene, grooming and clothing care; fictionalized health conditions and patient care, professional clinics/herbalists, military recovery and consent. Performers, music/storytelling and optional accessible rhythm interaction; festivals, weddings, banquets, real event supplies and contracts. Social hubs for employment, relationships, optional mutual romance and rumours grounded in world events (imperfect knowledge). Autonomous employees, shifts, satisfaction, competition, affordable meals/charitable shelter, CEUS justice and welfare, guilds/royal patronage, dynasties. NPCs and players use same capacity and economy. Multiplayer voluntary employment and social interactions, consent for medical care, protected/configurable social zones, room privacy, authorized offline management and no double booking or duplicate payment. No real medical procedures or gambling involving real money.

| ID | Phase | Scope |
|---|---|---|
| HS-01 | Service economy foundations | Shared service definitions, customer needs, capacity and transactions. |
| HS-02 | Hospitality employment | Service workers, employment contracts, wages and assignments. |
| HS-03 | Professional proficiency | Hospitality skills, education and professional development. |
| HS-04 | Tavern foundations | Basic tavern operations, food and beverage services. |
| HS-05 | Interactive customer service | Orders, table management, physical service and payments. |
| HS-06 | Cooking | Meal recipes, ingredients, preparation and quality. |
| HS-07 | Baking and brewing | Specialized food and beverage production using shared crafting systems. |
| HS-08 | Menu management | Product selection, pricing, availability and demand. |
| HS-09 | Inn and lodging management | Room reservations, guest accommodation and occupancy. |
| HS-10 | Stable management | Animal accommodation, feeding, care and service contracts. |
| HS-11 | Personal care services | Bathhouses, grooming, hygiene and appearance customization. |
| HS-12 | Medical foundations | Health conditions, patient records and fictional treatment mechanics. |
| HS-13 | Medical professions | Physicians, herbalists, clinics, education and military care. |
| HS-14 | Entertainment professions | Musicians, performers, reputation and performance contracts. |
| HS-15 | Social gathering systems | NPC conversations, friendships and voluntary social interactions. |
| HS-16 | Rumours and world information | Dynamic information, reliability, memories and local knowledge. |
| HS-17 | Customer satisfaction | Service quality, preferences, loyalty and establishment reputation. |
| HS-18 | Hospitality workforce | Hiring, schedules, compensation and employee mentorship. |
| HS-19 | Establishment expansion | Properties, management hierarchies and regional service enterprises. |
| HS-20 | Festivals and event management | Celebrations, weddings, banquets and public events. |
| HS-21 | Professional guilds and patronage | Professional organizations, royal appointments and prestigious contracts. |
| HS-22 | Hospitality justice and welfare | Commercial regulations, criminal integration and community assistance. |
| HS-23 | Service dynasties | Family establishments, succession and generational reputation. |
| HS-24 | Persistent hospitality simulation | Regional demand, autonomous competitors and service availability. |
| HS-25 | Multiplayer hospitality | Player services, employment, social venues and shared establishments. |
| HS-26 | Integration and optimization | Persistence, balancing, security, performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| HS-01–05 | First tavern kit: counter, tables, seats, mugs, plates, trays, food props, order board, cleaning props. (B1–B2) | Greet, sit, stand, serve tray/meal/drink, take order, pay, clean table; synchronize handoffs. (A1–A2) |
| HS-06–09 | Kitchen, ovens, cookware, ingredients, brewing barrels, menu boards, guest beds and room doors. (B2) | Cook/stir, prepare ingredients, bake, brew, eat/drink, prepare bed, room entry. (A2) |
| HS-10–14 | Stable and feed props, grooming/bathhouse kit, neutral fictional clinic/medical props, musical instruments. (B3) | Feed/groom animals, stylized hygiene/grooming, fictional patient examination/care, instrument playing. (A3) |
| HS-15–19 | Modular seating/social layouts, signage, ledger props, larger inn modules; information/customer logic code-only. (B3) | Conversation, gestures, social idle, applause, mentor/manager interactions; mutual social participation. (A2–A3) |
| HS-20–26 | Banquet furniture, festival stalls, ceremony decorations, community kitchens and scalable venue LODs. (B3–B4) | Dance/celebration, wedding/banquet, stage performance, relief meal handoff, crowd LOD and multiplayer interruption tests. (A4) |

### Forestry & Mining — NRFMS (28 phases)

Lumberjack/miner/quarry worker → experienced worker/prospector → independent extractor/foreman → owner/magnate → optional royal supplier. Forestry species/maturity/condition, harvesting, collection, processing and real transport; trees biologically regenerate with maturity, replanting and responsible management. Minerals, stone, clay and comparable nonrenewable extraction sites use the FINAL APPROVED REVISION: replenishment every six in-game months, synchronized January and July; cycle-specific deposits may temporarily run out, restore normal availability at refresh without accumulating unused reserves, never permanently exhaust a mine. No refresh via save/load, disconnect, restart or ownership transfer. Actual capacity, quality, infrastructure and proficiency determine output; numerical capacities provisional. Prospecting and imperfect survey estimates; surface rights distinct from extraction concession; permits, leases, royalties, protected/communal areas and authorized transfer. Initially predefined mine interiors/modular tunnels and designated plots, not unrestricted excavation. One Ashwick forestry camp/quarry/mine first. Shared resource processing (logs → lumber, ore → metal, stone → blocks), fuel, equipment, supply chains, real worker capacity and cargo. Precious-metal extraction is not automatic currency creation; authorized minting separate. Occupational hazards are fictionalized, care via HSSES. Environment and conservation, regional markets, competition, warfare/shortages and reconstruction, charity, resource dynasties and politics. Layered simulation and authoritative concurrent extraction, shared refresh event, no duplicate yield. Prior finite-lifetime depletion design superseded; any future alternative server rule requires explicit design review.

| ID | Phase | Scope |
|---|---|---|
| FM-01 | Natural resource foundations | Resource definitions, quantities, quality and persistent identities. |
| FM-02 | Resource employment | Lumberjacks, miners, quarry workers, wages and assignments. |
| FM-03 | Professional proficiency | Extraction skills, instruction, appraisal and experience. |
| FM-04 | Resource surveying | Prospecting, exploration and estimated resource availability. |
| FM-05 | Forestry foundations | Trees, woodland regions, species and harvestable resources. |
| FM-06 | Interactive logging | Physical harvesting, collection and accessible alternatives. |
| FM-07 | Forest regeneration | Tree maturity, replanting and sustainable production. |
| FM-08 | Forestry management | Woodland policies, harvesting schedules and commercial plantations. |
| FM-09 | Quarrying | Stone, clay and surface resource extraction with six-month refresh. |
| FM-10 | Mining foundations | Replenishable mineral deposits, ore extraction and designated mining areas. |
| FM-11 | Mine development | Modular interiors, infrastructure and extraction capacity. |
| FM-12 | Six-month mineral replenishment | January/July calendar cycles, temporary exhaustion, restored availability and no lifetime depletion. |
| FM-13 | Resource ownership and rights | Forestry leases, mining concessions and registered extraction boundaries. |
| FM-14 | Equipment and infrastructure | Tools, workstations, storage and equipment maintenance. |
| FM-15 | Resource processing | Sawmills, smelting, stoneworking and industrial byproducts. |
| FM-16 | Occupational safety | Workplace conditions, injuries and fictional industrial hazards. |
| FM-17 | Resource workforce | Hiring, scheduling, wages and autonomous employees. |
| FM-18 | Industrial management | Foremen, managers, production targets and delegated authority. |
| FM-19 | Resource transportation | Cargo, carts, warehouses and commercial distribution. |
| FM-20 | Industrial supply contracts | Commercial agreements, deliveries and government procurement. |
| FM-21 | Resource markets and competition | Dynamic shortages, autonomous competitors and periodic availability/pricing. |
| FM-22 | Environmental simulation | Woodland condition, regional environmental effects and restoration. |
| FM-23 | Resource justice and warfare | Unauthorized extraction, legal disputes, territorial conflicts and reconstruction. |
| FM-24 | Resource influence and nobility | Industrial recognition, political relationships and royal patronage. |
| FM-25 | Resource dynasties | Inheritance, enterprise succession and sustainable generational mining. |
| FM-26 | Persistent resource simulation | Regional extraction, forest regeneration and persistent mineral calendar refresh. |
| FM-27 | Multiplayer resource management | Concurrent extraction, permissions, joint enterprises, shared environments and synchronized refresh. |
| FM-28 | Integration and optimization | Persistence, balancing, security, refresh integrity, performance and acceptance testing. |

#### Coordinated Blender and animation deliverables

| Phase range | Blender deliverables / wave | Animation deliverables / wave |
|---|---|---|
| FM-01–04 | Ore, stone, clay, logs, branches, tool and survey props; reusable resource identifiers/anchors. (B1–B2) | Gather, inspect, survey gesture, carry tool/resource and report interaction. (A1–A2) |
| FM-05–08 | Tree species and maturity meshes, stump/harvest variants, saplings, forest camp, vegetation LODs. (B2) | Logging loop, collect branches/logs, plant saplings, lift/haul; tree state controlled by code. (A2) |
| FM-09–13 | Quarry kit, modular mine tunnels/supports, deposit full/partially harvested/empty variants, extraction boundaries and charter props. Refresh changes state, not permanent removal of mine. (B2–B3) | Quarry/mining tool loops, collect ore, lantern carry, generic inspection; refresh is world state, not a character animation. (A2–A3) |
| FM-14–20 | Axes, pickaxes, lanterns, sawmill/smelting/stoneworking stations, carts, ore crates, warehouses, worker camp. (B3) | Sawmill/smelting/stoneworking loops, equipment interaction, load carts, supervisor instruction and delivery. (A3) |
| FM-21–28 | Reclaimed/healthy/degraded environment variants, industrial expansion modules and LODs; ownership/calendar/market logic code-only. (B3–B4) | Restoration/gathering reuse, injury/recovery shared states, ceremonial/contract reuse; synchronize yield events and verify LOD. (A3–A4) |

## 8. Survival & Commoner Life System (SCLS)

Every new campaign begins as a homeless commoner without employment, a permanent residence, owned land or a business. The player can sleep outside, gather resources, make temporary shelter, seek work and save for accommodation. Camping is a valid ongoing lifestyle, not a compulsory tutorial step or a permanent land claim. Honest employment must provide a viable way out of poverty, but no profession, home purchase, noble title or criminal career is mandatory.

Survival is a meaningful early-game challenge that becomes easier to manage as the player grows prosperous. Health, hunger, thirst and energy come first; hygiene, morale and thermal comfort extend these foundations later. Neglect has graduated consequences, and work, travel, combat, rest, meals, clothing, shelter quality and weather influence condition. NPCs participate in the same underlying economy and need simulation at appropriate detail levels. Hardship offers recovery opportunities via work, affordable shelter, welfare, relationships and other voluntary careers. Household employees may procure and prepare real supplies rather than generating free resources.

### Living standards (not social ranks)

| Tier | Accommodation | Experience |
|---|---|---|
| 0 | Homeless commoner | Outdoor sleeping; optional lean-to, improved temporary shelter or established campsite. |
| 1 | Rented accommodation | More reliable shelter and rest. |
| 2 | Commoner's residence | Permanent housing, authorized storage and cooking facilities. |
| 3 | Comfortable residence | Improved furnishings and convenience. |
| 4 | Wealthy household | Household staff and delegated domestic operations. |
| 5 | Noble estate | Large estates, household management and generational ownership. |

### Camping and temporary shelter

- Gather or purchase materials through authorized resource and inventory systems; build, maintain, dismantle, relocate and upgrade camps using actual materials.
- Outdoor sleeping, basic lean-tos, improved shelters and established camps differ in protection and rest. Bedding, weather, condition and temperature affect recovery.
- Camps can support a bedroll, warmth and cooking at a campfire, and persistent storage as the relevant systems become available. No automatic land title is granted by placement. Respect land access and conflict rules; shared camps use independent player permissions and possessions.
- Persist camp identity, location, condition, ownership/access, contents and construction progress. Dismantling, relocation, consumption and cancellation cannot duplicate materials. Do not destroy or duplicate stored belongings through a visual object reload.
- Basic camps must not depend on the later full modular settlement construction system. Provide a minimal shared property/placement and material transaction foundation, then extend it through PDEMS.

### Balancing parameters

Prior proposals included 0C, worn clothing, one bread, a water container and a bedroll at campaign start; exact starting supplies, initial water fill, recipes, prices, wages, comfort scores, need thresholds and decay rates remain tunable rather than frozen implementation constants. The previously suggested daily budget (50C wages, 12C accommodation, 15C food/drink, 5C other) and shelter comfort values are illustrative. Test economic viability and recovery from low resources before finalizing. Avoid changing existing legacy campaign starting assets or resetting current saves when introducing the new-game origin.

### Approved survival phase register (original identifiers, titles and scope preserved)

| Phase | Title | Original scope | Camping integration / technical notes | Animation integration |
|---|---|---|---|---|
| SC-01 | Survival foundations | Persistent personal needs and integration with the Kingdom Clock. | Homeless new-campaign origin; versioned condition records, time-based updates. | Shared actor needs presentation; code-owned time |
| SC-02 | Hunger and nutrition | Food consumption, hunger progression and nutritional effects. | Basic affordable food and meaningful hunger penalties; consume actual goods. | Eat, food handoff |
| SC-03 | Thirst and hydration | Water, drinks and hydration requirements. | Drinking and refilling authorized containers; actual supplies. | Drink/refill |
| SC-04 | Energy and sleep | Fatigue, stamina recovery, resting and sleeping. | Outdoor sleep, bedding and shelter-dependent recovery. | Rest, bedroll, sleeping/stand |
| SC-05 | Health and physical condition | Survival consequences, basic illness and recovery. | Graduated neglect consequences; preserve combat/recovery interfaces. | Shared recovery and health presentation; preserve combat |
| SC-06 | Personal inventory and consumption | Food, supplies, ownership and authoritative item consumption. | Starting possessions, gathered materials, persistent storage. | Pick up/carry/place, consume |
| SC-07 | Commoner accommodation | Temporary shelter, inns and rented rooms. | Construct, maintain, dismantle and relocate temporary camps; permissions and persistent shelter records. | Shelter setup/dismantle, storage, bed, campfire/door interactions |
| SC-08 | Employment foundations | Job listings, employment contracts and assignments. | Accessible entry-level work; farmhand first candidate, other careers optional. | Read job notice, agreement, shared work loop |
| SC-09 | Wages and cost of living | Income, expenses, savings and household budgets. | Balance viable survival and savings, prevent repeated payments. | Generic transaction gestures, authoritative wages |
| SC-10 | Occupational routines | Work schedules, breaks, commuting and attendance. | Extend existing NPC clock schedules rather than replace them. | Idle, walk, work, breaks, schedule-driven transitions |
| SC-11 | Cooking and food preparation | Meals, ingredients, cooking facilities and food quality. | Campfire cooking and actual ingredient consumption. | Campfire and cooking workstation loops |
| SC-12 | Hygiene and sanitation | Washing, bathing and cleanliness. | Accessible washing options for homeless and housed citizens. | Stylized washing/grooming |
| SC-13 | Clothing and environmental exposure | Temperature, weather protection and suitable clothing. | Outdoor exposure, shelter protection and clothing. | Compatible clothing/gear, context-driven presentation |
| SC-14 | Morale and recreation | Comfort, leisure, motivation and everyday activities. | Living conditions, rest and social activities. | Shared social/rest/leisure states |
| SC-15 | Unemployment and poverty | Financial hardship, job loss and recovery opportunities. | Homelessness, recovery and accessible work options. | Optional job seeking, shelter and welfare interactions |
| SC-16 | Community welfare | Charitable assistance and integration with ORS. | Reusable lawful and outlaw welfare; actual goods and persistent memories. | Shared relief handoffs with ORS |
| SC-17 | Household management | Supplies, household expenses and domestic responsibilities. | Household stock and persistent budgets. | Shared domestic/storage/ledger interactions |
| SC-18 | Prosperity and delegation | Household workers and automated living arrangements. | NPC procurement, cooking and domestic labor consume real resources. | Shared employee/household routines; remote work is simulation |
| SC-19 | Multiplayer survival integration | Shared housing, employment, time and player permissions. | Shared camps, independent needs and inventory, reconnect and offline behavior. | Sync consent, permissions, interactions and reconnect |
| SC-20 | Integration and stabilization | Persistence, balancing, optimization and final acceptance. | Outdoor/camp regression, save migration, long-running simulation. | Regression and animation acceptance |

All phases are approved designs; implementation and acceptance are pending. MRA and persistence apply throughout, not just SC-19/20. Original phase IDs and order are retained. Technical dependencies below are proposed, not replacements for the approved phase definitions.

### Survival delivery dependencies and acceptance

- SC-01 establishes condition state, stable actor identifiers and time progression. SC-02/03 and SC-07 require a minimal SC-06 inventory/consumption/placement transaction interface early; complete the rest of SC-06 at its approved milestone. Do not implement parallel temporary inventories. SC-04 supports SC-07 sleep; SC-05 consumes SC-02–04 effects. SC-07 requires minimal land permission/placement and ownership hooks shared with PDEMS, not full settlement development.
- SC-08/09/10 share employment, wage, scheduling and financial services with AG-02/03/12, METN, CIPS and PWMC. Farmhand work is a practical first vertical slice given existing farming mechanics; other jobs follow as their systems become available.
- SC-11 uses AELM resources and production, METN distribution and shared CIPS recipes. SC-12/13/14 extend SC-01–05, clothing, weather and accommodation. SC-15/16 depend on employment/finances and shared ORS welfare/NA memories. SC-17/18 depend on reliable ownership, inventory, contracts, autonomous workers and domestic production. SC-19 verifies actual networked integration when networking exists; SC-20 checks all preceding phases.
- Suggested v0.4.5 playable slice: homeless new start, minimal inventory and consumption, hunger/thirst/energy/health, a basic buildable camp with outdoor sleep, basic accommodation and a paid farmhand job. Basic water/food sources and recovery opportunities must be accessible before harsh penalties are enabled. Later advanced shelter variants, full cooking, weather exposure, household operations and full network integration follow dependency readiness. No forced release assignment or phase renumbering.
- Preserve current clock and day/economy semantics until explicitly upgraded and accepted. Sleep must not unintentionally advance the entire multiplayer world. Local single-player uses the same authoritative command model; later networking is not a prerequisite to basic survival.

Blender: bedroll, lean-to, fire, water container, food, gathering resources and basic campsite storage before higher-tier residences; share lodging and cooking assets with property/hospitality. Animation: rest, outdoor sleep, stand, eat/drink/refill, pickup/carry/place, gather, construct/dismantle shelter, farmhand work, hygiene and household interactions as the corresponding mechanics are implemented.

- [ ] New campaigns start homeless and without employment, owned property or business; existing campaigns retain their state.
- [ ] Health, hunger, thirst and energy progress consistently with kingdom time; graduated consequences and recovery preserve combat and movement.
- [ ] Basic shelter can be built from actual materials in a permitted location; outdoor sleep and shelter-dependent rest differ.
- [ ] Campfire cooking, shelter maintenance, dismantling and relocation use authoritative material accounting; no duplication or loss of unrelated inventory.
- [ ] Camp identity, location, condition, contents and project state persist across save/load and simulation-layer transitions.
- [ ] Food/drink purchases and consumption are validated and committed exactly once; concurrent requests cannot use the same resources twice.
- [ ] Employment, attendance, assignments, wage settlement and cost-of-living calculations are correct; no duplicate pay.
- [ ] Accommodation, private possessions and shared camp permissions are enforced; no automatic land ownership on camp placement.
- [ ] Unemployment, welfare and household supply consumption are consistent with shared economic and NPC memory records.
- [ ] Host-authoritative actions and independent player condition are verified; actual multiplayer conflict, synchronization and reconnect checks run when networking exists.
- [ ] Backward-compatible save migration, existing gameplay/economy regression and standalone performance tests pass.

### Survival community playtester QA (not yet run)

Evaluate whether starting homeless feels immersive and fair; whether gathering, shelter construction and outdoor sleeping are understandable; whether food/water and early jobs are accessible; whether survival is engaging rather than tedious; whether saving for rent or a home feels meaningful; whether choosing to remain a camper is viable; whether job loss and financial mistakes have believable recovery routes; whether legitimate careers and charity feel rewarding; whether shared camping permissions are understandable when available; and whether prosperity reduces micromanagement. Submit routine gameplay feedback through https://forms.gle/YpqoURytXAsktKRk6. Major technical acceptance and transaction/security testing remain developer-only.

## 9. Multiplayer-Ready Architecture (MRA)

| ID | Objective |
|---|---|
| MRA-01 | Audit existing code for multiplayer compatibility |
| MRA-02 | Establish shared authoritative gameplay architecture |
| MRA-03 | Persistent player, NPC and entity identities |
| MRA-04 | Multiplayer-ready world state and time |
| MRA-05 | Player-specific inventory, currency and ownership |
| MRA-06 | Transaction integrity and concurrent interactions |
| MRA-07 | Networking foundation and player synchronization |
| MRA-08 | Multiplayer movement, animation and combat |
| MRA-09 | NPC synchronization and shared simulation |
| MRA-10 | Player employment, contracts and business partnerships |
| MRA-11 | Multiplayer property, military and political authority |
| MRA-12 | Multiplayer character creation and world configuration |
| MRA-13 | Persistent multiplayer saves and reconnection |
| MRA-14 | Hosting and dedicated server infrastructure |
| MRA-15 | Server administration, permissions and security |
| MRA-16 | Multiplayer performance, balancing and acceptance testing |

MRA-01–06 guide earlier singleplayer work; an early two-client proof is proposed before architecture is locked. Networked acceptance follows actual networking. No network stack, hosting solution, server rules or player cap has been selected. Full v0.8 integration remains conditional on stable foundations and actual testing.

## 10. Living Menu and presentation

The approved menu features Continue, New Game, Load Game, Multiplayer (future), Settings, Credits and Exit. The default environment is a living Ashwick marketplace; existing saves show the actual saved character, clothing/equipment and appropriate surroundings. Support campaign name, difficulty presets (Relaxed, Normal, Hard, Realistic, Custom), identity/appearance/background/attributes/traits/clothing, gameplay/graphics/audio/control/accessibility settings. Palette: copper #B87333, muted gold #C5A46D, parchment #E2D3B3, wood #292019, iron #373C40 and dark #141714. Safe bounded ambient movement may support seamless Continue from a validated safe position; unsafe saves preserve exact authoritative danger. No preview time, needs, business, crime, damage or autosave advancement. Multiplayer preview/rejoin cannot grant immunity, teleportation or duplicate characters. MM remains deferred, and physical parchment UI proposals remain outside approved production. Reuse shared marketplace models, clothing, idle/walk/turn and vendor clips rather than a second simulated world.

## 11. Technical acceptance and community QA

| System | Required evidence before marking implementation accepted |
|---|---|
| Shared identity / persistence | Round-trip saves, schema migration, stable references, no duplicate IDs, recovery after interrupted operations; preserve prior save/build regressions. |
| Economy / transactions | Copper conservation where applicable, input/output and accounting invariants, no duplicate refunds/payouts/items, negative/insufficient funds handling, concurrent purchase/lease. |
| NPC autonomy | Independent decisions, persistent personal memories, refusals and inaccurate reports separate from factual state; no duplicate worker assignments, payroll or actor creation. |
| Military | Claim/war persistence, legitimate command authority, promotion with vacancies, actual supply use, casualty and memory records, scaled drill performance. |
| Agriculture | Five-plot regression, bidding exclusivity, crop/animal cycles, yields, ownership, storage/spoilage, wages, supply chains. |
| Merchant | Regional pricing, independent customers, cargo location conservation, contract/debt persistence, accurate ledgers. |
| Craftsmanship | Recipe/input/fuel conservation, workstations and quality, repair/durability, maker history, interruption and completion exactly once. |
| Criminal / ORS | Distinct offense/report/evidence/judgment, persistent inventory provenance, redistribution fulfills actual household needs, donation does not erase guilt, asset permissions, lawful consequences. |
| Property | Unique ownership/leases, tenant/storage access, construction materials/labor and state, navigation/collision, foreclosure and joint votes/permissions. |
| Politics | Jurisdiction, separate public/private accounts, validated law changes, vassal obligations, appointments, voting, diplomacy, succession, regent limits, no admin escalation. |
| Hospitality | Real food consumption, room/service capacity, no double booking, staff shifts, patient and event state, consent, customer memories. |
| Forestry / Mining | Shared node/plot identity, no double extraction, biological regrowth independent of six-month mineral refresh, January/July catch-up once per boundary, no restart/reconnect/ownership refresh, no unused-cycle accumulation; resource/processing conservation. |
| MRA | Two-client concurrent operations and rejected commands, authority and permissions, disconnect/rejoin, local parity, synchronized calendar, conflict settings, no unauthorized asset seizure, performance and security checks. |
| Living menu / UI | Preview does not advance authoritative singleplayer systems; safe Continue, unsafe save fallback, actual character appearance, accessible inputs; multiplayer preview cannot grant immunity or duplicate/teleport characters. |

Community QA covers career enjoyment, progression, interaction clarity, difficulty, perceived fairness, immersion, economy usability, accessible alternatives, routine multiplayer experience and bug reporting. Major gameplay changes and all technical acceptance checks remain developer-owned; community feedback does not substitute for persistence/security validation.

### Blender acceptance

| Developer-owned technical checks | Community visual/gameplay feedback |
|---|---|
| Unity import scale/orientation, pivots and modular seams | Visual consistency and medieval atmosphere |
| Mesh normals, UVs/materials, textures and LODs | Readable resources, tools, shops and buildings |
| Rig/skin compatibility and clipping in test clips | Clothing and visual customization satisfaction |
| Collider/navmesh suitability, doors/steps, interaction anchors | Walkability, interaction clarity, immersion |
| State variants match authorized resource/building condition | Visible growth, depletion, repair and regeneration clarity |
| Representative crowded scene performance, memory/material counts | Perceived performance and routine visual bugs |
| Asset/license/provenance recorded, export/source version traceable | General aesthetic/variety feedback |

### Animation acceptance

| Developer-owned technical checks | Community gameplay/visual checks |
|---|---|
| Retargeting, import scale, rig/avatar correctness, root motion | Natural movement and occupation immersion |
| Locomotion and model/capsule synchronization | Responsive movement and transitions |
| Contact anchors, hand/prop alignment, clothing clipping | Interaction clarity and visual polish |
| No vertical lift or uncontrolled displacement on death | Combat feedback and readability |
| Footstep/audio receivers and event deduplication | Sound/animation consistency |
| Interrupted/rejected work, combat or paired interactions return to valid state | Repetition fatigue, pacing and accessibility |
| Authoritative hit/yield/transaction exactly once independent of clip delivery | Cooperative interactions and fairness |
| Two-client sync, late join, reconnect, crowd LOD/profile | Perceived multiplayer smoothness and routine bugs |
| Original/licensed sources recorded, version and test evidence | General animation feedback |

### Evidence and release workflow

Developer technical acceptance and community playtesting are independent. Major gameplay changes, compilation, migration, security, transaction integrity, rig/asset imports, scene/navmesh, regression, standalone packaging and performance are developer-owned. Community QA covers routine gameplay, progression, fairness, immersion, clarity, accessibility and observed bugs. Use the [official Player QA Form](https://forms.gle/YpqoURytXAsktKRk6); include build tag, reproduction steps, expected/actual behavior and relevant screenshots/logs.

Asset evidence fields: asset ID, owning A phase, linked phases, wave, source/export version, dimensions/pivot, materials, rig, anchors, collider/LOD, variants, license, Unity import and blockers/status. Clip evidence fields: clip ID, linked phases, source/license, rig/avatar, export version, duration/loop/root motion, prop anchors, contacts/events, transitions, cancellation, Unity and multiplayer evidence, blockers/status.

Release workflow: implement → developer acceptance → standalone verification → versioned community QA → feedback and regression fixes → milestone acceptance. No release is itself proof of successful tests.

## 12. Open design dependencies and immediate next work

Detailed family/age/heir eligibility, population and migration, unified economy and calendar, education and proficiency, world geography, dynamic events, combat/warfare refinement and multiplayer configuration still require specification. Preserve already approved survival (SCLS), resource replenishment, dynasty death rule, authority and military targets. Do not duplicate approved registers or assume unconfirmed combat/physical UI proposals. Resolve currency denominations, exact officer inclusion, active crowd limits, resource/calendar ordering, starting supplies/prices/wages, live rig/grid/asset conventions and network defaults before implementing dependent features.

- [ ] Verify project recovery, backups, scene/navigation and accepted baseline; reconcile existing source, asset and clip inventories.
- [ ] Install and accept KJ-03 only after recovery; finish KJ-04–08.
- [ ] Audit MRA-01 and establish dependency-safe shared foundations.
- [ ] Deliver and accept homeless commoner playable slice before larger career expansion.
- [ ] Align each future Unity milestone with reusable Blender and animation deliverables and distinct QA records.
- [ ] Confirm v1.0 scope, dependencies, deferred features and final release gates with the developer.
- [ ] Continue public QA feedback; update documentation only with approval.

## 13. Source and publication record

This roadmap reconciles the three supplied December 25, 2026 planning documents: `CrownAndCopper_Consolidated_Master_Roadmap(1).md`, `CrownAndCopper_Integrated_Blender_Master_Roadmap(1).md`, and `CrownAndCopper_Integrated_Animation_Roadmap(1).md`. The consolidated coding source supplies exact career phase titles and scopes; Blender and Animation supply grouped delivery mappings and integration contracts. The newer explicit approved rules and canonical registers supersede earlier conflicting summaries; the original documents remain unchanged. Detailed internal source-code audit, local recovery paths and archive metadata remain in the original internal planning file rather than this public roadmap; recovery remains a prerequisite. The release scope and version/production alignment are proposed planning decisions, not new approvals. No fresh Unity/Blender/animation audit or acceptance was performed. Developer approved this consolidated roadmap for publication; the proposed release scope remains conditional on demonstrated feasibility and final release acceptance.

**Your fortune. Your choices. Your legacy.**

> **You are born a commoner. What you become is entirely your decision.**

— The Commoner's Legacy Development
