# we-gaming

Rojo + Git + Roblox Studio MCP project for the **we gaming** Roblox place (`placeId: 114501899641640`).

- **Repository:** `https://github.com/stevanushia/roblox-project-1.git`
- **Local Workspace Path:** `D:\Hiaa\Project Roblox\we-gaming`
- **Multi-Developer Guide:** See [CONTRIBUTING.md](./CONTRIBUTING.md)

## Toolchain

Managed via [Rokit](https://github.com/rojo-rbx/rokit) in `rokit.toml`:

- `rojo` (`rojo-rbx/rojo@7.7.1`)

## Workflow (Hybrid Rojo + Studio MCP)

1. **Open this folder (`D:\Hiaa\Project Roblox\we-gaming`) as your active workspace** in Antigravity so project-local skills in `.agents/skills/` are loaded automatically.
2. **Start Rojo live sync** from this directory:
   ```powershell
   rojo serve
   ```
3. **Connect in Roblox Studio**: open `we gaming`, go to **Plugins -> Rojo -> Connect** (default `127.0.0.1:34872`).
   - Note: If you installed the Rojo plugin while Studio was already open, restart Roblox Studio once so `RojoManagedPlugin.rbxm` loads.
4. **Division of ownership**:
   - **Scripts (`src/server`, `src/client`, `src/shared`):** Edit on disk so Rojo syncs them live and Git tracks history.
   - **3D world, UI layout, Lighting, Playtesting:** Inspect and test in Roblox Studio / via `Roblox_Studio` MCP. `default.project.json` sets `$ignoreUnknownInstances: true` so Rojo never deletes Studio-built objects.
