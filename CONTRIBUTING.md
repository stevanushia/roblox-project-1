# Contributing & Multi-Developer Setup

This guide explains how collaborators can set up their own laptop/PC and develop on **we gaming** safely using **GitHub + Rojo + Roblox Studio Team Create**.

---

## 1. First-Time Collaborator Onboarding

1. **Accept the invites:**
   - Accept the **Roblox Studio Collaborate (Team Create)** invite on your Roblox account.
   - Accept the **GitHub collaborator** invite for `https://github.com/stevanushia/roblox-project-1.git` (required if you will write/edit `.luau` scripts).
2. **Clone the repository:**
   ```powershell
   git clone https://github.com/stevanushia/roblox-project-1.git we-gaming
   cd we-gaming
   ```
3. **Install Rokit & Rojo:**
   ```powershell
   # Windows PowerShell (macOS/Linux: use install.sh from rojo-rbx/rokit)
   Invoke-RestMethod https://raw.githubusercontent.com/rojo-rbx/rokit/main/scripts/install.ps1 | Invoke-Expression
   rokit install
   rojo plugin install
   ```
   - Restart **Roblox Studio** once after `rojo plugin install` so the Rojo plugin appears under the **Plugins** tab.
4. *(Optional — for Antigravity / AI Agent workflows)*
   - Open the cloned `we-gaming` folder as your active workspace so `.agents/skills/` loads automatically.
   - In Roblox Studio, open **Assistant -> `...` -> Manage MCP Servers** and toggle **Enable Studio as MCP server** to **On**.

---

## 2. How to Collaborate Without Overwriting Each Other

### A. 3D Maps, Models, Lighting & Studio UI (Live in Team Create)
* Multiple people can edit 3D objects, terrain, lighting, and Studio-built UI **simultaneously** in Roblox Studio Team Create.
* `default.project.json` sets `"$ignoreUnknownInstances": true` on services so Rojo **never** deletes or overwrites Studio-built 3D/UI objects.

### B. Luau Scripts (`src/server`, `src/client`, `src/shared`)
* **Never edit Rojo-managed scripts directly inside Roblox Studio's script editor** if someone is using Rojo—the next `rojo serve` sync will overwrite Studio edits with disk files.
* **Never run `rojo serve` from two different Git branches against the same live Team Create place at the same time**, or both laptops will fight over overwriting `ServerScriptService.Server` and `ReplicatedStorage.Shared`.
* **Safe branch workflow:**
  1. Create a feature branch:
     ```powershell
     git checkout main
     git pull
     git checkout -b feat/my-feature
     ```
  2. Test your feature branch in isolation using a local build (`rojo build -o local-test.rbxl`) or a personal test place—**or** coordinate so only one person connects `rojo serve` to the shared Team Create place at a time.
  3. Commit, push, and open a Pull Request into `main`:
     ```powershell
     git add -A
     git commit -m "feat: describe your change"
     git push -u origin feat/my-feature
     ```
  4. After merging to `main`, pull `main` and sync once into the shared Team Create place.
