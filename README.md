<div align="center">

# Awesome Loops

**A curated, receipt-backed, self-updating directory of ambitious, kick-off-and-walk-away AI loops.** Spanning Gemini 4 Neon `/goal` swarms, Claude Code `/goal`, `/loop`, `/schedule`, and Cloud Routines, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" mega-prompts, and production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, Cloudflare, StrongDM, and T3.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-259-7c9cff?style=flat-square)](catalog.json)
[![Auto-Updated](https://img.shields.io/badge/Pane_Loop-Every_3_Days-f5b963?style=flat-square)](meta/pane-loop-prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-9aa6be?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**3-Day Pane Loop**](meta/pane-loop-prompt.md) · [**Usage Burn Playbook**](meta/usage-burn-playbook.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Green, Then What?**](patterns/green-then-what.md) · [**One or Many?**](patterns/one-agent-or-many.md) · [**Review Rounds**](patterns/review-rounds.md) · [**Switched Off**](patterns/switched-off.md) · [**Research and Wiki Loops**](patterns/research-and-wiki-loops.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I create loops, and the loops do the work. My job is to create loops."* - **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* - **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Most loop lists collect basic lint or test cron snippets. **`awesome-loops`** collects **ambitious loops with a public source**. Every entry includes a **copy-paste prompt or contract**, a **stop signal**, and a link to where it came from. Not every loop has a proven result, so every entry has an **evidence grade**: `measured`, `reported`, `vendor` or `recipe` ([what they mean](CONTRIBUTING.md)).

Every loop lives in [`catalog.json`](catalog.json), renders into categorized Markdown under [`loops/`](loops/), and is searchable with 1-click copy on the [**interactive GitHub Pages directory**](https://parsakhaz.github.io/awesome-loops/).

---

## Start Here: 5 Loops Worth Trying First

New to the directory? These five are easy to understand and useful on most codebases. The first and the fifth have a run their author reports. The other three are methods with no published result yet.

1. [**Implicit State Machines & Concurrency Audit**](loops/03-architecture-and-purges.md#expanded-state-machine-audit-fix): Map hidden boolean soup into explicit transition tables before touching code, then kill entire bug classes at once.
2. [**Anomaly `tear` Deterministic Simulation Bug-Hunt**](loops/04-verification-and-security.md#anomalyco-tear-deterministic-simulation): Drive real production modules through thousands of action orders, then replay any failure exactly from a token.
3. [**PR-Comment Lintmaxxing**](loops/04-verification-and-security.md#blacklight-lintmaxxing-pr-comments-to-lints): Mine your PR review history and compile the mistakes reviewers keep catching into permanent AST and CI lint rules.
4. [**Weekly Codebase Gardener & Loud Rules**](loops/03-architecture-and-purges.md#paarangat-weekly-codebase-gardener): Patrol only newly merged PRs for dead code and repeated AI mistakes, fix approved weeds, and turn every fix into a rule, preferably one that fails loudly.
5. [**The Crossfall Loop / 1000× Game Gauntlet**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop): Combine gameplay footage study, physical/DSP audio oracles, and a blind visual judge to turn rough prototypes into polished games.

**Want proof first?** These five are graded `measured`, and their numbers include what went wrong.

| Loop | What it did | What to watch |
|---|---|---|
| [**Thanos Snap Test Purge**](loops/03-architecture-and-purges.md#theo-thanos-snap-test-purge) | Run twice on T3 Code and merged twice. Summed test time fell 59%, then local time fell 46% | Reviews put back 87 tests that were the only guard for something |
| [**Plant Bugs First**](loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter) | 5.9 million matching results found no bug. Then 129 planted bugs showed where the tests were blind | 16 planted bugs still got through |
| [**Turn Old Mistakes Into a Test, Then Delete Text**](loops/03-architecture-and-purges.md#t3code-mistakes-become-a-test-then-cut-text) | On 85 cases from real mistakes, right answers went from 66 to 84, with 63% less tool text | Users found a bug the test missed |
| [**Karpathy's Autoresearch**](loops/05-autoresearch-and-science.md#karpathy-autoresearch-loop) | About 700 tries in 2 days, about 20 kept, training 11% faster | It needs one exact score that you trust |
| [**One Label In, One Merge Request Out**](loops/06-shipping-and-ci-loops.md#liberec-issue-to-merge-honest-ledger) | 91 agent requests, 81 merged, 55 with no human commit | At least 6 merged ones had defects. The monitoring switched itself off after 21 days and nobody noticed |

---

## Latest Additions (Dec 2026)

- **Fixes That Held (Dec 24 Hunt):** Added 40 loops, each reopened by a second reader whose job was to get it rejected. Start with [**Eon's Flaky Test Repair**](loops/06-shipping-and-ci-loops.md#eon-statistically-confirmed-test-repair) (186 fixes merged; of the 172 with a clear result, 154 held and 18 failed again), [**The Standard Is the To-Do List**](loops/04-verification-and-security.md#wiseowl-standard-as-inventory-refuted-verdicts) (one row per rule, and a second agent attacks every yes), [**Every Bug That Got Away**](loops/04-verification-and-security.md#figma-every-missed-bug-becomes-an-eval) (Figma tests its reviewer on 66 bugs it once missed), [**Three Failed Ports of Postgres**](loops/02-performance-swarms.md#malisper-pgrust-wire-the-joins-first) (what each failed try cost, and why) and [**The Wiki That Proofreads Its Own Sources**](loops/05-autoresearch-and-science.md#oliveira-llm-wiki-cross-post-error-hunt). Also new: [**Lean Decides if the Campaign Moved**](loops/05-autoresearch-and-science.md#aftd-lean-judges-progress-not-the-agent) (the agents' own notes said 'moved' in 43 of 113 sessions; 41 of those were in campaigns that did not reach their goal). From outside coding: [**an agent that ran a small shop at a loss**](loops/07-growth-ops-and-personal.md#enrich-labs-shop-twelve-products-one-kept) and [**Why Did This Ticket Go to a Human?**](loops/07-growth-ops-and-personal.md#ambrook-pylon-why-did-a-human-get-this-ticket). From big companies: [**a fifth of the agent's own lessons were wrong**](loops/05-autoresearch-and-science.md#amazon-attune-check-the-agents-own-lessons) (Amazon checked all 155) and [**the fix came too late**](loops/06-shipping-and-ci-loops.md#google-flowagent-the-fix-came-too-late) (Google's agent fixed 421,818 failing changes, and people applied 28,554). And someone tested the famous one-liners: [**Your Prompts Should Feel a Little Delusional**](loops/01-delusional-mega-prompts.md#delusional-prompts-manifesto) (three of four beat a plain request; the fourth did nothing until the goal came with a yardstick). The new page [**Green, Then What?**](patterns/green-then-what.md) collects runs where a passing check was not enough. [**One Agent or Many?**](patterns/one-agent-or-many.md) puts every test we found of a team against one agent side by side, and says who spent more. [**Loops Their Makers Switched Off**](patterns/switched-off.md) lists loops and steps that their builders took out again, and why. [**How Many Review Rounds?**](patterns/review-rounds.md) collects what each extra round of review really added. [**Loops for Research and Wikis**](patterns/research-and-wiki-loops.md) has three prompts of our own and how they did on this directory. We also reopened the sources of our older entries, corrected 215 so far, and removed two: one whose source did not support it, and one that joined three talks but no run.
- **Opus 5.6 Usage-Reset Hunt (Dec 22, second run):** Added the [**Usage Burn Playbook**](meta/usage-burn-playbook.md) (what to run before the December 24 reset deadline, at which effort) and 12 loops, led by the [**Overnight Archive Discovery Swarm**](loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm) (two possibly unpublished historical findings in one night), [**Plant Bugs First**](loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter) (5.9M matching SQL results found nothing; planting 129 bugs then showed which tests were blind), the [**Identical-Output Speed Audit**](loops/02-performance-swarms.md#big2-identical-output-speed-audit) (comparing outputs in the study behind it exposed a data bug in about 90% of games) and the [**Expired-Rule Canary**](loops/03-architecture-and-purges.md#nazik-expired-rule-canary-audit) (stale rules obeyed 7 of 12 times, then 0 of 12).
- **Opus 5.6 Swarms, React Differential Fuzzing & Visual Loops (Dec 22 Hunt):** Added [**Sebastian McKenzie `sebmck/react`**](loops/02-performance-swarms.md#sebmck-react-one-update-path-fuzz-loop) (an experimental React branch written by Claude and directed by its author: interrupted renders resume, 145 open React issues fixed, checked by comparing random apps with React today), [**Anthropic 100+ Opus 5.6 Manhattan Swarm**](loops/01-delusional-mega-prompts.md#anmoltukrel-100-agent-manhattan-robot-cyclist-swarm) (very small jobs per worker, and a robot cyclist the agents built to test the map), [**Alex Albert's Reference & Picky-Expert 3D Loop**](loops/01-delusional-mega-prompts.md#alexalbert-opus-3d-reference-critic-loop) (verbatim Opus 5.6 prompt), and [**Tool-Result Token-Budget Countdown**](loops/06-shipping-and-ci-loops.md#opus-5-6-token-budget-countdown-harness-loop) (78.6% to 95.4% on ProgramBench in Anthropic's own test; Opus 5.5 did not gain).
- **Frontier AI Research, Self-Distilled Swarms & P2P Kernels (Dec 22 Hunt):** Added [**Noam Brown x OpenAI Voyager (`GPT-Ada`)**](loops/05-autoresearch-and-science.md#noam-brown-gpt-ada-48h-poker-research-loop) (a poker bot built in 48 hours with no research hints; a smaller copy made afterwards beat GTO Wizard v3 by 1.3 bb/100, 95% CI 0.1 to 2.5), [**TensorFold `Myelin Hive`**](loops/02-performance-swarms.md#tensorfold-myelin-hive-p2p-kernel-genomes) (search for faster Mac GPU kernels while idle, and share them signed; no speedup published yet), [**Hugging Face `SmolSwarm`**](loops/05-autoresearch-and-science.md#huggingface-smolswarm-self-distilled-team-loop) (4 trained 9B agents reach 76.0% against 74.6% for 16 untrained ones, with 4.8 times fewer output tokens), [**Autoresearch Scaling Laws & Periodic Forgetting**](loops/05-autoresearch-and-science.md#masterzhou-autoresearch-scaling-laws-and-forgetting) (1,473 runs + Berkeley/Stanford full-state reset protocol), and [**AHA `Agent Hacks Agents`**](loops/04-verification-and-security.md#aha-agent-hacks-agents-vcg-redteam-loop) (ICLR 2027 falsifier-gated red-team concept graph).
- **Self-Driving Product Loops & Physical Hardware Frontiers (Dec 22 Hunt):** Added [**PostHog Self-Driving**](loops/06-shipping-and-ci-loops.md#posthog-self-driving-product-scouts-pr-loop) (scouts with memory turn errors and session replays into sandboxed PRs), [**USC `WBC-Agent`**](loops/07-growth-ops-and-personal.md#wbc-agent-humanoid-self-improvement-grounding-loop) (1,300 agent-hours of humanoid skill building in simulation, then demonstrations on a real robot), [**`PhyHarness`**](loops/07-growth-ops-and-personal.md#phyharness-smt-mus-multiphysics-hardware-loop) (a feasibility check under 1 ms and a four-step fallback plan for RF and power design; the solver adapters are still stubs), and [**Anthropic + Arm `MHS` Physical AI**](loops/07-growth-ops-and-personal.md#anthropic-mhs-physical-ai-hardware-loops) (an agent-written script regained a laser lock in 695 of 700 trials at QuEra).
- **Formal Verification, Alignment & Frontier Science (Dec 19 Hunt):** Added [**Anthropic `Rattle` + `AnTT`**](loops/04-verification-and-security.md#anthropic-rattle-proof-carrying-mutation-loop) (proof-checked Rust-like code; the skill tells the agent to break its own code and check that the build refuses it), [**Anthropic `Claude Conjectures`**](loops/05-autoresearch-and-science.md#anthropic-claude-conjectures-genome-gazing-swarm), [**Capy Swarms**](loops/04-verification-and-security.md#capy-swarms-persistent-captain-vuln-hunt) (990 findings with a working proof by its launch post, 890 by its changelog), [**Antinuous Monitor**](loops/04-verification-and-security.md#antinuous-monitor-pair-alignment-loop), [**OpenAI Dynamic Weird Machine**](loops/04-verification-and-security.md#openai-dynamic-weird-machine-live-exploit-loop), [**Plumb**](loops/04-verification-and-security.md#plumb-51-agent-closed-source-0day-pipeline), [**RustLab `VFX Lab`**](loops/02-performance-swarms.md#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm), [**ASSERT-KTH `autoresearch`**](loops/05-autoresearch-and-science.md#assert-kth-osaudit-holdout-autoresearch), and [**HKUST `MLEvolver`**](loops/05-autoresearch-and-science.md#hkust-mlevolver-context-folding-skill-deletion).
- **Game-Dev, Production & Community PRs (Dec 12-14):** Added [**The Crossfall Loop**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop), [**1000× Your Game**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop), [**Two-Prototype Game Fusion**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop), [**Shopify's 90-Day Rust Factory**](loops/06-shipping-and-ci-loops.md#shopify-90day-rust-storefront-factory), [**Ramp `harness-opt`**](loops/02-performance-swarms.md#ramp-harness-opt-browser-code-optimization), [**`defuse/fourfold`**](loops/04-verification-and-security.md#defuse-fourfold-property-security-audit), and [**Agon / AutoSR / AgonAlpha**](loops/05-autoresearch-and-science.md#agon-prompt-economy-research-loop).

---

## Directory Map (259 Curated Loops)

| Category | Count | Signature Loops |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 18 | [`loop-hunter`](meta/loop-hunter.md), The Crossfall Loop, 1000× Game Gauntlet, 100+ Opus Manhattan Swarm, Alex Albert 3D Critic, `@gabriel1` Master Prompt |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 35 | `[NBR]` Wire-Byte Reduction, `sebmck/react` Fuzz Rewrite, TensorFold `Myelin Hive`, Ramp `harness-opt`, Weco Merge Oracle, `pgrust`, PostHog Query Lanes, Shopify Liquid `#2056` |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 23 | Implicit State Machines + TLA+, Theo Thanos Snap (-424k LOC), Weekly Codebase Gardener, Microsoft `Freehand`, Anthropic `harness-audit`, Comment Ratchet-Delete |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 46 | Anthropic `Rattle` + `AnTT`, Capy Swarms, AHA Falsifier Red-Team, Antinuous Monitor, Anomaly `tear`, `defuse/fourfold`, The Standard Is the To-Do List, Figma Missed-Bug Evals |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 57 | Karpathy `autoresearch`, Anthropic `Claude Conjectures`, OpenAI `GPT-Ada` 48h Poker, HF `SmolSwarm`, Periodic Forgetting Resets, Stanford Meta-Harness, The Wiki That Proofreads Its Own Sources |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 50 | Shopify 90-Day Rust Factory, Anthropic Cloud Routines, PostHog Self-Driving, Stripe Minions, Token-Budget Countdown, Ralph Wiggum, Eon Flaky-Test Repair |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 30 | Anthropic + Arm `MHS` Physical AI, USC `WBC-Agent` Humanoid, `PhyHarness` RF/Power SMT, OpenROAD Ibex RISC-V ASIC, PostHog `products/autoresearch`, Diode PCB |

---

## Self-Updating via `loop-hunter` & Pane Loops

This repository doesn't just catalog loops. **It runs its own recurring discovery loop** to stay fresh:

1. **The OSINT Meta-Loop ([`meta/loop-hunter.md`](meta/loop-hunter.md)):** A model-agnostic, search-expert hunting strategy covering X advanced dorks (`min_faves:`, `url:github.com`, `quoted_tweet_id:`, `filter:images` screenshot OCR), YouTube "Up Next" graphs + description/comment/transcript mining, GitHub global code & PR forensics (`filename:program.md`, `path:.claude/commands`, `path:.agents/skills`), Google HN/Reddit/Substack dorks, and non-coding frontiers (silicon/ASIC, quant, robotics, security/CVE, science).
2. **The Scheduled 3-Day Pane Loop ([`meta/pane-loop-prompt.md`](meta/pane-loop-prompt.md)):** Runs every 3 days at 9:00 AM (`0 9 */3 * *`) inside a fresh isolated git worktree via [Pane](https://runpane.com), hunting only what's new since the last tick in [`meta/discovery-ledger.tsv`](meta/discovery-ledger.tsv), opening a validated PR when genuine breakthroughs qualify, and pinging Approvals with a self-contained HTML run summary (staying quiet when nothing clears the taste bar).

Want to run the same self-updating loop on your own fork with Pane?

```bash
runpane loops create \
  --repo /path/to/awesome-loops \
  --name awesome-loops-hunter \
  --cron "0 9 */3 * *" \
  --worktree-name "loop-awesome-loops" \
  --tool-command 'agy --dangerously-skip-permissions --model gemini-4-neon-high -i "Read and follow meta/pane-loop-prompt.md for today'\''s scheduled 3-day awesome-loops OSINT hunt."' \
  --yes --json
```

*(Works equally well with `--agent claude`, `--agent codex`, or `--agent cursor` + `--prompt-file meta/pane-loop-prompt.md`.)*

---

## Deep-Dive Spotlights

### 1. [Theo (`t3.gg`) & T3 Open-Source Loops](theo/README.md)
Worked backwards directly from **`pingdotgg/t3code`** (43,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`**, and **18 video transcripts**:
- **`[NBR]` Neon Byte Reduction:** 16 PRs opened (`#48440` to `#48543`), **14 merged**. Theo reports **69.1%** fewer bytes in a video; two parts were left out, so the merged result may be smaller.
- **Thanos Snap v1 (`#22557`) & v2 (`#49319`):** Multi-pass voting swarms + AST deletion removing **11k tests (-258k LOC)** and **21k tests (-424k LOC)**. In v2, reviews and a CI audit put back 87 tests. Between the two, the suite grew from 14,847 to 38,122 tests in about six weeks.
- **12h Mobile Performance Run:** Built a benchmark first. Theo reports **86% faster** ([post](https://x.com/theo/status/2128344768203927826)). The pull request in that chart (`#47395`) was closed without merging. Fable then put its biggest win into about 300 lines, which were merged. A later one (`#51419`) made cold reopening about 25% faster.
- **All 7 Daily Loop Skills** from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack): `sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`.

### 2. [Anthropic's Landmark Loops & Research](companies/anthropic.md)
Full index across Anthropic's 2025–2026 research & engineering canon:
- **Frontier Science:** *New Dwarf Planet Hidden in Public Data* (a candidate, Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-Running Engineering & Production Scale:** *Cloud Routines + Stepping Out of the Loop* (2,500 to **30,000+ changes/day**, May to September 2026), *16 Parallel Claudes Building a 100k-LOC C Compiler*, *Effective Harnesses for Long-Running Agents*, *Planner/Generator/Evaluator*, *Agent Memory ("Dreaming")*, *Migrating Messages API to Rust*, *How the Claude Code Team Does Code Review* (bug hunters, a vote and a security check that blocks), *Mozilla Firefox Security* & *Project Glasswing* (10,000+ high or critical vulnerabilities, found by about 50 partners), *Auto Mode*, *Managed Agents*, and the *Fable 5.2 Ownership Prompt Finding* (under 10% to about 75% of runs merged duplicated code, at 70 to 80% more output tokens).

### 3. Game-Dev & Creative Oracle Loops
A growing frontier where sensory verification beats vibes:
- [**The Crossfall Loop**](meta/faithful-game-recreation-loop.md): Studies gameplay footage before coding, then hill-climbs movement parity, 200k-pose camera sweeps, headless DSP audio, 2,000-match AI sims, and WebRTC→relay failover.
- [**1000× Your Game Blind-Judge Gauntlet**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop): Compares live recorded gameplay against real reference footage using an independent blind judge and per-subsystem sub-agent gauntlets.
- [**Two-Prototype Game Fusion & Visual Hill-Climb**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop): Extracts the core 10% fun from rough older-model prototypes, scraps legacy spaghetti, and runs ≥5 Playwright visual review-compare-iterate rounds.

### 4. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Loops from companies and large projects: **Shopify** (90-Day Rust Storefront Factory: ~20k PRs, 80B requests on Black Friday; Liquid PR `#2056`, open and not merged; and Tobi Lütke's 500 tok/s DGX Station Rust/CUDA inference engine), **Ramp** (Inspect, 74% of merged PRs in October 2026, + `harness-opt` browser code optimization), **OpenAI** (Harness Engineering, an internal beta of about 1M lines), **Stripe** (Minions, Blueprints & Gru, 1,300 PRs merged a week in February 2026, about 9,000 opened a week by November), **Cursor** (FastRender, 1M+ lines in about a week by Cursor's count, disputed by outsiders, plus Cloud Agents), **Spotify** (Honk fleet migrations), **Cloudflare** (`vinext` + `security-audit-skill` v2), **Weco** ("Performance without Slop" merge oracle), **Defuse** (`fourfold` Zcash Orchard audit), **AutoResearch-Factory** (`Agon`, `AutoSR`, `AgonAlpha`), **StrongDM** (Software Factory), **LangChain**, **Airbnb**, **Google/DeepMind** (AlphaEvolve & `Harness²`), **NVIDIA Labs** (`nanolize`), **Vercel Labs**, **Block** (`goose`), and **OpenClaw**.

### 5. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the **6 fatal failure modes** with real examples (GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity, and self-approval / unstoppable `/goal` loops), and a pre-flight checklist before walking away.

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

Read [**METHODOLOGY.md**](METHODOLOGY.md) and [**meta/loop-hunter.md**](meta/loop-hunter.md) for our complete OSINT discovery & verification pipeline (Readwise `loops` taste baseline + Grok/X sweeps + 8 surgical X advanced dorks & quote-tweet graphs + 160 YouTube videos, Up-Next graphs & comment mining + GitHub global code/repo & PR forensics + Anthropic sitemap & company engineering blogs + synthesis of 7 existing directories).

## Contributing & License

Got a battle-tested loop with a concrete convergence mechanism and primary receipt? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
