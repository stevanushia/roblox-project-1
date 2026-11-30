# we-gaming

Rojo + Git + Roblox Studio MCP project for the **we gaming** Roblox place (`placeId: 114501899641640`).

- **Repository:** `https://github.com/stevanushia/roblox-project-1.git`
- **Multi-Developer & Branch Guide:** See [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## Collaborator Quick Start

Follow these steps once on your machine so your local environment, Studio plugin, and AI skills stay in sync with the team.

### 1. Prerequisites
- **Git** installed on your machine.
- **GitHub access:** Accept the collaborator invite to `stevanushia/roblox-project-1`.
- **Roblox Studio access:** Accept the **Team Create / Collaborate** invite for the **we gaming** place.

### 2. Clone & Install Toolchain
```powershell
git clone https://github.com/stevanushia/roblox-project-1.git we-gaming
cd we-gaming
```

Install [Rokit](https://github.com/rojo-rbx/rokit) (if not installed yet), then install all project tools (`rojo`, `StyLua`, `selene`, `wally`) and the Roblox Studio plugin:

```powershell
# Windows PowerShell (macOS/Linux: use install.sh from rojo-rbx/rokit)
Invoke-RestMethod https://raw.githubusercontent.com/rojo-rbx/rokit/main/scripts/install.ps1 | Invoke-Expression

# Install all tools pinned in rokit.toml
rokit install

# Install the Rojo plugin into Roblox Studio
rojo plugin install
```

> **Note:** If `rokit install` asks you to trust the tools on first run, run:
> ```powershell
> rokit trust rojo-rbx/rojo JohnnyMorganz/StyLua Kampfkarren/selene UpliftGames/wally
> rokit install
> ```
> Restart **Roblox Studio** once after `rojo plugin install` so the **Rojo** button appears under the **Plugins** tab.

### 3. Open Workspace & Enable Studio MCP (for Antigravity / AI Workflows)
1. Open the cloned `we-gaming` folder as your **active workspace** in Antigravity/VS Code—project-local skills in `.agents/skills/` are discovered and synced automatically via Git.
2. *(Optional)* In Roblox Studio, open **Assistant -> `...` -> Manage MCP Servers** and toggle **Enable Studio as MCP server** to **On**.

---

## Toolchain (`rokit.toml`)

All team members get the exact same tool versions via `rokit install`:

| Tool | Version | Purpose | Common Command |
| :--- | :--- | :--- | :--- |
| **Rojo** | `7.7.1` | Sync local `src/` scripts to Roblox Studio | `rojo serve` |
| **StyLua** | `2.6.0` | Auto-format Luau code to keep Git diffs clean | `stylua src` |
| **Selene** | `0.32.0` | Static linter for Luau bugs & deprecated APIs | `selene src` |
| **Wally** | `0.3.2` | Roblox Luau package manager | `wally install` |

---

## Daily Workflow (Staying Synced Without Conflicts)

### 1. Strict Ownership Split (Rojo vs. Studio / MCP)
| Area | Where to Edit | Why |
| :--- | :--- | :--- |
| `src/server`, `src/client`, `src/shared` | **Local files on disk + Git** (synced via Rojo) | Never edit Rojo-managed scripts directly inside Studio or via Studio MCP—`rojo serve` will overwrite Studio edits. |
| `Workspace`, `StarterGui`, `Lighting`, `ServerStorage`, `StarterCharacterScripts` | **Roblox Studio Team Create / Studio MCP** | Safe from Rojo overwrites because `default.project.json` sets `"$ignoreUnknownInstances": true`. |

### 2. Running Live Sync (`rojo serve`)
1. Pull the latest changes first:
   ```powershell
   git pull
   ```
2. Start Rojo from the repo root:
   ```powershell
   rojo serve
   ```
3. In Roblox Studio, open **we gaming** and click **Plugins -> Rojo -> Connect** (default `127.0.0.1:34872`).

### 3. Working on Branches (Team Create Rule)
- **Never** run `rojo serve` from two different Git branches into the **same** live Team Create place at the same time.
- Develop scripts on a feature branch (`git checkout -b feat/your-feature`), test in isolation using `rojo build -o local-test.rbxl` or a personal test place, then open a Pull Request into `main`. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full branch workflow.

---

## Project Structure

```text
we-gaming/
├── .agents/skills/       # Project-local Antigravity skills (auto-synced via Git)
├── src/
│   ├── server/           # -> ServerScriptService.Server
│   ├── client/           # -> StarterPlayer.StarterPlayerScripts.Client
│   └── shared/           # -> ReplicatedStorage.Shared
├── default.project.json  # Rojo mapping ($ignoreUnknownInstances: true on Studio services)
├── rokit.toml            # Pinned toolchain versions (Rojo, StyLua, Selene, Wally)
└── CONTRIBUTING.md       # Multi-developer onboarding & branch rules
```
