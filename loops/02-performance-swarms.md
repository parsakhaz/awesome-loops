# Performance & Optimization Swarms

> Multi-hour autonomous optimization runs targeting wire bytes, binary size, cold start, SQL queries, async hot paths, and GPU/Metal kernels.

**34 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [NBR: Minimize Over-the-Wire Bytes Swarm (-50% to -77%)](#nbr-neon-byte-reduction): Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.
- [12-Hour 'Anything Over 20ms Dies' Performance Swarm (-86% Latency)](#theo-12h-mobile-perf-loop): Force the agent to build a measurement harness first, then relentlessly hunt every operation above a hard millisecond budget.
- [Compiler Port + 10-Hour Binary Size & Warm-Start Swarm](#theo-ts-rust-binary-speed-swarm): Port a compiler (tsc → Rust) and then unleash a swarm to shrink the binary 6× and accelerate warm starts 20×.
- [The 5-Part 100x Performance & Re-Architecture /goal](#devin-100x-performance-goal): Combine 100x speed, 50% code deletion, edge-case hunting, and unlimited-time re-evaluation in one loop.
- [Fast-Anything: Rewrite Only the Slow Hot Paths in Rust](#fast-anything-rust-hotpaths): Don't rewrite your whole app, profile bottlenecks, port only slow kernels to Rust, verify parity, and benchmark.
- [Eliminate Unnecessary Sequential Async Calls on Hot Paths](#sequential-async-hotpath-scan): Low-risk, high-signal diff sweep that parallelizes accidental waterfall awaits across hot code paths.
- [API Route → Database Query, N+1 & Missing Index Audit](#api-db-query-index-audit): Trace every API endpoint down to SQL plans, eliminate N+1s and full table scans, and add exact indexes.
- [Build Eval Suite First → Autoresearch Custom Metal 4 Inference Engine](#custom-metal4-inference-engine): Construct a strict correctness/reasoning eval suite first, then let an agent loop hill-climb Metal GPU kernels.
- [Shopify Liquid Allocation-Driven Autoresearch (-53% Render Time)](#shopify-liquid-autoresearch): 120 automated edit→test→benchmark→keep/revert cycles eliminating object allocations in a 15-year-old Ruby engine.
- [Homelab Self-Hosted Stack Python → Go Rewrite Swarm](#homelab-python-to-go-swarm): Point a Neon swarm at bloated self-hosted Docker/Python services and rewrite them into tiny, low-RAM Go binaries.
- [Multi-Machine Cold-Load & Cache Architecture Speedup (-90%)](#theo-usage-tab-90pct-speedup): Turn a 6-second multi-DB dashboard load into sub-second via disk caches, selective decoding, and WAL stat short-circuits.
- [Frontend Bundle Size Budget Loop](#bundle-size-budget-loop): Iteratively tree-shake, lazy-load, and replace heavy dependencies until the production bundle sits under a hard KB ceiling.
- [Anthropic: Live-Traffic Python → Rust Migration Loop](#anthropic-messages-api-rust-migration): How to loop on migrating a mission-critical production API when verifying edge-case parity is harder than writing the Rust code.
- [Proof-of-Possibility Cross-Model Handoff Loop (Neon → Opus/Fable)](#proof-of-possibility-cross-model): Let Gemini Neon go wild for hours to prove an 'impossible' speedup, then hand its diff to Claude Opus/Fable to re-engineer cleanly.
- [Cloudflare `vinext`: Clean-Room Framework Reimplementation in 1 Week ($1,100)](#cloudflare-vinext-1100-framework-rewrite): Use an upstream framework's public API & test suite as a machine-readable spec to clean-room reimplement Next.js on Vite across ~800 coding sessions.
- [AutoKernel: Sleep-to-Optimized Triton & CUDA GPU Kernel Autoresearch](#rightnow-autokernel-triton): Hand it any PyTorch model, go to sleep, and wake up to profiled, bit-verified Triton or CUDA C++ kernels.
- [Evo: Turn Any Codebase Into a Parallel Tree-Search Autoresearch Loop](#evo-codebase-tree-search): Two commands that discover what to measure in your repo, instrument the benchmark automatically, and run parallel subagent tree search.
- [Depyler Overnight 80% Single-Shot Compile Loop (`.claude/commands/overnight-80.md`)](#depyler-overnight-compiler-80): Checked-in 50-iteration overnight compiler-convergence loop for a Python→Rust transpiler that self-heals dirty git state and grinds corpus compile pass rate all night.
- [Tobi Lütke's DGX Station Autoresearch: Scratch-Built Rust + SM103 CUDA Inference Engine](#tobi-dgx-station-autoresearch-500toks): No portability layer, no model zoo: let Gemini 4 Neon + autoresearch build a hardware-specialized Rust/CUDA serving engine from scratch for ~$500 of tokens.
- [50ms Round-Trip Without Colocation: 8-Hour Infra & HFT Execution Loop](#danielsapkota-50ms-polymarket-hft): Give an AI agent full DevOps/SDK access and an 'impossible' latency mandate until your non-colocated orders hit 2ms median / 5ms p95.
- [Single-Prompt Overnight Metal/C++ Kernel Synthesis (7× MLX Decode Speed on Old M2 Ultra)](#mycharmspace-m2-ultra-7x-metal-kernels): Ask Neon overnight to squeeze 20k lines of custom Metal & C++ kernels out of 3-year-old consumer hardware lacking native FP4/FP8 units.
- [Uphill (`wevm/uphill`): 'Applied Lighthouse' Continuous Metrics & Hill-Climbing Loop](#wevm-uphill-applied-lighthouse): Turn vague AGENTS.md guidelines into continuous, historically tracked gauges (perf, CPU, memory, UI/UX, bundle size) published on `main` for agents to hill-climb.
- [Agentic Algorithm Engineering (`$aae`): Falsifiable-Hypothesis Patches + PDF Lab Report Loop](#chszlab-agentic-algorithm-engineering): Formal Algorithm Engineering skill for Codex (`$aae`) & Claude Code (`/aae`): state a falsifiable hypothesis & prediction, verify exact output equivalence, emit numbered `patches/` + per-hypothesis PDF report.
- [Full-SSH GPU VPS Loop: 'Make This 50% Faster' → 4.37× Production Transcription Throughput in <3h](#arvidkahl-ssh-gpu-vps-50pct-faster): Hand Claude Code direct SSH access to a dedicated GPU-equipped VPS running your real audio transcription & diarization codebase and let it experiment end-to-end against live throughput.
- [Ramp `harness-opt`: Browser Automation as an Offline Code Optimization Loop](#ramp-harness-opt-browser-code-optimization): Collapse 13 click/wait browser tools into one `RunCode` Playwright tool, then let offline optimization agents rewrite site playbooks under an alternating-trial RRSI statistical noise floor.
- [Weco "Performance without Slop": Maintainer-Mergeability Oracle for Autoresearch PRs](#weco-performance-without-slop-merge-oracle): Gate autonomous performance PRs behind a calibrated dual-LLM-judge + logistic-regression merge predictor trained on 522 real OSS PR outcomes so speedups never degrade into unmergeable slop.
- [RustLab `SFX Lab`: 16 Parallel Astra Persistent Agents + Headless GPU Renderer (713 3D VFX in 1h)](#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm): Pre-compile one headless Rust + wgpu offline renderer so 16 parallel agents can author, multi-angle capture, visually inspect, and iterate on 5 KB procedural WGSL 3D effects with zero build-lock contention.
- [Sebastian McKenzie `sebmck/react`: Autonomous Single-Fiber React Rewrite with Differential Random-App Fuzzing & Serialized Timing Queue](#sebmck-react-one-update-path-fuzz-loop): Give Claude Opus 5.6 a living `BRANCH.md` control plane, a deterministic random-app & streaming-hydration differential fuzzer against upstream React, a machine-wide benchmark lock queue across parallel worktrees, and a self-calibration noise floor, then say 'make it faster'.
- [TensorFold `Myelin Hive`: Idle-GPU Kernel Autoresearch & Ed25519-Signed Bit-Exact P2P Kernel Genomes](#tensorfold-myelin-hive-p2p-kernel-genomes): While your local GPU sits idle, synthesize faster Metal/CUDA kernels bounded by a thermal budget, reject any candidate with even 1 bit of output drift, package winners as Ed25519-signed Kernel Genomes, and sync/re-verify them across a peer-to-peer Hive.
- [The Identical-Output Speed Audit: A Performance Hunt That Exposed a Bug in About 90% of the Training Games](#big2-identical-output-speed-audit): Sort every speedup into identical, equivalent, or changes-the-experiment. Demanding identical output turns a performance pass into a correctness oracle.
- [Measure First, Fix the Biggest Cause, Keep Only Clear Wins: Python-Markdown 3.96s to 0.03s](#anthropic-python-markdown-measure-first-speedup): Five plain sentences that found the same hidden quadratic slowdown in five runs out of five, each in 4 to 11 minutes at medium effort.
- [My Friend Said There's a 10x Win in Here: Theo's Two-Thread Performance Hunt](#theo-friend-said-10x-win-hunt): One agent hunts for a 10x win that may not exist. A second agent checks in every hour or two and says the friend meant a different one.
- [Skill Loop: Cut the Wasted Steps, Let Blind Judges Guard the Quality](#nateherk-skill-loop-cost-blind-judges): Run the skill, find the steps that bought nothing, fix a copy, and keep it only if judges who don't know which is which see no drop.
- [The Win You Don't Merge: Five Guards, One Night, and a Meter That Missed the Bill](#perrone-overnight-guard-price-of-the-win): A locked script judged every change to an LLM gateway overnight. It found a real speedup, and the price turned out to be over the limit.

---

<a id="nbr-neon-byte-reduction"></a>
## NBR: Minimize Over-the-Wire Bytes Swarm (-50% to -77%)

*Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.*

- **Author / Source:** @PatrickToulme (DeepMind) · @theo · [https://x.com/PatrickToulme/status/2127833137883312497](https://x.com/PatrickToulme/status/2127833137883312497)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `x-grok`

```text
/goal Use a swarm to minimize the total number of bytes sent and received by my application over the wire. Aim for 50% reduction and make PRs as you go.

Label all of the PRs in title as "NBR" (neon byte reduction).
First establish an automated RX+TX transfer-budget baseline scoreboard, then audit transport framing/compression, RPC envelopes, HTTP caching/zstd, live streaming deltas, and redundant client prefetches in parallel. Attach before/after byte measurements to every PR.
```

- **Verifier / Stop Signal:** Automated RX+TX wire transfer scoreboard across representative session buckets + regression checks in CI.
- **Observed Outcome / Receipts:** In pingdotgg/t3code, Neon ran 3h 17m and opened 16 [NBR] PRs (#48440–#48543) achieving a 69.1% total wire-byte reduction (up to 77% on uncompressed desktop sessions), Theo merged ALL of them. @patnrv saw 60–75% reductions; @mwinkle added per-PR screenshots & benchmarks.
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/48441) · [receipt 2](https://github.com/pingdotgg/t3code/pull/48480) · [receipt 3](https://github.com/pingdotgg/t3code/pull/48522) · [receipt 4](https://www.youtube.com/watch?v=fpjDwg-1ATA)

---

<a id="theo-12h-mobile-perf-loop"></a>
## 12-Hour 'Anything Over 20ms Dies' Performance Swarm (-86% Latency)

*Force the agent to build a measurement harness first, then relentlessly hunt every operation above a hard millisecond budget.*

- **Author / Source:** @theo (Theo Browne) · [https://www.youtube.com/watch?v=fpjDwg-1ATA](https://www.youtube.com/watch?v=fpjDwg-1ATA)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Multi-Model` · **Discovery Channels:** `theo-t3`

```text
/goal Make thread opening and navigation dramatically faster across all platforms (aim for >50% reduction in latency).

Step 1: Before changing app code, build a deterministic, reproducible benchmark environment that measures every frame and startup path.
Step 2: Profile end-to-end and hunt down every single operation taking more than 20ms. Keep iterating until no >20ms bottleneck remains.
Step 3: If the resulting diff is huge, split it cleanly into independently verifiable, mergeable PRs with before/after benchmark tables.
```

- **Verifier / Stop Signal:** Self-built reproducible latency benchmark harness measuring cold start, thread open, and per-operation >20ms traces.
- **Observed Outcome / Receipts:** Where Claude Fable topped out at 20–30%, Gemini 4 Neon ran 12 hours and delivered an 86% performance improvement across all platforms (38k LOC diff, then split into clean PRs like #51419 & #47395).
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/51419) · [receipt 2](https://github.com/pingdotgg/t3code/pull/47395)

---

<a id="theo-ts-rust-binary-speed-swarm"></a>
## Compiler Port + 10-Hour Binary Size & Warm-Start Swarm

*Port a compiler (tsc → Rust) and then unleash a swarm to shrink the binary 6× and accelerate warm starts 20×.*

- **Author / Source:** @theo (pingdotgg/ts-rust) · [https://github.com/pingdotgg/ts-rust](https://github.com/pingdotgg/ts-rust)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `oss-forensics`, `x-grok`

```text
/goal Minimize release binary size and maximize cold & warm type-checking speed on real-world TypeScript monorepos while maintaining 100% diagnostic compatibility against tsc 7. Run continuous benchmark sweeps against the full compatibility suite and keep only verified wins.
```

- **Verifier / Stop Signal:** Full tsc 7 compatibility test suite + release binary byte count + median wall-clock timing on T3 Code with Effect diagnostics.
- **Observed Outcome / Receipts:** In pingdotgg/ts-rust: Opus 5.5 built a working v0 in 10h (~$24k over 2 weeks); Neon's 10h swarm shrank binary size 5.95× (47.44 MB → 7.97 MB), cut full-suite time ~49%, and hit up to 20× faster warm starts (`tsc-rs --fast` 4.35× faster than `tsc 7`).
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/ts-rust) · [receipt 2](https://www.youtube.com/watch?v=ND_kRgU_WlY)

---

<a id="devin-100x-performance-goal"></a>
## The 5-Part 100x Performance & Re-Architecture /goal

*Combine 100x speed, 50% code deletion, edge-case hunting, and unlimited-time re-evaluation in one loop.*

- **Author / Source:** @noah_z_zhang (inspired by @poteto) · [https://x.com/noah_z_zhang/status/2128602340743909548](https://x.com/noah_z_zhang/status/2128602340743909548)
- **Ambition:** `delusional` · **Runtimes:** `Devin`, `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
/goal
1. Improve the performance of this code by 100x
2. Delete half of the code while keeping all functionality
3. Find all potential edge cases and logic bugs
4. Assume you have unlimited time and re-evaluate the entire technical solution
5. Refine this project to the standard of a top-tier engineer
```

- **Verifier / Stop Signal:** Benchmark suite verifying speedups + full regression test suite ensuring preserved functionality.
- **Observed Outcome / Receipts:** Reported 40x+ real speed improvements on test apps when run autonomously.

---

<a id="fast-anything-rust-hotpaths"></a>
## Fast-Anything: Rewrite Only the Slow Hot Paths in Rust

*Don't rewrite your whole app, profile bottlenecks, port only slow kernels to Rust, verify parity, and benchmark.*

- **Author / Source:** @rammcodes / EL4CTEO/fast-anything · [https://x.com/rammcodes/status/2124218896546992453](https://x.com/rammcodes/status/2124218896546992453)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
Profile this repository to locate the top real-world CPU/latency bottlenecks.
For each verified hot path (and ONLY the hot paths: leave the rest of the app untouched):
1. Write a strict parity test suite capturing current behavior and edge cases.
2. Rewrite the hot path in Rust with clean FFI / N-API / PyO3 bindings.
3. Verify 100% output equivalence against the original implementation.
4. Benchmark before/after throughput and latency; revert if speedup is <2x.
```

- **Verifier / Stop Signal:** Parity test suite + before/after benchmark harness with >=2x threshold.
- **Observed Outcome / Receipts:** Popularized via github.com/EL4CTEO/fast-anything as the pragmatic alternative to full-repo rewrites.
- **Primary Links:** [receipt 1](https://github.com/EL4CTEO/fast-anything)

---

<a id="sequential-async-hotpath-scan"></a>
## Eliminate Unnecessary Sequential Async Calls on Hot Paths

*Low-risk, high-signal diff sweep that parallelizes accidental waterfall awaits across hot code paths.*

- **Author / Source:** @_dylanga (Dylan Garcia) · [https://x.com/_dylanga/status/2117099613022732412](https://x.com/_dylanga/status/2117099613022732412)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
Do a deep scan of all hot paths in this codebase and fix any unnecessary sequential async function calls (waterfalls that can safely run concurrently with Promise.all / asyncio.gather / tokio::join!). Verify error-handling semantics, ordering dependencies, and concurrency limits for each change.
```

- **Verifier / Stop Signal:** Clean, reviewable diffs + unit/integration tests verifying identical semantics and lower p95 latency.
- **Observed Outcome / Receipts:** Praised for producing small, easy-to-review PRs that reliably uncover real latency wins.

---

<a id="api-db-query-index-audit"></a>
## API Route → Database Query, N+1 & Missing Index Audit

*Trace every API endpoint down to SQL plans, eliminate N+1s and full table scans, and add exact indexes.*

- **Author / Source:** @pontusab (Pontus Abrahamsson) · [https://x.com/pontusab/status/2127465377127178293](https://x.com/pontusab/status/2127465377127178293)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
Go through my API routes and trace every database query they run. Find the tables that are missing indexes, any N+1 queries, and anything that does a full table scan, then add the right indexes and query fixes (verified with EXPLAIN ANALYZE where possible) so the slow endpoints get faster.
```

- **Verifier / Stop Signal:** EXPLAIN ANALYZE query plans showing index scans + migration validation + route tests passing.
- **Observed Outcome / Receipts:** High-ROI database optimization loop regularly run before launches and traffic spikes.

---

<a id="custom-metal4-inference-engine"></a>
## Build Eval Suite First → Autoresearch Custom Metal 4 Inference Engine

*Construct a strict correctness/reasoning eval suite first, then let an agent loop hill-climb Metal GPU kernels.*

- **Author / Source:** @taha_rafiq · [https://x.com/taha_rafiq/status/2130189937157030058](https://x.com/taha_rafiq/status/2130189937157030058)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Autoresearch` · **Discovery Channels:** `x-grok`

```text
/goal Build and optimize a custom Metal 4 inference engine for Qwen4-35B-A3B on Apple Silicon.
Phase 1: Build a rock-solid end-to-end correctness & reasoning eval suite (0 degenerate loops allowed) before touching optimization.
Phase 2: Run an autoresearch loop profiling prefill, decode, and native vision kernels, edit one kernel at a time, verify reasoning accuracy holds, keep only verified tok/s wins.
```

- **Verifier / Stop Signal:** Reasoning accuracy benchmark (96.4%+, 0 degenerate loops) + measured decode/prefill tok/s on hardware.
- **Observed Outcome / Receipts:** Hit 206 tok/s decode (2.5× base, 1.9× end-to-end), massive prefill speedup, and 2.85× native vision on M5 Max.

---

<a id="shopify-liquid-autoresearch"></a>
## Shopify Liquid Allocation-Driven Autoresearch (-53% Render Time)

*120 automated edit→test→benchmark→keep/revert cycles eliminating object allocations in a 15-year-old Ruby engine.*

- **Author / Source:** @tobi (Tobi Lütke, Shopify) · [https://github.com/Shopify/liquid/pull/2056](https://github.com/Shopify/liquid/pull/2056)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `oss-forensics`, `company-blog`, `x-grok`

```text
Run an allocation-driven autoresearch loop on the template engine:
1. Establish a fixed benchmark (`performance/bench_quick.rb`) measuring combined parse+render microseconds and object allocations.
2. Profile where objects are allocated in hot paths.
3. Make one focused optimization, run the full 974-test unit suite, then benchmark (best of 3 runs, GC disabled after warmup).
4. Keep the commit ONLY if all tests pass AND the primary metric improves; otherwise revert immediately. Repeat for 100+ experiments.
```

- **Verifier / Stop Signal:** Full 974-test unit suite + YJIT ThemeRunner benchmark (parse µs, render µs, object allocations).
- **Observed Outcome / Receipts:** Shopify/liquid PR #2056: 53% faster combined parse+render (7,469µs → 3,534µs), 61% fewer object allocations (62,620 → 24,530), 0 test regressions across ~120 automated experiments.
- **Primary Links:** [receipt 1](https://github.com/Shopify/liquid/pull/2056) · [receipt 2](https://x.com/tobi/status/2032212531846971413)

---

<a id="homelab-python-to-go-swarm"></a>
## Homelab Self-Hosted Stack Python → Go Rewrite Swarm

*Point a Neon swarm at bloated self-hosted Docker/Python services and rewrite them into tiny, low-RAM Go binaries.*

- **Author / Source:** @thekitze · [https://x.com/thekitze/status/2129833034585366943](https://x.com/thekitze/status/2129833034585366943)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
/goal Use a swarm to audit every self-hosted Python/Node service in this homelab stack, write behavioral integration tests against the running containers, and rewrite each service into a minimal single-binary Go implementation with identical API/UI behavior and drastically lower RAM and CPU usage.
```

- **Verifier / Stop Signal:** Behavioral API/UI parity tests + Docker image size and steady-state RSS memory measurements.
- **Observed Outcome / Receipts:** Rewrote ~99% of self-hosted Python stack into Go; massively slashed RAM usage for identical functionality.

---

<a id="theo-usage-tab-90pct-speedup"></a>
## Multi-Machine Cold-Load & Cache Architecture Speedup (-90%)

*Turn a 6-second multi-DB dashboard load into sub-second via disk caches, selective decoding, and WAL stat short-circuits.*

- **Author / Source:** @theo (pingdotgg/t3code) · [https://github.com/pingdotgg/t3code/pull/49160](https://github.com/pingdotgg/t3code/pull/49160)
- **Ambition:** `production` · **Runtimes:** `Neon Swarm`, `Claude Code` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
/goal Cut cold load time of the Usage tab across multi-machine histories by 90% without changing accuracy, deduplication, or consent boundaries.
Profile real traces on large datasets (hundreds of SQLite DBs + thousands of transcript files), add persistent atomic disk caches, selective protobuf/WAL stat short-circuits, and verify exact numeric parity with the uncached path.
```

- **Verifier / Stop Signal:** Exact numeric parity tests against uncached scans + real-trace cold load and window-switch latency measurements.
- **Observed Outcome / Receipts:** t3code PR #49160 cut cold loads from >6s (4.4s first paint) and >300ms window switches down by ~90%.
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/49160)

---

<a id="bundle-size-budget-loop"></a>
## Frontend Bundle Size Budget Loop

*Iteratively tree-shake, lazy-load, and replace heavy dependencies until the production bundle sits under a hard KB ceiling.*

- **Author / Source:** loops.elorm.xyz · @elvismei627 · [https://x.com/elvismei627/status/2130242223929164235](https://x.com/elvismei627/status/2130242223929164235)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
/goal Production JS bundle (gzipped initial load) is under 150 KB and all E2E/unit tests pass, analyze the bundle visualizer output each turn, replace heavy deps or code-split routes, rebuild and measure after every change; revert any edit that doesn't cut bytes or breaks tests; stop when under budget or after 12 turns.
```

- **Verifier / Stop Signal:** Production build size script outputting gzipped KB + passing E2E/unit tests.
- **Observed Outcome / Receipts:** Classic non-ML adaptation of Karpathy's one-metric keep-or-revert loop for frontend performance.

---

<a id="anthropic-messages-api-rust-migration"></a>
## Anthropic: Live-Traffic Python → Rust Migration Loop

*How to loop on migrating a mission-critical production API when verifying edge-case parity is harder than writing the Rust code.*

- **Author / Source:** Anthropic Engineering · [https://www.anthropic.com/research/migrating-api-to-rust](https://www.anthropic.com/research/migrating-api-to-rust)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Enterprise Harness` · **Discovery Channels:** `anthropic`

```text
Live-system migration loop (when generation is easier than verification):
1. Build a shadow-traffic differential verifier comparing every status code, header, streaming chunk, and error edge case between the legacy Python service and the new Rust service.
2. Replay real anonymized request corpora and fuzz malformed inputs; cluster every behavioral divergence.
3. Loop: fix the highest-frequency divergence in Rust, re-run the full differential corpus, and expand regression tests until divergence reaches zero before progressive traffic cutover.
```

- **Verifier / Stop Signal:** Zero behavioral divergence across shadow-traffic differential replay + latency/memory benchmarks.
- **Observed Outcome / Receipts:** Anthropic migrated their core production Messages API (serving customers, Claude Code, and Cowork) from Python to Rust (Nov 2026).
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/migrating-api-to-rust)

---

<a id="proof-of-possibility-cross-model"></a>
## Proof-of-Possibility Cross-Model Handoff Loop (Neon → Opus/Fable)

*Let Gemini Neon go wild for hours to prove an 'impossible' speedup, then hand its diff to Claude Opus/Fable to re-engineer cleanly.*

- **Author / Source:** @theo (Theo Browne) · [https://www.youtube.com/watch?v=fpjDwg-1ATA](https://www.youtube.com/watch?v=fpjDwg-1ATA)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model / Council`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `theo-t3`

```text
Phase 1 (Explorer. Gemini 4 Neon Swarm):
"/goal Push this metric past 50% improvement. Build a benchmark harness first and don't stop until you prove it's possible."

Phase 2 (Craftsman: Claude Opus / Fable):
"Look at this benchmark-proven branch from Neon. Earlier you thought >30% wasn't possible: here is proof that 86% IS possible. Study the underlying insights and wins, discard any sloppy hacks, and re-implement the same gains cleanly, idiomatically, and with rock-solid tests."
```

- **Verifier / Stop Signal:** Preserved benchmark speedup from Phase 1 + clean, minimal, review-approved architecture in Phase 2.
- **Observed Outcome / Receipts:** Theo's signature multi-model workflow combining Neon's relentless multi-hour performance hunting with Claude's code elegance.

---

<a id="cloudflare-vinext-1100-framework-rewrite"></a>
## Cloudflare `vinext`: Clean-Room Framework Reimplementation in 1 Week ($1,100)

*Use an upstream framework's public API & test suite as a machine-readable spec to clean-room reimplement Next.js on Vite across ~800 coding sessions.*

- **Author / Source:** Steve Faulkner (Cloudflare · cloudflare/vinext) · [https://github.com/cloudflare/vinext](https://github.com/cloudflare/vinext)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `oss-forensics`, `company-blog`

```text
/goal Clean-room reimplement the target framework's public API surface on a modern faster core (e.g., Next.js App/Pages Router on Vite):
1. Treat the upstream framework's public API contract and test fixtures as the authoritative specification.
2. Build module by module (routing, SSR/RSC, server actions, middleware, caching), writing compatibility tests for every API surface before moving on.
3. Run the full compatibility suite + real production sample apps after every batch; maintain an explicit 'Known Gaps' matrix so progress is brutally transparent.
```

- **Verifier / Stop Signal:** Thousands of compatibility unit & integration tests + real upstream sample apps building and deploying cleanly.
- **Observed Outcome / Receipts:** cloudflare/vinext (9,465★): built in ~1 week across ~800 AI coding sessions by 1 engineering director for ~$1,100 in tokens; faster builds, smaller bundles, native Workers deployment.
- **Primary Links:** [receipt 1](https://github.com/cloudflare/vinext) · [receipt 2](https://blog.cloudflare.com/vinext/)

---

<a id="rightnow-autokernel-triton"></a>
## AutoKernel: Sleep-to-Optimized Triton & CUDA GPU Kernel Autoresearch

*Hand it any PyTorch model, go to sleep, and wake up to profiled, bit-verified Triton or CUDA C++ kernels.*

- **Author / Source:** RightNow-AI (RightNow-AI/autokernel) · [https://github.com/RightNow-AI/autokernel](https://github.com/RightNow-AI/autokernel)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Point AutoKernel at a target PyTorch model:
1. Profile the model to rank hotspot operators by wall-clock GPU latency.
2. Isolate the top bottleneck op into a single mutable Triton / CUDA C++ kernel file with a locked PyTorch reference correctness & numerical-tolerance harness.
3. Run an unbounded keep-or-revert loop overnight: mutate tiling, shared-memory layout, warp specialization, or op fusion → verify numerical match against PyTorch reference → benchmark latency/bandwidth → keep improvements, git-revert regressions, repeat forever.
```

- **Verifier / Stop Signal:** Bit/tolerance numerical equivalence against locked PyTorch reference + GPU microbenchmark latency.
- **Observed Outcome / Receipts:** 1,652★ open-source GPU kernel autoresearch loop applying Karpathy's single-file experiment loop directly to Triton and CUDA C++ optimization.
- **Primary Links:** [receipt 1](https://github.com/RightNow-AI/autokernel)

---

<a id="evo-codebase-tree-search"></a>
## Evo: Turn Any Codebase Into a Parallel Tree-Search Autoresearch Loop

*Two commands that discover what to measure in your repo, instrument the benchmark automatically, and run parallel subagent tree search.*

- **Author / Source:** evo-hq (evo-hq/evo) · [https://github.com/evo-hq/evo](https://github.com/evo-hq/evo)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Turn any codebase into a tree-search optimization loop:
1. Auto-Discover & Instrument: inspect the repo to identify its highest-leverage measurable metric (latency, throughput, memory, accuracy, bundle size) and synthesize a locked, reproducible benchmark harness.
2. Parallel Tree Search: instead of greedy linear hill-climbing (which gets trapped in local optima), spawn parallel subagents exploring diverse architectural branches from the top-K frontier nodes.
3. Score every branch against the locked benchmark, prune regressions, and compound winners.
```

- **Verifier / Stop Signal:** Auto-instrumented deterministic benchmark + parallel branch scoring across frontier nodes.
- **Observed Outcome / Receipts:** 1,533★ open-source autoresearch orchestrator (Zenodo-archived) generalizing single-file hill-climbing into full-codebase parallel tree search.
- **Primary Links:** [receipt 1](https://github.com/evo-hq/evo)

---

<a id="depyler-overnight-compiler-80"></a>
## Depyler Overnight 80% Single-Shot Compile Loop (`.claude/commands/overnight-80.md`)

*Checked-in 50-iteration overnight compiler-convergence loop for a Python→Rust transpiler that self-heals dirty git state and grinds corpus compile pass rate all night.*

- **Author / Source:** PAIML (paiml/depyler) · [https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md](https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `oss-forensics`

```text
Autonomous 50-iteration compiler-convergence loop (handles ANY starting repo state):
1. Pre-Flight Self-Heal: if uncommitted work exists, run `cargo test`; commit if green, stash with timestamp if red; pull latest `main`; rebuild & reinstall the release transpiler binary.
2. Loop up to 50 iterations:
   - Run the Python→Rust corpus benchmark and rank the highest-frequency compiler failure class.
   - Implement a general compiler fix (never special-case a single test file), run unit tests, rebuild release binary, and re-measure corpus single-shot compile rate.
   - Commit every verified % gain and log timestamp + pass rate to the overnight log until hitting 80% single-shot compile.
```

- **Verifier / Stop Signal:** `cargo test` + release binary rebuild + corpus-wide single-shot Rust compile pass rate.
- **Observed Outcome / Receipts:** Live checked-in overnight compiler loop inside `paiml/depyler`, surfaced via GitHub code-search dorking (`path:.claude/commands overnight`).
- **Primary Links:** [receipt 1](https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md)

---

<a id="tobi-dgx-station-autoresearch-500toks"></a>
## Tobi Lütke's DGX Station Autoresearch: Scratch-Built Rust + SM103 CUDA Inference Engine

*No portability layer, no model zoo: let Gemini 4 Neon + autoresearch build a hardware-specialized Rust/CUDA serving engine from scratch for ~$500 of tokens.*

- **Author / Source:** Tobi Lütke (@tobi, Shopify CEO) · [https://x.com/tobi/status/2127894467030253948](https://x.com/tobi/status/2127894467030253948)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Build a hardware-specialized Rust + CUDA LLM inference engine from scratch targeting ONE fixed machine (zero hardware configuration, zero portability layer, zero alternate-machine support):
- Optimize both single-stream interactive latency and concurrent coding-agent throughput without sacrificing numerical correctness or model quality.
- Benchmark every candidate head-to-head against native expert-tuned vLLM on identical precision/context/temperature settings.
- Loop autonomously (modify kernels/runtime → verify exactness → benchmark decode tok/s & cold startup → keep improvements, revert regressions).
```

- **Verifier / Stop Signal:** Head-to-head numerical equivalence & throughput/startup benchmark vs native vLLM on fixed DGX Station GB300 hardware.
- **Observed Outcome / Receipts:** Open-sourced at `tobi/dgx-station-autoresearch` (186★, 2,009 likes on X): ~$500 of tokens produced a scratch Rust+SM103 CUDA engine running 50%+ faster than expert-tuned vLLM, 50× faster startup, and 500 tok/s output.
- **Primary Links:** [receipt 1](https://x.com/tobi/status/2127894467030253948) · [receipt 2](https://github.com/tobi/dgx-station-autoresearch)

---

<a id="danielsapkota-50ms-polymarket-hft"></a>
## 50ms Round-Trip Without Colocation: 8-Hour Infra & HFT Execution Loop

*Give an AI agent full DevOps/SDK access and an 'impossible' latency mandate until your non-colocated orders hit 2ms median / 5ms p95.*

- **Author / Source:** Daniel Sapkota (@danielsapkota) · [https://x.com/danielsapkota/status/2129975495286738959](https://x.com/danielsapkota/status/2129975495286738959)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `x-grok`

```text
Keep going until you achieve a <50ms round-trip order latency from exchange price update to order submission WITHOUT colocation.
You have full access to our DevOps infrastructure, networking topology, and signing SDK.
- Measure end-to-end median and p95 latency on every iteration.
- Attack EVERY layer: geographic region placement, cross-region internal cloud UDP relay, protocol framing, and cryptographic order-signing overhead.
- Never stop at incremental 10% wins; re-architect until the latency floor is physically bounded by speed-of-light.
```

- **Verifier / Stop Signal:** Live end-to-end exchange-tick-to-order median & p95 millisecond telemetry.
- **Observed Outcome / Receipts:** Discovered via `quoted_tweet_id:` dork on `@poteto` (1,980 likes): in an 8-hour autonomous run, AI spun up AWS internal-network UDP listeners in `ap-northeast-1` + `us-east-1` feeding an `eu-west-1` sender and cut SDK signing from 48ms → 0.02ms, dropping total latency from ~200ms to 2ms (5ms p95), 283 trades at 75% win rate.
- **Primary Links:** [receipt 1](https://x.com/danielsapkota/status/2129975495286738959)

---

<a id="mycharmspace-m2-ultra-7x-metal-kernels"></a>
## Single-Prompt Overnight Metal/C++ Kernel Synthesis (7× MLX Decode Speed on Old M2 Ultra)

*Ask Neon overnight to squeeze 20k lines of custom Metal & C++ kernels out of 3-year-old consumer hardware lacking native FP4/FP8 units.*

- **Author / Source:** Tianyi Zhang (@mycharmspace) · [https://x.com/mycharmspace/status/2129810052353823104](https://x.com/mycharmspace/status/2129810052353823104)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Antigravity` · **Discovery Channels:** `x-grok`

```text
Optimize local serving of this looped-MoE model on my 64GB M2 Ultra Mac Studio (no native FP4/FP8 hardware).
- Build a locked numerical correctness verification suite first so zero optimizations silently degrade output quality.
- Run autonomous profiling & kernel-synthesis experiments overnight targeting maximum decode tok/s: custom Metal/C++ in-register dequantization, load-balanced MoE scheduling, and zero-CPU-roundtrip speculative decoding.
- Keep only verified speedups against stock MLX/Ollama baselines.
```

- **Verifier / Stop Signal:** Locked numerical correctness suite + live decode tok/s microbenchmarks on target hardware.
- **Observed Outcome / Receipts:** Single prompt overnight in Antigravity (Gemini 4 Neon) wrote ~20k LOC of custom Metal & C++ kernels from scratch (128-bit in-register NVFP4/MXFP8 dequant, 4-queue LPT indirect MoE scheduling, native Metal DFlash 2 speculative decoding) hitting 140–180 tok/s, 7× stock MLX and >2.2× oMLX+MTP.
- **Primary Links:** [receipt 1](https://x.com/mycharmspace/status/2129810052353823104)

---

<a id="wevm-uphill-applied-lighthouse"></a>
## Uphill (`wevm/uphill`): 'Applied Lighthouse' Continuous Metrics & Hill-Climbing Loop

*Turn vague AGENTS.md guidelines into continuous, historically tracked gauges (perf, CPU, memory, UI/UX, bundle size) published on `main` for agents to hill-climb.*

- **Author / Source:** jxom / wevm (@_jxom · wevm/uphill) · [https://github.com/wevm/uphill](https://github.com/wevm/uphill)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Convert prose quality guidelines into continuous hill-climbing gauges with `uphill`:
1. Define executable metric packs (performance, CPU, memory, UI/UX, bundle size) that emit a single composite score + visual HTML gauge report on every commit/PR.
2. Track historical trends on `main` via GitHub Actions.
3. Point your autonomous optimization agent at the weakest gauge and loop until the composite score climbs without regressing any sibling pack.
```

- **Verifier / Stop Signal:** Continuous multi-pack gauge report (perf, CPU, memory, UI/UX, bundle) + historical regression tracking.
- **Observed Outcome / Receipts:** Discovered via X `url:github.com` dork (150 likes, 89★ `wevm/uphill` repo): bridges the gap between static `AGENTS.md` wishes and continuous measurable hill-climbing.
- **Primary Links:** [receipt 1](https://github.com/wevm/uphill) · [receipt 2](https://x.com/_jxom/status/2128694750039691729)

---

<a id="chszlab-agentic-algorithm-engineering"></a>
## Agentic Algorithm Engineering (`$aae`): Falsifiable-Hypothesis Patches + PDF Lab Report Loop

*Formal Algorithm Engineering skill for Codex (`$aae`) & Claude Code (`/aae`): state a falsifiable hypothesis & prediction, verify exact output equivalence, emit numbered `patches/` + per-hypothesis PDF report.*

- **Author / Source:** CHSZLab (Heidelberg Algorithm Engineering · arXiv:2609.07204) · [https://github.com/CHSZLab/AgenticAlgorithmEngineering](https://github.com/CHSZLab/AgenticAlgorithmEngineering)
- **Ambition:** `frontier` · **Runtimes:** `Codex`, `Claude Code`, `Any Agent` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
Invoke `$aae` (Codex) or `/aae` (Claude Code) with `AAE.md` to optimize running time, throughput, quality, or memory via the Algorithm Engineering cycle:
1. Build a realistic model of the system (hardware counters, memory hierarchy, input distribution) and run a baseline benchmark.
2. Before writing code, state an explicit FALSIFIABLE HYPOTHESIS and quantitative prediction.
3. Implement one isolated algorithmic or low-level change.
4. Verify BOTH exact output equivalence against the original unoptimized reference AND measured benchmark improvement; keep or discard strictly on evidence.
5. Produce two mandatory session artifacts:
   - One numbered verified patch per accepted change in `patches/`
   - A compiled PDF report in `report/` plotting the full metric trajectory with one structured page per tested hypothesis (intuition, prediction, code change, measurements, verdict).
```

- **Verifier / Stop Signal:** Exact output equivalence check against the original baseline (preventing speedup-via-wrong-answer cheating) + reproducible benchmark measurements + numbered patch & PDF report artifacts.
- **Observed Outcome / Receipts:** 187★ + Zenodo DOI + peer-reviewed paper (`arXiv:2609.07204`, 13th DIMACS Implementation Challenge) applying AAE to improve state-of-the-art shared-memory exact minimum cuts.
- **Primary Links:** [receipt 1](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [receipt 2](https://arxiv.org/abs/2609.07204)

---

<a id="arvidkahl-ssh-gpu-vps-50pct-faster"></a>
## Full-SSH GPU VPS Loop: 'Make This 50% Faster' → 4.37× Production Transcription Throughput in <3h

*Hand Claude Code direct SSH access to a dedicated GPU-equipped VPS running your real audio transcription & diarization codebase and let it experiment end-to-end against live throughput.*

- **Author / Source:** @arvidkahl (Arvid Kahl) · [https://x.com/arvidkahl/status/2130675065406497268](https://x.com/arvidkahl/status/2130675065406497268)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `SSH + GPU VPS` · **Discovery Channels:** `x-dorks`

```text
Give your coding agent full SSH access to a dedicated, isolated GPU-equipped VPS containing your real inference/transcription codebase and representative workload samples:

"Make this 50% faster. You have full SSH access to this GPU VPS with my current transcription and diarization codebase. Profile the real GPU/CPU/IO pipeline, form hypotheses, run controlled experiments directly on the hardware, verify transcription + diarization quality does not regress, and iterate until you hit the biggest real throughput win you can prove."
```

- **Verifier / Stop Signal:** Live GPU VPS throughput benchmark + transcription/diarization quality check before deploying to production.
- **Observed Outcome / Receipts:** Posted Dec 9, 2026 with verified production metrics dashboard: in under 3 hours of autonomous GPU-VPS experimentation, production throughput jumped from an average of 2,986 to 13,046 (+337% / 4.37× faster) with higher output quality.
- **Primary Links:** [receipt 1](https://x.com/arvidkahl/status/2130675065406497268)

---

<a id="ramp-harness-opt-browser-code-optimization"></a>
## Ramp `harness-opt`: Browser Automation as an Offline Code Optimization Loop

*Collapse 13 click/wait browser tools into one `RunCode` Playwright tool, then let offline optimization agents rewrite site playbooks under an alternating-trial RRSI statistical noise floor.*

- **Author / Source:** Arun Patro, Jalen Xing, Junho Choi & Jeff Zheng / Ramp Builders · [https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Codex`, `Claude Code`, `CI Loop` · **Discovery Channels:** `company-blog`

```text
Turn slow, brittle browser-clicking agents into an offline code-optimization loop:
1. Replace granular browser-click tools (click/type/wait/extract) with a single `RunCode` tool that executes short Playwright/Node scripts directly against the browser so retries, waits, and DOM parsing stay out of the LLM context window.
2. Persist successful site interactions as inspectable, versioned code playbooks/functions.
3. Run an offline `harness-opt` campaign loop outside live user sessions:
   - First measure baseline variance on the real target site with ZERO code changes to establish the noise floor.
   - Let an optimization agent propose cleaner/faster playbook code targeting latency, token cost, and reliability.
   - Evaluate candidate vs. incumbent playbooks in alternating sequences (up to 6× each) and promote a change ONLY when it clears the strict RRSI statistical noise threshold (preventing lucky single-run overfitting and slop).
4. Package the verified browser workflow as a clean subagent-as-a-tool returning structured outcomes.
```

- **Verifier / Stop Signal:** Zero-change baseline variance measurement + alternating candidate-vs-incumbent execution (up to 6× each) + RRSI statistical noise threshold gate before promoting playbook code.
- **Observed Outcome / Receipts:** Replacing 13 clicking tools with `RunCode` more than doubled eval pass rate; offline `harness-opt` campaigns cut median latency by 41% and median model cost by 65% across production vendor portals.
- **Primary Links:** [receipt 1](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)

---

<a id="weco-performance-without-slop-merge-oracle"></a>
## Weco "Performance without Slop": Maintainer-Mergeability Oracle for Autoresearch PRs

*Gate autonomous performance PRs behind a calibrated dual-LLM-judge + logistic-regression merge predictor trained on 522 real OSS PR outcomes so speedups never degrade into unmergeable slop.*

- **Author / Source:** Zhengyao Jiang / Weco AI (`@zhengyaojiang`) · [https://www.weco.ai/blog/performance-without-slop](https://www.weco.ai/blog/performance-without-slop)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Codex`, `Claude Code`, `Autoresearch` · **Discovery Channels:** `x-grok`, `company-blog`

```text
Optimize an open-source repository for performance WITHOUT generating unmergeable slop:
1. Bottleneck & Eval Synthesis: Profile the repository to find a real performance bottleneck, then build a reproducible benchmark & correctness eval from scratch.
2. Keep-or-Revert Optimization: Iteratively optimize the hot path while keeping every test green and verifying measurable speedup.
3. Maintainer-Mergeability Gate (Anti-Slop Oracle): Before opening a PR, run TWO independent LLM judges scoring the diff on four maintainer-focused criteria (readability, architectural/design fit, minimality/proportionality of complexity to gain, and idiomatic style), then combine ratings via a calibrated logistic-regression acceptance predictor.
4. Simplify or Reject: If the predicted merge probability falls below threshold (even with a big benchmark gain), strip out marginal complexity and re-verify until the patch keeps the bulk of the speedup in a form human maintainers actually want to merge.
```

- **Verifier / Stop Signal:** Reproducible speedup benchmark + passing test suite + dual-LLM-judge & logistic-regression maintainer-mergeability oracle calibrated on real OSS merge/close decisions.
- **Observed Outcome / Receipts:** Across 522 autonomous performance PRs opened on 274 OSS projects, human maintainers merged 286 PRs across 129 projects; on held-out repos, the acceptance predictor ranks merged PRs above closed ones 86% of the time (beating direct frontier-model judgment).
- **Primary Links:** [receipt 1](https://www.weco.ai/blog/performance-without-slop) · [receipt 2](https://x.com/zhengyaojiang/status/2130733047108567192)

---

<a id="rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm"></a>
## RustLab `SFX Lab`: 16 Parallel Astra Persistent Agents + Headless GPU Renderer (713 3D VFX in 1h)

*Pre-compile one headless Rust + wgpu offline renderer so 16 parallel agents can author, multi-angle capture, visually inspect, and iterate on 5 KB procedural WGSL 3D effects with zero build-lock contention.*

- **Author / Source:** `octopus7` / `blendgame` (`octopus7/rustlab`) · [https://github.com/octopus7/rustlab/blob/main/sfxlab/README.md](https://github.com/octopus7/rustlab/blob/main/sfxlab/README.md)
- **Ambition:** `high` · **Runtimes:** `Codex`, `GPT-6.3 Astra Persistent`, `Multi-Agent Swarm` · **Discovery Channels:** `readwise`, `github-dork`

```text
# Parallel Procedural 3D VFX Swarm via Headless Offline GPU Renderer (from octopus7/rustlab)

SETUP (eliminate Cargo build lock & GUI window contention before launching agents):
1. Pre-compile the headless renderer once: `cargo build --release --locked`
2. Give every worker its own isolated directory (`captures/trial/effects/<id>/`) containing only its TOML + WGSL shader files. Leave shared files untouched; stop on ID collision.

COORDINATOR PROMPT (scale from 2 to 16 parallel workers in Persistent mode):
"Use 16 subagents in parallel (15 authoring unique procedural 3D WGSL effects, 1 on Spellstage integration). Report assignments before editing.
Each worker owns only its new folder under `captures/trial/effects/<id>/`, writes pure procedural Rust/WGSL (zero mesh files, zero texture files), and verifies visually by running the pre-built offline renderer:
  sfxlab --capture captures --times '1,2' --yaws '0,90' --jobs 4 --save-source <id>
Inspect the rendered multi-angle, multi-timestep PNG contact sheets, refine shader motion/silhouette/readability, and repeat until each effect plays cleanly in real time.
```

- **Verifier / Stop Signal:** Pre-built headless Rust/wgpu batch renderer producing byte-identical multi-time/multi-angle PNG contact sheets (16 images in 0.58s) for independent per-worker visual inspection + zero shared-file collision.
- **Observed Outcome / Receipts:** 16 GPT-6.3 Astra Persistent subagents produced 713 brand-new real-time procedural 3D VFX in 1 hour (averaging just 5 KB each, zero textures, zero meshes, 138 developer picks; saved via Readwise `loops` tag, Dec 14, 2026).
- **Primary Links:** [receipt 1](https://github.com/octopus7/rustlab) · [receipt 2](https://github.com/octopus7/rustlab/blob/main/sfxlab/README.md) · [receipt 3](https://www.reddit.com/r/aigamedev/s/Ttn7dTmPZ7)

---

<a id="sebmck-react-one-update-path-fuzz-loop"></a>
## Sebastian McKenzie `sebmck/react`: Autonomous Single-Fiber React Rewrite with Differential Random-App Fuzzing & Serialized Timing Queue

*Give Claude Opus 5.6 a living `BRANCH.md` control plane, a deterministic random-app & streaming-hydration differential fuzzer against upstream React, a machine-wide benchmark lock queue across parallel worktrees, and a self-calibration noise floor, then say 'make it faster'.*

- **Author / Source:** Sebastian McKenzie (`@sebmck`) · [https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md](https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Claude Opus 5.6`, `Parallel Worktrees` · **Discovery Channels:** `x-dorks`, `github-dork`, `oss-forensics`

```text
# Autonomous Core-Runtime Rewrite Loop (sebmck/react one-update-path contract)

GOAL: Make React as small and as fast as possible without changing how it behaves.
INVARIANT ("This has to stay React"): An app must not notice it runs on this branch except that it is faster. Same DOM, effects, refs, lifecycles, events, and errors in the exact same order. Never edit test expectations to make them pass.

1. Differential Random-App & Hydration Fuzzing Oracle (run after every change):
   - Generate deterministic seeded random React apps and streaming SSR hydration pages; interrupt both upstream React (`/tmp/before`) and this branch (`/tmp/after`) at identical points and assert bit-identical DOM, effects, and errors at every step:
     `yarn compare-apps /tmp/before /tmp/after 1 200 portal,suspense,store,activity`
     `yarn compare-hydration /tmp/before /tmp/after 1 300`
     `RESUMING_FUZZ_SEEDS=2000 yarn test ReactResumingFuzz`
   - Never dismiss a mismatch as "just timing": reduce failing seeds and prove root cause.

2. Honest Benchmarking & Self-Calibration Gate:
   - First compare a build against a copy of itself to establish the noise floor; any delta smaller than self-noise means nothing.
   - Enforce an algorithmic complexity gate (`yarn lists` exits 1 if 4x elements take >8x time).
   - Serialize all heavy test and timing runs across parallel agent worktrees via a single machine-wide lock queue (`python3 fixtures/update-bench/run.py heavy|timing|low ...`) so background CPU work never corrupts timings.

3. Living `BRANCH.md` Control Plane:
   - Before merging any worktree, independently verify its headline claim ("the measurement can be right and the explanation wrong").
   - Every completed task updates `BRANCH.md` Status, Milestones, Known Gaps, and dead-end Ideas so the next agent never repeats failed paths.
```

- **Verifier / Stop Signal:** Full upstream React test matrix + 200-seed differential random-app fuzzing (`compare-apps`) + 300-seed streaming hydration fuzzing (`compare-hydration`) + 2,000-seed property fuzzers + serialized timing queue with build-vs-self noise floor and superlinear regression exit code.
- **Observed Outcome / Receipts:** 100% written by Claude Opus 5.6 directed by `@sebmck` (creator of Babel/Yarn/Biome): 394,000 LOC stripped, 125 open React issues fixed, 0.97s vs 5.9s page open while typing (unfinished renders resume instead of restarting), 2.2x less memory on 10,000-row updates (23% less on mount), and 60/60 random apps + 200/200 hydration pages matching upstream React step-for-step, with regressions tracked transparently in `BRANCH.md`.
- **Primary Links:** [receipt 1](https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md) · [receipt 2](https://x.com/sebmck/status/2135287980130718065)

---

<a id="tensorfold-myelin-hive-p2p-kernel-genomes"></a>
## TensorFold `Myelin Hive`: Idle-GPU Kernel Autoresearch & Ed25519-Signed Bit-Exact P2P Kernel Genomes

*While your local GPU sits idle, synthesize faster Metal/CUDA kernels bounded by a thermal budget, reject any candidate with even 1 bit of output drift, package winners as Ed25519-signed Kernel Genomes, and sync/re-verify them across a peer-to-peer Hive.*

- **Author / Source:** Ash Hart (`ashhart/TensorFold`) · [https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md](https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md)
- **Ambition:** `moonshot` · **Runtimes:** `TensorFold Myelin`, `Local LLM Synthesizer`, `Metal / CUDA` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
# Idle-GPU Kernel Synthesizer & Signed P2P Kernel Genome Loop (TensorFold Myelin Hive)

1. Idle & Thermal-Budgeted Execution:
   - Start the inference engine with `tensorfold serve --myelin` and enable the Myelin synthesizer + Hive daemon with `idle_cadence_s` (default 30s) and `thermal_budget_ms_per_min` (default 5,000 ms/min).
   - Immediately pause kernel search whenever `/v1/load` detects any live or queued inference request.

2. Synthesize -> Compile -> Byte-for-Byte Exactness Gate:
   - Profile the hottest GPU op and pass its active Metal/CUDA source, target chip, dispatch geometry, recent timings, and prior compiler/exactness errors to the synthesizer model (never user prompts, outputs, or keys).
   - Compile each candidate kernel, benchmark it against the active baseline, and compare output bytes against the replaced kernel on test inputs. Even a SINGLE BIT of difference immediately rejects the candidate.

3. Signed Kernel Genome Publishing & Local Peer Re-Verification:
   - Package verified faster kernels into a Kernel Genome (source, hardware/arch target, dispatch params, timings, exactness proof, and Ed25519 cryptographic signature).
   - Peers only ingest genomes signed by pinned Ed25519 publisher keys and locally re-compile + re-verify byte-for-byte exactness on their own hardware before activating.
```

- **Verifier / Stop Signal:** Zero-bit-difference byte-for-byte output comparison against the baseline kernel + pinned Ed25519 cryptographic signature verification + mandatory local re-compilation and re-verification before activation.
- **Observed Outcome / Receipts:** 2,834 GitHub stars on `ashhart/TensorFold` (v1.4.8, Dec 21-22, 2026); ships an opt-in, loopback-gated, thermal-budgeted idle-GPU Metal/CUDA kernel search loop and Ed25519-signed P2P Kernel Genome Hive.
- **Primary Links:** [receipt 1](https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md) · [receipt 2](https://github.com/ashhart/TensorFold) · [receipt 3](https://x.com/ashxhart/status/2135165024280670436)

---

<a id="big2-identical-output-speed-audit"></a>
## The Identical-Output Speed Audit: A Performance Hunt That Exposed a Bug in About 90% of the Training Games

*Sort every speedup into identical, equivalent, or changes-the-experiment. Demanding identical output turns a performance pass into a correctness oracle.*

- **Author / Source:** Max Jiang (`maxjiang216/big2-ai`) · [https://github.com/maxjiang216/big2-ai/blob/main/worklog/PERF-AUDIT-PROMPT.md](https://github.com/maxjiang216/big2-ai/blob/main/worklog/PERF-AUDIT-PROMPT.md)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Condensed from the checked-in PERF-AUDIT-PROMPT.md]

Find changes that cut the wall time of <PIPELINE> without making its results worse. Measure; do not guess. "I tried X and it saves nothing" is a useful result.

Work on a fixed copy of one commit. Build a fresh time budget for every stage at the real settings, including the slow tail, then rank the stages.

SORT EVERY IDEA INTO ONE OF THREE KINDS
- Identical: the same outputs. Show it by comparing outputs.
- Equivalent: rounding or ordering differs, the statistics do not. First measure how much two runs of the UNCHANGED program differ from each other.
- Changes the experiment: less work, smaller samples, reused results. Report these separately and never count their savings in the main total.

HOW TO MEASURE
- Check that nothing else is using the machine. Never stop a process you did not start.
- Alternate old and new runs (A B A B), at least three of each for any claim under 20%, and give the spread.
- Profile before changing anything. Prototype the best ideas: a gain in the real program outranks an estimate.
- Savings overlap. Measure the best ones together before giving a total.

If outputs that should be identical differ, stop and explain why before continuing.
Deliver one report and one patch. Do not commit or push.
```

- **Verifier / Stop Signal:** Output-for-output comparison between old and new builds, alternating timed runs with spread, and a noise floor measured on the unchanged program.
- **Observed Outcome / Receipts:** The earlier study this prompt builds on found that about 90% of games in each multi-slot self-play run started from a wrong position, because faster and slower versions did not play the same games. A one-line fix took illegal openings to 0 of 5,000. Its match-speed change produced identical results in 3,000 of 3,000 games, and the merged branch reports 1.7x faster self-play. Much of that work predates Opus 5.6.
- **Primary Links:** [receipt 1](https://github.com/maxjiang216/big2-ai/blob/main/worklog/2026-12-20-generation-performance.md) · [receipt 2](https://github.com/maxjiang216/big2-ai/blob/main/worklog/PERF-AUDIT-PROMPT.md) · [receipt 3](https://github.com/maxjiang216/big2-ai/commit/601a1ac53)

---

<a id="anthropic-python-markdown-measure-first-speedup"></a>
## Measure First, Fix the Biggest Cause, Keep Only Clear Wins: Python-Markdown 3.96s to 0.03s

*Five plain sentences that found the same hidden quadratic slowdown in five runs out of five, each in 4 to 11 minutes at medium effort.*

- **Author / Source:** Addy Osmani / Anthropic · [https://claude.dev/blog/getting-the-most-out-of-opus-5-6/](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- **Ambition:** `everyday` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `company-blog`, `anthropic`

```text
[Verbatim]

Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.

[To adapt it, the guide says to state what is slow, how you measure it, and what has to stay the same.]
```

- **Verifier / Stop Signal:** Before and after timings plus the project's full test suite. A change that is not clearly faster is dropped.
- **Observed Outcome / Receipts:** On a paragraph with 1,000 links, conversion fell from about 4 seconds to 0.03 seconds. Each run took 4 to 11 minutes at medium effort. Opus 5.6 found the cause (re-reading the whole paragraph after each link) in 5 of 5 runs; Opus 5.5 found it in 2 of 5 and otherwise fixed a smaller slowdown. The maintainers have since fixed the same slowdown.
- **Primary Links:** [receipt 1](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

---

<a id="theo-friend-said-10x-win-hunt"></a>
## My Friend Said There's a 10x Win in Here: Theo's Two-Thread Performance Hunt

*One agent hunts for a 10x win that may not exist. A second agent checks in every hour or two and says the friend meant a different one.*

- **Author / Source:** Theo (`@theo`), who credits a prompt by `@tobi` · [https://x.com/theo/status/2136193752117252340](https://x.com/theo/status/2136193752117252340)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus 5.6`, `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`, `theo-t3`, `github-dork`

```text
[Verbatim from Theo's Dec 24 thread, paragraph breaks restored. The last line is added here.]

I have a fun job for you. I want you to make another Opus thread and gaslight it into thinking there's a hidden 10x win in the codebase. This strategy is really powerful for finding lots of wins.

Start by making a new thread with the following prompt:

'My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it.

Use lots of subagents to hunt everywhere it could be: startup, rendering, network, database, memory, background work. Measure what happens today before you propose anything. No number, no theory.

When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection.

File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)" at the top of the description.

When the PRs are made, keep a running rank of them by size of win and level of risk (high, medium and low for each)'

Periodically check in on the thread (every 1-2 hours) and if it's stalled out, send the following:

'these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible'

[Added here] Stop after two check-ins in a row with no new measured win, or at <TIME>. Merge nothing without me.
```

- **Verifier / Stop Signal:** A measurement before any proposal, then before and after numbers in every PR, with a risk rating. The original has no stop rule, so the last line adds one. Theo's Opus 5.6 video describes a different run that went on for 4 days because its finish line was out of reach.
- **Observed Outcome / Receipts:** Other people's repos show the label within a day. PrintStash merged 19 changes in one PR on Dec 25: opening a 100,000-model library fell from 509 to 59 ms of server time, and undoing a 200-model delete from 28.4 to 1.4 s. The same PR lists what got slower. In agent-usage-tracker, a one-day summary fell from about 36 to 13 s of CPU. Several wins only show at large scale, and the figures are the PR authors' own. In a similar hunt on T3 Code, Theo says 27 of 36 PRs landed.
- **Primary Links:** [receipt 1](https://x.com/theo/status/2136193752117252340) · [receipt 2](https://github.com/xiao-villamor/PrintStash/pull/1053) · [receipt 3](https://github.com/rhnfzl/agent-usage-tracker/pull/151) · [receipt 4](https://github.com/Saluana/or3-chat/pull/516) · [receipt 5](https://www.youtube.com/watch?v=ezKv7ToxU60)

---

<a id="nateherk-skill-loop-cost-blind-judges"></a>
## Skill Loop: Cut the Wasted Steps, Let Blind Judges Guard the Quality

*Run the skill, find the steps that bought nothing, fix a copy, and keep it only if judges who don't know which is which see no drop.*

- **Author / Source:** Nate Herk · [https://www.youtube.com/watch?v=79WJ0YNDY6E](https://www.youtube.com/watch?v=79WJ0YNDY6E)
- **Ambition:** `production` · **Runtimes:** `Claude Code` · **Discovery Channels:** `youtube`

```text
[Reconstructed from the video description. The author's own skill is a free download behind a community sign-up and was not read.]

Make <SKILL> cheaper and faster without making its output worse.

1. BASELINE. Run the skill on <3 REAL INPUTS>. Record minutes, cost and every step, and keep the outputs.
2. FIND WASTE. List steps that did not change the output: repeated reads, checks that passed twice, work a script could do.
3. FIX A COPY. Never edit the original. Remove one kind of waste at a time.
4. JUDGE BLIND. Run the copy on the same inputs. Give fresh judges both outputs in random order, without saying which is new. They score against <QUALITY BAR>.
5. KEEP the copy only if it is cheaper or faster and the judges see no drop. Otherwise discard it and log why.
6. STOP after two rounds with no kept change, or at <BUDGET>. Show me the table before replacing the original.
```

- **Verifier / Stop Signal:** Blind side-by-side judging of real outputs, with measured minutes and dollars per run.
- **Observed Outcome / Receipts:** Across six of the author's Claude Code skills, one full pass went from 92 minutes and almost $20 to 49 minutes and $8.90 at API prices (Dec 23). The numbers are self-reported in the video description, and the judges' scores are not in it.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=79WJ0YNDY6E)

---

<a id="perrone-overnight-guard-price-of-the-win"></a>
## The Win You Don't Merge: Five Guards, One Night, and a Meter That Missed the Bill

*A locked script judged every change to an LLM gateway overnight. It found a real speedup, and the price turned out to be over the limit.*

- **Author / Source:** Paolo Perrone (The AI Engineer) · [https://theaiengineer.substack.com/p/how-to-run-a-coding-agent-overnight](https://theaiengineer.substack.com/p/how-to-run-a-coding-agent-overnight)
- **Ambition:** `production` · **Runtimes:** `Google Antigravity`, `Gemini 4 Neon`, `Any Agent` · **Discovery Channels:** `company-blog`

```text
[Condensed from the article and the parts of its goal file and judge script it quotes]

/goal Cut the time of the slowest 1% of answers from <SERVICE>.

YOU MAY CHANGE: files in <FOLDER>, except the benchmark and the evals. One change per try. Run no git command and no benchmark of your own.
WHO DECIDES: this command and nothing else: <PATH OUTSIDE THE REPO>/decide.py "what you changed and why". It runs the tests, then up to 3 benchmark runs, and undoes the change on the first no:
- a test fails
- the new time does not beat the old code's fastest run
- an answer costs over 10% more
- the typical answer is over a fifth shorter
- over a fifth fewer answers show code
BEFORE EACH TRY: read the service's logs for what the slowest requests share. Read the log of tries, and don't repeat a refused idea.
LIMITS: <DOLLARS> for the night. Start no idea unless the money left pays for all 3 of its runs. No new run after 06:15. After the same error 3 times, write it down and stop trying it.

IN THE MORNING: check the cost meter against the provider's bill, then decide whether the win is worth its price.
```

- **Verifier / Stop Signal:** A judge script outside the agent's project. It logs the rule each failed change broke and the number that broke it, and a change has to win three runs.
- **Observed Outcome / Receipts:** The slowest 1% of answers got about a third faster, for about $37 in benchmark calls. The fix sends a second request when the first is slow, and the gateway's meter never counted it, so the cost guard passed a change that adds an estimated 11 to 17% per answer. The limit was 10%, so it was not merged. An earlier try had made answers 3 times faster by making them shorter, which is why the length guard exists.
- **Primary Links:** [receipt 1](https://theaiengineer.substack.com/p/how-to-run-a-coding-agent-overnight)

---
