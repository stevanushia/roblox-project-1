---
name: roblox-persistence
description: >-
  Implement safe Roblox DataStoreService and MemoryStoreService persistence
  with UpdateAsync, session locking, schema versioning, BindToClose flushes,
  and backoff retries. Use whenever building player save profiles, inventories,
  currencies, leaderboards, or cross-server ephemeral state.
---

# Roblox Persistence & Data Safety

Follow these rules whenever saving or loading game state:

1. **Use the Right Storage Service:**
   - **Durable player data** (currencies, inventories, progression, settings): `DataStoreService`.
   - **Ephemeral or cross-server coordinated state** (matchmaking queues, temporary locks, timed/rolling leaderboards, global auctions): `MemoryStoreService`.
   - **Live-tunable constants** (drop rates, prices, event flags, balance numbers): defer to Studio's built-in `rbx-configs-experimentation` (`ConfigService`) instead of abusing DataStores or hardcoding values.

2. **Prefer `UpdateAsync` Over `SetAsync` for Player Profiles:**
   - Use `UpdateAsync` to perform atomic read-modify-write updates so concurrent servers cannot silently overwrite newer data.
   - Include a schema `Version` field in saved tables and run pure, backward-compatible migration steps on load.

3. **Session Locking & Lifecycle Safety:**
   - Guard against duplicate-session item duplication by checking/acquiring a server session lock (`JobId` + timestamp lease) on `PlayerAdded` and releasing it on `PlayerRemoving`.
   - Kick or block mutations cleanly if a player's profile fails to load—never overwrite an unloaded profile with default starting data.
   - Save periodically on a safe autosave interval (respecting DataStore request budgets) and always flush active dirty profiles inside `game:BindToClose()`.

4. **Retries & Error Handling:**
   - Wrap every DataStore / MemoryStore call in `pcall` with bounded retries and exponential backoff (`task.wait(2 ^ attempt)`), logging failures clearly without crashing server loops.
   - Keep keys scoped cleanly (`"Player_" .. player.UserId`), respect the 4 MB key value limit, and avoid storing `Instance` references or cyclic tables.

5. **Studio Testing & Permissions:**
   - If DataStore/MemoryStore calls fail in Studio with API access or permission errors, invoke Studio's built-in `rbx-permissions` skill to diagnose and resolve required Studio/MCP permissions.
