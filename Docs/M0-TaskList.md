# Aegis Protocol — M0: Foundation Task List

**Target:** Week 2
**Success Criteria:** Clean build committed to main; CLAUDE.md populated with architecture overview

---

## 1. Unity Project Setup

- [X] Create new Unity 6 LTS project named `AegisProtocol` (3D URP or HDRP template)
- [X] Verify the project opens and builds with zero errors

---

## 2. GitHub Repository Setup

- [X] Initialize a Git repository at the project root
- [X] Create a remote repository on GitHub (solo, single `main` branch)
- [X] Add standard Unity `.gitignore` excluding `Library/`, `Temp/`, `Logs/`, `obj/`, `.vs/`
- [ ] Make the initial commit to `main` with message `[FOUNDATION] Initial Unity project setup`
- [ ] Push to GitHub remote and confirm the repository is accessible

---

## 3. Claude Code Configuration

### 3.1 Directory Structure

- [ ] Create `.claude/` directory at the repository root
- [ ] Create `.claude/commands/` subdirectory
- [ ] Create `.mcp/mcp-servers.json` (empty config placeholder)

### 3.2 Settings File

- [ ] Create `.claude/settings.json` with tool permissions appropriate for a Unity C# project

### 3.3 Custom Slash Commands

Create the following command files per GDD §10.3:

- [ ] `.claude/commands/new-scriptable-object.md` — scaffolds a new ScriptableObject class with asset menu entry and default values matching GDD schema
- [ ] `.claude/commands/implement-system.md` — instructs Claude to build a named system with tests, referencing the relevant GDD section
- [ ] `.claude/commands/test-system.md` — generates Unity Test Runner tests for a named system based on its public interface
- [ ] `.claude/commands/review-architecture.md` — audits the current system for GDD compliance and suggests refactors

---

## 4. CLAUDE.md Steering File

Create `.claude/CLAUDE.md` populated with the architecture overview per GDD §10.2. Required sections:

- [ ] **Project Summary** — single-developer Unity 6 LTS turn-based tactical strategy game; C#; solo GitHub repo
- [ ] **Architecture Overview** — six core systems listed with their responsibilities:
  - Combat Engine (`TurnManager`, `CombatResolver`, `GridController`, `PathfindingAgent`)
  - AI Director (`EnemyAI`, `VillainBrain`, `ThreatEvaluator`, `ReinforcementScheduler`)
  - Inventory & Equip (`InventoryManager`, `LoadoutController`, `CraftingSystem`, `ItemDatabase`)
  - Research System (`ResearchManager`, `ProjectData`, `UnlockEventBus`)
  - Containment System (`ContainmentManager`, `VillainAssetController`, `LoyaltySystem`, `EscapeEventController`)
  - Global Strategy (`StrategicController`, `VillainController`, `MissionGenerator`, `GlobalMap`)
- [ ] **Code Style** — C# Unity conventions (PascalCase public, `_camelCase` private, Awake() caching, ScriptableObjects for data)
- [ ] **Inter-System Communication Rule** — systems communicate via `UnlockEventBus` (observer pattern); no direct cross-system calls
- [ ] **Active System** placeholder — section for tracking the current session's work
- [ ] **Known Issues / Decisions** placeholder — section for architectural decisions and gotchas
- [ ] **Do Not Touch** placeholder — list files finalized and off-limits to refactoring

---

## 5. ScriptableObject Stubs

Create empty C# class stubs in `Assets/Scripts/Data/` for the six core SO types defined in GDD §10.6. No logic required — just class definitions with `[CreateAssetMenu]` attributes:

- [ ] `SoldierClassSO.cs`
- [ ] `WeaponDataSO.cs`
- [ ] `VillainDataSO.cs`
- [ ] `ResearchProjectSO.cs`
- [ ] `MissionTemplateSO.cs`
- [ ] `ContainmentProfileSO.cs`

---

## 6. Verification & Commit

- [ ] Confirm the project builds cleanly in Unity with no errors or warnings
- [ ] Confirm all `.claude/` files are present and tracked in Git
- [ ] Confirm `.gitignore` is correctly excluding `Library/`, `Temp/`, and Unity build artifacts
- [ ] Confirm Git LFS is tracking the correct binary extensions
- [ ] Make the final M0 commit to `main`:
  - Message: `[FOUNDATION] M0 complete — CLAUDE.md, .claude/ config, directory structure, SO stubs`
- [ ] Push to GitHub and verify the remote reflects the final state

---

## M0 Completion Checklist

| Item | Done |
|---|---|
| Unity 6 LTS project created and builds clean | [ ] |
| Full `Assets/` directory structure in place | [ ] |
| Placeholder scenes created | [ ] |
| GitHub repo initialized with `main` branch | [ ] |
| `.gitignore` and `.gitattributes` (LFS) configured | [ ] |
| `.claude/` directory with `settings.json` and `commands/` | [ ] |
| All four custom slash command files created | [ ] |
| `CLAUDE.md` populated with full architecture overview | [ ] |
| Six ScriptableObject stub classes created | [ ] |
| Clean build committed and pushed to `main` | [ ] |
