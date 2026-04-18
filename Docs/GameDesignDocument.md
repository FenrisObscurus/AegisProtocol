# AEGIS PROTOCOL
## Global Defense Initiative: Threat Containment Division
### Game Design Document — Version 1.2

---

> **Classification:** Internal Development Use Only
> **Engine:** Unity 6 LTS | **Version Control:** GitHub (solo) | **Coding Agent:** Claude Code + Visual Studio
> **Genre:** Turn-Based Tactical Strategy | **Platform:** PC (Windows / macOS / Linux)

---

## Table of Contents

1. [Game Overview](#1-game-overview)
2. [Core Gameplay Loop](#2-core-gameplay-loop)
3. [Setting & Narrative](#3-setting--narrative)
4. [Tactical Combat System](#4-tactical-combat-system)
5. [Soldier Classes & Abilities](#5-soldier-classes--abilities)
6. [Equipment Management](#6-equipment-management)
7. [Research & Progression](#7-research--progression)
8. [Base Management — GDI Command Center](#8-base-management--gdi-command-center)
9. [Mission Design](#9-mission-design)
10. [Technical Architecture](#10-technical-architecture)
11. [User Interface & Experience](#11-user-interface--experience)
12. [Campaign Structure](#12-campaign-structure)
13. [Development Roadmap](#13-development-roadmap)
14. [Appendix A: Glossary](#appendix-a-glossary)
15. [Appendix B: References & Inspirations](#appendix-b-references--inspirations)

---

## 1. Game Overview

Aegis Protocol is a single-player turn-based tactical strategy game set in a near-future world where superhuman mutation is not a gift — it is a curse. The Catalyst Mutation causes progressive neurological degradation in nearly all who carry it, producing violent, unstable, and increasingly dangerous individuals who pose an existential threat to civilization. The Global Defense Initiative (GDI), a clandestine paramilitary organization, exists to intercept these threats before they spiral beyond containment.

The player commands GDI operations from a hidden base, deploying squads to neutralize — or capture — enhanced individuals. Captured subjects can be studied to unlock new technologies, and in rare cases, may be stabilized and recruited as GDI assets. But every captured villain is a liability: they can escape, turn, or die on the table.

> **Core Fantasy:** Methodically hunting, outmaneuvering, and exploiting the world's most dangerous super-powered individuals — using squad tactics, technology, and the villains themselves as your greatest resource.

> **Differentiator:** Villains are not just obstacles — they are *assets*. Capturing and studying them yields research breakthroughs unavailable by any other means. But housing them is a ticking clock.

---

## 2. Core Gameplay Loop

The gameplay is structured as a repeating macro-loop with distinct phases. Each loop represents one GDI operation cycle — from threat intelligence to post-mission analysis.

| Phase | Location | Primary Activity | Key Decision |
|---|---|---|---|
| 1. Threat Watch | GDI Command Center | Monitor global threat map; prioritize missions | Which mission to accept; what to ignore |
| 2. Squad Selection | Barracks | Choose up to 6 soldiers from the roster | Class composition and risk tolerance |
| 3. Equipment Loadout | Armory | Assign weapons, armor, and gadgets per soldier | Resource allocation and tactical role |
| 4. Deployment | Dropship | Launch the mission; receive briefing | Entry point selection |
| 5. Tactical Combat | Turn-Based Grid Map | Fight through the villain operation in grid combat | Movement, abilities, cover, objectives |
| 6. Extraction | Exfil Zone | Recover soldiers, loot, and any captured subjects | Risk vs. reward on loot collection |
| 7. Debrief | GDI Command Center | Review casualties, XP, materials, and captures | Decide what to do with captured villains |
| 8. Villain Management | Containment Wing | Study, recruit, or secure captured subjects | Risk tolerance for housing dangerous assets |
| 9. Research & Build | Research Lab / Workshop | Spend materials to unlock tech and craft gear | Research priority queue |
| 10. Threat Escalation | Global Map | Villain influence grows if ignored; new threats emerge | Panic management |

### 2.1 Loop Tension Mechanisms

- **Villain Influence** — Each active villain has an Influence meter that rises over time. At certain thresholds they enact global effects: disabling research nodes, triggering panic in regions, or unleashing attacks on civilian infrastructure.
- **Soldier Permadeath** — Soldiers killed in action are permanently lost. Their equipment may be recovered or destroyed.
- **Resource Scarcity** — Exotic materials are finite and mission-specific. Poor mission performance means fewer upgrades.
- **Captured Villain Risk** — Every villain held in the Containment Wing has an Escape Rating that grows over time. A breakout can devastate the base. Recruiting a villain introduces the risk of in-mission betrayal.
- **Escalating Villain Power** — Villains grow stronger the longer they are ignored, gaining new abilities or deploying lieutenant sub-bosses in subsequent missions.

---

## 3. Setting & Narrative

### 3.1 World Context

The year is 2031. The Catalyst Mutation — a poorly understood genetic phenomenon first identified in 2018 — has emerged in roughly 0.3% of the global population. Initial public optimism gave way to horror within a decade: in the vast majority of carriers, the mutation does not grant power without cost. It progressively degrades the prefrontal cortex and limbic system, producing a documented pattern of impulse dysregulation, paranoid ideation, and escalating violence. Enhanced individuals — called **Catalysts** in clinical literature, and far worse names in the press — are not villains by choice. Most are victims of biology they cannot control.

A small number of Catalysts resist the neurological decline. The mechanism is unknown. These individuals — stable, often powerful — live in hiding. GDI intelligence estimates fewer than 200 stable Catalysts exist worldwide. They do not come forward. They have watched what happens to those who do.

International governments, unable to agree on a regulatory framework and unwilling to admit the scale of the problem publicly, have quietly funded the GDI — a black-budget paramilitary intelligence organization operating outside of any national jurisdiction. The GDI answers to a small allied council and reports to no one else.

The player assumes the role of the GDI Director — codename: **SHEPHERD** — responsible for all strategic and tactical decisions. SHEPHERD is one of the few people on Earth who knows the full scope of what is happening.

### 3.2 The Villain Tier System

Villains are organized into four threat tiers. The player progresses through tiers as the campaign advances. Higher-tier villains require advanced research to counter effectively. The tier system reflects not just raw power but *scope of harm*.

| Tier | Designation | Power Profile | Behavioral Pattern |
|---|---|---|---|
| I | Insurgent | Street-level powers: enhanced strength, minor telekinesis, low-level pyrokinesis, accelerated healing | Local-scale chaos — bank heists, prison breaks, terrorizing neighborhoods, extortion rings. Often acting on paranoid impulses rather than organized agenda. |
| II | Operative | Dangerous combat powers: flight, energy projection, advanced tech augmentation, elemental manipulation | Targeted high-value operations — breaking into nuclear facilities to absorb radiation, seizing military hardware, building personal power bases. Still acting somewhat alone. |
| III | Warlord | Reality-threatening powers: matter manipulation, temporal distortion, mind control, large-scale destruction | Leads or founded an organized villain faction. Commands dozens of lower-tier Catalysts. Destabilizes entire regions. Has an ideology or empire-building agenda. |
| IV | Apex | World-ending potential: energy absorption at planetary scale, city-scale destruction, dimensional breach, near-invulnerability | Singular catastrophic threat. Capable of ending civilization through direct action or cascading global crises. Rare — fewer than five confirmed worldwide. |

### 3.3 Antagonist Organizations by Tier

#### Tier I — Insurgent Operations

These are not centrally organized. They are opportunistic or impulse-driven operations by unstable Catalysts, sometimes loosely affiliated.

- **The Ruin Boys** — A street gang in Detroit whose leader, **FRACTURE**, can shatter any solid material with a touch. They've graduated from robberies to hostage-taking and are beginning to attract followers who want protection from a world that fears them. *Pattern: bank heists, protection rackets, escalating violence.*
- **The Breakout** — A charismatic Catalyst named **TORQUE** who can bend metal with his mind organized a mass prison break, freeing dozens of incarcerated Catalysts and "normals" alike. He sees himself as a revolutionary. The freed prisoners are scattered and dangerous. *Pattern: infrastructure sabotage, recruiting the desperate.*
- **BLISTER** — A solo Catalyst, no organization, no agenda. A former schoolteacher whose thermal absorption power is burning out her mind. She's torching city blocks in a pattern GDI hasn't decoded yet. *Pattern: unpredictable local terror, no demands.*
- **Pyrewatch Collective** — A small cult that has formed around a Catalyst called **THE HERALD**, who generates electromagnetic pulses. His followers believe the mutation is divine punishment and are targeting hospitals. *Pattern: ideological terror, escalating targets.*

#### Tier II — Operative Threats

Operatives have a goal. They are dangerous, focused, and often self-aware enough to plan.

- **RADIANCE** — A Catalyst who can absorb and re-emit ionizing radiation at lethal intensity. She infiltrated and nearly melted down a nuclear facility in Ukraine to amplify her power. Currently at large with output levels that can irradiate a city block. *Pattern: high-value facility infiltration, power acquisition.*
- **IRON COVENANT** — A mercenary cell of tech-augmented Catalysts led by **BULWARK**, whose power grants near-impenetrable personal force fields. They steal weapons tech and sell to the highest bidder. *Pattern: military hardware theft, corporate espionage, mercenary contracts.*
- **THE SHEPHERD PROTOCOL** *(irony intentional)* — An anonymous Operative who has been systematically eliminating GDI informants. Someone knows more about GDI's operations than they should. *Pattern: surgical assassinations, intelligence warfare.*
- **SURGE** — A young man whose bioelectrical power has been amplified by self-modification surgery he performed on himself. He's building a following online, livestreaming vigilante attacks that are growing more lethal. *Pattern: chaotic public displays, cult-of-personality violence.*

#### Tier III — Warlord Organizations

These are the organized threats — structured, territorial, and ideologically driven.

- **THE ASCENDANT** — An ideological movement founded on the belief that stable Catalysts are the next stage of human evolution and that neurological degradation is a lie propagated by governments to justify persecution. Led by **SERAPH**, who can fly and project devastating plasma blasts, The Ascendant recruits Tier I and II Catalysts, offering them belonging and purpose. Many members are genuinely suffering and genuinely dangerous. *Scale: operates across three continents; has begun seizing territory.*
- **THE LIZARD LEAGUE** *(working title: CHIMERA COLLECTIVE)* — A structured paramilitary organization of genetically-engineered Catalysts, their mutations deliberately enhanced through illegal biological modification. No ideology — pure mercenary hierarchy. Their Warlord, **CHIMERA**, has the power to copy any Catalyst ability she touches. *Scale: operates as a global private military contractor for the worst clients on Earth.*
- **DOMINION** — A criminal empire built by **OVERLORD**, a Catalyst whose telepathic power has been used to psychically enslave dozens of mid-tier Catalysts into a loyal army. They control narcotics, weapons, and now governments in two failing states. *Scale: regional destabilization; controls significant economic infrastructure.*
- **ZERO HOUR** — An apocalyptic organization that has concluded humanity cannot survive the Catalyst phenomenon and is working to accelerate collapse before a worse outcome. Led by the enigmatic **THE ARCHITECT**, whose power involves seeing probability threads. They believe they are saving the world from something worse. *Scale: international cell structure; unknown full membership.*

#### Tier IV — Apex Threats

Apex threats are campaign-defining. There are few, and each is a unique crisis.

- **NULLIFIER** *(Campaign Primary Antagonist)* — Leader of SYNDICATE ZERO, a corporate-backed coalition that has decided to privatize what remains of world governance after the Catalyst crisis collapses existing institutions. NULLIFIER's power neutralizes all technology — electronics, weapons systems, and eventually biological neural function — within an expanding radius. He is methodical, patient, and genuinely intelligent. He believes he is building something, not destroying it. *Scope: global destabilization through technology denial; has a plan that has been running for seven years.*
- **THE MONUMENT** — A Catalyst whose power is effectively Superman-level physical enhancement: flight, near-invulnerability, strength sufficient to crack tectonic plates. The tragedy is that the neurological degradation is nearly complete. What remains is a god-level engine of destruction with only fragments of a person inside. *Scope: direct physical threat to major cities; no negotiation possible.*

---

## 4. Tactical Combat System

### 4.1 Grid & Map Architecture

All combat takes place on tile-based maps rendered in Unity. Maps are generated from modular tile sets and hand-authored encounter zones to ensure tactical variety while maintaining performance.

| Specification | Detail |
|---|---|
| Tile Size | 2m × 2m world units per tile (Unity: 2 × 2 units) |
| Map Size | 32×32 tiles (small) to 64×64 tiles (large operations). Super-powered combatants need room — maps prioritize open corridors, flanking routes, and vertical space. |
| Elevation | 3 height levels: Ground, Mid (4m), High (8m). Elevation grants Hit Bonus and wider vision arc. |
| Cover Types | Half Cover (+20 Defense), Full Cover (+40 Defense), Exposed (no bonus) |
| Vision | Fog of War; soldiers have individual sight cones. Flanking removes cover bonuses. |
| Destructibility | Select cover tiles can be destroyed by explosives or high-powered attacks. Villain powers frequently destroy cover. |
| Open Zones | Large open tiles (4×4 and 8×8 clear areas) are built into every map to accommodate villain power use and encourage mobile play rather than turtling. |

### 4.2 Turn Structure

Combat follows a strict alternating turn order: Player Phase → Enemy Phase. Within the Player Phase, soldiers may be activated in any order. Each soldier has two Action Points (AP) per turn.

| Action | AP Cost | Description | Notes |
|---|---|---|---|
| Move | 1 AP | Move up to full movement range | Can move and still act |
| Shoot | 1 AP | Fire primary weapon at target | Ends turn if used after moving (some classes differ) |
| Overwatch | 1 AP | Enter reaction fire state | Fires automatically if enemy moves into sight line |
| Ability | 1–2 AP | Use class-specific skill | Costs vary; see Class Abilities section |
| Use Item | 1 AP | Use grenade, medkit, or gadget | Items have limited charges per mission |
| Interact | 1 AP | Hack terminal, extract intel, arm explosive | Objective-specific actions |
| Hunker Down | 1 AP | Gain +20 Defense, cannot react | Ends turn, defensive stance |
| Subdue | 2 AP | Non-lethal takedown attempt on adjacent downed target | Initiates Capture sequence; see Section 7.3 |

### 4.3 Hit Calculation

Combat uses a percentage-based hit system. All calculations are resolved in local game logic and displayed to the player — no hidden rolls.

> **Base Hit Chance** = Weapon Accuracy + Soldier Aim Stat − Target Defense − Range Penalty − Cover Bonus

> **Critical Hit Chance** = Base Crit Stat + Flanking Bonus (15%) + High Ground Bonus (10%) − Target Crit Defense

| Modifier | Effect | Condition | Stackable? |
|---|---|---|---|
| Flanking | +30 Hit, +15 Crit, removes cover | Target has no cover toward attacker's angle | With elevation |
| High Ground | +10 Hit, +10 Crit | Attacker is at higher elevation tier | Yes |
| Point Blank | +15 Hit | Attacker adjacent to target | Yes |
| Long Range | −10 to −30 Hit | Beyond weapon's optimal range band | Scales with distance |
| Suppressed | −20 Hit for target's actions | Target was suppressed this turn | No |
| Villain Aura | Variable | Villain power may modify hit/defense in radius | Unique per villain |

### 4.4 Villain Combat Mechanics

Villains are boss-level encounters with unique mechanics. Each villain has three phases based on HP thresholds:

- **Phase 1 (Full Health):** Standard power loadout. Villain uses powers on cooldown and commands minion units.
- **Phase 2 (Below 50% HP):** Villain becomes erratic. Powers trigger more frequently. An Enrage ability may activate, granting temporary buffs. Destructible cover destruction accelerates.
- **Phase 3 (Below 25% HP):** Villain attempts their **Desperate Gambit** — a powerful final ability unique to their power set. Can be interrupted via Overwatch or Suppress. At this threshold, the **Subdue** option becomes available if the player wants to capture rather than kill.

Villains cannot be permanently killed in most missions — the default outcome is Incapacitation, Capture, or Driving Off. Lethal neutralization is available but forfeits all research and recruitment value.

---

## 5. Soldier Classes & Abilities

GDI fields six soldier classes. All soldiers begin as **Recruits** using the default loadout before specializing. Soldiers gain experience and advance through three tiers: Recruit → Operative → Elite. Each tier unlocks abilities from a branching skill tree.

### 5.1 Class Roster

| Class | Role | Signature Ability | Preferred Equipment |
|---|---|---|---|
| **RECRUIT** *(default — no class)* | Generalist infantry; every soldier starts here | **Suppressive Fire** — fire a burst that pins the target, imposing −20 aim and preventing Overwatch until their next turn | Assault Rifle, Pistol, Standard Body Armor + Helmet |
| **EXO-SKELETON** | Powered-armor specialist; replaces Ranger | *See branching paths below* | Exo-Frame Chassis (class-specific armor), Melee Blade or Heavy Plating |
| **SHARPSHOOTER** | Long-range precision | **Serial** — a kill grants a bonus action; no aim penalty at any range | Sniper Rifle, Pistol, Light Armor |
| **SPECIALIST** | Field support & drone operations | **Combat Protocol** — remotely disable or take control of enemy systems via Gremlin Drone | Assault Rifle, Gremlin Drone, Medium Armor |
| **GRENADIER** | Area denial & demolition | **Suppression** — pin a target in place, denying actions for 1 turn | Grenade Launcher, Machine Gun, Heavy Armor |
| **PSIONIC** | Crowd control & power countermeasures | **Null Field** — suppress villain power auras in a radius for 2 turns | Psi-Amp, SMG, Psionic Armor |

**Recruit note:** The Recruit class is the starting state for every new soldier. It has no unlock requirements and no equipment restrictions. Specialization into one of the five advanced classes happens at the first promotion (end of Recruit tier). The Assault Rifle + Standard Body Armor loadout remains available to any class as a fallback.

### 5.2 Exo-Skeleton Class Detail

The Exo-Skeleton replaces the previous Ranger class. It is a powered-armor chassis that can be configured in two radically different directions at Operative rank, making it the most flexible — and visually distinct — class in the roster.

The Exo-Frame is a GDI-engineered full-body exoskeleton. At Recruit tier it provides moderate protection and enhanced melee capability. At Operative rank, the chassis is reconfigured into one of two variants:

**Path A — RAZORFRAME (Speed / Blades)**
The armor is stripped to its lightweight lattice. Servo-assisted blade arms replace the heavy plating. The Razorframe trades defense for terrifying mobility and close-quarters lethality.

- Signature: **Bladestorm** — counter-attack every adjacent enemy that moves on their turn. No AP cost.
- **Sprint** — double movement range, no action penalty. Replaces standard move once per turn.
- **Execution** — instantly kill a downed enemy; no AP cost if adjacent.
- Elite: **Phantom Step** — teleport up to 6 tiles once per mission after a kill.

**Path B — IRONWALL (Brute / Tank)**
The chassis is reinforced with additional plating and a hydraulic impact system. Slower, heavier, nearly immovable. Designed to absorb punishment that would kill anyone else.

- Signature: **Bulwark** — enter a stance that absorbs the next 3 incoming attacks at −50% damage. Costs 1 AP; lasts until the Ironwall's next turn.
- **Charge** — move up to 4 tiles in a straight line and deal knockback + damage to the first enemy hit. 1 AP.
- **Taunt** — force all enemies within 6 tiles to target the Ironwall on their next attack action.
- Elite: **Unstoppable** — once per mission, survive a lethal hit at 1 HP. Immediately recover 8 HP.

### 5.3 Skill Tree Structure

Each class has two skill branches diverging at Tier 2 (Operative rank). Players choose one path per promotion.

**Example: Exo-Skeleton Skill Tree**

| Tier | Abilities |
|---|---|
| Recruit | Power Strike (melee, 1 AP, bonus damage), Hardened (+5 Defense while adjacent to an enemy), Reactive Armor (50% chance to negate critical hits) |
| Operative — Razorframe Path | Bladestorm, Sprint, Execution; Light Exo-Frame equipped (−HP, +Mobility) |
| Operative — Ironwall Path | Bulwark, Charge, Taunt; Heavy Exo-Frame equipped (+HP, −Mobility) |
| Elite — Universal | Overdrive (gain 1 extra AP once per mission), Exo-Adaptability (switch between Razorframe and Ironwall mode once per mission at 2 AP cost), Adrenaline Surge (gain +10 aim and +2 mobility for 2 turns after taking damage) |

### 5.4 Soldier Attributes

| Attribute | Description | Scales With | Affected By |
|---|---|---|---|
| Aim | Base hit chance for all attacks | Rank promotion | Wounds, trauma debuffs |
| HP | Hit points; at 0 soldier is downed | Armor and rank | Wounds reduce max HP |
| Mobility | Tiles moved per action | Class baseline + gear | Encumbrance from heavy armor |
| Defense | Reduces enemy hit chance | Armor + cover | Flanking removes cover bonus |
| Will | Resistance to villain mind effects | Rank + psionic training | Psionic villain powers |

---

## 6. Equipment Management

### 6.1 Equipment Slots

Each soldier has six equipment slots: Primary Weapon, Secondary Weapon, Armor, Utility Item 1, Utility Item 2, and Augment (unlocked at Elite rank). Equipment must be crafted or recovered before it can be equipped.

### 6.2 Weapons

| Weapon | Class | Damage | Range | Special Property |
|---|---|---|---|---|
| Assault Rifle | All (Recruit default) / Specialist | 4–6 | Medium | Reliable — no aim penalty at medium range |
| Exo-Blade (Light) | Exo-Skeleton (Razorframe) | 7–10 | Melee | Bladestorm-compatible; returns blood on kill (visual) |
| Exo-Fists (Heavy) | Exo-Skeleton (Ironwall) | 9–13 | Melee | Knockback on hit; destroys half-cover on charge |
| Sniper Rifle | Sharpshooter | 8–12 | Long | Death From Above — +25 aim from elevation |
| Grenade Launcher | Grenadier | 6–8 AoE | Medium | Destroy Cover — removes destructible cover tiles |
| Machine Gun | Grenadier | 3–5 (×3) | Medium | Suppressive Fire — suppresses entire area |
| Psi-Amp | Psionic | 2–4 + effects | Medium | Amplify — increases psionic ability range and damage |
| SMG | Psionic / Secondary | 3–5 | Short-Med | Lightweight — no mobility penalty |
| Pistol | All (Secondary) | 2–4 | Short | Always Ready — free action shot once per turn |

### 6.3 Armor Tiers

All armor types exist at each tier, maintaining class balance. Higher tiers require rarer materials.

| Tier | Name (Light / Medium / Heavy) | HP Bonus | Defense Bonus | Special |
|---|---|---|---|---|
| 1 — Base | Tactical Vest / Combat Suit / Powered Frame | +0/+4/+8 | +0/+5/+10 | No specials; baseline equipment |
| 2 — Enhanced | Nano-Weave / Exo-Suit / Shield Frame | +4/+8/+14 | +5/+10/+15 | Nano-Weave: Dodge 15%. Shield: Grapple Hook utility. |
| 3 — Advanced | Ghost Suit / Warden Armor / Titan Plate | +6/+10/+18 | +10/+15/+20 | Ghost: Stealth ability. Titan: Immune to knockback. |
| 4 — Apex | Wraith Suit / Aegis Armor / Juggernaut Frame | +10/+15/+24 | +15/+20/+25 | Wraith: Phase Step (teleport 4 tiles). Juggernaut: AoE damage on charge. |

### 6.4 Utility Items & Gadgets

- **Frag Grenade** — Area damage; destroys half-cover. 2 charges.
- **Flashbang** — Disorients enemies in radius; removes Overwatch, −30 aim for 1 turn.
- **Med-Kit** — Heals 4 HP or stabilizes a bleeding-out soldier. 2 charges.
- **Null Grenade** — Suppresses villain power auras for 1 turn in radius. Requires Tier 2 research.
- **Smoke Canister** — Grants Full Cover to all friendlies in area for 1 turn.
- **EMP Charge** — Disables villain tech augmentations; destroys robotic minions. Requires Tier 3 research.
- **Grappling Hook** — Specialist/Sharpshooter — instant elevation change; no AP cost for movement following.
- **Mimic Beacon** — Draws all enemy fire for 1 turn; disposable drone decoy.
- **Subdue Kit** — Required for non-lethal capture attempts. Injector dart + restraint system. 1 use per mission.

---

## 7. Research & Progression

### 7.1 Research Overview

The GDI Research Lab is the engine of long-term progression. Research projects consume Materials gathered from missions and take in-game time (days) to complete. Only one project can be active at a time, forcing prioritization.

Research is divided into five trees: Weapons Technology, Defensive Systems, Psionic Countermeasures, Villain Intel, and **Catalyst Biology** (unlocked by first capture).

### 7.2 Materials System

Materials are scarce. They cannot be purchased or stockpiled infinitely — they degrade, expire, or are consumed by the Containment Wing's active prisoners.

| Material | Source | Primary Use | Rarity |
|---|---|---|---|
| Null Matter | Tier I–II villain defeats; mission loot caches | Tier 1–2 weapons, basic armor upgrades | Common |
| Siphon Core | Extracted from Tier II+ villains; power conduits | Enhanced weapons, Null Grenades, Psionic gear | Uncommon |
| Kinetic Residue | Villain Phase 3 defeat; high-priority missions | Apex armor, Tier 3–4 weapons, advanced augments | Rare |
| Neural Fragment | Mind-control villain defeats; psionic missions | Psionic ability upgrades, Will-boosting augments | Rare |
| Apex Shard | Tier IV villain encounters only | Wraith/Juggernaut armor, ultimate weapon mods | Legendary |
| **Live Specimen** | **Captured villain held in Containment Wing** | **Catalyst Biology research; recruitment candidate pool** | **Variable — actively managed** |

### 7.3 Captured Villain System

Captured villains are the highest-risk, highest-reward resource in the game. They are housed in the Containment Wing and managed as active assets.

#### Capture Process

1. During combat, a villain must be reduced to **Phase 3** (below 25% HP).
2. A soldier adjacent to the downed villain uses **Subdue** (2 AP, requires Subdue Kit in loadout).
3. A contested **Will check** occurs: soldier's Will vs. villain's Resistance. Failure means the villain recovers and re-enters Phase 2.
4. On success, the villain is incapacitated and extracted with the squad.

#### Containment Management

Each captured villain held in the Containment Wing generates ongoing risk and opportunity:

| Status | Effect | Player Action |
|---|---|---|
| **Sedated** | Safe; no escape risk. Yields basic biological data passively. Research benefit: slow. | Default state post-capture. |
| **Studied (Active)** | Research team interacts directly. Yields full research benefit. Escape Risk: **Medium** — active consciousness. | Player toggle; requires Medical Bay upgrade. |
| **Stabilized** | GDI medical team attempts neurological treatment. Long duration, high resource cost. Can reduce Escape Risk. | Requires Tier 3 Catalyst Biology research. |
| **Recruited** | Villain joins GDI as a deployable operative. Combat power is significant. | Requires successful Stabilization + loyalty check. See Section 7.4. |
| **Escaped** | Villain breaks out. Can trigger base assault mission or permanently flees. Escape Risk escalates over time. | Emergency response — lockdown available to delay. |
| **Deceased** | Villain dies in containment (injury, failed stabilization, or deliberate). Yields final autopsy materials. | Deliberate execution is an option with morale consequences. |

#### Escape Risk

Every villain in containment has an **Escape Rating** that increases by default each day. Factors that increase it: active study sessions, time in captivity, high-power villains, insufficient containment upgrades. Factors that reduce it: sedation, containment upgrades, stabilization progress.

If Escape Rating reaches 100%, an **Emergency: Breakout** event triggers. The player must either lockdown the base (delays escape 3 days, high resource cost) or respond with a base-defense tactical mission.

### 7.4 Villain Recruitment

Recruited villains are the most powerful assets in the game — and the most dangerous.

- A recruited villain occupies a **Specialist Operative** slot distinct from the regular soldier roster.
- They bring their full Catalyst power set into missions. A recruited RADIANCE can irradiate an entire tile zone. TORQUE can tear apart cover across the map.
- **Loyalty** is tracked per recruited villain. It decreases if: they witness GDI moral transgressions, their former allies are killed without their input, or they are benched for too long.
- At **Low Loyalty**, there is a % chance per mission of a **Betrayal Event** — the operative turns hostile mid-mission.
- Recruited villains cannot die of permadeath in the traditional sense — if reduced to 0 HP, they defect rather than die, returning to the villain roster as an **Active Threat** with a personal vendetta against GDI.

### 7.5 Research Trees (Summary)

**Weapons Technology**
1. Ballistic Upgrade — +1 damage all ballistic weapons. Cost: 10 Null Matter, 5 days.
2. Magnetic Weaponry — Tier 2 weapons unlock. Cost: 20 Null Matter, 4 Siphon Core, 10 days.
3. Advanced Optics — Aim +8 all soldiers. Cost: 12 Siphon Core, 8 days.
4. Beam Weaponry — Tier 3 weapons unlock. Cost: 10 Kinetic Residue, 8 Siphon Core, 14 days.
5. Resonance Weapons — Tier 4 weapons unlock; bonus damage to villain armor. Cost: 6 Apex Shard, 20 Kinetic Residue, 21 days.

**Villain Intel**
- *Power Analysis* — Identifies villain abilities and phase triggers. Unlocks cooldown visibility in combat.
- *Exploit Mapping* — Reveals villain weaknesses. Specific damage types deal bonus damage.
- *Tactical Profile* — Unlocks special pre-mission objectives that weaken the villain before direct confrontation.
- *Countermeasure Development* — Crafts a mission-specific device that neutralizes the villain's signature power for 3 turns.

**Catalyst Biology** *(Requires first capture)*
- *Neurological Survey* — Basic brain degradation mapping. Unlocks Sedated study yield. Enables Containment Wing upgrades.
- *Power Source Isolation* — Identifies the biological mechanism of a specific captured villain's power. Yields power-specific countermeasures.
- *Stabilization Protocol* — Experimental neurological treatment. Unlocks Stabilized containment status. Long research time, rare materials.
- *Integration Program* — Allows a stabilized villain to be offered GDI operative status. Unlocks recruitment mechanic.
- *Catalyst Augmentation* — Apply Catalyst biological adaptations to GDI soldiers (minor passive bonuses). Significant ethical weight — morale effects.

---

## 8. Base Management — GDI Command Center

### 8.1 Base Facilities

The GDI Command Center is navigated as a 3D environment. The player's camera orbits a stylized cross-section view of the base. Clicking a facility zooms into its management screen.

| Facility | Function | Upgrade Effect | Unlock Condition |
|---|---|---|---|
| Command Bridge | Global map monitoring; mission selection | Tier 2: +1 Intel/day; Tier 3: early villain movement warnings | Always available |
| Barracks | Soldier roster management; training | Tier 2: +2 soldier slots; Tier 3: monthly bonus XP training | Always available |
| Armory | Equipment crafting and loadout assignment | Tier 2: Bulk crafting (2 items simultaneously); Tier 3: Reduced material costs | Always available |
| Research Lab | Research project queue | Tier 2: −20% research time; Tier 3: Two projects simultaneously | Always available |
| Workshop | Craft consumables and augments | Tier 2: Recover partial materials from lost soldier gear; Tier 3: Prototype items | Research: Basic Workshop |
| Medical Bay | Heal wounded soldiers; manage trauma | Tier 2: −25% recovery time; Tier 3: Stabilize critically wounded soldiers | Always available |
| **Containment Wing** | **House, study, and manage captured villains** | **Tier 2: Reduces Escape Risk generation rate; Tier 3: Enables Stabilization Protocol** | **First successful capture** |
| Psionic Lab | Train soldiers in psionic resistance; unlock Psionic class | Tier 2: Psionic training; Tier 3: Advanced psionic abilities | Recover Neural Fragment |
| Intel Hub | Gather intel on villain movements; unlock bonus missions | Tier 2: Two intel missions tracked simultaneously; Tier 3: Villain Exploit research | Complete 5 missions |

### 8.2 Soldier Management

- Soldiers wounded in missions enter the Medical Bay for recovery time (1–10 days depending on injury severity).
- Soldiers who bleed out and are not stabilized on the battlefield are lost permanently.
- New recruits arrive at Recruit rank with randomly generated stats and a name/appearance. Players can customize callsigns.
- Soldiers can be dismissed to free roster slots; their equipment is returned to the Armory.
- Special named veterans may appear as recruitment opportunities from successful missions — higher baseline stats but may carry personal traits (positive or negative).
- **Recruited Villain Operatives** are managed separately from the standard soldier roster. They appear in the Containment Wing interface post-recruitment and are assigned missions from there.

### 8.3 Global Threat Map

Between missions, the global map displays active villain operations. Each villain's Influence meter is visible.

| Influence Level | Threshold | Global Effect | Recovery Method |
|---|---|---|---|
| Contained | 0–25% | No effect | Maintain pressure |
| Active | 26–50% | One GDI facility disrupted for 3 days | Complete any mission against this villain |
| Dominant | 51–75% | Research time +20%; recruit availability −1 | Defeat the villain's lieutenant mission |
| Critical | 76–99% | Villain gains new combat ability; panic spreads globally | Direct confrontation mission required |
| Apex Event | 100% | Villain enacts catastrophic global action; permanent map change | Emergency response mission; failure = campaign loss condition |

---

## 9. Mission Design

### 9.1 Mission Types

| Mission Type | Objective | Reward | Villain Present? |
|---|---|---|---|
| Intercept | Eliminate all enemies or reach extraction | Null Matter, Siphon Core | No — lieutenant-led |
| Sabotage | Destroy villain infrastructure objective | Kinetic Residue, intel data | No — heavy defenses |
| Rescue | Extract captive civilians or GDI agents | Bonus recruits, credits, GDI reputation | Possible — ambush risk |
| Intel Raid | Hack target terminal and extract | Villain Intel data; research unlocks | No — time pressure |
| Villain Confrontation | Incapacitate, capture, or drive off the target villain | Major materials; villain specimen if captured | YES — boss encounter |
| Containment Breach | Recapture or neutralize an escaped villain | Restore stability; prevent global consequences | YES — free and dangerous |
| Apex Event Response | Stop the villain's catastrophic act | Prevent global map consequence; Apex Shards | YES — full power villain |
| Side Operation | Optional bonus objectives on standard maps | Credits, rare equipment drops | No |

### 9.2 Mission Structure

All missions share a consistent three-phase flow:

1. **Infiltration Phase** — Optional stealth segment. Soldiers in Concealment can reposition before triggering combat. Breaking concealment begins Alert state.
2. **Combat Phase** — Primary engagement. Turn-based grid combat until all enemies are defeated or objectives are completed. Villain arrives at a scripted trigger point in confrontation missions.
3. **Extraction Phase** — Once objectives are complete, the Exfil Zone activates. Soldiers must reach the zone within 4 turns. Lingering soldiers face escalating reinforcement waves but can collect additional loot or complete secondary objectives.

### 9.3 Map Tile Sets

- **Urban Sprawl** — City streets, rooftops, parking structures. Dense cover, vertical play. Scaled for chase/intercept scenarios.
- **Corporate Campus** — Office complexes, server rooms, open plazas. Choke points and hackable systems.
- **Industrial Zone** — Factories, warehouses, container yards. Destructible cover-heavy environments; fire propagation optional.
- **Underground Facility** — Tunnels, laboratories, reactor rooms. Tight corridors offset by large open reactor chambers.
- **Coastal Platform** — Offshore rigs, docks, cargo vessels. Multiple elevation levels; limited natural cover.
- **Wilderness Outpost** — Forest camps, mountain installations. Long sightlines, natural cover, patrol routes.

---

## 10. Technical Architecture

### 10.1 Unity Project Structure

The project will be developed in Unity 6 LTS by a single developer. The following directory structure supports both the modular design requirements of Aegis Protocol and effective collaboration with Claude Code as a coding agent.

```
AegisProtocol/                        # Git repository root
│
├── .claude/                          # Claude Code configuration (tracked in Git)
│   ├── CLAUDE.md                     # Project steering file — Claude reads this every session
│   ├── settings.json                 # Claude Code tool permissions and behavior settings
│   └── commands/                     # Custom slash commands for Claude Code
│       ├── new-scriptable-object.md  # /new-scriptable-object — scaffolds a new SO with schema
│       ├── implement-system.md       # /implement-system — prompts Claude to build a named system
│       └── test-system.md            # /test-system — generates Unity Test Runner tests for a system
│
├── .mcp/                             # MCP server configuration (if used)
│   └── mcp-servers.json              # Defines any MCP tool servers Claude Code can call
│
├── Assets/
│   ├── Scripts/
│   │   ├── Combat/                   # TurnManager, CombatResolver, GridController, PathfindingAgent
│   │   ├── AI/                       # EnemyAI, VillainBrain, ThreatEvaluator, ReinforcementScheduler
│   │   ├── Inventory/                # InventoryManager, LoadoutController, CraftingSystem, ItemDatabase
│   │   ├── Research/                 # ResearchManager, ProjectData, UnlockEventBus
│   │   ├── Containment/              # ContainmentManager, VillainAssetController, LoyaltySystem
│   │   ├── Strategy/                 # StrategicController, VillainController, MissionGenerator, GlobalMap
│   │   ├── UI/                       # All UI controllers, HUD, menus
│   │   ├── Data/                     # ScriptableObject class definitions
│   │   └── Utils/                    # Shared helpers, extensions, constants
│   ├── Prefabs/                      # Soldiers, enemies, tiles, VFX, UI elements
│   ├── Scenes/
│   │   ├── MainMenu.unity
│   │   ├── CommandCenter.unity       # Base hub
│   │   ├── TacticalMap.unity         # Combat
│   │   └── LoadingScreen.unity
│   ├── ScriptableObjects/            # Data asset instances (see 10.3)
│   ├── Art/                          # Characters, Environment, UI, VFX
│   ├── Data/                         # JSON/CSV balancing and localization files
│   └── Tests/                        # Unity Test Runner unit and integration tests
│
├── ProjectSettings/                  # Unity project settings (tracked in Git)
├── Packages/                         # Unity Package Manager manifest
├── .gitignore                        # Standard Unity .gitignore
└── .gitattributes                    # Git LFS tracking rules for binary assets
```

### 10.2 Claude Code Steering File (CLAUDE.md)

`CLAUDE.md` is the most important Claude Code configuration file. It is read automatically at the start of every Claude Code session and acts as persistent project memory — compensating for the fact that Claude has no memory between sessions. It should be kept up to date as the project evolves.

**Recommended contents for `CLAUDE.md`:**

```markdown
# Aegis Protocol — Claude Code Project Steering

## Project Summary
Single-developer turn-based tactical strategy game. Unity 6 LTS, C#, solo GitHub repo.
See GDD for full design specification.

## Architecture Overview
Six core systems: Combat Engine, AI Director, Inventory, Research, Containment, Global Strategy.
Each system is a self-contained module. New code must not create circular dependencies between systems.
Systems communicate via UnlockEventBus (observer pattern) — do not call systems directly across boundaries.

## Code Style
- C# with Unity conventions
- PascalCase for classes and public members
- camelCase with underscore prefix for private fields: _fieldName
- All MonoBehaviours cached in Awake(), never in Update()
- ScriptableObjects for all game data — never hardcode stats

## Active System: [UPDATE THIS EACH SESSION]
Currently working on: ContainmentManager.cs (Section 7.3 of GDD)
Last completed: ResearchManager.cs — tests passing

## Known Issues / Decisions
- GridController uses A* pathfinding (Assets/Scripts/Combat/Pathfinding/)
- VillainBrain uses Unity behavior trees via the NodeCanvas package
- Escape Risk is stored per-villain in ContainmentProfileSO, not in scene state

## Do Not Touch
- Assets/Scripts/Utils/EventBus.cs — finalized, do not refactor
- ProjectSettings/ — do not modify Unity project settings via code
```

### 10.3 Claude Code Custom Commands

Custom slash commands in `.claude/commands/` give Claude Code reusable, project-specific instructions. Each file is a markdown document that Claude reads when the command is invoked.

| Command | File | Purpose |
|---|---|---|
| `/new-scriptable-object` | `new-scriptable-object.md` | Scaffolds a new SO class + asset menu entry + default values matching the GDD schema |
| `/implement-system` | `implement-system.md` | Prompts Claude to build a named system with tests, referencing the relevant GDD section |
| `/test-system` | `test-system.md` | Generates Unity Test Runner tests for a named system based on its public interface |
| `/review-architecture` | `review-architecture.md` | Asks Claude to audit the current system for GDD compliance and suggest refactors |

**Example `implement-system.md`:**
```markdown
Implement the system named in my message.

Steps:
1. Read the relevant GDD section from the project docs.
2. Read any existing interfaces or base classes this system must implement.
3. Write the implementation with XML doc comments on all public members.
4. Write Unity Test Runner tests covering at least the happy path and one edge case.
5. Summarize what was built and flag any GDD ambiguities you encountered.

Code style: see CLAUDE.md.
```

### 10.4 GitHub — Solo Version Control

This project uses GitHub as a single-developer version control system. No branching strategy, CI pipelines, or pull request reviews are required.

| Practice | Detail |
|---|---|
| Repository | Single `main` branch. Commit directly. |
| Commit Frequency | Commit after each meaningful unit of work — a working feature, a passing test, a significant refactor. |
| Commit Messages | `[SYSTEM] Short description` — e.g., `[CONTAINMENT] Escape Risk daily escalation` or `[COMBAT] Fix AP deduction on Overwatch trigger` |
| `.gitignore` | Standard Unity .gitignore. Excludes `Library/`, `Temp/`, `Logs/`, `obj/`, `.vs/` |
| Git LFS | Track binary assets: `*.png`, `*.jpg`, `*.fbx`, `*.wav`, `*.mp3`, `*.unity`, `*.prefab` |
| Backup Commits | Before any large Claude Code session, make a commit so the state is recoverable if something goes wrong. |

### 10.5 Core System Architecture

Aegis Protocol is divided into six major code systems. Each system is a self-contained module with defined interfaces to reduce coupling.

| System | Responsibility | Key Classes | Unity Integration |
|---|---|---|---|
| Combat Engine | Turn management, hit resolution, AP, grid pathfinding | TurnManager, CombatResolver, GridController, PathfindingAgent | Scene: TacticalMap |
| AI Director | Enemy behavior trees, villain state machines, reinforcement logic | EnemyAI, VillainBrain, ThreatEvaluator, ReinforcementScheduler | Component on enemy prefabs |
| Inventory & Equip | Item data, loadout management, crafting recipes | InventoryManager, LoadoutController, CraftingSystem, ItemDatabase | Persistent via GameManager |
| Research System | Project queue, time simulation, unlock events | ResearchManager, ProjectData, UnlockEventBus | Persistent via GameManager |
| Containment System | Villain capture state, escape risk, loyalty, recruitment | ContainmentManager, VillainAssetController, LoyaltySystem, EscapeEventController | Persistent via GameManager |
| Global Strategy | Threat map, mission generation, villain influence, time progression | StrategicController, VillainController, MissionGenerator, GlobalMap | Scene: CommandCenter |

### 10.6 ScriptableObject Data Model

Game data is defined via Unity ScriptableObjects to allow designer iteration and easy inspector editing. Claude Code generates and modifies these data files via the defined schema.

- **SoldierClassSO** — Class stats, ability tree nodes, equipment restrictions, unlock conditions.
- **WeaponDataSO** — Damage range, accuracy, range bands, special properties, material crafting costs.
- **VillainDataSO** — Villain tier, power list, phase thresholds, dialogue triggers, material drops, Containment stats (Escape Rating base, Resistance stat, Loyalty floor).
- **ResearchProjectSO** — Name, description, material costs, duration, unlock effects.
- **MissionTemplateSO** — Mission type, valid tile sets, enemy composition pools, objective parameters.
- **ContainmentProfileSO** — Per-villain containment data: sedation cost, study yield, stabilization duration, recruitment dialogue tree.

---

## 11. User Interface & Experience

### 11.1 HUD — Tactical Combat

- **Action Point Indicator** — Per-soldier AP display in the bottom left; glows when AP is available.
- **Ability Bar** — Bottom center; shows active abilities, cooldowns, and AP costs with hover tooltips.
- **Aim Percentage Preview** — When hovering a target, shows hit%, crit%, and damage range before confirming.
- **Cover Indicators** — Tiles highlighted on soldier selection: Full Cover (green), Half Cover (yellow), Exposed (red).
- **Turn Order Panel** — Right side; shows all units in turn order with HP bars and status icons.
- **Villain Status Panel** — Dedicated villain HP bar at top of screen showing phase thresholds and active ability cooldowns.
- **Capture Indicator** — When a villain reaches Phase 3 threshold, a Subdue prompt appears adjacent to the downed villain with a Will check preview.
- **Mission Timer** *(if applicable)* — Top center countdown for timed objectives.

### 11.2 Base Interface

The GDI Command Center is navigated as a 3D environment. The player's camera orbits a stylized cross-section view of the base. Clicking a facility zooms into its management screen. The Containment Wing displays each held villain with their current status, Escape Rating bar, and available actions.

### 11.3 Global Map

The Global Map is a stylized world map with real-time villain activity indicators. Each active villain has a pulsing icon showing their current Influence tier with color coding: Green (Contained) → Yellow (Active) → Orange (Dominant) → Red (Critical) → Flashing Red (Apex Event). Containment Wing escapes also pulse on the map if the villain flees the base perimeter.

---

## 12. Campaign Structure

### 12.1 Campaign Overview

The campaign is a non-linear escalating threat arc. Players are not forced into a specific villain order, but the global map creates organic urgency through the Influence system. The campaign ends when NULLIFIER is defeated or his Apex Event is stopped in the final mission.

| Campaign Phase | Duration (Est.) | Available Threats | Key Unlocks |
|---|---|---|---|
| Phase 1: Emergence | 3–5 hours | 4 Tier I villains (tutorial arc) | Tier 1 weapons, basic armor, Containment Wing (after first capture), Medical Bay |
| Phase 2: Escalation | 5–8 hours | Tier II villains + Tier I remnants | Tier 2 weapons, enhanced armor, Psionic Lab, Intel Hub, Catalyst Biology research |
| Phase 3: Dominance | 6–10 hours | Tier III villain organizations + org leaders | Tier 3 weapons, advanced armor, Stabilization Protocol, recruitment |
| Phase 4: Apex Threat | 4–6 hours | Tier IV villains; NULLIFIER final arc | Apex gear, ultimate research, final countermeasure; optionally deployed recruited villains |

### 12.2 Narrative Milestones

1. **The First Intercept** — Tutorial mission. Two-soldier Recruit squad vs. Tier I lieutenant. Introduces grid combat, cover, and AP system. Soldiers are basic loadout — assault rifles, body armor. No class abilities yet.
2. **Subject Zero** — First opportunity to capture a live Catalyst. Introduces the Subdue mechanic and Containment Wing. GDI scientist Dr. Chen delivers the moral stakes briefing.
3. **Containment Failure** — First Villain Confrontation. Player faces a Tier I villain for the first time. Introduces phase mechanics and the option to capture vs. kill.
4. **The Ascendant Rising** — SERAPH's first appearance. Introduces flight mechanics, elevation combat, and aerial villain tactics.
5. **The Stabilized** — Optional milestone: first successful villain stabilization. The recruited operative joins the roster. Soldier dialogue reflects unease or acceptance depending on morale.
6. **Null Zone** — First NULLIFIER encounter (he escapes). Introduces power nullification; player loses tech access mid-combat. If a recruited villain is in the squad, their loyalty is tested.
7. **Apex Protocol** — Final campaign mission. Multi-stage confrontation against NULLIFIER at full power. Player brings a 6-soldier elite squad. Recruited villain operatives can participate — their presence changes available dialogue outcomes.

### 12.3 Difficulty Settings

| Setting | Permadeath? | Villain Influence Speed | Enemy Accuracy | Resource Drops | Escape Risk Rate |
|---|---|---|---|---|---|
| Rookie | Optional (toggle) | Slow (−30%) | −15 aim | +20% drops | Slow |
| Veteran (Default) | Yes | Standard | Standard | Standard | Standard |
| Commander | Yes | Fast (+20%) | +10 aim | −15% drops | Fast |
| Legend | Yes | Very Fast (+40%) | +20 aim | −30% drops | Very Fast; no save scumming |

---

## 13. Development Roadmap

### 13.1 Milestones

| Milestone | Target | Deliverables | Success Criteria |
|---|---|---|---|
| M0 — Foundation | Week 2 | Unity project initialized, GitHub repo with CLAUDE.md and .claude/ folder configured, .gitignore + LFS set up | Clean build committed to main; CLAUDE.md populated with architecture overview |
| M1 — Combat Prototype | Week 6 | Grid movement, AP system, basic weapon fire, cover calculation, enemy AI placeholder | Playable grid; 2 soldiers vs. 4 enemies; win/lose state |
| M2 — Soldier Classes | Week 10 | All 6 classes implemented (including Recruit + Exo-Skeleton paths); ability trees functional; skill UI; permadeath system | Class abilities functional; soldier death triggers roster removal |
| M3 — Base Loop | Week 14 | GDI Command Center navigable; Research system; Armory crafting; Medical Bay; Containment Wing basic flow | Full base loop playable without tactical missions |
| M4 — First Villain & Capture | Week 18 | One Tier II villain with phases, powers, and dialogue; full mission flow; capture/containment loop functional | Playable confrontation with capture outcome; Escape Risk escalation working |
| M5 — Alpha Build | Week 24 | Phase 1 + Phase 2 campaign content; all core systems integrated; 3 tile sets; recruitment prototype | 30+ minutes of playable content; no critical bugs |
| M6 — Beta Build | Week 32 | Full campaign content; all 4 villain tiers; all facility upgrades; recruited villain in-mission | Full campaign completable; performance profiling complete |
| M7 — Gold | Week 38 | Bug fixes; localization; final QA; platform submission prep | Zero P0/P1 bugs; all achievements implemented; press build ready |

---

## Appendix A: Glossary

| Term | Definition |
|---|---|
| AP (Action Points) | Resource governing how many actions a soldier can take per turn. Default: 2 AP per turn. |
| Apex Event | A villain reaching 100% Influence and enacting a catastrophic global action. |
| Catalyst Mutation | The in-world genetic phenomenon responsible for superhuman abilities and associated neurological degradation. |
| Concealment | A pre-combat stealth state allowing repositioning without triggering enemy alerts. |
| Escape Rating | A per-villain containment risk value that escalates over time; at 100%, a Breakout Event triggers. |
| Exfil Zone | The extraction area soldiers must reach to end a mission safely. |
| Live Specimen | A captured villain held in the Containment Wing; the rarest and most active research resource. |
| Loyalty | A per-recruited-villain stat tracking their commitment to GDI; at Low Loyalty, betrayal risk activates. |
| Null Matter | The most common exotic material; dropped by Tier I–II villain encounters. |
| Overwatch | A reaction fire ability; soldiers fire automatically when enemies enter their sight line. |
| Permadeath | Permanent, irreversible death of a soldier unit upon HP reaching 0 without stabilization. |
| Psi-Amp | The Psionic class's primary weapon; amplifies psychic abilities and projects psionic energy. |
| Siphon Core | Rare material extracted from Tier II+ villains; required for enhanced equipment. |
| Stabilization | An experimental GDI medical process that arrests neurological degradation in a captured Catalyst. |
| Subdue | A 2 AP combat action targeting a Phase 3 villain to attempt non-lethal capture. |
| Villain Phase | A threshold-based behavioral shift in villain AI as their HP decreases through defined breakpoints. |
| Will | A soldier attribute governing resistance to villain mind-control and psionic effects. |

---

## Appendix B: References & Inspirations

- **XCOM 2** (Firaxis Games, 2016) — Primary mechanical inspiration for turn-based tactical combat, permadeath soldier management, and research progression.
- **Invincible** (Robert Kirkman / Amazon Studios) — Tonal and conceptual inspiration for the global defense agency premise, grounded superhero conflict, and the moral complexity of organizations that exist in ethical grey zones.
- **Into the Breach** (Subset Games, 2018) — Grid design clarity and readability principles.
- **Midnight Suns** (Firaxis Games, 2022) — Superhero tactical combat reference; hero-villain interaction design and recruited asset management.
- **The Boys** (Amazon Studios) — Tone calibration for morally complex super-powered antagonists in a realist setting; institutional ethics of organizations managing superhuman assets.
- **Control** (Remedy Entertainment, 2019) — Reference for the aesthetic and moral tone of a paramilitary organization confronting phenomena it doesn't fully understand.

---

*Document prepared by: Solo Developer — Aegis Protocol Project*
*Version 1.2 — Revised Draft*
*Classification: Internal Development Use Only*
