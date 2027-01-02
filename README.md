<div align="center">

# Awesome Loops

**A curated, receipt-backed, self-updating directory of ambitious, kick-off-and-walk-away AI loops.** Spanning Gemini 4 Neon `/goal` swarms, Claude Code `/goal`, `/loop`, `/schedule`, and Cloud Routines, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" mega-prompts, and production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, Cloudflare, StrongDM, and T3.

A loop keeps an agent working until a check passes or a limit stops it. New here? Read [One Minute Before You Paste](patterns/anatomy-of-a-loop.md#one-minute-before-you-paste) and the [checklist before you walk away](patterns/anatomy-of-a-loop.md#pre-flight-checklist-before-you-walk-away), then try [one of these five](#start-here-5-loops-worth-trying-first). Have one job in mind? [Find a Loop by Job](patterns/find-by-job.md) lists 33 ordinary jobs. Or use the search box on the [interactive site](https://parsakhaz.github.io/awesome-loops/).

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-375-7c9cff?style=flat-square)](catalog.json)
[![Auto-Updated](https://img.shields.io/badge/Pane_Loop-Month_days_1%2C_4%2C_7...-f5b963?style=flat-square)](meta/pane-loop-prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-9aa6be?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**Pane Schedule**](meta/pane-loop-prompt.md) · [**Usage Burn Playbook**](meta/usage-burn-playbook.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Find a Loop by Job**](patterns/find-by-job.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Green, Then What?**](patterns/green-then-what.md) · [**One or Many?**](patterns/one-agent-or-many.md) · [**Review Rounds**](patterns/review-rounds.md) · [**Switched Off**](patterns/switched-off.md) · [**Research and Wiki Loops**](patterns/research-and-wiki-loops.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I have loops that are running. They're the ones that are prompting Claude… My job is to write loops."* - **Boris Cherny**, creator of Claude Code, [in an interview published June 2, 2026](https://www.youtube.com/watch?v=RkQQ7WEor7w)
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* - **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Every entry has a **prompt to copy**, a **stop signal** (or a note that it has none), and a link to its source. A first line in [brackets] flags a shortened or rebuilt prompt. The [evidence grade](CONTRIBUTING.md#what-belongs-here) tells you what you can check. `measured` means the method and numbers are public. Raw data is optional. `reported` means the people who ran it describe the result, `vendor` means the seller makes the claim and `recipe` means there is no published result.

Every loop lives in [`catalog.json`](catalog.json), renders into categorized Markdown under [`loops/`](loops/), and is searchable with 1-click copy on the [**interactive GitHub Pages directory**](https://parsakhaz.github.io/awesome-loops/).

---

## Start Here: 5 Loops Worth Trying First

New to the directory? These five are easy to understand and useful on most codebases. The first and the fifth have a run their author reports (the fifth is by the maintainer of this list, and its logs are not public). The other three are methods with no published result yet. None of them gives a cost, so set your own limit first.

1. [**Implicit State Machines & Concurrency Audit**](loops/03-architecture-and-purges.md#expanded-state-machine-audit-fix): List the states your app can be in, find the ones that should not happen, and fix the confirmed bugs. One user said half of their finds were not real.
2. [**Anomaly `tear` Deterministic Simulation Bug-Hunt**](loops/04-verification-and-security.md#anomalyco-tear-deterministic-simulation): Run your real code with its actions in thousands of different orders, then replay any failure. For TypeScript, Rust and Swift.
3. [**Lintmaxxing: Turn Pull Request Comments Into Lint Rules**](loops/04-verification-and-security.md#blacklight-lintmaxxing-pr-comments-to-lints): Find the mistakes your reviewers keep catching, and write a lint rule for each.
4. [**Weekly Codebase Gardener & Loud Rules**](loops/03-architecture-and-purges.md#paarangat-weekly-codebase-gardener): Read the repo and any new PRs, list dead code and repeated AI mistakes, and fix only what you approve. Every fix becomes a rule, preferably one that fails loudly. From the second week it checks only new PRs.
5. [**The Crossfall Loop / 1000× Game Gauntlet**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop): Combine gameplay footage study, physical/DSP audio oracles, and a blind visual judge to turn rough prototypes into polished games.

**Want measured examples instead?** The following five are graded `measured`. The last column shows what went wrong.

| Loop | What it did | What to watch |
|---|---|---|
| [**Thanos Snap Test Purge**](loops/03-architecture-and-purges.md#theo-thanos-snap-test-purge) | Run twice on T3 Code and merged twice. Summed test time fell 59%, then local time fell 46% | Reviews put back 87 tests that were the only guard for something |
| [**Plant Bugs First**](loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter) | 5.9 million matching results found no bug. Then 129 planted bugs showed where the tests were blind | 16 planted bugs still got through |
| [**Turn Old Mistakes Into a Test, Then Delete Text**](loops/03-architecture-and-purges.md#t3code-mistakes-become-a-test-then-cut-text) | On 85 cases from real mistakes, right answers went from 66 to 84, with 63% less tool text | Users found a bug the test missed |
| [**Karpathy's Autoresearch**](loops/05-autoresearch-and-science.md#karpathy-autoresearch-loop) | About 700 tries in 2 days, about 20 kept, training 11% faster | It needs one exact score that you trust |
| [**One Label In, One Merge Request Out**](loops/06-shipping-and-ci-loops.md#liberec-issue-to-merge-honest-ledger) | 91 agent requests, 81 merged, 55 with no human commit | At least 6 merged ones had defects. The nightly data collection stopped after 21 days, and nobody noticed for weeks |

---

## Latest Additions (Dec 2026 and Jan 2027)

- **Who Wrote the Other Side of Your Check? (Jan 1 Hunt):** Added 33 loops from X, GitHub, papers, YouTube and blogs, three of them in Japanese and one in Chinese. GPT-6.3 Astra and Gemini 4 Neon reopened the sources and found something to correct in 32 of them.
  - To use today: [read your old logs for changes nobody told you about](loops/06-shipping-and-ci-loops.md#vogel-what-did-it-change-without-telling-you), [find the checks that grade an AI answer with the same AI answer](loops/04-verification-and-security.md#kensaurus-who-wrote-the-other-side), [ask what was done to read a messy file, and skip the confidence score](loops/06-shipping-and-ci-loops.md#kinopee-ask-what-it-did-to-read-the-file) and [make a small program faster with one plain sentence](loops/02-performance-swarms.md#gregg-just-make-it-faster-then-profile-again).
  - To learn from: [a proof that got stuck and led to a 57-second Super Mario Bros.](loops/05-autoresearch-and-science.md#lysenko-look-where-the-proof-gets-stuck), [a swarm that copies the cheats it can see](loops/04-verification-and-security.md#vaid-hide-the-flagged-work-from-the-swarm), [two good edits that failed together 349 times out of 356](loops/02-performance-swarms.md#satoriyoukai-test-the-merge-not-the-wins) and [a rerun in which a plain search beat the clever program](loops/05-autoresearch-and-science.md#edward40-run-the-boring-part-alone).

- **Does It Hold on a Second Look? (Dec 31 Hunt):** Added 23 loops from X, GitHub, papers, YouTube and blogs, two of them in Japanese. GPT-6.3 Astra and Gemini 4 Neon reopened the sources. They found something to correct in all 23, and one more was dropped as a duplicate.
  - To use today: [find out whether your scheduled agent has ever done its job](loops/07-growth-ops-and-personal.md#jakez-never-proven-scheduled-agent-audit), [give "done means" a second line](loops/06-shipping-and-ci-loops.md#yonyon-done-means-and-do-not-change-the-meaning), [replay old commands before you loosen a guard](loops/04-verification-and-security.md#yukichi-replay-old-commands-before-loosening) and [run six read-only audits before any cleanup](loops/03-architecture-and-purges.md#marinovic-six-read-only-audits-first).
  - To learn from: [published "measurements" that match a random number generator](loops/05-autoresearch-and-science.md#elton-seed-42-published-data-scan), [a processor proof tested with planted bugs](loops/04-verification-and-security.md#harris-break-the-cpu-to-test-the-proof), [177 proofs, of which 57 had no earlier solution](loops/05-autoresearch-and-science.md#open-math-swarm-prior-art-first) and [60 results that passed the practice test, 34 of which passed the real one](loops/05-autoresearch-and-science.md#bioscope-forty-looks-then-a-sealed-test).

- **Six practitioner loops from Dec 28 and 29.** [Run four solutions head to head](loops/02-performance-swarms.md#yu-deepseek-sandbox-tournament), [turn slow commands into project rules](loops/06-shipping-and-ci-loops.md#saraiya-slow-commands-from-session-logs) or [surface choices the brief left open](loops/04-verification-and-security.md#thariq-unasked-decisions-and-conflicting-tests). Three recipes show how to [catch duplicate writes](loops/04-verification-and-security.md#pontus-same-millisecond-double-fire), [test an idea against project goals](loops/03-architecture-and-purges.md#poteto-three-skills-before-building) and [hand a first-time user's bug report to fixers and reviewers](loops/04-verification-and-security.md#gott-first-user-report-fix-and-review).

- **Two recipes from Dec 28.** [Split a research review across open models](loops/02-performance-swarms.md#zero-frontier-research-swarm) and trace every conclusion to a line of evidence. [Test a 3D doorway](loops/04-verification-and-security.md#afterlight-visual-qa-gate) with a gap just large enough to trip the check. Neither recipe has a published result.

- **Everyday Prompts and Honest Failures (Dec 26 Hunt):** Added 29 loops from GitHub, papers, YouTube, Reddit, Substack and company blogs. GPT-6.3 Astra reopened the sources and tried to get each loop rejected, and two were dropped. X was not searched this time.
  - To use today: [ask your agent to break a rule and see if it does](loops/04-verification-and-security.md#calobrisi-ask-your-agent-to-break-a-rule), [stop paying it to watch the clock](loops/06-shipping-and-ci-loops.md#ashenglow-dont-pay-the-agent-to-watch-the-clock), [keep a list of everything you said no to](loops/07-growth-ops-and-personal.md#ramza-keep-a-list-of-what-you-said-no-to) and [check a docs folder for a third less](loops/06-shipping-and-ci-loops.md#manuele-docs-check-cheap-readers-one-judge).
  - To learn from: [an 18-line spec that people can read, tested by breaking it](loops/04-verification-and-security.md#google-hadwiger-break-the-spec-not-just-the-proof), [a swarm where each agent sees only three others](loops/02-performance-swarms.md#swarm-each-agent-sees-three-others), [a physics simulator that passed every test and was 12% off](loops/05-autoresearch-and-science.md#safdi-planted-bugs-detector-simulator) and [thousands of pull requests about whale clicks, with no translation yet](loops/05-autoresearch-and-science.md#whales2human-try-to-disprove-it).
- **Opus 5.6 + Cross-Vendor Astra Receipt Audit (Dec 23-26 Hunt):** Added 10 net-new verified loops (272 -> 282), every URL audited independently by GPT-6.3 Astra, led by [**`base-r-fuzz` Oracle-Per-Harness**](loops/04-verification-and-security.md#base-r-fuzz-oracle-per-harness) (110k+ differential fuzz runs), [**`Ramulus` Claim-Tree Delaunay Proof**](loops/05-autoresearch-and-science.md#ramulus-claim-tree-delaunay-proof), [**`arena` Seeded-Bug Review Ablation**](loops/04-verification-and-security.md#arena-seeded-bug-review-ablation), [**Delete-the-Prohibition Gate Audit**](loops/04-verification-and-security.md#zhang-delete-the-prohibition-gate-audit), [**Wireless Lab Do-Nothing Null Test**](loops/05-autoresearch-and-science.md#wireless-lab-do-nothing-null-test), [**Santa Boss Fight 100-10-1 Swarm**](loops/01-delusional-mega-prompts.md#santa-boss-fight-100-10-1-agents), and [**Theo's "My Friend Said 10x" & Tool-Call History Audits**](loops/02-performance-swarms.md#theo-friend-said-10x-win-hunt).
- **Fixes That Held (Dec 24 Hunt):** Added 53 loops, each reopened by a second reader whose job was to get it rejected. Start with [a solo win at the ISUCON2026 contest, where the author says nobody typed](loops/02-performance-swarms.md#kawasaki-isucon-practice-on-old-contests), [flaky test fixes, where 18 of 172 failed again](loops/06-shipping-and-ci-loops.md#eon-statistically-confirmed-test-repair), [an agent's own lessons, a fifth of them wrong](loops/05-autoresearch-and-science.md#amazon-attune-check-the-agents-own-lessons) and [the famous one-line prompts, tested](loops/01-delusional-mega-prompts.md#delusional-prompts-manifesto). Six new pages: [when a passing check was not enough](patterns/green-then-what.md), [one agent or many](patterns/one-agent-or-many.md), [how many review rounds](patterns/review-rounds.md), [loops their makers switched off](patterns/switched-off.md), [loops for research and wikis](patterns/research-and-wiki-loops.md) and [what happened when agents ran a business](patterns/agent-run-businesses.md). We also reopened the sources of our older entries, corrected 214 so far, and removed two. [What was wrong, counted](patterns/research-and-wiki-loops.md#loop-1-the-claim-audit).
- **Opus 5.6 Usage-Reset Hunt (Dec 22, second run):** Added the [**Usage Burn Playbook**](meta/usage-burn-playbook.md) (what to run before the December 24 reset deadline, at which effort) and 12 loops, led by the [**Overnight Archive Discovery Swarm**](loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm) (two possible historical findings in one night, not yet reviewed by a specialist), [**Plant Bugs First**](loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter) (5.9M matching SQL results found nothing; planting 129 bugs then showed which tests were blind), the [**Identical-Output Speed Audit**](loops/02-performance-swarms.md#big2-identical-output-speed-audit) (comparing outputs in the study behind it exposed a data bug in about 90% of games) and the [**Expired-Rule Canary**](loops/03-architecture-and-purges.md#nazik-expired-rule-canary-audit) (stale rules obeyed 7 of 12 times, then 0 of 12).
- **Opus 5.6 Swarms, React Differential Fuzzing & Visual Loops (Dec 22 Hunt):** Added [**Sebastian McKenzie `sebmck/react`**](loops/02-performance-swarms.md#sebmck-react-one-update-path-fuzz-loop) (an experimental React branch written by Claude and directed by its author: interrupted renders resume, 145 open React issues fixed, checked by comparing random apps with React today), [**Anthropic 100+ Opus 5.6 Manhattan Swarm**](loops/01-delusional-mega-prompts.md#anmoltukrel-100-agent-manhattan-robot-cyclist-swarm) (very small jobs per worker, and a robot cyclist the agents built to test the map), [**Alex Albert's Reference & Picky-Expert 3D Loop**](loops/01-delusional-mega-prompts.md#alexalbert-opus-3d-reference-critic-loop) (verbatim Opus 5.6 prompt), and [**Tool-Result Token-Budget Countdown**](loops/06-shipping-and-ci-loops.md#opus-5-6-token-budget-countdown-harness-loop) (78.6% to 95.4% on ProgramBench in Anthropic's own test; Opus 5.5 did not gain).
- **Frontier AI Research, Self-Distilled Swarms & P2P Kernels (Dec 22 Hunt):** Added [**Noam Brown x OpenAI Voyager (`GPT-Ada`)**](loops/05-autoresearch-and-science.md#noam-brown-gpt-ada-48h-poker-research-loop) (a poker bot built in 48 hours with no research hints; a smaller copy made afterwards beat GTO Wizard v3 by 1.3 bb/100, 95% CI 0.1 to 2.5), [**TensorFold `Myelin Hive`**](loops/02-performance-swarms.md#tensorfold-myelin-hive-p2p-kernel-genomes) (search for faster Mac GPU kernels while idle, and share them signed; no speedup published yet), [**Hugging Face `SmolSwarm`**](loops/05-autoresearch-and-science.md#huggingface-smolswarm-self-distilled-team-loop) (4 trained 9B agents reach 76.0% against 74.6% for 16 untrained ones, with 4.8 times fewer output tokens), [**Autoresearch Scaling Laws & Periodic Forgetting**](loops/05-autoresearch-and-science.md#masterzhou-autoresearch-scaling-laws-and-forgetting) (1,473 runs + Berkeley/Stanford full-state reset protocol), and [**AHA `Agent Hacks Agents`**](loops/04-verification-and-security.md#aha-agent-hacks-agents-vcg-redteam-loop) (ICLR 2027 falsifier-gated red-team concept graph).
- **Self-Driving Product Loops & Physical Hardware Frontiers (Dec 22 Hunt):** Added [**PostHog Self-Driving**](loops/06-shipping-and-ci-loops.md#posthog-self-driving-product-scouts-pr-loop) (scouts with memory turn errors and session replays into sandboxed PRs), [**USC `WBC-Agent`**](loops/07-growth-ops-and-personal.md#wbc-agent-humanoid-self-improvement-grounding-loop) (1,300 agent-hours of humanoid skill building in simulation, then demonstrations on a real robot), [**`PhyHarness`**](loops/07-growth-ops-and-personal.md#phyharness-smt-mus-multiphysics-hardware-loop) (a feasibility check under 1 ms and a four-step fallback plan for RF and power design; the solver adapters are still stubs), and [**Anthropic + Arm `MHS` Physical AI**](loops/07-growth-ops-and-personal.md#anthropic-mhs-physical-ai-hardware-loops) (an agent-written script regained a laser lock in 695 of 700 trials at QuEra, in Anthropic's own case study).
- **Formal Verification, Alignment & Frontier Science (Dec 19 Hunt):** Added [**Anthropic `Rattle` + `AnTT`**](loops/04-verification-and-security.md#anthropic-rattle-proof-carrying-mutation-loop) (proof-checked Rust-like code; the skill tells the agent to break its own code and check that the build refuses it), [**Anthropic `Claude Conjectures`**](loops/05-autoresearch-and-science.md#anthropic-claude-conjectures-genome-gazing-swarm), [**Capy Swarms**](loops/04-verification-and-security.md#capy-swarms-persistent-captain-vuln-hunt) (990 findings with a working proof by its launch post, 890 by its changelog), [**Antinuous Monitor**](loops/04-verification-and-security.md#antinuous-monitor-pair-alignment-loop), [**OpenAI Dynamic Weird Machine**](loops/04-verification-and-security.md#openai-dynamic-weird-machine-live-exploit-loop), [**Plumb**](loops/04-verification-and-security.md#plumb-51-agent-closed-source-0day-pipeline), [**RustLab `VFX Lab`**](loops/02-performance-swarms.md#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm), [**ASSERT-KTH `autoresearch`**](loops/05-autoresearch-and-science.md#assert-kth-osaudit-holdout-autoresearch), and [**HKUST `MLEvolver`**](loops/05-autoresearch-and-science.md#hkust-mlevolver-context-folding-skill-deletion).
- **Game-Dev, Production & Community PRs (Dec 12-14):** Added [**The Crossfall Loop**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop), [**1000× Your Game**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop), [**Two-Prototype Game Fusion**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop), [**Shopify's 90-Day Rust Factory**](loops/06-shipping-and-ci-loops.md#shopify-90day-rust-storefront-factory), [**Ramp `harness-opt`**](loops/02-performance-swarms.md#ramp-harness-opt-browser-code-optimization), [**`defuse/fourfold`**](loops/04-verification-and-security.md#defuse-fourfold-property-security-audit), and [**Agon / AutoSR / AgonAlpha**](loops/05-autoresearch-and-science.md#agon-prompt-economy-research-loop).

---

## Directory Map (375 Curated Loops)

| Category | Count | Signature Loops |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 23 | [`loop-hunter`](meta/loop-hunter.md), The Crossfall Loop, 1000× Game Gauntlet, 100+ Opus Manhattan Swarm, Alex Albert 3D Critic, `@gabriel1` Master Prompt |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 50 | [Profile the biggest slowdown](loops/02-performance-swarms.md#anthropic-python-markdown-measure-first-speedup), [Find slow queries](loops/02-performance-swarms.md#api-db-query-index-audit), DeepSeek Sandbox Tournament, `sebmck/react` Fuzz Rewrite, Ramp `harness-opt` |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 29 | Three Skills Before Building, Implicit State Machines + TLA+, Theo Thanos Snap, Weekly Codebase Gardener, Anthropic `harness-audit` |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 71 | [Test every feature](loops/04-verification-and-security.md#tomosman-canonical-user-story-qa-loop), [Double-Fire Idempotency](loops/04-verification-and-security.md#pontus-same-millisecond-double-fire), First-Time User Report, Unasked Design Decisions, Anthropic `Rattle` + `AnTT`, Figma Missed-Bug Evals |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 88 | [Research with a checker](patterns/research-and-wiki-loops.md#loop-2-the-research-swarm-with-a-hostile-checker), Karpathy `autoresearch`, Anthropic `Claude Conjectures`, OpenAI `GPT-Ada` 48h Poker, HF `SmolSwarm`, [Seed 42](loops/05-autoresearch-and-science.md#elton-seed-42-published-data-scan) |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 68 | Slow Commands in Claude Code, Shopify 90-Day Rust Factory, Stripe Minions, Ralph Wiggum, Eon Flaky-Test Repair |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 46 | [Improve an app's look](loops/07-growth-ops-and-personal.md#theo-ui-council-hillclimb), [Small shop ads](loops/07-growth-ops-and-personal.md#enrich-labs-shop-twelve-products-one-kept), [Match invoices to payments](loops/07-growth-ops-and-personal.md#mateev-imoto-books-leave-every-doubt-open), USC `WBC-Agent` Humanoid, Diode PCB, [Never Proven](loops/07-growth-ops-and-personal.md#jakez-never-proven-scheduled-agent-audit) |

---

## Self-Updating via `loop-hunter` & Pane Session Triggers

The discovery loop has two parts.

1. **The OSINT Meta-Loop ([`meta/loop-hunter.md`](meta/loop-hunter.md)):** A model-agnostic, search-expert hunting strategy covering X advanced dorks (`min_faves:`, `url:github.com`, `quoted_tweet_id:`, `filter:images` screenshot OCR), YouTube "Up Next" graphs + description/comment/transcript mining, GitHub global code & PR forensics (`filename:program.md`, `path:.claude/commands`, `path:.agents/skills`), Google HN/Reddit/Substack dorks, and non-coding frontiers (silicon/ASIC, quant, robotics, security/CVE, science).
2. [**Pane schedule**](meta/pane-loop-prompt.md). At 9 AM local time on days 1, 4, 7 and so on through the end of each month (`0 9 */3 * *`), [Pane](https://runpane.com) starts a fresh worktree. The schedule restarts on day 1, so two runs can fall on consecutive days. The hunter checks the [ledger](meta/discovery-ledger.tsv) for duplicates and opens a PR only when new loops qualify.

Want to run the same self-updating loop on your own fork with Pane? Pane now runs recurring loops as **Session triggers** (replacing the removed `runpane loops create` command). First change the file paths, secret name, and repo name in [the prompt](meta/pane-loop-prompt.md), and run unattended loops inside a sandbox:

```sh
runpane sessions add-trigger --session "<id|name>" --name awesome-loops-hunter --cron "0 9 */3 * *" --message "Start a fresh Pane worktree from origin/main and follow meta/pane-loop-prompt.md for this hunt."
```

*(Inspect active triggers with `runpane sessions get --session "<id|name>"`. Works with any agent attached to the Session: Claude, Codex, Cursor, or Antigravity.)*

---

## Deep-Dive Spotlights

### 1. [Theo (`t3.gg`) & T3 Open-Source Loops](theo/README.md)
Worked backwards directly from **`pingdotgg/t3code`** (43,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`**, and **18 video transcripts**:
- **[`[NBR]` Neon Byte Reduction](loops/02-performance-swarms.md#nbr-neon-byte-reduction):** 16 PRs opened (`#48440` to `#48543`), **14 merged**. Theo reports **69.1%** fewer bytes in a video; two parts were left out, so the merged result may be smaller.
- **Thanos Snap v1 (`#22557`) & v2 (`#49319`):** Multi-pass voting swarms + AST deletion removing **11k tests (-258k LOC)** and **21k tests (-424k LOC)**. In v2, reviews and a CI audit put back 87 tests. Between the two, the suite grew from 14,847 to 38,122 tests in about six weeks.
- **12h Mobile Performance Run:** Built a benchmark first. Theo reports **86% faster** ([post](https://x.com/theo/status/2128344768203927826)). The pull request in that chart (`#47395`) was closed without merging. Fable then put its biggest win into about 300 lines, which were merged. A later one (`#51419`) made cold reopening about 25% faster.
- **All 7 Daily Loop Skills** from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack): `sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`.

### 2. [Anthropic's Landmark Loops & Research](companies/anthropic.md)
Full index across Anthropic's 2025–2026 research & engineering canon:
- **Frontier Science:** *New Dwarf Planet Hidden in Public Data* (a candidate, Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-running engineering.** Cloud routines, a C compiler built by 16 parallel agents, agent memory, the Messages API migration to Rust, Claude Code review, Auto Mode and Managed Agents.
- **Firefox and Project Glasswing.** Of 5,279 flaws reported in open source, [1,424 had been patched by December 5, 2026](https://red.anthropic.com/2026/cvd/). Partners found at least 10,000 more in their own software.
- **[Fable 5.2 ownership prompts](loops/01-delusional-mega-prompts.md#anthropic-ownership-unlock).** With the first wording, duplicate code was merged in about 50% of runs, up from under 10%, at about 1.5 times the output tokens. The replacement reached about 75% with 70 to 80% more output tokens. Anthropic gave no percentage for fixes to related bugs.

### 3. Game-Dev & Creative Oracle Loops
A growing frontier where sensory verification beats vibes:
- [**The Crossfall Loop**](meta/faithful-game-recreation-loop.md): Studies gameplay footage before coding, then hill-climbs movement parity, 200k-pose camera sweeps, headless DSP audio, 2,000-match AI sims, and WebRTC→relay failover.
- [**1000× Your Game Blind-Judge Gauntlet**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop): Compares live recorded gameplay against real reference footage using an independent blind judge and per-subsystem sub-agent gauntlets.
- [**Two-Prototype Game Fusion & Visual Hill-Climb**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop): Extracts the core 10% fun from rough older-model prototypes, scraps legacy spaghetti, and runs ≥5 Playwright visual review-compare-iterate rounds.

### 4. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Loops from companies and large projects (the numbers are their own): **Shopify** ([90-Day Rust Storefront Factory](loops/06-shipping-and-ci-loops.md#shopify-90day-rust-storefront-factory): ~20k PRs, 80B requests on Black Friday; Liquid PR `#2056`, open and not merged; and Tobi Lütke's [Rust/CUDA inference engine](loops/02-performance-swarms.md#tobi-dgx-station-autoresearch-500toks) for one DGX Station, 384 to 434 tok/s), **Ramp** (Inspect, 74% of merged PRs in October 2026, + [`harness-opt`](loops/02-performance-swarms.md#ramp-harness-opt-browser-code-optimization) browser code optimization), **OpenAI** (Harness Engineering, an internal beta of about 1M lines), **Stripe** (Minions, Blueprints & Gru, 1,300 PRs merged a week in February 2026, about 9,000 opened a week by November), **Cursor** (FastRender, 1M+ lines in about a week by Cursor's count, disputed by outsiders, plus Cloud Agents), **Spotify** (Honk fleet migrations), **Cloudflare** (`vinext` + [`security-audit-skill`](loops/04-verification-and-security.md#cloudflare-security-audit-skill-v2) v2), **Weco** (["Performance without Slop"](loops/02-performance-swarms.md#weco-performance-without-slop-merge-oracle) merge oracle), **Defuse** ([`fourfold`](loops/04-verification-and-security.md#defuse-fourfold-property-security-audit); an earlier version found the Zcash Orchard bug), **AutoResearch-Factory** ([`Agon`](loops/05-autoresearch-and-science.md#agon-prompt-economy-research-loop), `AutoSR`, `AgonAlpha`), **StrongDM** (Software Factory), **LangChain**, **Airbnb**, **Google/DeepMind** ([AlphaEvolve](loops/05-autoresearch-and-science.md#alphaevolve-openevolve-shinkaevolve) & [`Harness²`](loops/05-autoresearch-and-science.md#google-research-harness2-recursive)), **NVIDIA Labs** (`nanolize`), **Vercel Labs**, **Block** (`goose`), and **OpenClaw**.

### 5. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the **9 fatal failure modes** with real cautionary receipts (runaway review loops & OpenClaw $1.3M bill, GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity, self-approval / unstoppable `/goal` loops, over-checking & eager context tax, same-model judge blindness, and silent safeguard downgrades / concurrency cliffs), and a pre-flight checklist before walking away.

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

Read [**METHODOLOGY.md**](METHODOLOGY.md) and [**meta/loop-hunter.md**](meta/loop-hunter.md) for our complete OSINT discovery & verification pipeline (Readwise `loops` taste baseline + Grok/X sweeps + 8 surgical X advanced dorks & quote-tweet graphs + 160 YouTube videos, Up-Next graphs & comment mining + GitHub global code/repo & PR forensics + Anthropic sitemap & company engineering blogs + synthesis of 8 existing directories). The [160 YouTube videos](youtube/README.md) have their own page.

## Contributing & License

Know a loop with a public source and a clear way to stop? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
