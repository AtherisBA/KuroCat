# Spec: 4 new cat expressions (3D engine)

Add four short expressions to the 3D cat: **shock**, **grumpy**, **star_eyes**, **shy**.
Model each on the existing demos in `src/catEngine3d.ts` (`triggerHappyDemo`,
`triggerCrossDemo`, `triggerCuriousDemo`): a public `triggerXxxDemo(durSec)` that wakes
the cat gently (`this.wake('gentle'); this.wakeAt = -100;`), clears conflicting state
(`isCross`, `annoy`, `curiousUntil`, other new expressions), sets an `xxxUntil = elapsed + durSec`
timer, and is rendered in the per-frame update by easing a 0..1 amount toward target
(use the existing `approach()` helper) so it fades in/out smoothly. Never show any of them
while asleep or in privacy mode. Triggering one cancels the others.

## The expressions

1. **shock** — `triggerShockDemo(durSec = 1.8)`
   - pupils dilate (larger + rounder for the duration), eyes open wide (no squint/blink),
   - ears pressed back/flattened, a quick upward hop (`sSquash.kick`),
   - spawn the existing `'bang'` fx above the head (same style as the existing bang usage).
2. **grumpy** (side-eye) — `triggerGrumpyDemo(durSec = 4.0)`
   - upper eyelids half-closed (~0.55 lid droop, reuse the eyeSquint/lid mechanism),
   - pupils shifted toward one side (pick the side away from the cursor) and held there,
   - mouth flat (render as the `flat` mouth shape for the duration, then restore the skin's mouth),
   - slow irritated tail flicks; no anger mark (that stays exclusive to Cross).
3. **star_eyes** — `triggerStarEyesDemo(durSec = 2.8)`
   - temporarily render pupils as the existing `'star'` pupil shape, slightly enlarged,
     then restore the skin's own pupil shape when it ends (do not mutate the skin config),
   - spawn 3–5 `'sparkle'` fx around the head over the duration, small happy bounce.
4. **shy** (embarrassed) — `triggerShyDemo(durSec = 3.0)`
   - strong cheek blush (force blush visible, ~1.4× its normal scale/opacity),
   - eyes squeezed into happy "^ ^" arcs (reuse the existing happy-arc eye rendering),
   - head ducked down and slightly tilted, ears slightly lowered.

## Automatic triggers

- `src/agentCompanion.ts`:
  - status `done` → `triggerStarEyesDemo(2.8)` (fallback to `triggerHappyDemo` if missing).
  - status `error` → `triggerShockDemo(1.8)`, then 1.9 s later `triggerCrossDemo()` — but only
    if the status is still `error` at that moment (fallback: `triggerCrossDemo` immediately).
  - status `waiting` that is still `waiting` after 45 s → `triggerGrumpyDemo(4.0)`,
    repeat at most every 45 s while still waiting; cancel the timer when status changes.
- `src/catEngine3d.ts` (local, from real input):
  - 6+ Backspace/Delete key-downs within 2 s → shock (cooldown 20 s).
  - Chin scratch held longer than 2.5 s, or 3 boops within 6 s → shy (cooldown 15 s).
    Hook into the existing chin-scratch and boop handling.

## Wiring

- `AgentCompanionTarget` (agentCompanion.ts): add optional `triggerShockDemo?`,
  `triggerGrumpyDemo?`, `triggerStarEyesDemo?`, `triggerShyDemo?`. In `dispatchAction`
  add cases `shock`, `grumpy`, `star_eyes`, `shy`; if the method is missing (2D engine)
  fall back to cross / cross / happy / happy respectively.
- `src-tauri/src/mcp.rs`:
  - `normalize_action`: add `"shock" | "surprised" | "shocked" | "wow" => "shock"`,
    `"grumpy" | "side_eye" | "sideeye" | "annoyed" => "grumpy"` (remove `"grumpy"` from the
    angry aliases), `"star_eyes" | "star" | "stars" | "starry" | "excited" => "star_eyes"`,
    `"shy" | "blush" | "embarrassed" => "shy"`.
  - `trigger_action` schema enum and the error text: add the four names.
  - the doc comment listing actions (~line 27).
- Menu (`menu.html`, `src/menuMain.ts`, `locales/*.json`): in the **Interact** tab add a row
  "Expressions" with 4 small buttons (😳 Shock, 😒 Grumpy, 🤩 Star eyes, 😊 Shy). Clicking
  emits the Tauri event `kuro-agent-event` with payload
  `{ "kind": "action", "action": "<name>", "source": "Menu" }` using `emit` from
  `@tauri-apps/api/event` (main.ts already listens to `kuro-agent-event`). Add i18n keys
  to every locale file (English text is fine for non-English files).

## Out of scope
- 2D renderer (`catEngine.ts`), Android, OBS-specific changes beyond what compiles.

## Acceptance
- `npx tsc --noEmit` and `npx vite build` pass.
- Rust changes compile (verified later in CI; keep them minimal and mirror existing code).
- Existing expressions and the idle loop behave exactly as before when none of the
  new triggers fire.
