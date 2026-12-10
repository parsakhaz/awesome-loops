<div align="center">

# Awesome Loops

**A curated, receipt-backed, self-updating directory of ambitious, kick-off-and-walk-away AI loops** — spanning Gemini 4 Neon `/goal` swarms, Claude Code `/goal` · `/loop` · `/schedule` · Cloud Routines, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" god-tier mega-prompts, and real production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, Cloudflare, StrongDM, and T3.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-168-7c9cff?style=flat-square)](catalog.json)
[![Auto-Updated](https://img.shields.io/badge/Pane_Loop-Every_3_Days-f5b963?style=flat-square)](meta/pane-loop-prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-9aa6be?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**3-Day Pane Loop**](meta/pane-loop-prompt.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I create loops — and the loops do the work. My job is to create loops."* — **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* — **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* — **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Most loop lists collect basic lint/test cron snippets. **`awesome-loops`** focuses strictly on **high-leverage, ambitious loops that actually shipped** — every entry includes a **copy-paste prompt or contract**, a **real convergence mechanism / stop signal**, and **primary receipts** (PR numbers, measured speedups, benchmark tables, silicon PPA/CoreMark results, or published engineering reports).

Every loop lives in [`catalog.json`](catalog.json), renders into categorized Markdown under [`loops/`](loops/), and is searchable with 1-click copy on the [**interactive GitHub Pages directory**](https://parsakhaz.github.io/awesome-loops/).

---

## Self-Updating via `loop-hunter` & Pane Loops

This repository doesn't just catalog loops — **it runs its own recurring discovery loop** to stay fresh:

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

## Directory Map (168 Curated Loops)

| Category | Count | Highlights |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 11 | **`loop-hunter` OSINT Search-Expert Meta-Loop**, `@poteto` delusional manifesto, `@gabriel1` Master Prompt, `@hvnsen` $100M Finish-Line Orchestrator, `@infinterenders` Minimal Semantic Model, `@hooeem` Delusional Maxxing, Anthropic Fable 5.2 Ownership Unlock, `@alexalbert__`, `@anthonyriera`, Boris Cherny's elegance pass |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 24 | **Agentic Algorithm Engineering (`$aae`, 13th DIMACS)**, **`@arvidkahl` SSH GPU-VPS 4.37× Transcription Loop**, **Tobi Lütke's DGX Station Autoresearch (500 tok/s)**, **50ms Non-Colocated Polymarket HFT**, **M2 Ultra 7× Metal Kernels**, **AutoKernel Triton**, **Evo**, **Depyler**, **wevm Uphill**, `[NBR]` (-69% to -77%), Cloudflare `vinext`, Theo 12h Swarm (-86%), `ts-rust`, Shopify Liquid `#2056` |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 19 | **Microsoft `Freehand` 200-Word Single-Bash Harness (9.6k★)**, **Anthropic `harness-audit` & `prompt-audit` Unhobbling**, **Amp Trestle Graph Migration Loop**, **Weekly Codebase Gardener**, `@steveruizok` Implicit State Machines + TLA+, Theo Thanos Snap v1 & v2 (-258k & -424k LOC), Boris Cherny 80% Prompt Wipe, NVIDIA `nanolize`, `@mattpocockuk` Comment Ratchet, `@pontusab` Dead-Weight Purge |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 27 | **Anomaly `tear` Deterministic Simulation & Model-Based Testing**, **`@0xblacklight` Lintmaxxing (PR Comments → AST + Decision Lints)**, **Cloudflare `security-audit-skill` v2 (84k★)**, **Tom Osman 183-Story QA**, **Ratchet Pre-Execution Rule Typechecker**, **RELAI `agent-eval-loop` (`verdict`)**, **`find-cve-agent`**, **REA Ghidra MCP**, StrongDM Dark Factory, LangChain Middleware (+13.7%), `obra/superpowers`, Simon Willison TDD, Anthropic Shadow-Traffic, Firefox & Glasswing (10k+ vulns) |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 28 | **Google Research `Harness²` (27.8k★)**, **Weco `AIDE²` 8-Day Recursive Self-Improvement**, **AutoZyme Bioinformatics (Up to 1,482× CPU)**, **Interpretable Weight-Space Programming (`iWSP`)**, **Kryptos K4 Scrambled-Null Ledger**, **Auto-Arch RV32IM FPGA**, **AlphaEvolve / OpenEvolve**, **Darwin.skill v3 (7.2k★)**, **46h 89-Agent ML Swarm**, **Game Autoresearch Bench**, Karpathy `autoresearch`, Stanford Meta-Harness, Anthropic Dwarf Planet & Nine Loops |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 39 | **`@jumperz` Adaptive 6-Phase Neon `/swarm`**, **Anthropic Cloud Routines + Stepping Out of the Loop (30k changes/day)**, **2anki Live Overnight Issue-to-Deploy**, **Self-Driving L1–L5 Bedtime `/goal`**, **5-Day Codex `/goal` Marathon**, **Continuous Claude & Ralphex**, Steve Yegge Gas Town & Beads, Airbnb 3.5k-File Migration, Mitchell Hashimoto, `obra/superpowers`, Vercel `ralph-loop-agent`, OpenAI Harness, Stripe Minions, Cursor FastRender, Ramp Inspect, Spotify Honk |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 20 | **PostHog Built-In `products/autoresearch` (41.5k★)**, **OpenROAD Ibex RISC-V ASIC**, **Pollen Robotics Microduck Sim2Real RL (3k★)**, **Nunchi Hyperliquid Quant Loop**, **Ole Lehmann Marketing Autoresearch (56%→92%)**, Nick Saraev 24×/Day Cold-Email, OpenClaw $100→$8.4k MRR, OpenAI PII-Sweep, Matt Pocock `/loop-me`, Theo 18h UI `council`, J-Link Firmware, Diode PCB |

---

## Deep-Dive Spotlights

### 1. [Theo (`t3.gg`) & T3 Open-Source Loops](theo/README.md)
Worked backwards directly from **`pingdotgg/t3code`** (52,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`** (4.6k★), and **18 video transcripts**:
- **`[NBR]` Neon Byte Reduction** — 16 merged PRs (`#48440`–`#48543`) in 3h 17m cutting total wire bytes **69.1%** (up to **77%** desktop).
- **Thanos Snap v1 (`#22557`) & v2 (`#49319`)** — multi-pass voting swarms + AST deletion removing **11k tests (-258k LOC)** and **21k tests (-424k LOC)** with 25 over-cut security reviewers restoring 87 sole guards.
- **12h Mobile "Nothing Over 20ms" Swarm** — built its own benchmark first, hit **-86% latency** across all platforms where Claude plateaued at 20–30%.
- **All 7 Daily Loop Skills** from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack): `sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`.

### 2. [Anthropic's Landmark Loops & Research](companies/anthropic.md)
Full index across Anthropic's 2025–2026 research & engineering canon:
- **Frontier Science:** *New Dwarf Planet Hidden in Public Data* (Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-Running Engineering & Production Scale:** *Cloud Routines + Stepping Out of the Loop* (2,500 → **30,000+ changes/day**), *16 Parallel Claudes Building a 100k-LOC C Compiler*, *Effective Harnesses for Long-Running Agents*, *Planner/Generator/Evaluator*, *Agent Memory ("Dreaming")*, *Migrating Messages API to Rust*, *Parallel Bug-Hunter + Voting + Blocking Security PR Review* (16% → 54% substantive review), *Mozilla Firefox Security* & *Project Glasswing* (10k+ vulns), *Auto Mode*, *Managed Agents*, and the *Fable 5.2 Ownership Prompt Finding* (<10% → ~50% proactive cleanup).

### 3. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Production loops with hard receipts from **OpenAI** (Harness Engineering, 1M LOC), **Stripe** (Minions, Blueprints & Gru, 1,300+ PRs/week), **Cursor** (FastRender 3M LOC hierarchical swarm + Cloud Agents), **Ramp** (Inspect, ~75% of merged PRs), **Spotify** (Honk fleet migrations), **Shopify** (Liquid PR `#2056` + Tobi Lütke's 500 tok/s DGX Station Rust/CUDA inference engine), **Cloudflare** (`vinext`), **StrongDM** (Dark Factory), **LangChain**, **Airbnb**, **Google/DeepMind** (AlphaEvolve), **NVIDIA Labs** (`nanolize`), **Vercel Labs**, **Block** (`goose`), and **OpenClaw**.

### 4. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the **6 fatal failure modes** with real cautionary receipts (OpenClaw $1.3M bill, GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity, and self-approval / unstoppable `/goal` loops), and a pre-flight checklist before walking away.

---

## Companion Directories & Related Awesome Lists

- [**serenakeyitan/awesome-agent-loops**](https://github.com/serenakeyitan/awesome-agent-loops) — Copy-paste `/loop`, `/goal`, and `/schedule` commands sourced from X power users.
- [**loops.elorm.xyz/loops**](https://loops.elorm.xyz/loops) — Searchable web catalog of 40+ structured loops for Claude Code, Cursor, and Codex.
- [**webfuse-com/awesome-autoresearch**](https://github.com/webfuse-com/awesome-autoresearch) — Curated index of Karpathy autoresearch descendants and domain adaptations.
- [**invincible04/awesome-loop-engineering**](https://github.com/invincible04/awesome-loop-engineering) — Teaching book, case studies with receipts, prompts, and loop-engineering skill.
- [**ChaoYue0307/awesome-loop-engineering**](https://github.com/ChaoYue0307/awesome-loop-engineering) — 1,000+ resource atlas, operational contracts, and Hugging Face dataset.
- [**snwfdhmp/awesome-ralph**](https://github.com/snwfdhmp/awesome-ralph) — Comprehensive catalog of Geoffrey Huntley's Ralph loop playbooks and implementations.
- [**rudy2steiner/awesome-agent-loops**](https://github.com/rudy2steiner/awesome-agent-loops) & [**agentloophub.com**](https://www.agentloophub.com/) — Loop templates with measured token costs per cycle.
- [**mrsarac/awesome-agentic-loops**](https://github.com/mrsarac/awesome-agentic-loops) — Proof-oriented registry of operating loop cards and receipt schemas.
- [**t3dotgg/tstack**](https://github.com/t3dotgg/tstack) — Theo's everyday agent loop skills (`sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`).

---

## How This Repo Was Built

Read [**METHODOLOGY.md**](METHODOLOGY.md) and [**meta/loop-hunter.md**](meta/loop-hunter.md) for our complete OSINT discovery & verification pipeline (Readwise `loops` taste baseline + Grok/X sweeps + 8 surgical X advanced dorks & quote-tweet graphs + 160 YouTube videos, Up-Next graphs & comment mining + GitHub global code/repo & PR forensics + Anthropic sitemap & company engineering blogs + synthesis of 7 existing directories).

## Contributing & License

Got a battle-tested loop with a concrete convergence mechanism and primary receipt? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
