---
name: roblox-luau-architecture
description: >-
  Enforce modern Roblox Luau coding standards, service architecture, Rojo file
  conventions, and the Rojo + Roblox Studio MCP hybrid workflow. Use whenever
  creating, refactoring, or debugging Luau scripts, ModuleScripts, or game
  systems in this Roblox project.
---

# Roblox Luau Architecture & Hybrid Workflow

Follow these standards whenever writing or organizing Luau code in this project:

1. **Modern Luau & Type Safety:**
   - Start modules and scripts with `--!strict` when practical, and explicitly type public module functions, remote payloads, and state tables.
   - Always use the `task` library (`task.wait`, `task.spawn`, `task.defer`, `task.delay`, `task.cancel`). Never use deprecated globals (`wait`, `spawn`, `delay`).
   - Prefer `Animator:LoadAnimation()` (on `Humanoid.Animator` or `AnimationController.Animator`) over deprecated `Humanoid:LoadAnimation()`.
   - Prefer modern Mover Constraints (`LinearVelocity`, `AlignPosition`, `AlignOrientation`, `VectorForce`) over legacy `BodyVelocity`, `BodyPosition`, `BodyGyro`, or `BodyForce`.
   - Use `GetAttribute` / `SetAttribute` and `CollectionService` tags (`GetTagged`, `GetInstanceAddedSignal`) instead of polling loops or ValueObject clutter where appropriate.

2. **Service Placement & Rojo Naming:**
   - Place server-only scripts in `src/server/` (`ServerScriptService.Server`), client-only scripts in `src/client/` (`StarterPlayerScripts.Client`), and shared constants/types/modules in `src/shared/` (`ReplicatedStorage.Shared`).
   - Follow Rojo file suffixes:
     - `*.server.luau` -> `Script`
     - `*.client.luau` -> `LocalScript`
     - `*.luau` -> `ModuleScript`
     - `init.luau` inside a directory -> folder acts as a `ModuleScript`.
   - Never hardcode player-count assumptions or yield indefinitely on `WaitForChild` without a sensible structure or timeout where objects may be optional.

3. **Deterministic Cleanup (No Memory Leaks):**
   - Track every `RBXScriptConnection`, `Tween`, spawned task, and temporary `Instance` created during gameplay.
   - Clean them up explicitly on `Instance.Destroying`, `Players.PlayerRemoving`, or character death/respawn (use a lightweight Janitor/Trove helper or an explicit cleanup table).

4. **Hybrid Ownership (Rojo vs. Roblox Studio MCP):**
   - **Edit scripts on disk (`src/`)** so Rojo syncs them live and Git tracks diffs. **Do not** use `Roblox_Studio` MCP `multi_edit` on Rojo-managed scripts under `ServerScriptService.Server`, `StarterPlayerScripts.Client`, or `ReplicatedStorage.Shared`.
   - **Use `Roblox_Studio` MCP** for scene/UI inspection, 3D parts/Lighting/Terrain edits, playtesting (`start_stop_play`), console logs (`get_console_output`), and screenshots (`screen_capture`).
   - See [hybrid-workflow.md](./references/hybrid-workflow.md) for the exact Studio MCP runbook.

5. **Use Studio MCP Built-In Skills Instead of Guessing:**
   - Call `rbx-docs-search` when verifying unfamiliar Roblox Engine APIs.
   - Call `rbx-debug`, `rbx-unit-test`, `rbx-perf-profiling`, or `rbx-scene-analysis` for debugging, ModuleScript unit tests, MicroProfiler analysis, or memory/instance audits.
