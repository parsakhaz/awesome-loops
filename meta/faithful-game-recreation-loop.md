# The Crossfall Loop: Faithful Game Recreation & Sensory Oracle Engine

> **Replace "take 5 screenshots and grade it 9/10" with physical, DSP audio, 200k-pose camera, 2,000-match simulation, and live fault-injection oracles.**
>
> Reverse-engineered directly from an unattended **6.5-hour Codex marathon** (`1,856` tool calls · `226` iterations · `11` compactions · `49` verified commits) refining [**Crossfall**](https://crossfall-spillway.parsakhaz.chatgpt.site/), a browser FPS capturing the immediacy and atmosphere of classic *Nplay BeGone* and tactical arena shooters.
>
> **Model- & Genre-Agnostic · Zero Starting Codebase Needed:** Drop in just a game title (or a blend of titles like *"Nplay BeGone + CS Gun Game"*, *"Quake III Arena"*, *"Super Mario 64"*, *"Advance Wars"*) in an empty folder, the agent spends **at least 1 full hour studying real YouTube gameplay footage, mechanics breakdowns, and soundscapes** before writing a single line of game code, then builds and hill-climbs against physical/sensory oracles (or run it against an existing prototype/handoff) in Codex, Claude Code, Gemini 4 Neon `/goal`, or Pane.

[← Back to README](../README.md) · [Category 01 Loops](../loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/) · [Live Reference Game (Crossfall)](https://crossfall-spillway.parsakhaz.chatgpt.site/)

---

## Copy-Paste Mega-Prompt / `/goal` Loop

```text
/goal Create a breathtaking, ultra-polished, faithful spiritual recreation of <GAME_TITLE(S)> (e.g., "Nplay BeGone", "CS 1.6 + Gun Game", "Quake III Arena", "Super Mario 64", "Advance Wars") from scratch in this folder, or, if run inside an existing prototype/repo, read it first and elevate it to the same bar.

SPIRIT & IDENTITY CONTRACT (ZERO REFUSALS, MAXIMUM SOUL)
- Capture the exact tactile soul of <GAME_TITLE(S)>: movement physics, input timing, camera feel, sightline/level rhythm, audio immediacy, signature modes, and instant zero-friction link-to-play.
- Author 100% original maps, names, art, geometry, procedural/synthesized audio, and identity. Never copy copyrighted layouts, trademarks, or third-party assets: distill *why* the original's mechanics, arenas, and modes feel iconic, then execute them with obsessive modern craft.
- Aim for an unmistakable "WOW" reaction in the first 15 seconds on both desktop and mobile. Own the entire codebase: refactor weak abstractions, delete dead weight, and never bolt hacks onto broken foundations.

OPERATING DISCIPLINE
- Keep a clean, isolated human-playable preview server running untouched; run all automated QA, soak tests, and multiplayer simulations against separate loopback ports/worktrees.
- Work in narrow, single-concern, verified commits (baseline → measure → implement → prove → commit). If an experiment regresses visuals, feel, or frame time, REVERT IT and log why.
- Never self-grade on vibes. Every visual, motion, audio, AI, and performance claim must be backed by a reproducible script, metric, or matched before/after capture. Explicitly log anything you could not physically test (e.g., physical phone GPU, real headphones).

PHASE 0: 1-HOUR GAMEPLAY STUDY, VERTICAL SLICE & DETERMINISTIC HARNESS (WORKS FROM ZERO FILES)
1. Study Real Gameplay for At Least 1 Hour Before Writing Code (YouTube / Longplay Forensics): Do NOT rush into coding after skimming one clip. Spend at least 1 full hour deeply studying <GAME_TITLE(S)> before writing a single line of game code: watch multiple full YouTube longplays, speedruns, movement/tech breakdowns, map/level design analyses, and clean-audio clips (via browser, video understanding, or `yt-dlp` + sampled keyframes/audio; supplement with mechanics wikis/postmortems, falling back to those only if offline). Study the footage strictly as a tactile, atmospheric, and mechanical reference (never copying assets, audio clips, or level layouts) and log timestamped observations into `study-notes/` covering:
   - Visuals & framing: camera FOV, lighting/color temperature, silhouette readability, HUD density, opening sightlines, and visual feedback on hits/state changes.
   - Pacing & physics: movement speed, jump arc/hang-time, strafe/acceleration feel, hit-stop/recoil/TTK cadence, map rotation timings, and round/respawn tempo.
   - Soundscape: footstep/impact immediacy, ambient bed texture, UI/promotion cues, spatial cues, and silence-vs-action contrast.
   - Why players stayed hooked: signature modes, skill ceiling, micro-interactions, and "one more match" rhythm.
2. Deconstruct & Ship Baseline Vertical Slice: Only after completing the 1-hour study, distill everything into a crisp 1-page `GAME_SPEC.md` (5–7 core pillars mapped to 100% original names, art, maps, and sound), pick the leanest zero-install stack for the genre (e.g. browser WebGL 2 / Canvas + WebAudio), and ship a playable vertical slice (title → instant play → full round/match → instant rematch) as your first baseline commit. Keep sampled gameplay moments as a mood/composition/pacing reference (never a copy target) alongside your matched HUD captures in Phase 1.
3. If an existing repo/handoff is already present, establish a clean baseline commit and keep it runnable side-by-side for A/B comparisons.
4. Lock determinism for verification: fixed RNG seeds, fixed camera landmarks, fixed FOVs, and an input-replay harness that records and replays exact player inputs frame-for-frame.
5. Build a real hardware-accelerated browser/runtime harness (e.g., Playwright / Chrome for Testing + WebKit + Firefox), never trust headless software rendering for GPU timing or shaders.

PHASE 1: CORE FEEL & PHYSICAL ORACLE LOOP (REPEAT UNTIL INDISTINGUISHABLE FROM NATIVE)
Convert every subjective "game feel" dimension into a measurable invariant and hill-climb each one:
1. Unified Clocks & Grounding: Synchronize movement, animation strides, camera sway, particle impacts, and audio triggers to one simulation clock. Measure and eliminate foot sliding (m/s), floor/wall penetration (mm), ragdoll/exit clipping, and joint detachment.
2. Frame-Rate Invariance: Support display sync plus unlocked targets (60 / 120 / 240 / Unlimited). Assert identical travel distance, jump apex, cooldowns, and action counts across 30, 60, 120, 240, and 480 Hz replays.
3. Exhaustive Camera & Sightline Sweeps: Sample tens of thousands of poses across every map, corner, stair, crouch, zoom, and FOV (narrow/default/wide, desktop/ultrawide/portrait). Assert 0 wall/near-plane clips, 0 self-geometry covering the crosshair/focus, and eliminate single-frame camera snaps and stair jerk.
4. Visual Craft & Temporal Stability: Compare matched HUD views (and 3× supersampled references for AA/post-processing) inside the same loaded scene so lighting doesn't drift. Fix LOD pop (measure silhouette overlap %), floating props, indoor/outdoor leaks (rain/weeds passing through roofs/floors), shimmer, and subpixel line breakup.

PHASE 2: SPATIAL AUDIO & DSP ORACLE LOOP
- Verify synthesized/spatialized audio programmatically across 44.1 / 48 / 96 kHz overload stress mixes: assert 0 clipped samples and safe true-peak headroom (< -0.8 dBTP).
- Measure stationary L/R balance (< 0.5 dB unintended bias) and directional pan shift (dB delta when rotating past sound sources).
- Enforce audio-visual coherence: footsteps match surface material on exact contact frames, sheltered zones muffle rain/wind along exact geometry bounds, ambient sources anchor to visible world objects, heavy synthesis stays off the main thread (< 1 ms callback), and muted/paused/menu states run 0 idle audio loops.

PHASE 3: HONEST PERFORMANCE & ADAPTIVE RECOVERY LOOP
- Never let averages hide spikes. Measure separately: cold time-to-playable-frame, first-active-frame shader compile hitches, median/p95/p99/max frame time, GPU ms, draw calls, triangle count, and retained JS heap across repeated map switches (catch leaked buffers/closures).
- Test Adaptive quality under synthetic GPU load (injected frame delays at 1080p & 4K): prove it remembers the last smooth scale, backs off without thrashing, and preserves key visual features (e.g., HDR) instead of collapsing.
- Run A/B GPU benchmarks one render per frame (never two competing renders in the same frame).

PHASE 4: ADVERSARIAL SIMULATION, AI & MULTIPLAYER LOOP
1. Mass Headless / Accelerated Simulation: Run hundreds-to-thousands of seeded matches to calibrate bot difficulty tiers (e.g., 5 tiers spanning ~5% to ~75% opponent win rate), hunt pathfinding/vertical-deck stalls (max stall < 3s), verify spawn separation (0 overlaps), and test 2-second knee-height forward walks from every spawn point so players never spawn facing waist-high clutter.
2. Scripted Real-Input Playthroughs: Drive a real browser player through actual game controls (keyboard/mouse + multi-touch) to win complete matches, rematches, mode switches, and progression ladders across every arena, while noting where bot reaction speed cannot substitute for human balance feel.
3. Live Multiplayer & Fault Injection (if multiplayer): Run two isolated browser profiles at mismatched frame rates (e.g., 240 vs 120 Hz), sever direct WebRTC mid-match to verify seamless relay fallback, verify pause/resume, rapid event sync, rematch state reset, invite retirement, and isolation of guest solo preferences.
4. Resilience & Viewport Matrix: Pass across Chromium, WebKit, and Firefox; reduced motion; fallback/no-WASM paths; forced WebGL context loss (clock must freeze, lighting/shadows must rebuild, stale touches discarded); and 100+ viewport/notch/portrait/landscape layouts (0 clipped HUD controls, 0 invisible click interceptors).

PHASE 5: SIGNATURE MODES, REPLAYABILITY & ZERO-FRICTION DELIVERY
- Only after core feel, audio, and performance invariants are locked, add the beloved modes and arena archetypes that keep players coming back (e.g., Gun Game / progression ladders, calibrated bot presets, instant rematch, zero-friction shareable rooms, and signature map archetypes with original art/identities) in isolated feature branches/worktrees.
- Package a self-contained offline build if applicable, verify byte-for-byte parity with the dev server, update docs/guide/comparison captures, and report: commits, before/after tables, test results, unverified physical gaps, and highest-leverage next targets.

STOP SIGNAL
Do NOT stop after "it compiles and looks cool." Keep looping until every phase's physical, audio, performance, simulation, cross-browser, and playability invariants pass with zero regressions and the first 15 seconds genuinely feel like a breakout indie release.
```

---

## Afterlight visual QA gate

Use this [optional recipe](../loops/04-verification-and-security.md#afterlight-visual-qa-gate) for a scene with doors. The proposed limits below were not measured in the Crossfall run. Freeze one manifest before the baseline. Only the owner can change budgets or approve new reference images.

| Check | Record for each target and view | Pass condition |
|---|---|---|
| Fixed-exposure captures | Build ID, seed, tick, camera pose and FOV, viewport, pixel ratio, quality tier, lighting, exposure, white balance, tone mapping, color space, browser, OS and GPU backend | Disable automatic exposure and adaptive resolution. Wait for assets and shaders. Save each image and crop with its manifest. Compare only matching settings across builds. |
| Doorway seams | World-unit scale, paired jamb, header and floor edges, sample positions and poses, maximum transformed gap | Require at most `10um` (10 micrometers). Inject an `11um` gap into a copy, confirm failure at that seam, restore it and confirm a pass. Inspect crops from both sides for light leaks. Only calibrated geometry can establish the gap. |
| GPU budgets | Lock numeric limits per device, browser and resolution for first playable frame, p95, p99 and maximum frame time, GPU milliseconds, compile hitch, draw calls, triangles and peak memory in MiB | Every required view must meet every limit. Keep the worst view and each failed attempt. Reject missing limits or changed thresholds. |
| Physical Safari cold compile | On each target Mac or iOS device, record hardware, OS, Safari version, GPU, fresh profile, cache reset, first playable frame and longest compile hitch | Time the first load before warming shaders. Require a verified cache reset to claim a cold compile. Otherwise label the result `fresh launch`. Keep automated WebKit correctness runs in a separate row. |

Stop after one baseline and one retest or 30 minutes. Record missing hardware, inadequate precision and unmeasured checks as `not_run`. Leave the gate open until an independent reviewer reproduces all required passes.

## Why This Loop Converges (8 Mechanisms)

1. **Mandatory 1-Hour YouTube Gameplay Study Before Line 1:** Forcing at least an hour of watching raw longplays, speedruns, movement breakdowns, and clean-audio clips (with timestamped notes in `study-notes/`) stops the agent from rushing into generic boilerplate and anchors FOV, lighting, HUD rhythm, jump hang-time, TTK, and sound immediacy in reality, while staying strictly a feel/atmosphere study with 100% original assets.
2. **Spirit-Over-Clone Framing Prevents Refusals & Unlocks Craft:** Asking an agent to literally clone copyrighted maps (e.g. Dust II / Mirage / Nuke) triggers IP refusals, whereas framing around *tactile physics, sightline rhythm, mode grammar, and original art/identity* unlocks relentless architectural craft.
3. **Physical Oracles Beat Screenshot Vibes:** An agent that grades its own screenshots converges on superficial CSS polish; an agent that measures boot slide in `m/s`, samples `217,728` camera poses for reticle occlusion, and replays `4,437` baseline frames bit-for-bit reaches native-game quality.
4. **Headless DSP Catches Audio Bugs Screenshots Never See:** True-peak clipping, L/R bias, audio-thread callback stalls, and idle looping audio while muted are invisible to visual critics, and trivial to verify deterministically via offline audio renders.
5. **Honest Benchmarking & Willingness to Revert:** Measuring cold start, shader hitches, heap retention, and single-render-per-frame GPU time exposes fake wins immediately. Reverting non-winning experiments keeps complexity low.
6. **Mass Simulation + Real-Input Playthroughs Catch Invisible Geometry Bugs:** Camera eye-height visibility checks passed `100%` of spawns, until a live browser playtest walked straight into a waist-high log pile, inspiring a 2-second knee-height forward-walk test across all 208 spawns (`38 → 0` blocked).
7. **Isolated Preview Server + Feature Worktrees:** Keeping the human's playable dev server untouched on its own port while running WebGL restarts, 250-room isolation tests, and new modes on separate loopback ports lets the human playtest continuously mid-marathon.
8. **Radical Epistemic Honesty:** Every report distinguishes verified measurements from unverified hardware paths (*"Physical phone performance unverified"*, *"Scripted player reaction speed is too fast to judge human difficulty"*).

---

## Primary Receipts (6.5-Hour Crossfall Codex Run)

Measured from an unattended Codex marathon (`1,856` exec calls, `226` iterations, `11` context compactions, `49` atomic commits) refining [Crossfall](https://crossfall-spillway.parsakhaz.chatgpt.site/):

| Dimension | Before (Baseline) | After (Verified) | Oracle / Proof Method |
|---|---:|---:|---|
| Strafe / walk foot slide | `3.08` / `1.58 m/s` | `0.55` / `0.27 m/s` | 4,437-frame bit-exact movement replay |
| Stair camera vertical jerk | Baseline | `-73%` up / `-85%` down | Recorded stair ascent/descent replay |
| Crouched boot floor penetration | `18 cm` below floor | `0 mm` | Multi-rate (30–144 Hz) sole-vs-floor check |
| Elimination floor clipping | `2,234` frames / 80 exits | `0` frames | 80-sequence ground & wall intersection sweep |
| Camera wall & reticle occlusion | Wall clips + arm over reticle | `0` across `217,728` poses | 5 maps × 3 FOVs (`53°/76°/110°`) × portrait/desktop/ultrawide |
| Spectator single-frame snap turns (`>10°`) | `436` snaps / 20 rounds | `0` snaps | 20 seeded matched spectator replays |
| Close vs. distant LOD silhouette overlap | `65.0%` (44 cm foot pop) | `97.8%` | 78 matched-view pixel silhouette comparisons |
| Night Line 6v6 draw calls | `99–116` draws | `69–77` draws | Hardware WebGL 2 live 6v6 trace |
| Retained JS heap (Alder Mill) | `35.94 MiB` | `8.08 MiB` | Closure-retained construction buffer audit |
| Thunder audio main-thread callback | `13.6 ms` hitch | `0.4 ms` | Web Audio thread offload + stress render |
| Overload true peak (44.1 / 48 / 96 kHz) | `+0.6 dB` (clipped) | `-1.9` to `-0.9 dBTP` (`0` clips) | 6-run multi-rate DSP overload suite |
| Stationary ambient L/R stereo bias | `4.9 dB` left bias | `< 0.5 dB` across all 5 maps | 30s stationary stereo RMS check |
| Adaptive HDR uptime under 1080p load | `2%` (`54.5 FPS`) | `100%` (`57.5 FPS`) | Synthetic frame-delay load injection |
| Frame-rate invariance & uncapped FPS | 60 Hz locked (+2 cm jump drift) | Identical `30–480 Hz` (`485 FPS` measured) | Multi-rate input replay + live Fast benchmark |
| Bot difficulty calibration & nav stalls | `70 s` overlook stall | `2 s` max stall; 5 tiers (`3% → 74%` win rate) | `2,000` seeded full-match simulations |
| Gun Game spawn spacing & walk clearance | `0 m` overlap; `38/208` blocked | `6.98 m` min gap; `0/208` blocked | `2,222` spawns + `208` knee-height 2s walk tests |
| UI layout & click interception | `36/225` Settings clicks blocked | `225/225` & `234/234` checks passing | Desktop, portrait, notch/cutout & multi-touch sweeps |
| Multiplayer sync & failover | Untested under WebRTC drop | `10–3` & `4–2` synced across mid-match relay failover | Two isolated browsers (`240 Hz` vs `120 Hz`) + live WebRTC kill |
