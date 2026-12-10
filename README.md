<div align="center">

# Awesome Loops

**A curated, receipt-backed directory of ambitious, kick-off-and-walk-away AI loops** — spanning Gemini 4 Neon `/goal` swarms, Claude Code `/goal` · `/loop` · `/schedule`, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" god-tier mega-prompts, and real production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, and T3.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-122-7c9cff?style=flat-square)](catalog.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-f5b963?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I create loops — and the loops do the work. My job is to create loops."* — **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* — **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* — **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Most existing loop lists collect basic lint/test cron snippets. **`awesome-loops`** focuses on **high-leverage, ambitious loops that actually shipped** — every entry includes a **copy-paste prompt or contract**, a **concrete verifier / stop signal**, and **primary receipts** (PR numbers, measured speedups, benchmark tables, or published engineering reports).

Every loop is stored in [`catalog.json`](catalog.json), rendered into categorized Markdown under [`loops/`](loops/), and searchable with 1-click copy on the [**interactive GitHub Pages site**](https://parsakhaz.github.io/awesome-loops/).

---

## Directory Map (122 Curated Loops)

| Category | Count | What's Inside |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 11 | **`loop-hunter` Model-Agnostic Meta-Loop**, `@poteto` delusional manifesto, `@gabriel1` Master Prompt, `@hvnsen` $100M Finish-Line Orchestrator, `@infinterenders` Minimal Semantic Model, `@hooeem` Delusional Maxxing, Anthropic Fable 5.2 Ownership Unlock, `@alexalbert__`, `@anthonyriera`, Boris Cherny's elegance pass |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 15 | `[NBR]` Neon Byte Reduction (-69% to -77% wire bytes), **Cloudflare `vinext` ($1,100 Next.js clean-room rewrite on Vite)**, Theo's 12h "Nothing >20ms" Mobile Swarm (-86%), `ts-rust` 10h binary/speed swarm (5.95× smaller, 20× warm start), Shopify Liquid PR `#2056` (-53% render, -61% allocs), Metal 4 inference engine (206 tok/s), Anthropic Messages API → Rust, `fast-anything`, DB index/N+1 audit, Proof-of-Possibility handoff |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 15 | `@steveruizok` Implicit State Machines + TLA+, Theo's **Thanos Snap v1 & v2** (-258k & -424k LOC), **Boris Cherny's 6-Month 80% Blank-Slate Prompt Wipe**, NVIDIA `nanolize` (-50% tokens), `@mattpocockuk` Comment Ratchet-Delete & Deepening-Opportunities HTML Report, `@pontusab` Dead-Weight Purge, `/untangle-codebase`, Ousterhout deep modules |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 19 | **StrongDM Dark Factory (Digital Twin Universe + Holdout Scenarios)**, **LangChain `PreCompletionChecklist` + `LoopDetection` (+13.7% TerminalBench)**, **`obra/superpowers` Iron Law**, **Simon Willison Red/Green TDD**, **SpaceXAI Post-Peak Harness Pillars**, `@KingBootoshi` Golden-Paths TLA+ Lock, IndyDevDan Hooks & Jev On-Call Durable Pi, Anthropic Shadow-Traffic Replay, Firefox & Project Glasswing (10k+ vulns), 24/7 `deepsec` + `council`, RedAmon |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 14 | `karpathy/autoresearch` (101k★), **Stanford Meta-Harness (10M-token raw-trace loop, 6× gap)**, **UC Berkeley Exo (OS-split self-improving harness)**, **Anthropic Dwarf Planet Discovery**, **Nine-Loop Amplitude**, **Black Holes & BootLoops**, `@Yuchenj_UW` 8-GPU Chief Scientist, 24h Lean 4 Math Swarm, GPUMode `eigh` (8.56×), 16-Claude C Compiler, Game Decomp SHA-256 |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 33 | **Steve Yegge Gas Town (19k★) & Beads (29.5k★)**, **Airbnb 3,500-File State-Machine Migration (6w vs 1.5y)**, **Mitchell Hashimoto "Engineer the Harness"**, **`obra/superpowers` Subagent-Driven Dev ("Rulings, Not Stalls")**, **Vercel `ralph-loop-agent`**, **Block Goose MCP Recipes**, HumanLayer RPI (<40% Compaction), Matt Pocock `/implement-spec` & `/retro`, Warp Software Factory, Peter Steinberger Multi-Terminal, OpenAI Harness, Stripe Minions & Gru, Cursor FastRender, Ramp Inspect, Spotify Honk |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 15 | **Nick Saraev 24×/Day Cold-Email & Ad Autoresearch**, **OpenClaw $100 → $8.4k MRR Paid Pre-Order Loop**, **OpenAI PII-Sweep & Runbooks → Code**, **Matt Pocock `/loop-me`**, Theo's 18h 5-Model UI `council`, 4h Three.js Visual Critique, `@brian_lovin` Machine Hygiene, `Illyism/seo-skills`, Stackable Deal Radar, J-Link Firmware `/goal`, Anthropic × Diode PCB, `atlas-gic` Sharpe/Growth |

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
- **Frontier Science**: *New Dwarf Planet Hidden in Public Data* (Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-Running Engineering**: *16 Parallel Claudes Building a 100k-LOC C Compiler*, *Effective Harnesses for Long-Running Agents*, *Harness Design for Long-Running Apps (Planner/Generator/Evaluator)*, *The Components of Agent Memory ("Dreaming")*, *Migrating Messages API to Rust*, *Parallel Bug-Hunter + Voting + Blocking Security PR Review* (16% → 54% substantive review), *Mozilla Firefox Security* & *Project Glasswing* (10k+ vulns), *Auto Mode*, *Managed Agents*, and the *Fable 5.2 Ownership Prompt Finding* (<10% → ~50% proactive cleanup).

### 3. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Production loops with real receipts from **OpenAI** (Harness Engineering, 1M LOC), **Stripe** (Minions, Blueprints & Gru, 1,300+ PRs/week), **Cursor** (FastRender 3M LOC hierarchical swarm + Cloud Agents), **Ramp** (Inspect, ~75% of merged PRs), **Spotify** (Honk fleet migrations), **Shopify** (Liquid PR `#2056` + Rails security test oracle), **Google/DeepMind**, **Cloudflare**, **Augment**, **Factory**, **NVIDIA Labs** (`nanolize`), **Vercel Labs** (`deepsec`), and **OpenClaw**.

### 4. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the 5 fatal failure modes with real cautionary receipts (OpenClaw $1.3M bill, GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity), and a pre-flight checklist before walking away.

---

## Companion Directories & Related Awesome Lists

This repo builds on and credits the broader loop-engineering ecosystem:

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

Read [**METHODOLOGY.md**](METHODOLOGY.md) for the complete breakdown of our 6-channel discovery and verification pipeline (Readwise `loops` baseline + 3 Grok/X sweeps across 258 sources + 18 Theo YouTube transcripts + `pingdotgg/t3code` & OSS PR forensics + Anthropic sitemap & company engineering blog crawl + synthesis of 7 existing directories).

## Contributing & License

Got a battle-tested loop with a concrete verifier and receipt? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
