<div align="center">

# Awesome Loops

**AI loops you can start and walk away from, each with its prompt, its stop signal and its receipts.** Covers Gemini 4 Neon `/goal` swarms, Claude Code `/goal`, `/loop`, `/schedule`, and Cloud Routines, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" mega-prompts, and production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, Cloudflare, StrongDM, and T3.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-232-7c9cff?style=flat-square)](catalog.json)
[![Auto-Updated](https://img.shields.io/badge/Pane_Loop-Every_3_Days-f5b963?style=flat-square)](meta/pane-loop-prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-9aa6be?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**3-Day Pane Loop**](meta/pane-loop-prompt.md) · [**Usage Burn Playbook**](meta/usage-burn-playbook.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I create loops, and the loops do the work. My job is to create loops."* - **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* - **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Most loop lists collect lint and test cron snippets. **`awesome-loops`** collects the ambitious ones. Every entry has a **prompt or contract to copy**, a **reason it stops**, and **links to the source** (PR numbers, measured speedups, benchmark tables, silicon PPA/CoreMark results, or published engineering reports).

Every loop lives in [`catalog.json`](catalog.json), renders into categorized Markdown under [`loops/`](loops/), and is searchable with 1-click copy on the [**interactive GitHub Pages directory**](https://parsakhaz.github.io/awesome-loops/).

---

## Start Here: 5 Battle-Tested Loops

New here? Start with these five:

1. [**Implicit State Machines & Concurrency Audit**](loops/03-architecture-and-purges.md#expanded-state-machine-audit-fix): Map hidden boolean soup into explicit transition tables before touching code, then kill entire bug classes at once.
2. [**Anomaly `tear` Deterministic Simulation Bug-Hunt**](loops/04-verification-and-security.md#anomalyco-tear-deterministic-simulation): Drive real production modules across thousands of deterministic async interleavings to reproduce 1-in-1,000 race conditions on demand.
3. [**PR-Comment Lintmaxxing**](loops/04-verification-and-security.md#blacklight-lintmaxxing-pr-comments-to-lints): Mine your PR review history and compile the mistakes reviewers keep catching into permanent AST and CI lint rules.
4. [**Weekly Codebase Gardener & Loud Rules**](loops/03-architecture-and-purges.md#paarangat-weekly-codebase-gardener): Patrol only newly merged PRs for dead code and repeated AI mistakes, fix approved weeds, and lock every fix behind a blocking check.
5. [**The Crossfall Loop / 1000× Game Gauntlet**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop): Combine gameplay footage study, physical/DSP audio oracles, and a blind visual judge to turn rough prototypes into polished games.

---

## Latest Additions (Dec 2026)

- **Dec 26 Hunt (Dec 23-26, +11, cross-vendor audited):** Theo's [**"My friend said there's a 10x win" hunt**](loops/02-performance-swarms.md#theo-friend-said-10x-win-hunt), with merged PRs from other people's repos as receipts, and the [**Tool Call Wins**](loops/06-shipping-and-ci-loops.md#theo-tool-call-wins-history-audit) audit that mines old agent sessions for waiting time. Three loops test the loop itself: [**delete the rule and see if your gate notices**](loops/04-verification-and-security.md#zhang-delete-the-prohibition-gate-audit) (a visible-test gate let it go 40 of 40 times), [**feed it changes that do nothing**](loops/05-autoresearch-and-science.md#wireless-lab-do-nothing-null-test) (three fixed seeds kept 12% of them), and [**seed bugs to size your review panel**](loops/04-verification-and-security.md#arena-seeded-bug-review-ablation) (one reviewer matched five at half the tokens on a 375-line diff). Also [**67 bugs in base R**](loops/04-verification-and-security.md#base-r-fuzz-oracle-per-harness), [**Ramulus**](loops/05-autoresearch-and-science.md#ramulus-claim-tree-delaunay-proof) (two proofs on a problem open for nearly four decades), and [**100 agents vs 10 vs 1**](loops/01-delusional-mega-prompts.md#santa-boss-fight-100-10-1-agents) on the same game in the same hour.
- **Opus 5.6 Usage-Reset Hunt (Dec 22, second run):** Added the [**Usage Burn Playbook**](meta/usage-burn-playbook.md) (what to run before a usage reset, and at which effort) and 12 loops, led by the [**Overnight Archive Discovery Swarm**](loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm) (two possibly unpublished historical findings in one night), [**Plant Bugs First**](loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter) (129 planted bugs, then 5.9M matching SQL results), the [**Identical-Output Speed Audit**](loops/02-performance-swarms.md#big2-identical-output-speed-audit) (comparing outputs in the study behind it exposed a data bug in about 90% of games) and the [**Expired-Rule Canary**](loops/03-architecture-and-purges.md#nazik-expired-rule-canary-audit) (stale rules obeyed 7 of 12 times, then 0 of 12).
- **Opus 5.6 Swarms, React Differential Fuzzing & Visual Loops (Dec 22 Hunt):** Added [**Sebastian McKenzie `sebmck/react`**](loops/02-performance-swarms.md#sebmck-react-one-update-path-fuzz-loop) (autonomous single-fiber React rewrite, 394k LOC cut, 125 issues fixed, 200-seed differential app/hydration fuzzer + serialized timing queue), [**Anthropic 100+ Opus 5.6 Manhattan Swarm**](loops/01-delusional-mega-prompts.md#anmoltukrel-100-agent-manhattan-robot-cyclist-swarm) (17k likes, micro-scoped workers + self-built robot cyclist tester), [**Alex Albert's Reference & Picky-Expert 3D Loop**](loops/01-delusional-mega-prompts.md#alexalbert-opus-3d-reference-critic-loop) (verbatim Opus 5.6 prompt), and [**Tool-Result Token-Budget Countdown**](loops/06-shipping-and-ci-loops.md#opus-5-6-token-budget-countdown-harness-loop) (78.6% -> 95.4% on ProgramBench).
- **Frontier AI Research, Self-Distilled Swarms & P2P Kernels (Dec 22 Hunt):** Added [**Noam Brown x OpenAI Voyager (`GPT-Ada`)**](loops/05-autoresearch-and-science.md#noam-brown-gpt-ada-48h-poker-research-loop) (48h unguided research loop beating GTO Wizard v3), [**TensorFold `Myelin Hive`**](loops/02-performance-swarms.md#tensorfold-myelin-hive-p2p-kernel-genomes) (2.8k★ idle-GPU bit-exact Ed25519 P2P kernel genomes), [**Hugging Face `SmolSwarm`**](loops/05-autoresearch-and-science.md#huggingface-smolswarm-self-distilled-team-loop) (4 self-distilled 9B agents match 16 at >2.4x speedup), [**Autoresearch Scaling Laws & Periodic Forgetting**](loops/05-autoresearch-and-science.md#masterzhou-autoresearch-scaling-laws-and-forgetting) (1,473 runs + Berkeley/Stanford full-state reset protocol), and [**AHA `Agent Hacks Agents`**](loops/04-verification-and-security.md#aha-agent-hacks-agents-vcg-redteam-loop) (ICLR 2027 falsifier-gated red-team concept graph).
- **Self-Driving Product Loops & Physical Hardware Frontiers (Dec 22 Hunt):** Added [**PostHog Self-Driving**](loops/06-shipping-and-ci-loops.md#posthog-self-driving-product-scouts-pr-loop) (6,000+ PRs shipped via telemetry Scouts + persistent memory), [**USC `WBC-Agent`**](loops/07-growth-ops-and-personal.md#wbc-agent-humanoid-self-improvement-grounding-loop) (1,300h humanoid self-improvement & Unitree G1 sim-to-real grounding), [**`PhyHarness`**](loops/07-growth-ops-and-personal.md#phyharness-smt-mus-multiphysics-hardware-loop) (<1 ms SMT/MUS pre-check + L0-L3 RF/power hardware backtracking), and [**Anthropic + Arm `MHS` Physical AI**](loops/07-growth-ops-and-personal.md#anthropic-mhs-physical-ai-hardware-loops) (QuEra 99.3% quantum laser lock + CMU 3x faster wet-lab robotics).
- **Formal Verification, Alignment & Frontier Science (Dec 19 Hunt):** Added [**Anthropic `Rattle` + `AnTT`**](loops/04-verification-and-security.md#anthropic-rattle-proof-carrying-mutation-loop) (18.6k★ in 24h), [**Anthropic `Claude Conjectures`**](loops/05-autoresearch-and-science.md#anthropic-claude-conjectures-genome-gazing-swarm), [**Capy Swarms**](loops/04-verification-and-security.md#capy-swarms-persistent-captain-vuln-hunt) (990 verified PoCs), [**Antinuous Monitor**](loops/04-verification-and-security.md#antinuous-monitor-pair-alignment-loop), [**OpenAI Dynamic Weird Machine**](loops/04-verification-and-security.md#openai-dynamic-weird-machine-live-exploit-loop), [**Plumb**](loops/04-verification-and-security.md#plumb-51-agent-closed-source-0day-pipeline), [**RustLab `SFX Lab`**](loops/02-performance-swarms.md#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm), [**ASSERT-KTH `autoresearch`**](loops/05-autoresearch-and-science.md#assert-kth-osaudit-holdout-autoresearch), and [**HKUST `MLEvolver`**](loops/05-autoresearch-and-science.md#hkust-mlevolver-context-folding-skill-deletion).
- **Game-Dev, Production & Community PRs (Dec 12-14):** Added [**The Crossfall Loop**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop), [**1000× Your Game**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop), [**Two-Prototype Game Fusion**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop), [**Shopify's 90-Day Rust Factory**](loops/06-shipping-and-ci-loops.md#shopify-90day-rust-storefront-factory), [**Ramp `harness-opt`**](loops/02-performance-swarms.md#ramp-harness-opt-browser-code-optimization), [**`defuse/fourfold`**](loops/04-verification-and-security.md#defuse-fourfold-property-security-audit), and [**Agon / AutoSR / AgonAlpha**](loops/05-autoresearch-and-science.md#agon-prompt-economy-research-loop).

---

## Directory Map (232 Curated Loops)

| Category | Count | Signature Loops |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 20 | [`loop-hunter`](meta/loop-hunter.md), The Crossfall Loop, 1000× Game Gauntlet, 100+ Opus Manhattan Swarm, Alex Albert 3D Critic, `@gabriel1` Master Prompt |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 33 | `[NBR]` Wire-Byte Reduction (-69% to -77%), Theo's 10x Win Hunt, `sebmck/react` Fuzz Rewrite, Ramp `harness-opt`, Weco Merge Oracle, Shopify Liquid `#2056` |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 21 | Implicit State Machines + TLA+, Theo Thanos Snap (-424k LOC), Weekly Codebase Gardener, Microsoft `Freehand`, Anthropic `harness-audit`, Comment Ratchet-Delete |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 40 | Anthropic `Rattle` + `AnTT`, Capy Swarms (990 PoCs), Delete-the-Rule Gate Audit, Antinuous Monitor, Anomaly `tear`, `defuse/fourfold` |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 47 | Karpathy `autoresearch`, Anthropic `Claude Conjectures`, OpenAI `GPT-Ada` 48h Poker, HF `SmolSwarm`, Periodic Forgetting Resets, Stanford Meta-Harness |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 46 | Shopify 90-Day Rust Factory, Anthropic Cloud Routines (30k/day), PostHog Self-Driving (6k PRs), Stripe Minions, Token-Budget Countdown, Ralph Wiggum |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 25 | Anthropic + Arm `MHS` Physical AI, USC `WBC-Agent` Humanoid, `PhyHarness` RF/Power SMT, OpenROAD Ibex RISC-V ASIC, PostHog `products/autoresearch`, Diode PCB |

---

## Self-Updating via `loop-hunter` & Pane Session Triggers

A recurring loop finds new entries for this repository:

1. **The OSINT Meta-Loop ([`meta/loop-hunter.md`](meta/loop-hunter.md)):** A search guide any model can follow. It covers X advanced dorks (`min_faves:`, `url:github.com`, `quoted_tweet_id:`, `filter:images` screenshot OCR), YouTube "Up Next" graphs + description/comment/transcript mining, GitHub global code & PR forensics (`filename:program.md`, `path:.claude/commands`, `path:.agents/skills`), Google HN/Reddit/Substack dorks, and non-coding frontiers (silicon/ASIC, quant, robotics, security/CVE, science).
2. **The Scheduled 3-Day Pane Trigger ([`meta/pane-loop-prompt.md`](meta/pane-loop-prompt.md)):** Runs at 9:00 AM local time on the 1st, 4th, 7th, and every 3rd day of the month (`0 9 */3 * *`) inside a fresh isolated git worktree via [Pane](https://runpane.com), hunting only what's new since the last tick in [`meta/discovery-ledger.tsv`](meta/discovery-ledger.tsv), opening a PR when new loops qualify, and sending an Approvals card with an HTML run summary. If nothing clears the bar, it stays quiet.

Want to run the same self-updating loop on your own fork with Pane? Pane now runs recurring loops as **Session triggers** (replacing the removed `runpane loops create` command). Paste this single line in POSIX shells or PowerShell:

```sh
runpane sessions add-trigger --session "<id|name>" --name awesome-loops-hunter --cron "0 9 */3 * *" --message "Start a fresh Pane worktree from origin/main and follow meta/pane-loop-prompt.md for this hunt."
```

*(Inspect active triggers with `runpane sessions get --session "<id|name>"`. Works with any agent attached to the Session: Claude, Codex, Cursor, or Antigravity.)*

---

## Deep-Dive Spotlights

### 1. [Theo (`t3.gg`) & T3 Open-Source Loops](theo/README.md)
Worked backwards directly from **`pingdotgg/t3code`** (52,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`** (4.6k★), and **18 video transcripts**:
- **`[NBR]` Neon Byte Reduction:** 16 merged PRs (`#48440`–`#48543`) in 3h 17m cutting total wire bytes **69.1%** (up to **77%** desktop).
- **Thanos Snap v1 (`#22557`) & v2 (`#49319`):** Multi-pass voting swarms + AST deletion removing **11k tests (-258k LOC)** and **21k tests (-424k LOC)** with 25 over-cut security reviewers restoring 87 sole guards.
- **12h Mobile "Nothing Over 20ms" Swarm:** Built its own benchmark first and hit **-86% latency** across all platforms where Claude plateaued at 20–30%.
- **All 7 Daily Loop Skills** from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack): `sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`.

### 2. [Anthropic's Loops & Research](companies/anthropic.md)
Anthropic's 2025–2026 research and engineering posts, indexed:
- **Frontier Science:** *New Dwarf Planet Hidden in Public Data* (Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-Running Engineering & Production Scale:** *Cloud Routines + Stepping Out of the Loop* (2,500 → **30,000+ changes/day**), *16 Parallel Claudes Building a 100k-LOC C Compiler*, *Effective Harnesses for Long-Running Agents*, *Planner/Generator/Evaluator*, *Agent Memory ("Dreaming")*, *Migrating Messages API to Rust*, *Parallel Bug-Hunter + Voting + Blocking Security PR Review* (16% → 54% substantive review), *Mozilla Firefox Security* & *Project Glasswing* (10k+ vulns), *Auto Mode*, *Managed Agents*, and the *Fable 5.2 Ownership Prompt Finding* (<10% → ~50% proactive cleanup).

### 3. Game-Dev & Creative Oracle Loops
Loops that check a game by looking at it, listening to it and playing it:
- [**The Crossfall Loop**](meta/faithful-game-recreation-loop.md): Spends ≥1 hour studying gameplay footage before coding, then hill-climbs movement parity, 200k-pose camera sweeps, headless DSP audio, 2,000-match AI sims, and WebRTC→relay failover.
- [**1000× Your Game Blind-Judge Gauntlet**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop): Compares live recorded gameplay against real reference footage using an independent blind judge and per-subsystem sub-agent gauntlets.
- [**Two-Prototype Game Fusion & Visual Hill-Climb**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop): Extracts the core 10% fun from rough older-model prototypes, scraps legacy spaghetti, and runs ≥5 Playwright visual review-compare-iterate rounds.

### 4. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Production loops with hard receipts from **Shopify** (90-Day Rust Storefront Factory ~20k PRs / 80B req/day, Liquid PR `#2056`, and Tobi Lütke's 500 tok/s DGX Station Rust/CUDA inference engine), **Ramp** (Inspect ~75% of merged PRs + `harness-opt` browser code optimization), **OpenAI** (Harness Engineering, 1M LOC), **Stripe** (Minions, Blueprints & Gru, 1,300+ PRs/week), **Cursor** (FastRender 3M LOC hierarchical swarm + Cloud Agents), **Spotify** (Honk fleet migrations), **Cloudflare** (`vinext` + `security-audit-skill` v2), **Weco** ("Performance without Slop" merge oracle), **Defuse** (`fourfold` Zcash Orchard audit), **AutoResearch-Factory** (`Agon`, `AutoSR`, `AgonAlpha`), **StrongDM** (Dark Factory), **LangChain**, **Airbnb**, **Google/DeepMind** (AlphaEvolve & `Harness²`), **NVIDIA Labs** (`nanolize`), **Vercel Labs**, **Block** (`goose`), and **OpenClaw**.

### 5. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the **9 fatal failure modes** with real cautionary receipts (OpenClaw $1.3M bill, GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity, self-approval / unstoppable `/goal` loops, over-checking & eager context tax, same-model judge blindness, and silent safeguard downgrades / concurrency cliffs), and a pre-flight checklist before walking away.

---

## Companion Directories & Related Awesome Lists

- [**serenakeyitan/awesome-agent-loops**](https://github.com/serenakeyitan/awesome-agent-loops): Copy-paste `/loop`, `/goal`, and `/schedule` commands sourced from X power users.
- [**loops.elorm.xyz/loops**](https://loops.elorm.xyz/loops): Searchable web catalog of 40+ structured loops for Claude Code, Cursor, and Codex.
- [**webfuse-com/awesome-autoresearch**](https://github.com/webfuse-com/awesome-autoresearch): Curated index of Karpathy autoresearch descendants and domain adaptations.
- [**invincible04/awesome-loop-engineering**](https://github.com/invincible04/awesome-loop-engineering): Teaching book, case studies with receipts, prompts, and loop-engineering skill.
- [**ChaoYue0307/awesome-loop-engineering**](https://github.com/ChaoYue0307/awesome-loop-engineering): 1,000+ resource atlas, operational contracts, and Hugging Face dataset.
- [**snwfdhmp/awesome-ralph**](https://github.com/snwfdhmp/awesome-ralph): Comprehensive catalog of Geoffrey Huntley's Ralph loop playbooks and implementations.
- [**rudy2steiner/awesome-agent-loops**](https://github.com/rudy2steiner/awesome-agent-loops) & [**agentloophub.com**](https://www.agentloophub.com/): Loop templates with measured token costs per cycle.
- [**mrsarac/awesome-agentic-loops**](https://github.com/mrsarac/awesome-agentic-loops): Proof-oriented registry of operating loop cards and receipt schemas.
- [**t3dotgg/tstack**](https://github.com/t3dotgg/tstack): Theo's everyday agent loop skills (`sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`).

---

## How This Repo Was Built

Read [**METHODOLOGY.md**](METHODOLOGY.md) and [**meta/loop-hunter.md**](meta/loop-hunter.md) for how entries are found and checked (Readwise `loops` taste baseline + Grok/X sweeps + 8 surgical X advanced dorks & quote-tweet graphs + 160 YouTube videos, Up-Next graphs & comment mining + GitHub global code/repo & PR forensics + Anthropic sitemap & company engineering blogs + synthesis of 7 existing directories).

## Contributing & License

Have a loop you ran, with a clear stop signal and a public receipt? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
