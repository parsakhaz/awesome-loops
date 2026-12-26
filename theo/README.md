# The Theo (`t3.gg`) & T3 Open-Source Loop Directory

> Reverse-engineered directly from **`pingdotgg/t3code`** (43,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`**, **`t3dotgg/ui-design-bench`**, **`t3dotgg/lust-lang`**, **`t3dotgg/melee4mac`**, and **18 recent Theo YouTube video transcripts** (Oct–Dec 2026).

[← Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## Why Start With Theo & T3?

Most discussions of "AI loops" stay abstract. Theo Browne (`@theo` / `t3dotgg`) and the T3 team run some of the most aggressive, public, real-world autonomous loops on a live open-source product with 500,000+ users (`pingdotgg/t3code`), and leave every single PR, benchmark table, reviewer verdict, and skill file out in the open.

Working backwards from their commit bursts, PR prefixes, skill repo (`t3dotgg/tstack`), and video walkthroughs gives us **concrete receipts** for what actually merges at production scale.

---

## 1. Large Autonomous Campaigns (Reverse-Engineered From GitHub PRs)

| # | Loop Campaign | Repo & PR Receipts | Model / Setup | Measured Outcome |
|---|---|---|---|---|
| 1 | **NBR: Neon Byte Reduction Swarm** | `pingdotgg/t3code` PRs [`#48440`](https://github.com/pingdotgg/t3code/pull/48440)–[`#48543`](https://github.com/pingdotgg/t3code/pull/48543) (16 PRs) | Gemini 4 Neon `/goal` swarm (3h 17m) | Theo reports **-69.1% wire bytes** in a video (up to **-77%** on uncompressed desktop); **14 of the 16 PRs were merged**. `#48444` (scoreboard) and `#48488` (binary message format) were closed |
| 2 | **Thanos Snap v1: 11k Test Purge Swarm** | `pingdotgg/t3code` [`#22557`](https://github.com/pingdotgg/t3code/pull/22557) (+5,771 / -258,735) | Claude Opus 5.5 + Haiku 5.5 voting swarm + TS AST + `sol-loop` (<2h) | Deleted **11,081 / 25,928 tests (43%)**, 456 files removed, **-59% summed test time** (1,205s → 490s) |
| 3 | **Thanos Snap v2: 21k Test Purge Cross-Model Swarm** | `pingdotgg/t3code` [`#49319`](https://github.com/pingdotgg/t3code/pull/49319) (+15,710 / -423,992) | Started on Fable → Opus → finished overnight on Gemini 4 Neon (165 batches + 25 over-cut reviewers) | Deleted **20,900 / 38,122 tests (54.8%)**, **-424k LOC**, **-46% wall time**, restored 87 sole security/migration guards |
| 4 | **12-Hour Mobile "Nothing Over 20ms" Loop** | `pingdotgg/t3code` (38k LOC split into PRs incl. [`#51419`](https://github.com/pingdotgg/t3code/pull/51419), [`#47395`](https://github.com/pingdotgg/t3code/pull/47395)) | Gemini 4 Neon (12h unattended after Fable plateaued at 20–30%) | Theo reports **-86% latency** in a video. `#47395`, about 36,000 added lines, was closed. Fable then put the biggest win into about 300 lines, merged: an Android resume went from over 4 seconds to under 1.5, [by Theo's account](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4). A later one, `#51419` (merged), claims about 25% faster cold reopen. Neon built its own benchmark harness first, then hunted every >20ms op |
| 5 | **Thread-Load Payload Slash** | `pingdotgg/t3code` [`#24899`](https://github.com/pingdotgg/t3code/pull/24899) | Claude/Neon perf pass | Cut thread-open payload from **0.3–3 MB → 16–75 KB** via on-demand workspace snapshots |
| 6 | **Usage Tab 90% Cold-Load Speedup** | `pingdotgg/t3code` [`#49160`](https://github.com/pingdotgg/t3code/pull/49160) | Multi-machine trace optimization | Cut cold loads from **>6s (4.4s first paint) → sub-second (-90%)** via disk caches, protobuf selective decode & WAL short-circuits |
| 7 | **TypeScript 7 Compiler → Rust Port (`tsc-rs`)** | [`pingdotgg/ts-rust`](https://github.com/pingdotgg/ts-rust) + [`t3dotgg/lust-lang`](https://github.com/t3dotgg/lust-lang) | GPT-5.6/6 Astra ($400k, 84%) → Opus 5.5 (10h v0, ~$24k/2w) → Neon 10h binary/speed swarm | Theo reports that Neon cut the binary **5.95× (47.4 → 7.97 MB)** in 10 hours, with warm starts up to **20×** faster. We do not see that build in the repo. The core merged on Dec 21 ([`#215`](https://github.com/pingdotgg/ts-rust/pull/215)) is 12.19 MB, and its fast mode is **6.7× as fast as `tsc 7`** on 11 projects |
| 8 | **18-Hour UI Council Hill-Climb** | [`council`](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md) skill and [video](https://www.youtube.com/watch?v=xq0eB8vxeqk) | Claude, Codex and Muse score screenshots. Gemini is the "jester" and its score is ignored | Scores went from about 6 to 9 of 10, over about 18 hours and 30-plus review rounds, for about $400. Theo calls the scores "vibes": the same screenshot can get three different ones, and a rival's unchanged screenshot rose from 8.3 to 9.1 |
| 9 | **Fully Automated Slop Experiments** | [`t3dotgg/melee4mac`](https://github.com/t3dotgg/melee4mac), Slop Farmer macOS app, IP-KVM remote setup, 10k-tunnel FRP bench | Unattended `/goal` + swarm builds | "Reality keeps enabling me": 10k simulated tunnels in 850 MB RAM; signed universal macOS.app built end-to-end |

---

## 2. Anatomy of the `[NBR]` Swarm (Dec 3, 2026)

From `fpjDwg-1ATA` (*"I think I'm addicted to Neon"*) and `pingdotgg/t3code` PRs `#48440`–`#48543`, here is how the exact 3h 17m swarm unfolded:

1. **The Prompt** (adapted from `@PatrickToulme` at Google DeepMind):
   ```text
   /goal Use a swarm to minimize the total number of bytes sent and received by my application over the wire. Aim for 50% reduction and make PRs as you go.

   Label all of the PRs in title as "NBR" (neon byte reduction)
   ```
2. **Parallel Swarm Decomposition** (visible in the live run + merged PRs):
   - `baseline` → built the bidirectional RX+TX wire transfer scoreboard across 6 session buckets (`#48444`, `#48543`).
   - `transport-audit` → batched WebSocket Ack frames & suppressed active pings (`#48440`), added HTTP zstd + ETag/304 (`#48474`), prototyped binary WS RPC framing (`#48488`).
   - `payload-audit` → streamed wire-only text deltas (-80%+ active turn bytes, `#48441`), cut provider config wire bytes 70–90% (`#48446`), cut shell snapshots 80% (`#48467`), pruned off-window messages (`#48472`), cut ServerConfig/settings 70%+ (`#48486`), deferred folded turns behind Worked-for anchors (-72.5% gzip cold open, `#48522`).
   - `aux-audit` → gated hidden diff fetches (`#48480`), cut full-projection prefetches (`#48483`), incremental terminal attach & preview frame dedupe (`#48490`), scoped PR refreshes & mobile widget polling (`#48507`).
3. **Key Operational Lessons Theo Shared**:
   - **Tag every PR title with a unique prefix (`[NBR]`)** so you can batch-inspect or bulk-close an entire swarm campaign if it goes sideways.
   - **Do NOT interrupt long loops with unrelated steers**: injecting side comments into a multi-hour loop makes models dramatically more likely to stop early.
   - **Build the measurement harness first**: every huge win (`NBR`, 12h mobile -86%, `ts-rust`) started with an ungameable scoreboard.

---

## 3. Theo's Daily Loop Skills (`t3dotgg/tstack`)

Published openly at [`github.com/t3dotgg/tstack`](https://github.com/t3dotgg/tstack) (4,610★) and explained in *"These 3 skills changed my life"* (`5Bmp9cz1JN8`) and *"Agents Sucked At UI (Until Today)"* (`xq0eB8vxeqk`):

| Skill | Trigger | Loop Mechanics |
|---|---|---|
| [`sol-loop`](https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md) | `"sol loop"` | Adversarial diff-review loop running **3 rounds default** (up to 5 for security/auth/concurrency) with a strict issue ledger and early exit once only nits remain. Originally dispatched GPT-6.1 Sol; as of late Dec 2026 Theo pairs an **Opus 5.6 builder with a GPT-6.3 Astra reviewer** in the same cross-vendor loop. |
| [`council`](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md) | `"council"` | Spawns **3 flagship models from 3 different providers** (Claude Opus + GPT Sol + Muse) in parallel at high reasoning effort for architecture or visual UI critique until consensus. Gemini may join as a "jester" whose score does not count. |
| [`full-send`](https://github.com/t3dotgg/tstack/blob/main/skills/full-send/SKILL.md) | `"full send"` | Explicit unattended autonomy contract: own task from current state through proof, review, rebase (`--force-with-lease`), CI, and **merge** once gates pass. |
| [`full-stop`](https://github.com/t3dotgg/tstack/blob/main/skills/full-stop/SKILL.md) | `"full stop"` | Identical unattended end-to-end execution and testing authority as `full-send`, **except never merge**, stops with a green, merge-ready PR waiting for the human. |
| [`babysit-pr`](https://github.com/t3dotgg/tstack/blob/main/skills/babysit-pr/SKILL.md) | `"babysit"` | Event-driven PR monitoring (`watch_pull_request` / `pr-wait`, never shell `sleep` loops) that evaluates AI review-bot comments critically instead of blindly accepting them. |
| [`modernize`](https://github.com/t3dotgg/tstack/blob/main/skills/modernize/SKILL.md) | `"modernize"` | "Modernize the idea, not just the branch", re-evaluates whether an old PR still belongs in the product before rebasing cleanly. |
| [`takeover`](https://github.com/t3dotgg/tstack/blob/main/skills/takeover/SKILL.md) | `"takeover"` | Takes over an existing PR/branch with fresh eyes, treating prior handoffs as context (not proof) while preserving contributor git authorship. |

---

## 4. Theo's Cross-Model Meta-Pattern: "Proof of Possibility"

One of the sharpest insights from Theo's Neon video (`fpjDwg-1ATA`):

1. **Let Gemini 4 Neon run wild for hours** to shatter a performance ceiling that Claude Opus/Fable claimed wasn't reachable (e.g., 86% mobile speedup vs 20–30%).
2. **Use Neon's diff as an undeniable proof of possibility**, then hand it to Claude Opus/Fable:
   > *"Look: you said >30% wasn't possible. Here is benchmarked proof that 86% is possible. Study how it achieved this and re-implement it cleanly, safely, and idiomatically."* (our wording)
3. **It worked once, by Theo's account.** Theo asked Fable for the biggest wins in "simpler, smaller PRs". After about an hour it had about 300 lines that took an Android resume from over 4 seconds to under 1.5, and that was merged ([captions, 16:59](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4)).

---

## 5. Dec 21, 2026 Update: Early-Access Opus 5.6 Findings

In his December 21 early-access breakdown, Theo pushed Opus 5.6 across real codebases and updated two core daily habits:

- **Benchmarks & campaigns:** Drove [`pingdotgg/ts-rust`](https://github.com/pingdotgg/ts-rust) to **4.5x faster** and **4x smaller** than prior baselines, ran systems ports across **Rattle** and **V8**, shipped a **27-PR performance swarm** on [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code), and sustained a **4-day autonomous WebGPU / Unreal Engine 5.9 loop** on Slopwater.
- **Cross-vendor builder/reviewer split:** Standardized on **Opus 5.6** for implementation paired with **GPT-6.3 Astra** for fast adversarial diff review (updating his `sol-loop` habit).
- **Lean `CLAUDE.md` files:** Pruned oversized `CLAUDE.md` rules because Opus 5.6 follows instructions aggressively enough that stale rules and eager skill pre-loading cause severe over-checking and token waste.

---

## Source Videos Analyzed

- [`fpjDwg-1ATA`](https://www.youtube.com/watch?v=fpjDwg-1ATA): *I think I'm addicted to Neon* (NBR swarm, 424k LOC Thanos Snap v2, 12h -86% mobile overhaul, Proof-of-Possibility handoff)
- [`DkNUoPbqdQ4`](https://www.youtube.com/watch?v=DkNUoPbqdQ4): *Your prompts should feel delusional* (`@poteto`'s manifesto, PR `#22557` Thanos Snap v1, PR `#24899`, PR `#49160`, `ts-rust`, psychosis-score self-audit)
- [`5Bmp9cz1JN8`](https://www.youtube.com/watch?v=5Bmp9cz1JN8): *These 3 skills changed my life* (`sol-loop`, `full-send`, `full-stop`, `fleet` skill management)
- [`xq0eB8vxeqk`](https://www.youtube.com/watch?v=xq0eB8vxeqk): *Agents Sucked At UI (Until Today)* (18h UI hill-climb, `council` skill, side-by-side comparative judging)
- [`TFCDWrEBaFM`](https://www.youtube.com/watch?v=TFCDWrEBaFM): *How Claude Fixes It's Own Code* (Anthropic multi-agent PR review + voting + blocking security review + agent-side PR babysitting)
- [`ND_kRgU_WlY`](https://www.youtube.com/watch?v=ND_kRgU_WlY): *You can rewrite typescript in rust for $420k* (`pingdotgg/ts-rust` multi-model `/goal` history)
- Plus 12 additional channel transcripts cross-checked (`jI25v3pp5aY`, `ebILGCoN4UU`, `m-B3jIMMmUE`, `OBNVzWYMKbE`, `NE006pkiAnk`, `hiI0Vk4NgeY`, `GtJKFhztgdM`, `uLGxb4F3SyI`, `XtykeVoSmP8`, `TDoXk7o3rxs`, `9KvI-zg4mfo`, `y5TEATUDDfc`).
