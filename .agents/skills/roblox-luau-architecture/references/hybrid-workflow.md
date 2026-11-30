# Rojo + Roblox Studio MCP Hybrid Runbook

Follow this loop when building and verifying features in Roblox Studio:

1. **Resolve Target Studio Session First:**
   - Call `list_roblox_studios` to get `studio_id` and confirm the target place name (`we gaming`) before making any Studio MCP changes.
   - Call `get_studio_state` when unsure whether Studio is in `Edit` or `Play` mode.

2. **Inspect Before Acting:**
   - Use `search_game_tree` and `inspect_instance` to verify Workspace models, attributes, tags, UI hierarchy, and service children before writing scripts that reference them.
   - Use `script_read` only for non-Rojo scripts (if any exist in Studio); read Rojo-managed scripts directly from `src/` on disk.

3. **Keep `execute_luau` Non-Blocking:**
   - `execute_luau` runs on Studio's main thread. Until it yields, Studio freezes and the MCP bridge can drop.
   - For bulk instance generation or batch edits, process in small chunks and call `task.wait()` once per chunk. Build each chunk outside `DataModel` and `.Parent` only one chunk at a time.

4. **Verify Every Gameplay Change:**
   - Ensure `rojo serve` is running (or remind the user to connect Rojo in Studio if scripts aren't synced).
   - Start a playtest with `start_stop_play` (`is_start: true`).
   - Inspect runtime errors and warnings via `get_console_output` (and `screen_capture` for visuals/UI).
   - Stop playtest (`is_start: false`) before making further `Edit`-mode Studio changes.

5. **Save Responsibly:**
   - Do **not** call `save_place` after every individual edit (each cloud save creates a new place version).
   - Call `save_place` only when the user asks to save or at the end of a completed Studio-side milestone.

6. **Multi-Developer Team Create + Rojo Caution:**
   - Never have two collaborators connect `rojo serve` from different Git branches to the **same** live Team Create place simultaneously.
   - Use feature branches + Pull Requests on GitHub, test isolated branches via `rojo build -o local-test.rbxl` or a personal test place, and coordinate when syncing `main` to the shared Team Create place. See `CONTRIBUTING.md`.
