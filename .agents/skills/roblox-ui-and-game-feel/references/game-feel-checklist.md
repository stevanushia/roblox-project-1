# Game-Feel & Polish Checklist (Roblox Luau)

Apply these primitives to make interactions feel responsive and satisfying rather than stiff:

1. **Motion & `TweenService` Curves:**
   - Use `Enum.EasingStyle.Quad`, `Quint`, or `Back` (`Out` for snappy arrivals/pop-ins, `InOut` for transitions) instead of `Linear` for UI panels, popups, and pickups.
   - Keep UI feedback fast (`0.08s`–`0.22s`) so menus never feel sluggish.
   - Add subtle scale/color response on hover, press, and reward collection.

2. **Input Forgiveness (Movement & Actions):**
   - **Coyote Time (~0.08s–0.14s):** Allow jumps or edge actions briefly after leaving a ledge.
   - **Input Buffering (~0.10s–0.15s):** Queue early jump/attack presses made right before landing or cooldown completion and trigger on the first valid frame.
   - **Cancel Windows:** Let players cancel recovery frames with movement or dodge where appropriate so controls feel snappy.

3. **Impact & Weight:**
   - **Camera Trauma / Shake:** Add short, decaying rotational/positional camera shake on heavy hits, explosions, or landings (keep toggleable for accessibility).
   - **FOV Kick:** Brief, subtle camera `FieldOfView` widen/snap on dashes, boosts, or big strikes.
   - **Hit-Stop / Micro-Pause:** Brief local impact freeze or animation speed dip on critical hits to sell weight (never freeze server simulation for all players).

4. **Layered Feedback Rule:**
   - Every meaningful player action should combine at least **two** feedback channels:
     - **Visual:** Particle burst, highlight flash, floating number, or squash/stretch.
     - **Audio:** Crisp `Sound` effect with subtle `PlaybackSpeed` randomization (`0.95`–`1.05`) to prevent ear fatigue.
     - **UI / Haptic:** HUD counter tween or `HapticService` pulse on supported controllers/mobile.
