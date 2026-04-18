# Aegis Protocol — M0: Foundation Task List

**Target:** Week 2
**Success Criteria:** Clean build committed to main; CLAUDE.md populated with architecture overview

---

## 1. Unity Project Setup

- [X] `1.0.1` Create new Unity 6 LTS project named `AegisProtocol` (3D URP or HDRP template)
- [X] `1.0.2` Verify the project opens and builds with zero errors

---

## 2. GitHub Repository Setup

- [X] `2.0.1` Initialize a Git repository at the project root
- [X] `2.0.2` Create a remote repository on GitHub (solo, single `main` branch)
- [X] `2.0.3` Add standard Unity `.gitignore` excluding `Library/`, `Temp/`, `Logs/`, `obj/`, `.vs/`
- [X] `2.0.4` Make the initial commit to `main` with message `[FOUNDATION] Initial Unity project setup`
- [X] `2.0.5` Push to GitHub remote and confirm the repository is accessible

---

## 3. Claude Code Configuration

### 3.1 Directory Structure

- [X] `3.1.1` Create `.claude/` directory at the repository root
- [X] `3.1.2` Create `.claude/commands/` subdirectory
- [X] `3.1.3` ~~Create `.mcp/mcp-servers.json` (empty config placeholder)~~ — superseded; `.mcp/` directory deleted as unused

### 3.2 Settings File

- [X] `3.2.1` Create `.claude/settings.json` with tool permissions appropriate for a Unity C# project

### 3.3 Unity MCP Integration

**Prerequisites:** Unity 6 (6000.0)+ with `com.unity.ai.assistant` package installed.

- [X] `3.3.1` **Install the AI Assistant package** _(manual)_ — open Package Manager, add `com.unity.ai.assistant` v2.0+ if not already present
- [X] `3.3.2` **Verify the Unity Bridge is running** _(manual)_ — navigate to `Edit > Project Settings > AI > Unity MCP` and confirm the Bridge status shows a green "Running" indicator; click Start if it is stopped (the relay binary auto-installs to `%USERPROFILE%\.unity\relay\relay_win.exe` on first editor launch)
- [X] `3.3.3` **Create `.mcp.json` at the project root** _(Claude)_ — Claude Code does NOT read from `.mcp/mcp-servers.json`; the correct location is a `.mcp.json` file at the repo root. `%USERPROFILE%` does not expand in JSON; use the literal path:
  ```json
  {
    "mcpServers": {
      "unity": {
        "command": "C:/Users/nbath/.unity/relay/relay_win.exe",
        "args": ["--mcp"]
      }
    }
  }
  ```
- [X] `3.3.4` **Approve `.mcp.json` in settings** _(Claude)_ — `mcpServers` is not a valid key in `.claude/settings.json`; instead add `"enabledMcpjsonServers": ["unity"]` to approve the server defined in `.mcp.json`
- [X] `3.3.5` **Restart Claude Code** _(manual)_ — required for the new MCP config to be picked up and the relay process to launch
- [X] `3.3.6` **Approve the connection in Unity** _(manual)_ — after restarting Claude Code, go to `Edit > Project Settings > AI > Unity MCP > Pending Connections` and click **Accept**
- [X] `3.3.7` **Verify the connection** _(manual)_ — confirm Claude Code appears under **Connected Clients** in Unity MCP settings
- [X] `3.3.8` **Smoke test** _(Claude)_ — used `Unity_GetConsoleLogs` MCP tool; returned 0 errors, 0 warnings confirming a live connection

---

## 4. CLAUDE.md Steering File

Create `.claude/CLAUDE.md` populated with the architecture overview per GDD §10.2. Required sections:

- [X] `4.0.1` **Project Summary** — single-developer Unity 6 LTS turn-based tactical strategy game; C#; solo GitHub repo
- [X] `4.0.2` **Architecture Overview** — six core systems listed with their responsibilities:
  - Combat Engine (`TurnManager`, `CombatResolver`, `GridController`, `PathfindingAgent`)
  - AI Director (`EnemyAI`, `VillainBrain`, `ThreatEvaluator`, `ReinforcementScheduler`)
  - Inventory & Equip (`InventoryManager`, `LoadoutController`, `CraftingSystem`, `ItemDatabase`)
  - Research System (`ResearchManager`, `ProjectData`, `UnlockEventBus`)
  - Containment System (`ContainmentManager`, `VillainAssetController`, `LoyaltySystem`, `EscapeEventController`)
  - Global Strategy (`StrategicController`, `VillainController`, `MissionGenerator`, `GlobalMap`)
- [X] `4.0.3` **Code Style** — C# Unity conventions (PascalCase public, `_camelCase` private, Awake() caching, ScriptableObjects for data)
- [X] `4.0.4` **Inter-System Communication Rule** — systems communicate via `UnlockEventBus` (observer pattern); no direct cross-system calls
- [X] `4.0.5` **Active System** placeholder — section for tracking the current session's work
- [X] `4.0.6` **Known Issues / Decisions** placeholder — section for architectural decisions and gotchas
- [X] `4.0.7` **Do Not Touch** placeholder — list files finalized and off-limits to refactoring

---

## 5. Verification & Commit

- [X] `5.0.1` Confirm the project builds cleanly in Unity with no errors or warnings — forced recompile via `AssetDatabase.Refresh(ImportAssetOptions.ForceUpdate)` using `Unity_RunCommand`; followed by `Unity_GetConsoleLogs` confirming 0 errors, 0 warnings
- [X] `5.0.2` Confirm all `.claude/` files are present and tracked in Git
- [X] `5.0.3` Confirm `.gitignore` is correctly excluding `Library/`, `Temp/`, and Unity build artifacts
- [X] `5.0.4` Make the final M0 commit to `main`:
  - Message: `[FOUNDATION] M0 complete — CLAUDE.md, .claude/ config, Unity MCP integration`
- [X] `5.0.5` Push to GitHub and verify the remote reflects the final state
