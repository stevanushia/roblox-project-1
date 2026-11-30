# we-gaming — Workspace Rules

Project: **we gaming** (`placeId: 114501899641640`) — Hybrid Rojo + Git + Roblox Studio MCP repository.

## 1. Hard Ownership Boundary (Rojo vs. Studio MCP)
- **Scripts (`src/server`, `src/client`, `src/shared`):** Always create and edit `.luau` files on disk so Rojo syncs them live and Git tracks diffs. **Never** edit Rojo-managed scripts under `ServerScriptService.Server`, `StarterPlayerScripts.Client`, or `ReplicatedStorage.Shared` via `Roblox_Studio` MCP tools.
- **Studio-Owned Assets (`Workspace`, `StarterGui`, `Lighting`, `ServerStorage`, `StarterCharacterScripts`):** Use Roblox Studio / `Roblox_Studio` MCP for 3D building, UI layout, lighting, inspection, playtesting, and screenshots.
- **Protect Studio Objects:** Never set `"$ignoreUnknownInstances": false` on Studio-owned services in `default.project.json`.

## 2. Multi-Developer & Git Safety
- Never have two collaborators run `rojo serve` from different Git branches against the same live Team Create place simultaneously. Use feature branches + PRs into `main` (see `CONTRIBUTING.md`).
- Never commit binary place files (`*.rbxl`, `*.rbxlx`) or generated Wally package folders (`Packages/`, `ServerPackages/`, `DevPackages/`).
- Do not call `save_place` after every individual Studio edit; save only when requested or at a completed milestone.

## 3. Luau Standards & Toolchain Checks
- Use Rojo file suffixes: `*.server.luau` (`Script`), `*.client.luau` (`LocalScript`), `*.luau` (`ModuleScript`), `init.luau` (directory module).
- Prefer `--!strict` and always use the `task` library (`task.wait`, `task.spawn`, `task.defer`, `task.delay`). Never use deprecated globals (`wait`, `spawn`, `delay`).
- After editing Luau files in `src/`, run `stylua src` and `selene src` to keep formatting and lint checks clean across the team.

## 4. Roblox Studio MCP Safety
- Always call `list_roblox_studios` first to confirm the target place (`we gaming`) before making Studio MCP changes.
- Keep `execute_luau` non-blocking: process bulk operations in small chunks with `task.wait()` so Studio does not freeze.

## 5. Project Skills (Read On Demand)
Before working in these domains, read the matching skill under `.agents/skills/`:
- Luau architecture & Studio MCP runbook -> `roblox-luau-architecture`
- RemoteEvents, anti-exploit & MarketplaceService -> `roblox-networking-security`
- DataStoreService & MemoryStoreService -> `roblox-persistence`
- Responsive ScreenGuis & gameplay feel -> `roblox-ui-and-game-feel`
- Core loop, economy & MVP scoping -> `game-design-loop`
