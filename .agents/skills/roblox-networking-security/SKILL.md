---
name: roblox-networking-security
description: >-
  Enforce server-authoritative networking, RemoteEvent/RemoteFunction payload
  validation, anti-exploit sanity checks, rate limiting, and safe Roblox
  MarketplaceService monetization. Use whenever designing or auditing
  client-server communication, combat, inventory, economy, or purchases.
---

# Roblox Networking & Monetization Security

Apply these checks to every client-server boundary and purchase flow:

1. **Strict Server Authority:**
   - Clients send **intent** (e.g., `"Attack"`, `"BuyItem"`, `"EquipTool"`), never outcomes (damage numbers, currency deltas, final prices, cooldown bypasses, or arbitrary stat values).
   - Recompute prices, rewards, cooldowns, and damage entirely on the server from trusted server/shared definitions.

2. **Validate Every Remote Payload:**
   - Check `typeof(arg)` for every argument received by `OnServerEvent`, `OnServerInvoke`, or `UnreliableRemoteEvent.OnServerEvent`.
   - For numbers: reject `NaN` (`val ~= val`), reject `math.huge` / `-math.huge` (`math.abs(val) == math.huge`), and clamp or reject out-of-range values.
   - For strings: check length bounds (`#str <= MAX_LEN`) and validate against an allowlist/enum table when selecting items, actions, or modes.
   - For `Instance` arguments: verify `typeof(inst) == "Instance"`, confirm `inst:IsDescendantOf(...)` inside the expected container, and verify ownership/permissions.

3. **Spatial, State & Cooldown Sanity Checks:**
   - Verify the player is alive (`Humanoid.Health > 0`), in the valid game state/round, owns or has equipped the item, and is within plausible range/line-of-sight before applying effects.
   - Enforce server-side cooldowns per `player.UserId` (never trust client-side cooldown timers).

4. **Per-Player Rate Limiting & Clean Cleanup:**
   - Gate hot `RemoteEvent` handlers with per-player rate limiting (token bucket or minimum interval timestamps) to prevent remote-spam lag or DoS.
   - Clean up per-player rate-limit and cooldown tables on `Players.PlayerRemoving`.

5. **RemoteFunction & UnreliableRemoteEvent Rules:**
   - **Never** call `RemoteFunction:InvokeClient()` from the server against untrusted clients—a modified client can yield forever or error and hang server threads. Use one-way `RemoteEvent:FireClient()` instead.
   - Reserve `UnreliableRemoteEvent` strictly for high-frequency, non-critical state (e.g., cosmetic VFX/aim previews) where dropped packets are harmless.

6. **Monetization (`MarketplaceService`) Security:**
   - In `ProcessReceipt`, validate `receiptInfo.ProductId`, grant the reward **atomically and idempotently** by recording `receiptInfo.PurchaseId` in persistent DataStore data, and only return `Enum.ProductPurchaseDecision.PurchaseGranted` after the save succeeds (return `NotProcessedYet` on failure).
   - Always check `MarketplaceService:UserOwnsGamePassAsync(player.UserId, passId)` on the server before granting game-pass perks (and cache safely per session).
