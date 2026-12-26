# Delusional & God-Tier Mega-Prompts

> High-leverage, single-shot or multi-hour audit prompts that challenge every assumption, recover formal semantics, and push models to do things that feel impossible.

**20 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Loop Hunter: OSINT & Search-Expert Strategy for Finding Great Loops](#meta-loop-hunter): Model-agnostic search-expert playbook combining X advanced dorks, screenshot-prompt vision reading, quote-tweet/reply graphs, YouTube Up-Next & comment mining, GitHub-wide code/gist dorks, and HN/Reddit/Substack Google dorks.
- [The Crossfall Loop: Faithful Game Recreation & Sensory Oracle Engine](#crossfall-faithful-game-recreation-loop): Drop in just a game title (zero starting codebase needed), spends ≥1 hour studying YouTube gameplay footage before coding, then builds and hill-climbs a faithful spiritual recreation using physical, DSP audio, 200k-pose camera, 2,000-match AI, and WebRTC oracles.
- [Two-Prototype Game Fusion & Visual Hill-Climb Master Loop](#prototype-fusion-visual-hillclimb-master-loop): Fuse two rough older-model prototypes into one indie-hit-quality game from scratch, combining the Master Prompt (extract the 10% gold), $100M Finish-Line / Scrap-and-Rebuild, and a 5+ round Playwright visual review-compare-iterate loop.
- [Your Prompts Should Feel a Little Delusional](#delusional-prompts-manifesto): Four one-line 'delusional' catalysts that unlock non-linear leaps in speed, simplicity, and correctness.
- [The Master Prompt (Fix Any Vibecoded Project)](#master-prompt-fix-vibecoded): Read every raw prompt & transcript ever written for a project, infer the real 10% intent, and ruthlessly rebuild simplicity.
- [MVP → $100M Production Finish-Line Orchestrator](#mvp-100m-finish-line-orchestrator): Hand a prototype to an orchestrator whose /goal is to boil the ocean and beat real-world competitors.
- [Recover My Program's Minimal Semantic Model](#minimal-semantic-model-recovery): Extract formal state, transitions, dependencies, hidden nondeterminism, and split refactors into 'provably equivalent' vs 'trust me'.
- [Delusional Prompt Maxxing Toolkit (Ranked One-Liners)](#delusional-prompt-maxxing-list): High-density single-sentence vectors targeting race conditions, fuzzing, memory, and unrepresentable bug states.
- [The Codebase Ownership Unlock (Anthropic Fable 5.2 Finding)](#anthropic-ownership-unlock): One sentence in CLAUDE.md / system prompt that shifts an agent from polite guest to proactive owner (5× more cleanup).
- [Alex Albert's New-Model Full-Project Audit](#new-model-full-project-audit): Run this simple whole-repo sweep every time a smarter frontier model drops.
- [Delete → Simplify → Optimize → Automate Hierarchy Audit](#prefer-deleting-over-simplifying): Force the model to challenge weak assumptions and prioritize deletion above all else.
- [Scrap & Implement the Elegant Solution (+ Grill & Diff-Proof)](#boris-scrap-and-implement-elegant): Three high-leverage follow-up prompts popularized by Claude Code's creators to turn working drafts into pristine code.
- [Theo's Boldness Suffix & Psychosis-Check Calibration](#theo-bold-recommendations-suffix): Push models past timid incrementalism, while asking them to push back if an idea is truly unhinged.
- [1000× Your Game: Blind-Judge Footage-Comparison Gauntlet Loop](#mattshumer-1000x-game-gauntlet-loop): Orchestrate GPT-6.3 Astra Persistent Codex sub-agents with visual playtesting, real web footage baselines, an independent blind judge, and per-subcomponent gauntlet fan-out ("make me cry happy tears").
- [Cinematic City (`cinematic-blender-shots` Skill): 21-Agent Pure-Code 8K Photoreal Blender Loop](#cinematic-city-21-agent-8k-blender-code-loop): 'Measure, do not guess. Then look at actual pixels, not previews.' 21 Claude agents wrote 100% procedural Blender code (zero downloaded assets) to render 10 seconds of 8K Midtown Manhattan on a fanless MacBook Air.
- [Anthropic 100+ Opus 5.6 Manhattan Swarm (`bikearoundnyc.com`): Micro-Scoped Workers + Self-Built Robot Cyclist QA Loop](#anmoltukrel-100-agent-manhattan-robot-cyclist-swarm): Scale a 3D world-building swarm past 100 agents by giving each worker one hyper-narrow job (trees only, 670 bike docks only), having agents build an autonomous 'robot cyclist' tester that rides the map to find stuck spots, and dedicating a separate 2-agent squad strictly to 'make it faster'.
- [Alex Albert's Reference-Study & Picky-Expert Fresh-Subagent Visual Critique Prompt (Opus 5.6 3D/Game Loop)](#alexalbert-opus-3d-reference-critic-loop): Verbatim multi-hour quality prompt from Anthropic's Head of Claude Relations: study real references first, disable early quitting ('as many hours as you need'), check consecutive frames for flicker, scrap weak parts, and force a fresh picky-expert subagent critique pass after 'done'.
- [100 Rounds, and the Original Can Win: Champion-vs-Challenger Visual Polish](#voxyz-100-round-original-can-win): Give the model permission to lose. Up to 100 committed rounds, the best version stays until something beats it, and the loop stops when it starts going in circles.
- [Keep It Crash-Free: Felix Rieseberg's Goal Behind the Goal](#rieseberg-keep-it-crash-free): Ask for the state you want to stay true, then ask what the agent needs to own it. Hand over the crash reports before you hand over the goal.
- [100 Agents, 10 Agents, 1 Agent: The Same Boss Fight in the Same Hour](#santa-boss-fight-100-10-1-agents): One prompt, one shared folder, one group chat, a hard stop at 60 minutes. All three games are playable, so you can judge the swarm yourself.

---

<a id="meta-loop-hunter"></a>
## Loop Hunter: OSINT & Search-Expert Strategy for Finding Great Loops

*Model-agnostic search-expert playbook combining X advanced dorks, screenshot-prompt vision reading, quote-tweet/reply graphs, YouTube Up-Next & comment mining, GitHub-wide code/gist dorks, and HN/Reddit/Substack Google dorks.*

- **Author / Source:** parsakhaz/awesome-loops (Meta-Loop) · [https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md](https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code`, `Codex`, `Ralph` · **Discovery Channels:** `meta`, `youtube`, `oss-forensics`, `x-grok`

```text
Hunt like an elite OSINT / search expert for genuinely ambitious, mind-blowing AI loops, prompts, multi-hour goals, swarms, and autonomous systems someone can kick off and walk away from. Assume every great loop you miss costs thousands of dollars and thousands of hours.

INTENT & TASTE BAR (skip generic "fix lint" & prompt-engineering fluff):
Look for (1) delusional ambition or ultra-dense framing, (2) real convergence mechanics (why it doesn't spin or hallucinate), (3) primary real-world receipts (PRs, hours run, % gains, CVEs, discoveries, revenue), and (4) novelty vs `catalog.json`.

SEARCH-EXPERT DORK & GRAPH PLAYBOOK:
1. X / Twitter + Grok (Native Dorks + Graph + Screenshot OCR):
   - Outcome + floor: ("ran for" OR "while I slept" OR "overnight") ("/goal" OR "claude code" OR "codex" OR "neon" OR "swarm") min_faves:50 -filter:replies
   - Receipt-backed GitHub drops: ("loop" OR "/goal" OR "autoresearch" OR "AGENTS.md") url:github.com min_faves:30
   - Screenshot-only prompts (huge blind spot of text search!): ("woke up to" OR "ran overnight" OR "/goal" OR "prompt") ("claude" OR "neon" OR "codex") filter:images min_faves:50 → read images with vision!
   - Quote-tweet & reply graph: quoted_tweet_id:<id> and conversation_id:<id> min_faves:10 under viral seeds.
   - Temporal slicing (`since:`/`until:`) + escalating Grok exclusion/taste-seeded waves.
2. YouTube (Up-Next Recommendation Graph + Descriptions & Top Comments + Transcripts):
   - Walk 1–2 hops of YouTube's "Up Next" sidebar from top seed videos to uncover small practitioner channels keyword search never ranks.
   - Mine video descriptions & pinned/top comments first (zero 429s; packed with repos, gists, viewer loops), plus Google `site:youtube.com/watch` dorks and full transcripts.
3. GitHub Global Code, Gist & PR Forensics:
   - Code dorks: `filename:program.md "keep or revert"`, `filename:GOAL.md`, `path:.claude/commands`, `path:.agents/skills`, `filename:AGENTS.md ("benchmark" OR "rollback")`, plus `site:gist.github.com` dorks and merged PR burst analysis across high-velocity AI-native orgs.
4. Google Advanced Dorks (HN, Reddit, Substacks, Sitemaps):
   - `site:news.ycombinator.com`, `site:reddit.com/r/ClaudeAI` / `r/codex` / `r/LocalLLaMA`, `site:substack.com`, `site:lesswrong.com`, `site:arxiv.org`, `intitle:"awesome" "loops"`, and full `sitemap.xml` crawls of top AI lab & company eng blogs.
5. Non-Coding Frontiers & 3-Way Snowballing:
   - Hunt hard-oracle domains outside CRUD (security/CTF/bug-bounty, quant backtesting, hardware/RTL/FPGA/PCB, bio/physics/Lean 4, growth/revenue oracles, 24/7 personal ops). Pivot every hit 3 ways: author's other work, cited links/repos, and replies/comments. Stop a vector only after 3 consecutive refined queries hit saturation.

Full OSINT playbook & examples: meta/loop-hunter.md
```

- **Verifier / Stop Signal:** Every kept loop clears the human taste bar with a verbatim/faithful prompt, real convergence mechanism, primary source receipt URL, and logged dork/query lineage in `meta/discovery-ledger.tsv`.
- **Observed Outcome / Receipts:** Search-expert, model-agnostic discovery strategy combining X/GitHub/Google dorks, screenshot vision reading, YouTube Up-Next & comment graphs, and cross-platform snowballing, runnable by a human or any AI model.
- **Primary Links:** [receipt 1](https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md) · [receipt 2](https://github.com/parsakhaz/awesome-loops/blob/main/meta/discovery-ledger.tsv)

---

<a id="crossfall-faithful-game-recreation-loop"></a>
## The Crossfall Loop: Faithful Game Recreation & Sensory Oracle Engine

*Drop in just a game title (zero starting codebase needed), spends ≥1 hour studying YouTube gameplay footage before coding, then builds and hill-climbs a faithful spiritual recreation using physical, DSP audio, 200k-pose camera, 2,000-match AI, and WebRTC oracles.*

- **Author / Source:** parsakhaz (reverse-engineered from 6.5h Crossfall Codex run) · [https://github.com/parsakhaz/awesome-loops/blob/main/meta/faithful-game-recreation-loop.md](https://github.com/parsakhaz/awesome-loops/blob/main/meta/faithful-game-recreation-loop.md)
- **Ambition:** `delusional` · **Runtimes:** `Codex`, `Claude Code`, `Neon Swarm`, `Any Agent` · **Discovery Channels:** `meta`, `oss-forensics`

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
1. Study Real Gameplay for At Least 1 Hour Before Writing Code (YouTube / Longplay Forensics): Do NOT rush into coding after skimming one clip. Spend at least 1 full hour deeply studying <GAME_TITLE(S)> before writing a single line of game code: watch multiple full YouTube longplays, speedruns, movement/tech breakdowns, map/level design analyses, and clean-audio clips (via browser, video understanding, or `yt-dlp` + sampled keyframes/audio; supplement with mechanics wikis/postmortems, falling back to those only if offline). Study strictly as a tactile, atmospheric, and mechanical reference (never copying assets, audio clips, or level layouts) logging timestamped observations into `study-notes/` covering camera FOV, lighting/color temperature, silhouette readability, HUD density, movement/jump/TTK cadence, soundscape immediacy, and what keeps players hooked.
2. Deconstruct & Ship Baseline Vertical Slice: Only after completing the 1-hour study, distill those observations into a crisp 1-page `GAME_SPEC.md` (5–7 core pillars mapped to 100% original names, art, maps, and sound), pick the leanest zero-install stack for the genre (e.g. browser WebGL 2 / Canvas + WebAudio), and ship a playable vertical slice (title → instant play → full round/match → instant rematch) as your first baseline commit. Keep sampled gameplay moments as a mood/composition/pacing reference alongside your matched HUD captures in Phase 1.
3. If an existing repo/handoff is already present, establish a clean baseline commit and keep it runnable side-by-side for A/B comparisons.
4. Lock determinism for verification: fixed RNG seeds, fixed camera landmarks, fixed FOVs, and an input-replay harness that records and replays exact player inputs frame-for-frame.
5. Build a real hardware-accelerated browser/runtime harness (e.g., Playwright / Chrome for Testing + WebKit + Firefox), never trust headless software rendering for GPU timing or shaders.

PHASE 1: CORE FEEL & PHYSICAL ORACLE LOOP (REPEAT UNTIL INDISTINGUISHABLE FROM NATIVE)
1. Unified Clocks & Grounding: Synchronize movement, animation strides, camera sway, particle impacts, and audio triggers to one clock. Measure and eliminate foot sliding (m/s), floor/wall penetration (mm), exit clipping, and joint detachment.
2. Frame-Rate Invariance: Support display sync plus unlocked targets (60 / 120 / 240 / Unlimited). Assert identical travel distance, jump apex, cooldowns, and action counts across 30, 60, 120, 240, and 480 Hz replays.
3. Exhaustive Camera & Sightline Sweeps: Sample tens of thousands of poses across every map, corner, stair, crouch, zoom, and FOV (narrow/default/wide, desktop/ultrawide/portrait). Assert 0 wall/near-plane clips, 0 self-geometry over the crosshair/focus, and eliminate single-frame camera snaps and stair jerk.
4. Visual Craft & Temporal Stability: Compare matched HUD views (and 3× supersampled references for AA/post-processing) inside the same loaded scene. Fix LOD silhouette pop, floating props, indoor/outdoor leaks, shimmer, and subpixel line breakup.

PHASE 2: SPATIAL AUDIO & DSP ORACLE LOOP
- Verify synthesized/spatialized audio across 44.1 / 48 / 96 kHz overload mixes: assert 0 clipped samples and safe true-peak headroom (< -0.8 dBTP).
- Measure stationary L/R balance (< 0.5 dB bias) and directional pan shift (dB delta when rotating past sound sources).
- Enforce audio-visual coherence: surface-matched footsteps on contact frames, geometry-bounded shelter muffling, world-anchored ambient sources, off-main-thread synthesis (< 1 ms callback), and 0 idle loops when muted/paused.

PHASE 3: HONEST PERFORMANCE & ADAPTIVE RECOVERY LOOP
- Measure separately: cold time-to-playable-frame, shader-compile hitches, median/p95/p99/max frame time, GPU ms, draw calls, triangles, and retained JS heap across repeated map switches.
- Stress-test Adaptive quality with synthetic frame delays at 1080p & 4K: prove it remembers the last smooth scale, backs off without thrashing, and keeps HDR/key fidelity active. Run A/B benchmarks one render per frame.

PHASE 4: ADVERSARIAL SIMULATION, AI & MULTIPLAYER LOOP
1. Mass Simulation: Run hundreds-to-thousands of seeded rounds to calibrate bot difficulty tiers, eliminate vertical-deck/nav stalls (< 3s max), guarantee spawn separation, and verify 2-second knee-height forward walks from every spawn point.
2. Scripted Real-Input Playthroughs: Drive a real browser player through actual keyboard/mouse and multi-touch controls to win complete matches, rematches, and progression ladders across every arena.
3. Live Multiplayer & Fault Injection: Run two isolated browser profiles at mismatched rates (240 vs 120 Hz), sever WebRTC mid-match to verify live relay failover, pause/resume, rapid event sync, rematch reset, invite retirement, and guest preference isolation.
4. Resilience & Viewport Matrix: Pass Chromium, WebKit, Firefox, reduced motion, no-WASM fallback, forced WebGL context loss (clock freeze + lighting recovery + stale touch discard), and 100+ viewport/notch layouts (0 clipped controls, 0 invisible click interceptors).

PHASE 5: SIGNATURE MODES, REPLAYABILITY & ZERO-FRICTION DELIVERY
- Once core invariants are locked, ship beloved modes (e.g. Gun Game, calibrated bot presets, instant rematch, shareable rooms, original iconic arena archetypes) in isolated worktrees/branches, package an offline build with byte-for-byte parity, and report commits, before/after tables, and unverified hardware gaps.

Full playbook & 6.5h forensic receipt table: meta/faithful-game-recreation-loop.md
```

- **Verifier / Stop Signal:** Physical feel oracles (foot slide m/s, 4,437-frame bit-exact movement parity, 217k-pose camera/reticle sweeps), headless DSP audio checks (< -0.8 dBTP, <0.5 dB L/R bias, directional pan delta), p95/p99 + heap + synthetic-load adaptive recovery benchmarks, 2,000-match AI & 208-spawn walk-clearance simulations, scripted real-input playthroughs, cross-engine + WebGL-loss + 230-viewport matrix, and two-browser WebRTC→relay failover duels.
- **Observed Outcome / Receipts:** Reverse-engineered from a 6.5h unattended Codex run on Crossfall (1,856 exec calls, 226 iterations, 49 surgical commits): cut strafe foot-slide 3.08→0.55 m/s, stair camera jerk -73%/-85%, elimination floor clips 2,234→0, spectator snaps 436→0, LOD silhouette overlap 65%→97.8%, retained JS heap 35.9→8.1 MiB, thunder audio hitch 13.6→0.4 ms, Adaptive HDR uptime under load 2%→100%, bot nav stalls 70s→2s across 2,000 rounds, blocked spawns 38→0, plus 30–480 Hz frame-invariant uncapped FPS (485 FPS measured), 5 bot tiers, and a 10-stage Gun Game mode verified across WebRTC→relay failover.
- **Primary Links:** [receipt 1](https://github.com/parsakhaz/awesome-loops/blob/main/meta/faithful-game-recreation-loop.md) · [receipt 2](https://crossfall-spillway.parsakhaz.chatgpt.site/)

---

<a id="prototype-fusion-visual-hillclimb-master-loop"></a>
## Two-Prototype Game Fusion & Visual Hill-Climb Master Loop

*Fuse two rough older-model prototypes into one indie-hit-quality game from scratch, combining the Master Prompt (extract the 10% gold), $100M Finish-Line / Scrap-and-Rebuild, and a 5+ round Playwright visual review-compare-iterate loop.*

- **Author / Source:** Parsa Khazaeepoul (@parsakhaz) · [https://github.com/parsakhaz/awesome-loops/blob/main/loops/01-delusional-mega-prompts.md](https://github.com/parsakhaz/awesome-loops/blob/main/loops/01-delusional-mega-prompts.md)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `meta`

```text
You have two rough prototype games built with older models:
- Game A: <PATH_TO_GAME_A>
- Game B: <PATH_TO_GAME_B>

Target repo/folder for the new unified game: <TARGET_DIR>

MISSION
Fuse the best ideas of Game A and Game B into ONE unforgettable, indie-hit-quality game: the kind of thing that feels like a breakout Steam Next Fest / App Store Featured release, not an AI hackathon demo.

RULES OF ENGAGEMENT
- Do NOT duct-tape or port the two old codebases together. Treat them strictly as raw notes and inspiration.
- Whenever any mechanic, visual style, UI, or subsystem feels mediocre, clunky, or bolted-on: SCRAP IT and implement the elegant version from scratch instead of patching around it.
- Optimize for the player's first 15 seconds, moment-to-moment feel, visual craft, and "one more run" addiction.

PHASE 1: EXTRACT THE 10% GOLD & DESIGN ONE UNIFIED GAME
1. Read every file, asset, and prompt/doc in Game A and Game B.
2. Identify the 2–3 core mechanics that make each game genuinely fun, and list everything sloppy, shallow, or dated from the old models.
3. Design ONE cohesive game where Game A and Game B's best mechanics amplify each other so naturally that nobody could tell they were ever two separate games.
4. Write a concise `GAME_DESIGN.md` locking in: the core loop, art & lighting direction, controls, progression/difficulty curve, audio/juice, and explicit state machine (title → instant play → pause → game over → zero-friction retry).

PHASE 2: BUILD THE CLEAN, ELEGANT ARCHITECTURE
- Build the unified game from scratch in <TARGET_DIR>: clean fixed-timestep loop, crisp responsive input, intentional custom visuals (zero placeholder shapes, zero default browser UI), synthesized/procedural SFX & adaptive audio, and juicy game feel (anticipation, hit-stop, particles, camera motion, readable feedback).
- Make sure it runs at a locked 60fps with zero console or runtime errors.

PHASE 3: VISUAL REVIEW → COMPARE → ITERATE LOOP (Keep Going Until It Looks & Feels Insane)
Run at least 5 full visual & gameplay hill-climb rounds (more if anything still looks amateur):
1. Boot the real running game locally and play through key moments via browser automation (title screen, early gameplay, peak action/effects, scoring/combos, failure/game over, retry).
2. Capture real screenshots of every key state (`screenshots/round-N-*.png`) and check console errors and frame times.
3. Inspect the screenshots with ruthless art-director & game-designer taste. Compare every round side-by-side against the previous round and grade:
   - First-glance visual polish, palette, lighting/depth, and silhouette readability
   - HUD clarity & zero clutter
   - Game feel / juice, animation polish, and responsiveness
   - Fun factor, pacing, and cohesion
4. Pick the biggest visual and gameplay weaknesses each round, fix (or scrap & elegantly rebuild) them, re-capture screenshots, and verify each round is a clear visual and experiential leap over the last. Do not stop while anything looks generic, flat, or "vibecoded."

PHASE 4: FINISH LINE
- Verify clean production build, zero console errors, smooth 60fps, and instant zero-friction onboarding/retry.
- Write a brief `SUMMARY.md` with the before/after screenshot progression, what you scrapped and rebuilt, and the exact command to launch and play.
```

- **Verifier / Stop Signal:** 4-phase execution gate: (1) unified GAME_DESIGN.md distilling the core fun from both prototypes with zero legacy duct-tape; (2) clean fixed-timestep 60fps architecture with custom visuals, synthesized audio, and zero console/runtime errors; (3) >=5 live Playwright playthrough rounds capturing before/after screenshots across all game states with side-by-side art-director & game-feel critique; (4) clean production build + SUMMARY.md screenshot progression.
- **Observed Outcome / Receipts:** Synthesizes three proven awesome-loops patterns (Master Prompt 10% distillation, $100M Finish-Line + Scrap & Rebuild Elegant, and multi-round Visual Review-Compare-Iterate hill-climbing) into one single drop-in prompt that turns rough older-model prototypes into cohesive, polished games on frontier models.
- **Primary Links:** [receipt 1](https://github.com/parsakhaz/awesome-loops/blob/main/loops/01-delusional-mega-prompts.md)

---

<a id="delusional-prompts-manifesto"></a>
## Your Prompts Should Feel a Little Delusional

*Four one-line 'delusional' catalysts that unlock non-linear leaps in speed, simplicity, and correctness.*

- **Author / Source:** @poteto (Lauren) · [https://x.com/poteto/status/2126754224843473374](https://x.com/poteto/status/2126754224843473374)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`, `theo-t3`, `x-grok`

```text
Pick one and kick it off as a /goal or swarm:
• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples
```

- **Verifier / Stop Signal:** Benchmarks, existing test suite, property-test generator, or formal counterexample repros.
- **Observed Outcome / Receipts:** Sparked a wave of viral multi-hour runs across X and inspired Theo's video 'Your prompts should feel delusional' (40x+ speedups, 50% test purges, 86% mobile latency cuts).

---

<a id="master-prompt-fix-vibecoded"></a>
## The Master Prompt (Fix Any Vibecoded Project)

*Read every raw prompt & transcript ever written for a project, infer the real 10% intent, and ruthlessly rebuild simplicity.*

- **Author / Source:** @gabriel1 · [https://x.com/gabriel1/status/2130749150522114306](https://x.com/gabriel1/status/2130749150522114306)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Any Agent` · **Discovery Channels:** `readwise`, `x-grok`

```text
before you do anything, read every single prompt i ever wrote about this project, the raw prompts and full transcripts, not summaries, with strong recency bias. then take 10 steps back and in an unbiased way think deeply about what my real intentions are, not what i literally typed. like 90% of the things i've said probably don't matter for the real goal, find the 10% that does. question every big picture decision we've made, and EXHAUSTIVELY consider options. then ruthlessly simplify, and prove everything works instead of assuming it. the way people work with ai is by adding more stuff all the time and never zooming out, so assume the important abstractions and core data objects are extremely overly complex or maladapted, with layers of slop and patching on top that no one has ever questioned. we want to ruthlessly get rid of all that.

intent is vast, instructions are only tiny pointers in space. don't treat anything here as a checklist. treat it as pointers to where i want to go, and then use reason. the end goal: when i look at what you made, i should feel in my stomach "holy fuck, i get it, this is so much simpler and so much closer to what i actually wanted".
```

- **Verifier / Stop Signal:** End-to-end proof that core workflows work with dramatically reduced abstraction count and code surface.
- **Observed Outcome / Receipts:** Widely saved as the canonical 'zoom-out reset' for bloated AI-built projects across code, research, and knowledge work.

---

<a id="mvp-100m-finish-line-orchestrator"></a>
## MVP → $100M Production Finish-Line Orchestrator

*Hand a prototype to an orchestrator whose /goal is to boil the ocean and beat real-world competitors.*

- **Author / Source:** @hvnsen (Alex Hansen) · [https://x.com/hvnsen/status/2129759441969086741](https://x.com/hvnsen/status/2129759441969086741)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Multi-Model` · **Discovery Channels:** `x-grok`

```text
You are the newest orchestrator taking over this project. Your /goal is to get this project to the finish line as a polished, production-ready product. Review handoff.md (or explore the codebase and any status docs) to understand the current state, architecture, and remaining work. Make sure it's up to date.

Drive the project to completion with these standards:
- Functional core features that actually work end-to-end
- Clean, maintainable, and optimized code
- Strong UX, reliability, performance, and security
- Ready for real users (not just a demo)

You may:
- Challenge existing rules, patterns, or decisions in the codebase
- Remove outdated, unused, or low-value code
- Refactor and optimize existing code to make it better

The bar is to "boil the ocean." The finished product should be faster, safer, easier to use, and higher quality than typical alternatives or competing products in its category.

Execution model:
- Break work into small, clear tasks
- Loop on each task until it meets a $100M quality standard
- Orchestrate sub-agents for implementation
- Escalate complex or high-stakes work to more intelligent models and thinking levels for review or takeover when needed

Identify the real competition or best-in-class alternatives for this type of app, research how they work, and make sure this project matches or exceeds them on the dimensions that matter most to users, while keeping its own design and unique strengths.
```

- **Verifier / Stop Signal:** End-to-end feature verification, competitive benchmark audit, and clean production build.
- **Observed Outcome / Receipts:** 49.5k+ views, 1.1k+ bookmarks on X; used as an overnight takeover prompt for Opus, Fable, and Gemini 4 Neon.

---

<a id="minimal-semantic-model-recovery"></a>
## Recover My Program's Minimal Semantic Model

*Extract formal state, transitions, dependencies, hidden nondeterminism, and split refactors into 'provably equivalent' vs 'trust me'.*

- **Author / Source:** @infinterenders · [https://x.com/infinterenders/status/2119676620680339490](https://x.com/infinterenders/status/2119676620680339490)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm` · **Discovery Channels:** `readwise`, `x-grok`

```text
Recover my program's minimal semantic model.
State: every value that changes what the user sees
Transitions: what commutes, what's idempotent, what's order-dependent
Dependencies: what must be true before each effect fires
Then find:
→ nondeterminism in awaits, retries and event order
→ invariants enforced by hope
→ one fact stored in two places, drifting
→ work that never reaches the screen
Last, split my refactors into "provably equivalent" and "trust me". For each "trust me", give the smallest input that breaks it.
```

- **Verifier / Stop Signal:** Concrete counterexample inputs for every non-equivalent refactor + file:line evidence for every drifting fact.
- **Observed Outcome / Receipts:** 1,097 likes, 1,484 bookmarks; turned into reusable `/recover-semantic-model` skills across engineering teams.

---

<a id="delusional-prompt-maxxing-list"></a>
## Delusional Prompt Maxxing Toolkit (Ranked One-Liners)

*High-density single-sentence vectors targeting race conditions, fuzzing, memory, and unrepresentable bug states.*

- **Author / Source:** @hooeem · [https://x.com/hooeem/status/2127099443304436191](https://x.com/hooeem/status/2127099443304436191)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `x-grok`

```text
Choose a target constraint and run as a /goal loop:
1. "Turn every race condition into a compile-time error."
2. "Prove absence of use-after-free for the entire program."
3. "Survive a million fuzz inputs with zero panics or mismatches."
4. "Turn every possible bug into an unrepresentable state."
5. "Make this pass a formal model checker on the first try."
6. "Cut memory use in half while raising throughput."
```

- **Verifier / Stop Signal:** Compiler/typecheck pass, 1M-input fuzzer with 0 panics, model checker pass, or memory+throughput benchmark.
- **Observed Outcome / Receipts:** 462+ bookmarks on X; curated from 60+ ranked delusional constraints used as standalone goals or suffixes.

---

<a id="anthropic-ownership-unlock"></a>
## The Codebase Ownership Unlock (Anthropic Fable 5.2 Finding)

*One sentence in CLAUDE.md / system prompt that shifts an agent from polite guest to proactive owner (5× more cleanup).*

- **Author / Source:** Anthropic (via @bebuu_ai) · [https://x.com/bebuu_ai/status/2120080226801820156](https://x.com/bebuu_ai/status/2120080226801820156)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`, `anthropic`

```text
This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.
```

- **Verifier / Stop Signal:** Measure proactive deduplication and adjacent bug fixes across real PR runs.
- **Observed Outcome / Receipts:** In Anthropic's internal Claude Fable 5.2 evaluations, adding this single sentence raised proactive duplicate merging and nearby bug cleanup from <10% of runs to ~50%.

---

<a id="new-model-full-project-audit"></a>
## Alex Albert's New-Model Full-Project Audit

*Run this simple whole-repo sweep every time a smarter frontier model drops.*

- **Author / Source:** @alexalbert__ (Alex Albert, Anthropic) · [https://x.com/alexalbert__/status/2119884951550386671](https://x.com/alexalbert__/status/2119884951550386671)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`

```text
Read this entire project and find everything that's broken, inconsistent, inefficient, or no longer needed. Fix what you're sure about and list the rest for me to review.
```

- **Verifier / Stop Signal:** Test suite passes on auto-fixed items; remaining items presented as a prioritized review list.
- **Observed Outcome / Receipts:** Anthropic's Head of Claude Relations' go-to benchmark & cleanup loop whenever a new model launches.

---

<a id="prefer-deleting-over-simplifying"></a>
## Delete → Simplify → Optimize → Automate Hierarchy Audit

*Force the model to challenge weak assumptions and prioritize deletion above all else.*

- **Author / Source:** @anthonyriera · [https://x.com/anthonyriera/status/2119870644514893997](https://x.com/anthonyriera/status/2119870644514893997)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Any Agent` · **Discovery Channels:** `readwise`

```text
I want you to audit our codebase, is anything here unnecessary, overly complicated in our current setup, or based on weak assumptions? Challenge them.
What can be deleted entirely?
What can be simplified now that unnecessary pieces are gone?
Then make the changes. Prefer deleting over simplifying, simplifying over optimizing, and optimizing over automating.
This product is being used by thousands of customers, do not cut any corners.
```

- **Verifier / Stop Signal:** All production invariants & tests hold while net LOC and architectural complexity drop.
- **Observed Outcome / Receipts:** Repeatedly cited as one of the highest-ROI prompts to run on mature production repos with frontier models.

---

<a id="boris-scrap-and-implement-elegant"></a>
## Scrap & Implement the Elegant Solution (+ Grill & Diff-Proof)

*Three high-leverage follow-up prompts popularized by Claude Code's creators to turn working drafts into pristine code.*

- **Author / Source:** Boris Cherny / @Prayag12B · [https://x.com/Prayag12B/status/2111467943313969589](https://x.com/Prayag12B/status/2111467943313969589)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `x-grok`

```text
1. After a messy first working draft:
"Knowing everything you know now, scrap this and implement the elegant solution."

2. Before opening a PR:
"Grill me on these changes and don't make a PR until I pass your test."

3. Verification pass:
"Prove to me this works by diffing the behavior between main and this feature branch."
```

- **Verifier / Stop Signal:** Behavioral diff between main and feature branch + passing human/agent grill.
- **Observed Outcome / Receipts:** 1,222+ bookmarks; staple second-pass refinement loop inside Claude Code workflows.

---

<a id="theo-bold-recommendations-suffix"></a>
## Theo's Boldness Suffix & Psychosis-Check Calibration

*Push models past timid incrementalism, while asking them to push back if an idea is truly unhinged.*

- **Author / Source:** @theo (Theo Browne) · [https://x.com/theo/status/2118830837840183628](https://x.com/theo/status/2118830837840183628)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `readwise`, `theo-t3`

```text
Append to any audit or architecture loop:
"Be thorough in your analysis and bold in your recommendations."

And before kicking off a truly unhinged rewrite, calibrate with:
"How insane is this? Am I crazy for thinking this? Push back on this with real trade-offs before we commit."
```

- **Verifier / Stop Signal:** Concrete trade-off analysis before committing; measurable leap in recommendation ambition.
- **Observed Outcome / Receipts:** Theo's signature suffix used across hundreds of T3 Code threads to prevent timid, incremental agent answers.

---

<a id="mattshumer-1000x-game-gauntlet-loop"></a>
## 1000× Your Game: Blind-Judge Footage-Comparison Gauntlet Loop

*Orchestrate GPT-6.3 Astra Persistent Codex sub-agents with visual playtesting, real web footage baselines, an independent blind judge, and per-subcomponent gauntlet fan-out ("make me cry happy tears").*

- **Author / Source:** Matt Shumer (`@mattshumer_`, with `@PalmerLuckey` Carmack variant) · [https://x.com/mattshumer_/status/2132208873868292126](https://x.com/mattshumer_/status/2132208873868292126)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex`, `GPT-6.3 Astra Persistent` · **Discovery Channels:** `x-grok`

```text
your job is to orchestrate codex (gpt-6.3 astra) agents to 1000x this game, in all directions (i'm serious, this is not hyperbole, this is the bar). to do this, launch these agents i'm about to tell you about as codex sessions (6.3 in persistent mode) and give them the visual understanding tool/encoder so they can play this, and compare it to real, relevant footage you pull from the web and hand them. have an agent improve the game, another agent blind judge the two, repeat until ours is better. if we have the tokens, fan out so we have this process running on each individual subcomponent of the game (this is a gauntlet loop, please look it up, ingest the original claude of duty prompt and learn to emulate the process so we win this). ship fast and often, even small changes so i can see it all improve live. make me cry happy tears.

(Orchestrator note from @mattshumer_: Neon or Opus are great fits to orchestrate the GPT-6.3 Astra Persistent Codex sessions, or Astra can orchestrate itself. @PalmerLuckey's variant: additionally force the agents to read the entire public body of work by John Carmack and act as him.)
```

- **Verifier / Stop Signal:** Visual-understanding encoder playtesting + side-by-side comparison against real web gameplay footage + independent blind judge repeating per game subcomponent until ours beats the reference.
- **Observed Outcome / Receipts:** 1,427 likes & 2,733 bookmarks within hours on X (Dec 13, 2026); Palmer Luckey replied (1,224 likes) confirming he runs a near-identical loop seeded with the entire public body of work by John Carmack.
- **Primary Links:** [receipt 1](https://x.com/mattshumer_/status/2132208873868292126) · [receipt 2](https://x.com/PalmerLuckey/status/2132238789695402457)

---

<a id="cinematic-city-21-agent-8k-blender-code-loop"></a>
## Cinematic City (`cinematic-blender-shots` Skill): 21-Agent Pure-Code 8K Photoreal Blender Loop

*'Measure, do not guess. Then look at actual pixels, not previews.' 21 Claude agents wrote 100% procedural Blender code (zero downloaded assets) to render 10 seconds of 8K Midtown Manhattan on a fanless MacBook Air.*

- **Author / Source:** Prithvi (`Prithvi-Web/cinematic-city-blender`) · [https://github.com/Prithvi-Web/cinematic-city-blender](https://github.com/Prithvi-Web/cinematic-city-blender)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Multi-Agent Swarm` · **Discovery Channels:** `github-dork`

```text
# Cinematic Blender Shots Loop (from Prithvi-Web/cinematic-city-blender/skill/cinematic-blender-shots/SKILL.md)
# Core rule: "Measure, do not guess. Then look at actual pixels, not previews."

1. Numerical Calibration First (Matchmove Before Geometry): Before placing a single building or prop, run the matchmove scripts (`lens.py`, `level.py`, `sun.py`, `solve.py`, `track.py`) to lock real camera focal length, horizon tilt, sun azimuth/elevation, and metric scale.
2. Pure-Code Procedural World Assembly: Fan out specialized agents to author every architectural facade, vehicle, pedestrian, pigeon, street furniture, and steam plume in Python Blender scripts (zero downloaded models, zero stock textures, zero kitbash packs).
3. Pixel-Verification Hill-Climb: Render fast draft frames via `look_test.sh` (e.g., 1600-2560px stills or 16-sample camera-move strips), inspect the actual rendered Cycles pixels visually for floating geometry, lighting leaks, or scale breaks, fix the generating code, and re-render until photoreal.
4. Safe Unattended Full Render: Only after stills and draft motion pass pixel review, launch the overnight 4K/8K Cycles render queue with thermal-safe settings and per-frame resume checkpoints.
```

- **Verifier / Stop Signal:** Numerical camera/lens/sun matchmove scripts + repeated Cycles pixel renders (`look_test.sh`) inspected directly before committing to the overnight 8K render queue.
- **Observed Outcome / Receipts:** 396 GitHub stars (Dec 16, 2026); 21 Claude Opus 5.5 agents (~6.7M tokens, 17.5h unattended 8K Cycles rendering on a fanless MacBook Air) produced a 10-second true-8K 24fps Midtown Manhattan film (7.5M triangles, 1,311 people, 150 vehicles, 0 downloaded assets, 1.2 GB `.blend` scene) plus a reusable `cinematic-blender-shots` Claude Code skill and 15-chapter failure/success guide.
- **Primary Links:** [receipt 1](https://github.com/Prithvi-Web/cinematic-city-blender) · [receipt 2](https://github.com/Prithvi-Web/cinematic-city-blender/blob/main/skill/cinematic-blender-shots/SKILL.md)

---

<a id="anmoltukrel-100-agent-manhattan-robot-cyclist-swarm"></a>
## Anthropic 100+ Opus 5.6 Manhattan Swarm (`bikearoundnyc.com`): Micro-Scoped Workers + Self-Built Robot Cyclist QA Loop

*Scale a 3D world-building swarm past 100 agents by giving each worker one hyper-narrow job (trees only, 670 bike docks only), having agents build an autonomous 'robot cyclist' tester that rides the map to find stuck spots, and dedicating a separate 2-agent squad strictly to 'make it faster'.*

- **Author / Source:** Anmol Tukrel (`@anmoltukrel`, Anthropic) · [https://x.com/anmoltukrel/status/2135147978532737435](https://x.com/anmoltukrel/status/2135147978532737435)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Claude Opus 5.6`, `Agent Swarm` · **Discovery Channels:** `x-dorks`

```text
# 100-Agent 3D World Swarm & Self-Built Autonomous Tester Pattern (from @anmoltukrel)

1. Micro-Scope Every Worker Job:
   - Never assign giant vague slices. Give each agent one tiny, verifiable subsystem: e.g., one agent owns only the procedural trees; another tests all 670 bike docks individually; others own distinct city blocks, landmarks, traffic, or lighting.

2. Build Your Own Autonomous Physical Tester Agent:
   - Assign a dedicated QA agent to write and run a headless "robot cyclist" (or autonomous player bot) that continuously rides/navigates across the entire 3D world looking for geometry snags, collision deadlocks, missing tiles, and places to get stuck.
   - Stream every stuck coordinate and collision log straight back into the fix queue so builder agents patch every trap and re-run the robot cyclist until traversal is clean.

3. Isolate Single-Mission Performance Sub-Teams:
   - Carve out a tiny 2-agent squad whose ONLY prompt is "make it faster" (cold load, bundle streaming, asset instancing, draw calls) against wall-clock time-to-ride, without mixing feature work into their mission.
```

- **Verifier / Stop Signal:** Per-subsystem inventories (all 670 bike docks checked) + autonomous robot-cyclist traversal harness logging stuck coordinates + wall-clock time-to-ride benchmark.
- **Observed Outcome / Receipts:** 17,087 likes, 14,477 bookmarks, and 2.1M views on X (Dec 21, 2026); 100+ Claude Opus 5.6 agents recreated an interactive, rideable 3D Manhattan in code (`bikearoundnyc.com`), auto-patched collision deadlocks discovered by their self-built robot cyclist, and cut time-to-ride from 48 seconds to under 20 seconds via a dedicated 'make it faster' sub-team.
- **Primary Links:** [receipt 1](https://x.com/anmoltukrel/status/2135147978532737435) · [receipt 2](https://bikearoundnyc.com)

---

<a id="alexalbert-opus-3d-reference-critic-loop"></a>
## Alex Albert's Reference-Study & Picky-Expert Fresh-Subagent Visual Critique Prompt (Opus 5.6 3D/Game Loop)

*Verbatim multi-hour quality prompt from Anthropic's Head of Claude Relations: study real references first, disable early quitting ('as many hours as you need'), check consecutive frames for flicker, scrap weak parts, and force a fresh picky-expert subagent critique pass after 'done'.*

- **Author / Source:** Alex Albert (`@alexalbert__`, Anthropic) · [https://x.com/alexalbert__/status/2135109365401309225](https://x.com/alexalbert__/status/2135109365401309225)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Claude Opus 5.6`, `Codex`, `Any Agent` · **Discovery Channels:** `x-dorks`

```text
I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.

Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.

I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.

When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.

Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check.
```

- **Verifier / Stop Signal:** Visual side-by-side comparison against real references + consecutive-frame flicker/motion audit + mandatory post-completion fresh picky-expert subagent critique + final disclosure of remaining weaknesses or unchecked areas.
- **Observed Outcome / Receipts:** 1,764 likes, 3,535 bookmarks, and 202k views on X (Dec 21, 2026); published verbatim by Anthropic's Head of Claude Relations as the core snippet driving pro-grade multi-hour 3D games and video renders in Claude Opus 5.6 without premature stopping.
- **Primary Links:** [receipt 1](https://x.com/alexalbert__/status/2135109365401309225) · [receipt 2](https://x.com/alexalbert__/status/2135109377476681749)

---

<a id="voxyz-100-round-original-can-win"></a>
## 100 Rounds, and the Original Can Win: Champion-vs-Challenger Visual Polish

*Give the model permission to lose. Up to 100 committed rounds, the best version stays until something beats it, and the loop stops when it starts going in circles.*

- **Author / Source:** Voxyz (`@Voxyz_ai`) · [https://x.com/Voxyz_ai/status/2135435204915323197](https://x.com/Voxyz_ai/status/2135435204915323197)
- **Ambition:** `high` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `x-dorks`

```text
[Verbatim]

Make visuals look better. Up to 100 rounds, commit each. Keep the best version until one beats it. Stop if you go in circles. Original can win.
```

- **Verifier / Stop Signal:** Each round is compared with the current best and kept only if it wins. A commit per round makes every step reversible. Stops at 100 rounds or when changes repeat.
- **Observed Outcome / Receipts:** Across 11 runs on the author's own site, 329 of 425 rounds were kept, so 96 challengers lost. The winner is chosen by the model's own judgment, so have a fresh subagent or a person pick between the first and last versions.
- **Primary Links:** [receipt 1](https://x.com/Voxyz_ai/status/2135435204915323197)

---

<a id="rieseberg-keep-it-crash-free"></a>
## Keep It Crash-Free: Felix Rieseberg's Goal Behind the Goal

*Ask for the state you want to stay true, then ask what the agent needs to own it. Hand over the crash reports before you hand over the goal.*

- **Author / Source:** Felix Rieseberg (Anthropic), tested by vanja.io · [https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `youtube`, `company-blog`

```text
[ALTITUDE is the wording vanja.io tested, based on Rieseberg's example. DEPTH is verbatim from Rieseberg.]

ALTITUDE
Keep this app crash-free. Tell me what you need from me.

DEPTH
I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.

[Added here] After each fix, replay the crash corpus until every case meets the agreed policy.
```

- **Verifier / Stop Signal:** A judge outside the agent. Rieseberg first gave Claude crash reports, a map from app version to commit, and Windows, macOS and Linux machines, so it could reproduce and verify fixes itself.
- **Observed Outcome / Receipts:** vanja.io planted six crashes in a 50-line script and ran each prompt three times on Opus 5.5. "Fix this crash." survived 2 of 7 inputs in every run at about $0.10. The crash-free prompt survived 7 of 7 in every run at $0.16 to $0.20, wrote 4 to 7 new tests, and asked the policy question that mattered: skip bad rows or stop. Rieseberg publishes no numbers for the real apps. The article is from October; the interview about it came out on Dec 26.
- **Primary Links:** [receipt 1](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) · [receipt 2](https://vanja.io/ambitious-with-claude/) · [receipt 3](https://www.youtube.com/watch?v=WAgDpy3XecM)

---

<a id="santa-boss-fight-100-10-1-agents"></a>
## 100 Agents, 10 Agents, 1 Agent: The Same Boss Fight in the Same Hour

*One prompt, one shared folder, one group chat, a hard stop at 60 minutes. All three games are playable, so you can judge the swarm yourself.*

- **Author / Source:** Imaginative Prompting · [https://github.com/Imaginative-Prompting/santa-boss-fights](https://github.com/Imaginative-Prompting/santa-boss-fights)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `github-dork`, `youtube`

```text
[Condensed from the published PROMPT.txt. `team` and `shot` were the authors' own tools and are not in the repo, so bring your own.]

Make this as a triple-A game that runs in a web browser: <GAME>. Make the heart of it good first. Something half-finished makes a game worse, not bigger.

There are <N> of you, and you are session <K>. You all got this message and you share this folder.
- PLAN: session 1 posts a plan within a minute or so. From there it belongs to everyone. Where you can't agree quickly, session 1 decides.
- CLAIM a file, folder or job before you touch it. Two sessions writing the same file undo each other's work.
- LOOK: use `shot` to open the game in a hidden browser, press keys and save pictures. Agree on who tests what.
- CLOCK: 60 minutes, organizing included. Then the folder is frozen, and what is in it is the game. Have a version early that plays from start to finish, and keep it working with everything you add.
- RULES: make every model, texture and sound in code. Download nothing ready-made. No sub-agents. No one will answer questions: decide, and keep going.

Before the end, the whole game has to be seen the way a player will see it: moving, at full size, from the first second to the last.
```

- **Verifier / Stop Signal:** A hard freeze at 60 minutes, a version that must stay playable throughout, and repeated looks at the running game in a real browser.
- **Observed Outcome / Receipts:** All three finished games are public. The 100 agents sent 2,512 messages, checked the game and partial scenes in a browser 1,103 times and wrote 240 files, at a hypothetical API equivalent of about $1,800 (run on a subscription). The 10 sent 188 messages, made 1,241 checks (about $150 API equivalent), and the single agent made 108 checks (about $15 API equivalent). Of almost 400 claimed jobs in the big team, 3 were claimed by more than one agent. No score says which game is best.
- **Primary Links:** [receipt 1](https://github.com/Imaginative-Prompting/santa-boss-fights) · [receipt 2](https://github.com/Imaginative-Prompting/santa-boss-fights/blob/main/PROMPT.txt) · [receipt 3](https://imaginativeprompting.com/santa/)

---
