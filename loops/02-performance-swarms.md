# Performance & Optimization Swarms

> Multi-hour autonomous optimization runs targeting wire bytes, binary size, cold start, SQL queries, async hot paths, and GPU/Metal kernels.

**34 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [NBR: A Swarm That Cuts the Bytes Your App Sends](#nbr-neon-byte-reduction): Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.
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
- [RustLab `VFX Lab` (formerly SFX Lab): 16 Parallel Agents and One Prebuilt Renderer (713 Effects in an Hour)](#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm): Build one offline renderer first, so 16 agents can write, render, look at and fix 3D effects at the same time without waiting for each other's builds.
- [Sebastian McKenzie `sebmck/react`: A React Rewrite Checked by Random Apps Against React Today](#sebmck-react-one-update-path-fuzz-loop): Let Claude rewrite a core library, and check every change by running random apps on the old and the new version and comparing each step. One living `BRANCH.md` holds the status, the known gaps and the dead ends.
- [TensorFold `Myelin Hive`: Kernel Search While Your Mac Is Idle, Shared as Signed Kernel Genomes](#tensorfold-myelin-hive-p2p-kernel-genomes): While your Mac's GPU sits idle, search for faster Metal kernels within a heat budget, reject any candidate whose output differs by one bit on the test inputs, then sign the winners so other machines can check them again.
- [The Identical-Output Speed Audit: A Performance Hunt That Exposed a Bug in About 90% of the Training Games](#big2-identical-output-speed-audit): Sort every speedup into identical, equivalent, or changes-the-experiment. Demanding identical output turns a performance pass into a correctness oracle.
- [Measure First, Fix the Biggest Cause, Keep Only Clear Wins: Python-Markdown 3.96s to 0.03s](#anthropic-python-markdown-measure-first-speedup): Five plain sentences that found the same hidden quadratic slowdown in five runs out of five, each in 4 to 11 minutes at medium effort.
- [Three Failed Ports of Postgres, Then Wire the Risky Joins First](#malisper-pgrust-wire-the-joins-first): Port one piece at a time, audit each piece against the original, and connect the pieces as you go. The third try left the joins for last, and about ten thousand of them did not fit.
- [Know How Far You Are From the Floor: An LP Solver Rebuilt Overnight and Tested on Problems Picked by Hash](#convexfeld-know-your-floor-lp-solver): Prove the least time the job could take, so every gap has a name. Freeze the code, draw new test problems by the hash of their names, and print the score again without your best case.
- [Overnight Query Hunt: Campaigns, Lanes and a Written Reflection After Every Experiment](#posthog-campaign-lanes-query-autoresearch): Give the loop one slow query, one branch and named lanes. Overnight it found a time zone wrapper that had slowed queries with a time filter for almost three years.

---

<a id="nbr-neon-byte-reduction"></a>
## NBR: A Swarm That Cuts the Bytes Your App Sends

*Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.*

- **Author / Source:** @PatrickToulme (DeepMind) · @theo · [https://x.com/PatrickToulme/status/2127833137883312497](https://x.com/PatrickToulme/status/2127833137883312497)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `x-grok`

```text
/goal Use a swarm to minimize the total number of bytes sent and received by my application over the wire. Aim for 50% reduction and make PRs as you go.

Label all of the PRs in title as "NBR" (neon byte reduction).
First establish an automated RX+TX transfer-budget baseline scoreboard, then audit transport framing/compression, RPC envelopes, HTTP caching/zstd, live streaming deltas, and redundant client prefetches in parallel. Attach before/after byte measurements to every PR.
```

- **Verifier / Stop Signal:** Automated RX+TX wire transfer scoreboard across representative session buckets + regression checks in CI.
- **Observed Outcome / Receipts:** In pingdotgg/t3code, Neon opened 16 pull requests marked [NBR]. 14 were merged and 2 were closed, including the scoreboard and a binary message format. Theo reports 69.1% fewer bytes in a video; the merged result may be smaller, because two parts were left out.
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
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
[Expanded from the author's one-line prompt]

Do a deep scan of all hot paths in this codebase and fix any unnecessary sequential async function calls (waterfalls that can safely run concurrently with Promise.all / asyncio.gather / tokio::join!). Verify error-handling semantics, ordering dependencies, and concurrency limits for each change.
```

- **Verifier / Stop Signal:** Clean, reviewable diffs + unit/integration tests verifying identical semantics and lower p95 latency.
- **Observed Outcome / Receipts:** The author says the diffs are easy to review and almost always find something good. No numbers are published.

---

<a id="api-db-query-index-audit"></a>
## API Route → Database Query, N+1 & Missing Index Audit

*Trace every API endpoint down to SQL plans, eliminate N+1s and full table scans, and add exact indexes.*

- **Author / Source:** @pontusab (Pontus Abrahamsson) · [https://x.com/pontusab/status/2127465377127178293](https://x.com/pontusab/status/2127465377127178293)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
[Adapted: we added the query fixes and the EXPLAIN ANALYZE check]

Go through my API routes and trace every database query they run. Find the tables that are missing indexes, any N+1 queries, and anything that does a full table scan, then add the right indexes and query fixes (verified with EXPLAIN ANALYZE where possible) so the slow endpoints get faster.
```

- **Verifier / Stop Signal:** EXPLAIN ANALYZE query plans showing index scans + migration validation + route tests passing.
- **Observed Outcome / Receipts:** Shared as a prompt of the day. No result is published.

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
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `oss-forensics`, `company-blog`, `x-grok`

```text
Run an allocation-driven autoresearch loop on the template engine:
1. Establish a fixed benchmark (`performance/bench_quick.rb`) measuring combined parse+render microseconds and object allocations.
2. Profile where objects are allocated in hot paths.
3. Make one focused optimization, run the full 974-test unit suite, then benchmark (best of 3 runs, GC disabled after warmup).
4. Keep the commit ONLY if all tests pass AND the primary metric improves; otherwise revert immediately. Repeat for 100+ experiments.
```

- **Verifier / Stop Signal:** Full 974-test unit suite + YJIT ThemeRunner benchmark (parse µs, render µs, object allocations).
- **Observed Outcome / Receipts:** The pull request reports 53% faster parse and render (7,469 to 3,534 microseconds) and 61% fewer object allocations (62,620 to 24,530) after about 120 automated experiments. It has been open since March 2026 and is not in Liquid.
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
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
/goal Production JS bundle (gzipped initial load) is under 150 KB and all E2E/unit tests pass, analyze the bundle visualizer output each turn, replace heavy deps or code-split routes, rebuild and measure after every change; revert any edit that doesn't cut bytes or breaks tests; stop when under budget or after 12 turns.
```

- **Verifier / Stop Signal:** Production build size script outputting gzipped KB + passing E2E/unit tests.
- **Observed Outcome / Receipts:** No run or result found. The linked post explains Karpathy's one-metric loop and only names bundle size as a good metric to try. The prompt is a worked example.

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
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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
## RustLab `VFX Lab` (formerly SFX Lab): 16 Parallel Agents and One Prebuilt Renderer (713 Effects in an Hour)

*Build one offline renderer first, so 16 agents can write, render, look at and fix 3D effects at the same time without waiting for each other's builds.*

- **Author / Source:** `octopus7` / `blendgame` (`octopus7/rustlab`) · [https://github.com/octopus7/rustlab/blob/main/vfxlab/README.md](https://github.com/octopus7/rustlab/blob/main/vfxlab/README.md)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Codex`, `GPT-6.3 Astra Persistent`, `Multi-Agent Swarm` · **Discovery Channels:** `readwise`, `github-dork`

```text
[The two quoted prompts are from the project's README; the setup lines are ours]

SETUP: build the renderer once with `cargo build --release --locked`. Give every worker its own folder.

START WITH TWO:
"Use two subagents in parallel. Assign one a blue spiral of sparks named `blue-spiral` and the other a rising ring of frost named `frost-ring`. Report the assignments before editing.

Work from `vfxlab`. Use the built executable and the commands below with your own ID. Each worker owns only its new folder under `captures/trial/effects/`. Edit its TOML and WGSL. Leave shared files alone. If an ID exists, stop and report the collision.

Render each effect offline at two times and two angles. Inspect all four PNGs for clipping, motion and depth. Fix issues and repeat. Stop after both pass or ten minutes, whichever comes first. Return the IDs, report paths and remaining issues. Do not commit."

SCALE UP:
"Use up to 16 subagents for 60 minutes of active work. Assign 15 distinct effect themes with unique ID prefixes. Reserve one worker for a separate Spellstage sequence. Keep the same folder boundaries and visual checks. Review each batch before starting the next. Stop creating effects after 55 minutes. Use the remaining time to verify the combined catalog and report unique additions, failures and elapsed time."
```

- **Verifier / Stop Signal:** Pre-built headless Rust/wgpu batch renderer producing byte-identical multi-time/multi-angle PNG contact sheets (16 images in 0.58s) for independent per-worker visual inspection + zero shared-file collision.
- **Observed Outcome / Receipts:** 16 subagents added 713 real-time 3D effects in one hour, and the developer picked 138 of them. Rendering 16 images in one batch took 0.58 s instead of 2.53 s in four launches, with identical files.
- **Primary Links:** [receipt 1](https://github.com/octopus7/rustlab) · [receipt 2](https://github.com/octopus7/rustlab/blob/main/vfxlab/README.md) · [receipt 3](https://www.reddit.com/r/aigamedev/s/Ttn7dTmPZ7)

---

<a id="sebmck-react-one-update-path-fuzz-loop"></a>
## Sebastian McKenzie `sebmck/react`: A React Rewrite Checked by Random Apps Against React Today

*Let Claude rewrite a core library, and check every change by running random apps on the old and the new version and comparing each step. One living `BRANCH.md` holds the status, the known gaps and the dead ends.*

- **Author / Source:** Sebastian McKenzie (`@sebmck`) · [https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md](https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md)
- **Evidence:** `measured` (the method and data are public)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Claude Opus 5.6`, `Parallel Worktrees` · **Discovery Channels:** `x-dorks`, `github-dork`, `oss-forensics`

```text
[Condensed from BRANCH.md; the commands are quoted, the author published no prompt]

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

- **Verifier / Stop Signal:** React's own test suite, random apps and random pages compared step by step with React today, and all heavy runs sent through one queue so that timings are not disturbed.
- **Observed Outcome / Receipts:** As of December 23, 2026: 145 open React issues fixed. Opening a page while someone types takes 0.97 s instead of 5.9 s, and 10,000 rows need about 40% less memory after an update. Of 122 timings in Chrome, 65 are faster and 9 slower; long lists in Firefox are up to 45% slower. The bundle did not shrink: about the same size with `createRoot`, 9% larger with `hydrateRoot`. Of the last 4,000 random apps and pages, two differed from React today without being meant to. Written by Claude Opus 5.6 and directed by the author, apart from a few outside commits. Not part of React: the upstream pull request is still open.
- **Primary Links:** [receipt 1](https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH.md) · [receipt 2](https://github.com/sebmck/react/blob/sebmck/one-update-path/BRANCH_PERFORMANCE.md) · [receipt 3](https://github.com/react/react/pull/38863)

---

<a id="tensorfold-myelin-hive-p2p-kernel-genomes"></a>
## TensorFold `Myelin Hive`: Kernel Search While Your Mac Is Idle, Shared as Signed Kernel Genomes

*While your Mac's GPU sits idle, search for faster Metal kernels within a heat budget, reject any candidate whose output differs by one bit on the test inputs, then sign the winners so other machines can check them again.*

- **Author / Source:** Ash Hart (`ashhart/TensorFold`) · [https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md](https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `moonshot` · **Runtimes:** `TensorFold Myelin`, `Local LLM Synthesizer`, `Metal / CUDA` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
[Reconstructed from the project's docs]

# Idle-GPU Kernel Synthesizer & Signed P2P Kernel Genome Loop (TensorFold Myelin Hive)

1. Idle & Thermal-Budgeted Execution:
   - Start the inference engine with `tensorfold serve --myelin` and enable the Myelin synthesizer + Hive daemon with `idle_cadence_s` (default 30s) and `thermal_budget_ms_per_min` (default 5,000 ms/min).
   - Immediately pause kernel search whenever `/v1/load` detects any live or queued inference request.

2. Synthesize -> Compile -> Byte-for-Byte Exactness Gate:
   - Profile the hottest GPU op and pass its active Metal source, target chip, dispatch geometry, recent timings, and prior compiler/exactness errors to the synthesizer model (never user prompts, outputs, or keys).
   - Compile each candidate kernel, benchmark it against the active baseline, and compare output bytes against the replaced kernel on test inputs. Even a SINGLE BIT of difference immediately rejects the candidate.

3. Signed Kernel Genome Publishing & Local Peer Re-Verification:
   - Package verified faster kernels into a Kernel Genome (source, hardware/arch target, dispatch params, timings, exactness proof, and Ed25519 cryptographic signature).
   - Peers only ingest genomes signed by pinned Ed25519 publisher keys and locally re-compile + re-verify byte-for-byte exactness on their own hardware before activating.
```

- **Verifier / Stop Signal:** Zero-bit-difference byte-for-byte output comparison against the baseline kernel + pinned Ed25519 cryptographic signature verification + mandatory local re-compilation and re-verification before activation.
- **Observed Outcome / Receipts:** Shipped as an opt-in feature on December 22, 2026. No speedup from a shared kernel has been published yet. The docs say the output check is not a proof for every input and is not a sandbox.
- **Primary Links:** [receipt 1](https://github.com/ashhart/TensorFold/blob/v1.4.8/docs/myelin-web.md) · [receipt 2](https://github.com/ashhart/TensorFold) · [receipt 3](https://x.com/ashxhart/status/2135165024280670436)

---

<a id="big2-identical-output-speed-audit"></a>
## The Identical-Output Speed Audit: A Performance Hunt That Exposed a Bug in About 90% of the Training Games

*Sort every speedup into identical, equivalent, or changes-the-experiment. Demanding identical output turns a performance pass into a correctness oracle.*

- **Author / Source:** Max Jiang (`maxjiang216/big2-ai`) · [https://github.com/maxjiang216/big2-ai/blob/main/worklog/PERF-AUDIT-PROMPT.md](https://github.com/maxjiang216/big2-ai/blob/main/worklog/PERF-AUDIT-PROMPT.md)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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
- **Observed Outcome / Receipts:** The earlier study this prompt builds on found that about 90% of games in each multi-slot self-play run started from a wrong position, because the last move was not cleared between games. It came to light because faster and slower versions did not play the same games. A one-line fix took illegal openings to 0 of 5,000. The study's match-speed change produced identical results in 3,000 of 3,000 games. The audit this prompt asks for has no published report yet, and much of the earlier work predates Opus 5.6.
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

<a id="malisper-pgrust-wire-the-joins-first"></a>
## Three Failed Ports of Postgres, Then Wire the Risky Joins First

*Port one piece at a time, audit each piece against the original, and connect the pieces as you go. The third try left the joins for last, and about ten thousand of them did not fit.*

- **Author / Source:** Michael Malis and Jason Seibel (`malisper/pgrust`) · [https://malisper.me/postgres-in-rust-regression-suite/](https://malisper.me/postgres-in-rust-regression-suite/)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Codex`, `Multi-Agent Swarm` · **Discovery Channels:** `forums`

```text
[Reconstructed from the post, attempts 3 and 4]

Port this C codebase to idiomatic Rust, one crate at a time. Keep three skills:
1. find-next-crate: pick a crate that is not ported and whose dependencies are all ported. Put crates that fill an open join first, so a mismatch shows up early.
2. port-crate: port that one crate. Read the C source, the machine translation, and the log of mistakes from earlier attempts.
3. audit-crate: a fresh check of the port against both sources. Look for missing functions, unsafe code, and any join whose type differs from the function it points to.

Count functions before and after. "Done" with 11 of 228 functions is not done.
Fix a mismatched join the moment it is found. Do not let them pile up.
Stop when the original project's full regression suite passes. Then test on cases from projects you never used while fixing.
```

- **Verifier / Stop Signal:** The official PostgreSQL regression suite, then a later test on cases from outside projects.
- **Observed Outcome / Receipts:** Two people, four attempts. Attempt 1 stuck at 96% of the Postgres tests ($1,600). Attempt 3 was thrown away after $50,000. Attempt 4 used the same three skills, did the joins first, and passed 100% of the regression suite for about $50,000 (July 2026). It was about 8 times slower than Postgres, and a faster version cost $200,000 more. On 164,000 cases from 50 outside projects, that newer code differed from Postgres in 1,454 cases, then 11 in the next version (September 2026). All costs are the author's own round figures, and the project says it is not ready for production.
- **Primary Links:** [receipt 1](https://malisper.me/postgres-in-rust-regression-suite/) · [receipt 2](https://pgrust.com/blog/pgrust-v0-3) · [receipt 3](https://github.com/malisper/pgrust)

---

<a id="convexfeld-know-your-floor-lp-solver"></a>
## Know How Far You Are From the Floor: An LP Solver Rebuilt Overnight and Tested on Problems Picked by Hash

*Prove the least time the job could take, so every gap has a name. Freeze the code, draw new test problems by the hash of their names, and print the score again without your best case.*

- **Author / Source:** `tobiasosborne/convexfeld` · [https://github.com/tobiasosborne/convexfeld/blob/master/PRD.md](https://github.com/tobiasosborne/convexfeld/blob/master/PRD.md)
- **Evidence:** `measured` (the method and data are public)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus 5.6`, `Multi-Agent Swarm` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the project's PRD, plan and rules, in our words]

Build the fastest correct <SOLVER> for this machine.

CORRECT FIRST
- Every answer carries a certificate. A separate checker that shares no code with the solver reads the original input and verifies it exactly. "Could not certify" is always better than wrong. One wrong answer stops all other work.

KNOW THE FLOOR
- Work out the least work the task needs and divide by the hardware's ceiling. Someone who did not write the proof reviews it.
- Split the gap: slow code, too many steps, or a better method may exist.

THE LEDGER
- One line per idea: effect, where it helps, where it hurts, evidence commit, and what would have to change before trying it again. Read it before starting an idea.
- [Planned by the project, not yet in force when it paused] Each frozen problem has a ceiling in counted work, not seconds. A merge that raises it fails.

THE HONEST TEST
- Freeze the code. Draw new problems by the hash of their names. Report the result with and without the case that flatters you most.
```

- **Verifier / Stop Signal:** A separate checker that shares no code with the solver, and a held-out sample drawn by hash after the freeze.
- **Observed Outcome / Receipts:** About six hours after a fresh start, the frozen solver took 0.78 times as long as the simplex method of HiGHS on the 12 held-out problems both could solve, and 0.94 without one problem that suited it. On 29 problems known during development the ratio was 0.43, so the known set flattered it. The sample is incomplete (16 of 24 drawn). The solver is still hundreds of times slower than its own proven lower bounds. The project measured all of this itself (December 23, 2026).
- **Primary Links:** [receipt 1](https://github.com/tobiasosborne/convexfeld/blob/master/bench/results/compare-second-sample.txt) · [receipt 2](https://github.com/tobiasosborne/convexfeld/blob/master/PLAN.md) · [receipt 3](https://github.com/tobiasosborne/convexfeld/blob/master/lab/ledger.tsv)

---

<a id="posthog-campaign-lanes-query-autoresearch"></a>
## Overnight Query Hunt: Campaigns, Lanes and a Written Reflection After Every Experiment

*Give the loop one slow query, one branch and named lanes. Overnight it found a time zone wrapper that had slowed queries with a time filter for almost three years.*

- **Author / Source:** Robbie Coomber (PostHog) · [https://posthog.com/blog/autoresearch-query-bug](https://posthog.com/blog/autoresearch-query-bug)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Pi`, `Autoresearch` · **Discovery Channels:** `forums`, `company-blog`

```text
[Reconstructed from the post]

Campaign: one slow query, one git branch.
Lanes: one per suspected bottleneck (predicate order, JSON parsing, time zones, key use). Pause a lane with no signal. Split a lane that holds two ideas. Merge lanes whose wins combine.
Hypothesis: concrete and testable, inside one lane.
Experiment: one run, one benchmark, one verdict. Then write a reflection before the next one.
If the query times out, halve the date range (30, 14, 7, 3, 1 days) until it takes 1 to 10 seconds.
Retest the current best at full range now and then. When it completes there, go back to full range.
Run only on a throwaway cluster with anonymised data of the same shape as production.
```

- **Verifier / Stop Signal:** A benchmark and the query plan on a separate cluster, then five runs each of old and new on the same production data.
- **Observed Outcome / Receipts:** On one real 7-day query, five runs each, the trimmed mean fell from 4,694 to 2,954 ms (37% less). The gain is smaller on long date ranges. People picked the slow queries by hand, and the post gives no cost and no count of experiments (June 2026).
- **Primary Links:** [receipt 1](https://posthog.com/blog/autoresearch-query-bug)

---
