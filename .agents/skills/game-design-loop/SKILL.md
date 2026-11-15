---
name: game-design-loop
description: >-
  Structure Roblox game concepts, core gameplay loops, economy progression, and
  playable MVP milestones before writing code. Use when brainstorming a new
  Roblox game, designing new gameplay systems, or scoping feature milestones.
---

# Roblox Game Design & Core Loop Checklist

Before scaffolding major scripts or systems for a new Roblox game or feature, align on these 5 pillars:

1. **Core Loop (30-Second to 5-Minute Cycle):**
   - Map the loop clearly: `Action -> Immediate Feedback -> Reward -> Upgrade / Goal -> Harder or New Challenge`.
   - If the base 30-second action isn't fun on an empty Baseplate, refine the mechanic before adding shops, pets, or quests.

2. **First-60-Seconds Onboarding:**
   - A new player joining the experience should understand what to do within seconds without reading paragraphs of tutorial text.
   - Use clear spatial cues (arrows, highlights, glowing zones, immediate starter objective) and give an early win fast.

3. **Progression & Economy Balance:**
   - Pair every **faucet** (coins, XP, drops earned) with meaningful **sinks** (upgrades, unlocks, crafting, prestige/rebirth, consumables) so currencies don't inflate into irrelevance.
   - Identify what keeps players returning on Day 2 and Day 7 (collection, mastery, social cooperation/competition, or live-ops events).

4. **Multiplayer & Social Hooks (Roblox Native Strength):**
   - Decide early how players interact in the same server: co-op, PvP, trading, spectating, leaderboards, or shared world events.
   - Ensure early-game and late-game players can coexist without griefing or empty-server deadlocks.

5. **Playable Vertical Slice (MVP First):**
   - Break work into small, playable milestones rather than building every menu and meta-system up front:
     - **Slice 1:** Core movement/interaction + win/reward trigger playable in Studio.
     - **Slice 2:** Loop progression + basic HUD + sound/VFX feedback.
     - **Slice 3:** Persistence (`DataStoreService`), polish, and monetization/live-ops hooks.
