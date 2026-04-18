# Aegis Protocol — Claude Steering File

## Project Summary

Single-developer Unity 6 LTS turn-based tactical strategy game written in C#. Solo GitHub repository on a single `main` branch. The player manages a covert agency: recruiting agents, researching technology, containing captured villains, and running tactical missions on a hex grid.

---

## Architecture Overview

Six core systems. Each owns its domain; cross-system communication happens only through `UnlockEventBus`.

### Combat Engine
Owns all in-mission tactical logic.
- `TurnManager` — tracks initiative order and phase transitions
- `CombatResolver` — applies hit/damage/status calculations
- `GridController` — manages the hex grid, cell state, and occupancy
- `PathfindingAgent` — A* pathfinding over the hex grid

### AI Director
Controls enemy behaviour and difficulty pacing.
- `EnemyAI` — per-unit decision loop
- `VillainBrain` — high-level villain strategy during missions
- `ThreatEvaluator` — scores board states for AI decision-making
- `ReinforcementScheduler` — spawns and times enemy reinforcements

### Inventory & Equip
Manages all items, loadouts, and crafting.
- `InventoryManager` — runtime item storage and transfer
- `LoadoutController` — pre-mission agent equipment assignment
- `CraftingSystem` — recipe resolution and item fabrication
- `ItemDatabase` — ScriptableObject registry of all item definitions

### Research System
Tracks technology progression and fires unlock events.
- `ResearchManager` — project queue and progress tracking
- `ProjectData` — ScriptableObject per research project
- `UnlockEventBus` — observer bus; the only legal channel for cross-system notifications

### Containment System
Manages captured villains and associated risks.
- `ContainmentManager` — cell assignments and containment status
- `VillainAssetController` — villain-derived abilities and intel
- `LoyaltySystem` — tracks staff loyalty degradation from villain influence
- `EscapeEventController` — triggers and resolves escape attempts

### Global Strategy
The meta-game layer above individual missions.
- `StrategicController` — global state machine and turn loop
- `VillainController` — villain world-map behaviour between missions
- `MissionGenerator` — procedural mission parameters
- `GlobalMap` — region data and threat visualisation

---

## Code Style

- **Public members:** `PascalCase`
- **Private fields:** `_camelCase`
- **Caching:** acquire all component references in `Awake()`; never call `GetComponent` outside of `Awake`/`Start`
- **Data:** use ScriptableObjects for all static/config data (items, research projects, mission templates)
- **No magic numbers:** all tunable values live in ScriptableObjects or named constants
- **Namespaces:** `AegisProtocol.<SystemName>` (e.g. `AegisProtocol.Combat`)

---

## Inter-System Communication Rule

Systems **must not** hold direct references to other systems. All cross-system communication goes through `UnlockEventBus` (observer pattern). A system publishes an event; interested systems subscribe. This keeps systems independently testable and prevents circular dependencies.

---

## Active System

_Update at the start of each session with the system currently being worked on._

```
Current session: (none)
```

---

## Known Issues / Decisions

_Record architectural decisions and non-obvious gotchas here as they arise._

| # | Decision / Issue | Rationale |
|---|-----------------|-----------|
| — | _(none yet)_ | — |

---

## Do Not Touch

_Files that are finalized and off-limits to refactoring without explicit sign-off._

_(none yet)_
