---
name: roblox-ui-and-game-feel
description: >-
  Build responsive Roblox ScreenGuis across phone, tablet, desktop, and console
  and polish gameplay feel (tweens, camera feedback, input responsiveness,
  hit-stop, VFX/SFX layering). Use when creating HUDs, menus, input bindings,
  cameras, movement, combat feel, or interaction polish.
---

# Roblox UI & Game Feel

Use these standards whenever building interfaces or tuning gameplay feel:

1. **Responsive Layout First (All Screen Sizes):**
   - Default to `UDim2.fromScale(...)` for sizing and positioning rather than hardcoded pixel offsets.
   - Use `UIAspectRatioConstraint`, `UISizeConstraint`, `UIListLayout` / `UIGridLayout`, and `UIPadding` so buttons, cards, and HUD bars stay crisp across phones, tablets, ultrawide monitors, and consoles.
   - Avoid tiny touch targets on mobile; keep interactive controls comfortably clickable/tappable with clear hover/press visual states.

2. **Roblox ScreenGui Lifecycle & Safe Areas:**
   - Set `ResetOnSpawn = false` on persistent HUD `ScreenGui`s so UI state does not wipe or duplicate on character respawn.
   - Respect topbar/notch safe areas (`ScreenInsets` / `SafeAreaCompatibility`) and test both landscape and narrow mobile viewports.
   - Use `ContextActionService` or `UserInputService` cleanly—always check `gameProcessedEvent` before triggering gameplay actions on raw key/click input so typing in chat or UI boxes doesn't fire abilities.

3. **Multi-Device Visual Verification:**
   - Pair UI changes with Studio MCP's built-in `rbx-device-simulator-lua` skill and `screen_capture` to visually inspect phone, tablet, and desktop layouts instead of assuming scaling works.

4. **Gameplay Feel & Juice:**
   - Replace instant snaps or flat linear movement with eased `TweenService` motion, layered audio/particles, and forgiving input timing.
   - Read [game-feel-checklist.md](./references/game-feel-checklist.md) whenever tuning movement, combat impacts, pickups, cameras, or button/menu juice.
