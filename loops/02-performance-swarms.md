# Performance & Optimization Swarms

> Multi-hour autonomous optimization runs targeting wire bytes, binary size, cold start, SQL queries, async hot paths, and GPU/Metal kernels.

**50 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [NBR: A Swarm That Cuts the Bytes Your App Sends](#nbr-neon-byte-reduction): Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.
- [12-Hour Mobile Speed Run: Go After Anything Over 20 ms (86% Faster, by Theo's Account)](#theo-12h-mobile-perf-loop): Let the agent build its own benchmark first, then go after everything that takes over 20 milliseconds.
- [TypeScript Compiler Port to Rust, Then a 10-Hour Run to Shrink It](#theo-ts-rust-binary-speed-swarm): Port a compiler (tsc to Rust), then make it 6 times smaller (by Theo's account), with the full compatibility suite as the judge.
- [The 5-Part 100x Performance & Re-Architecture /goal](#devin-100x-performance-goal): Combine 100x speed, 50% code deletion, edge-case hunting, and unlimited-time re-evaluation in one loop.
- [Fast-Anything: Change Only the Slow Hot Paths](#fast-anything-rust-hotpaths): Do not rewrite the whole app. Profile it, change or port only the slow parts, check the output is the same, and measure.
- [Eliminate Unnecessary Sequential Async Calls on Hot Paths](#sequential-async-hotpath-scan): Low-risk, high-signal diff sweep that parallelizes accidental waterfall awaits across hot code paths.
- [API Route → Database Query, N+1 & Missing Index Audit](#api-db-query-index-audit): Trace every API endpoint down to SQL plans, eliminate N+1s and full table scans, and add exact indexes.
- [Build Eval Suite First → Autoresearch Custom Metal 4 Inference Engine](#custom-metal4-inference-engine): Construct a strict correctness/reasoning eval suite first, then let an agent loop hill-climb Metal GPU kernels.
- [Shopify Liquid Allocation-Driven Autoresearch (-53% Combined Parse+Render Time)](#shopify-liquid-autoresearch): About 120 automated edit→test→benchmark→keep/revert cycles cutting object allocations in a 15-year-old Ruby engine. The pull request is not merged.
- [Homelab Self-Hosted Stack Python → Go Rewrite Swarm](#homelab-python-to-go-swarm): Point a Neon swarm at bloated self-hosted Docker/Python services and rewrite them into tiny, low-RAM Go binaries.
- [Multi-Machine Cold-Load & Cache Architecture Speedup (-90%)](#theo-usage-tab-90pct-speedup): Turn a 6-second multi-DB dashboard load into sub-second via disk caches, selective decoding, and WAL stat short-circuits.
- [Frontend Bundle Size Budget Loop](#bundle-size-budget-loop): Iteratively tree-shake, lazy-load, and replace heavy dependencies until the production bundle sits under a hard KB ceiling.
- [Anthropic: Live-Traffic Python → Rust Migration Loop](#anthropic-messages-api-rust-migration): How to loop on migrating a mission-critical production API when verifying edge-case parity is harder than writing the Rust code.
- [Proof-of-Possibility Cross-Model Handoff Loop (Neon to Fable)](#proof-of-possibility-cross-model): Let one model run for hours to prove that a hard speed goal can be met. Then give its branch to a second model to rebuild cleanly.
- [Cloudflare vinext: Next.js Rebuilt on Vite in One Week for About $1,100 in Tokens](#cloudflare-vinext-1100-framework-rewrite): Use a framework's public API and its own tests as the specification, and rebuild it on a new base over about 800 coding sessions.
- [AutoKernel: Sleep-to-Optimized Triton & CUDA GPU Kernel Autoresearch](#rightnow-autokernel-triton): The makers say: hand it any PyTorch model, go to sleep, and wake up to profiled Triton or CUDA C++ kernels that were checked against PyTorch.
- [Evo: Turn Any Codebase Into a Parallel Tree-Search Autoresearch Loop](#evo-codebase-tree-search): Two commands that discover what to measure in your repo, instrument the benchmark automatically, and run parallel subagent tree search.
- [Depyler: An Overnight Command That Aims for 80% (the Goal Took Two Months)](#depyler-overnight-compiler-80): Checked-in 50-iteration overnight compiler-convergence loop for a Python→Rust transpiler that self-heals dirty git state and grinds corpus compile pass rate all night.
- [Tobi Lütke's DGX Station Autoresearch: Scratch-Built Rust + SM103 CUDA Inference Engine](#tobi-dgx-station-autoresearch-500toks): No portability layer, no model zoo: let Gemini 4 Neon + autoresearch build a hardware-specialized Rust/CUDA serving engine from scratch for ~$500 of tokens.
- [Asked for a 50 ms Round Trip Without Colocation: an 8-Hour Latency Loop](#danielsapkota-50ms-polymarket-hft): Give an agent your cloud setup and a latency target that sounds impossible, then let it work on every layer for hours.
- [Single-Prompt Overnight Metal/C++ Kernel Synthesis (7× MLX Decode Speed on Old M2 Ultra)](#mycharmspace-m2-ultra-7x-metal-kernels): Ask Neon overnight to squeeze 20k lines of custom Metal & C++ kernels out of 3-year-old consumer hardware lacking native FP4/FP8 units.
- [Uphill (`wevm/uphill`): 'Applied Lighthouse' Continuous Metrics & Hill-Climbing Loop](#wevm-uphill-applied-lighthouse): Turn vague AGENTS.md guidelines into continuous, historically tracked gauges (perf, CPU, memory, UI/UX, bundle size) published on `main` for agents to hill-climb.
- [Agentic Algorithm Engineering (`$aae`): Falsifiable-Hypothesis Patches + PDF Lab Report Loop](#chszlab-agentic-algorithm-engineering): Formal Algorithm Engineering skill for Codex (`$aae`) & Claude Code (`/aae`): state a falsifiable hypothesis & prediction, verify exact output equivalence, emit numbered `patches/` + per-hypothesis PDF report.
- [Full-SSH GPU VPS Loop: 'Make This 50% Faster' → 4.37× Production Transcription Throughput in <3h](#arvidkahl-ssh-gpu-vps-50pct-faster): Hand Claude Code direct SSH access to a dedicated GPU-equipped VPS running your real audio transcription & diarization codebase and let it experiment end-to-end against live throughput.
- [Ramp `harness-opt`: Browser Automation as an Offline Code Optimization Loop](#ramp-harness-opt-browser-code-optimization): Collapse 13 click/wait browser tools into one `RunCode` Playwright tool, then let offline optimization agents rewrite site playbooks under an alternating-trial RRSI statistical noise floor.
- [Weco "Performance without Slop": Maintainer-Mergeability Oracle for Autoresearch PRs](#weco-performance-without-slop-merge-oracle): An agent opened 522 speed pull requests in open source projects. The maintainers' decisions were then used to train a model that predicts which ones get merged.
- [RustLab `VFX Lab` (formerly SFX Lab): 16 Parallel Agents and One Prebuilt Renderer (713 Effects in an Hour)](#rustlab-sfxlab-16-agent-offline-gpu-vfx-swarm): Build one offline renderer first, so 16 agents can write, render, look at and fix 3D effects at the same time without waiting for each other's builds.
- [Sebastian McKenzie `sebmck/react`: A React Rewrite Checked by Random Apps Against React Today](#sebmck-react-one-update-path-fuzz-loop): Let Claude rewrite a core library, and check every change by running random apps on the old and the new version and comparing each step. One living `BRANCH.md` holds the status, the known gaps and the dead ends.
- [TensorFold `Myelin Hive`: Kernel Search While Your Mac Is Idle, Shared as Signed Kernel Genomes](#tensorfold-myelin-hive-p2p-kernel-genomes): While your Mac's GPU sits idle, search for faster Metal kernels within a heat budget, reject any candidate whose output differs by one bit on the test inputs, then sign the winners so other machines can check them again.
- [The Identical-Output Speed Audit: A Performance Hunt That Exposed a Bug in About 90% of the Training Games](#big2-identical-output-speed-audit): Sort every speedup into identical, equivalent, or changes-the-experiment. Demanding identical output turns a performance pass into a correctness oracle.
- [Measure First, Fix the Biggest Cause, Keep Only Clear Wins: Python-Markdown from About 4 Seconds to 0.03](#anthropic-python-markdown-measure-first-speedup): Four plain sentences that found the same hidden slowdown in five runs out of five with Opus 5.6, each in 4 to 11 minutes at medium effort.
- [Three Failed Ports of Postgres, Then Wire the Risky Joins First](#malisper-pgrust-wire-the-joins-first): Port one piece at a time, audit each piece against the original, and connect the pieces as you go. The third try left the joins for last, and about ten thousand of them did not fit.
- [Know How Far You Are From the Floor: An LP Solver Rebuilt Overnight and Tested on Problems Picked by Hash](#convexfeld-know-your-floor-lp-solver): Prove the least time the job could take, so every gap has a name. Freeze the code, draw new test problems by the hash of their names, and print the score again without your best case.
- [Overnight Query Hunt: Campaigns, Lanes and a Reflection After Every Experiment](#posthog-campaign-lanes-query-autoresearch): Give the loop one slow query, one branch and named lanes. Overnight it found a time zone wrapper that had slowed queries with a time filter for almost three years.
- [The Night That Went in the Bin: Turn the Expert's Objections Into Checks](#octra-expert-rules-become-guards): Run the swarm, show the result to someone who knows the field, turn every objection into a check, and run again.
- [Practise on Old Contests, Then Nobody Types: a Solo Win at ISUCON2026](#kawasaki-isucon-practice-on-old-contests): Rebuild old contests and let the agent play them again and again. Those runs showed that an almost plain agent beat the carefully built one. With a few additions it then won the real 8-hour contest.
- [My Friend Said There's a 10x Win in Here: Theo's Two-Thread Performance Hunt](#theo-friend-said-10x-win-hunt): One agent hunts for a 10x win that may not exist. A second agent checks in every hour or two and says the friend meant a different one.
- [The Win You Don't Merge: Five Guards, One Night, and a Meter That Missed the Bill](#perrone-overnight-guard-price-of-the-win): A locked script judged every change to an LLM gateway overnight. It found a real speedup, and the price turned out to be over the limit.
- [Let Each Agent See Three Others, Not the Whole Swarm](#swarm-each-agent-sees-three-others): When 32 agents could all see each other's scores, they copied the leader and stalled. When each could see only three others, they kept improving.
- [HOpt: Find What Quietly Breaks Your Prompt Cache](#hopt-find-what-breaks-the-prompt-cache): Agents look for requests that should have been cached and weren't. Plain code, not an agent, replays both versions and estimates the bill.
- [Before You Add Agents, Measure What Four Times as Many Buys](#anthropic-try-four-times-the-agents-first): Sixteen agents sharing one microscope were a little over twice as fast as four. Agents with separate questions scaled almost perfectly. A short test shows which kind of job you have.
- [Zero-Frontier Research Swarm](#zero-frontier-research-swarm): Split a review across 12 to 16 open-model tracks. Keep a trail from every conclusion back to the exact line and every rejection back to its reason.
- [DeepSeek Sandbox Tournament with Seven Agents](#yu-deepseek-sandbox-tournament): Four workers solve the same task independently. Two judges run the solutions in pairs, then a third judge runs both finalists.
- [Give a Swarm a Metric, a Noise Floor and Half of Itself as a Control](#github-takeoff-swarm-with-a-noise-floor): GitHub's internal swarm tunes CI and production from live metrics. Then it splits itself in two and tests changes to its own setup.
- [Show the Agent Every Public Error, but Only Pass or Fail on the Hidden Tests](#nvidia-kda-judge-that-says-one-word): An agent's code looked 3.74x faster because it exploited the tests. Repaired, it was 2.48x. So the team built a judge whose hidden stage says one word.
- [Write Five More Workloads Before You Touch the Slow Code](#apo-five-more-workloads-before-you-optimize): As one agent kept tuning, its gain on the visible benchmark rose to 97% while fewer of the hidden ones got faster. Five extra inputs, written first, guard against that.
- [Keep the Faster Version Only if a New Proof Goes Through](#doppio-faster-only-if-the-proof-holds): Agents rewrote a proof checker's hot code for 40 hours. Each change had to use fewer instructions and come with a machine-checked proof that every yes agrees with the reference checker.
- [Write the Smallest Program That Prints This File](#leviathan-smallest-program-that-prints-the-file): Compression as a treasure hunt: the agent works out how a file was made, writes that down as code, and one checker compares every byte.
- ["Make It Faster" Beat the Careful Plan in Every Round](#gregg-just-make-it-faster-then-profile-again): A performance expert's prompt asks for a ranked plan first. In a small test, a two-step version of it lost with both models, because it kept ranking by the old timing profile. One extra line should fix that.
- [Two Edits That Helped Separately Failed Together 349 Times out of 356](#satoriyoukai-test-the-merge-not-the-wins): An agent swarm that keeps every separate win still has to test the sum. Here two good changes canceled each other almost completely.

---

<a id="nbr-neon-byte-reduction"></a>
## NBR: A Swarm That Cuts the Bytes Your App Sends

*Unleash a swarm across transport, WebSocket framing, HTTP compression, payload diffs, and prefetching to slash wire bytes.*

- **Author / Source:** @PatrickToulme (DeepMind) · @theo · [https://x.com/PatrickToulme/status/2127833137883312497](https://x.com/PatrickToulme/status/2127833137883312497)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `x-grok`

```text
[The goal and the line about labels are the author's. The rest is ours.]

/goal Use a swarm to minimize the total number of bytes sent and received by my application over the wire. Aim for 50% reduction and make PRs as you go.

Label all of the PRs in title as "NBR" (neon byte reduction).
First establish an automated RX+TX transfer-budget baseline scoreboard, then audit transport framing/compression, RPC envelopes, HTTP caching/zstd, live streaming deltas, and redundant client prefetches in parallel. Attach before/after byte measurements to every PR.
```

- **Verifier / Stop Signal:** Automated RX+TX wire transfer scoreboard across representative session buckets + regression checks in CI.
- **Observed Outcome / Receipts:** In pingdotgg/t3code, Neon opened 16 pull requests marked [NBR]. 14 were merged and 2 were closed, including the scoreboard and a binary message format. Theo reports 69.1% fewer bytes in a video; the merged result may be smaller, because two parts were left out.
- **Worth knowing:** Before you paste: this says "Aim for 50% reduction", but not when to stop if your app cannot get there. Add this line: "Stop after 20 pull requests, 12 hours or $AMOUNT, whichever comes first, and report what you reached."
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/48441) · [receipt 2](https://github.com/pingdotgg/t3code/pull/48480) · [receipt 3](https://github.com/pingdotgg/t3code/pull/48522) · [receipt 4](https://www.youtube.com/watch?v=fpjDwg-1ATA)

---

<a id="theo-12h-mobile-perf-loop"></a>
## 12-Hour Mobile Speed Run: Go After Anything Over 20 ms (86% Faster, by Theo's Account)

*Let the agent build its own benchmark first, then go after everything that takes over 20 milliseconds.*

- **Author / Source:** @theo (Theo Browne) · [https://x.com/theo/status/2128344768203927826](https://x.com/theo/status/2128344768203927826)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Multi-Model` · **Discovery Channels:** `theo-t3`

```text
[Our reconstruction. The post does not give the prompt.]

/goal Make thread opening and navigation dramatically faster across all platforms (aim for >50% reduction in latency).

Step 1: Before changing app code, build a deterministic, reproducible benchmark environment that measures every frame and startup path.
Step 2: Profile end-to-end and hunt down every single operation taking more than 20ms. Keep iterating until no >20ms bottleneck remains.
Step 3: If the resulting diff is huge, split it cleanly into independently verifiable, mergeable PRs with before/after benchmark tables.
```

- **Verifier / Stop Signal:** Release builds compared on iPhone, iPad and Android, 9 launches per side, with 95 percent intervals. Neon built its own way to measure first.
- **Observed Outcome / Receipts:** Theo asked three models to make T3 Code's mobile apps reopen threads 50 percent faster. Opus stopped at 8 percent and Fable at 30. Gemini 4 Neon ran for 12 hours and reached 86 percent, with about 36,000 added lines that Theo would not merge. Fable then put the biggest win into about 300 lines, which cut an Android resume from over 4 seconds to under 1.5, and that was merged. A later one by Neon, #51419, made cold reopening about 25 percent faster.
- **Worth knowing:** Before you paste: this repeats "until no >20ms bottleneck remains", and some steps, such as a network call, may never get that fast. Add this line: "Stop after 12 hours or $AMOUNT, and list what is still over 20 ms and why."
- **Primary Links:** [receipt 1](https://x.com/theo/status/2128344768203927826) · [receipt 2](https://github.com/pingdotgg/t3code/pull/47395) · [receipt 3](https://github.com/pingdotgg/t3code/pull/51419) · [receipt 4](https://www.youtube.com/watch?v=fpjDwg-1ATA) · [receipt 5](https://youtubesummary.com/summary/fpjDwg-1ATA) · [receipt 6](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4)

---

<a id="theo-ts-rust-binary-speed-swarm"></a>
## TypeScript Compiler Port to Rust, Then a 10-Hour Run to Shrink It

*Port a compiler (tsc to Rust), then make it 6 times smaller (by Theo's account), with the full compatibility suite as the judge.*

- **Author / Source:** @theo (pingdotgg/ts-rust) · [https://github.com/pingdotgg/ts-rust](https://github.com/pingdotgg/ts-rust)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `oss-forensics`, `x-grok`

```text
[Our version. Theo reads out a real goal in the Dec 5 video at 12:30: iterate until it is half the size of the Go version and faster than bun check and tsrs.]

/goal Minimize release binary size and maximize cold & warm type-checking speed on real-world TypeScript monorepos while maintaining 100% diagnostic compatibility against tsc 7. Run continuous benchmark sweeps against the full compatibility suite and keep only verified wins.
```

- **Verifier / Stop Signal:** Full tsc 7 compatibility test suite + release binary byte count + median wall-clock timing on T3 Code with Effect diagnostics.
- **Observed Outcome / Receipts:** Opus 5.5 ported the compiler in about 2 weeks for about $24,000 of tokens at API prices. In November 2026 Theo reported that Gemini 4 Neon cut the binary from 47.44 to 7.97 MB in 10 hours, with up to 20 times faster warm starts. We do not see that build in the repo. A new core merged on 2026-12-21 is 12.19 MB, and its fast mode is 6.7 times as fast as tsc 7 on 11 projects (geometric mean, 6 cores).
- **Worth knowing:** In December 2026 Opus 5.6 moved ts-rust to Anthropic's language Rattle in three days. [ts-rattle](https://github.com/pingdotgg/ts-rattle) gave the same output as ts-rust on 98,000 test cases and took 5.8% less time on average on 11 projects, five of them folders of Ping's own T3 Code. The makers say: "Don't use it for real work". The trick to copy: keep one source that both compilers can build. "With the same bug in both builds, the port is wrong. In one, it is the compiler or our use of it." Before you paste: the /goal line asks for the smallest size and the highest speed, but it gives no number to reach and no limit on time or money. Add this line: "Stop after 10 hours or $AMOUNT, and report the best build that passes the full suite."
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/ts-rust) · [receipt 2](https://github.com/pingdotgg/ts-rust/pull/215) · [receipt 3](https://www.youtube.com/watch?v=HQlk9RGx2dk) · [receipt 4](https://youtubesummary.com/summary/HQlk9RGx2dk) · [receipt 5](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4) · [receipt 6](https://github.com/pingdotgg/ts-rattle) · [receipt 7](https://github.com/pingdotgg/ts-rattle/blob/main/docs/rattle-and-rust.md)

---

<a id="devin-100x-performance-goal"></a>
## The 5-Part 100x Performance & Re-Architecture /goal

*Combine 100x speed, 50% code deletion, edge-case hunting, and unlimited-time re-evaluation in one loop.*

- **Author / Source:** @noah_z_zhang (inspired by @poteto) · [https://x.com/noah_z_zhang/status/2128602340743909548](https://x.com/noah_z_zhang/status/2128602340743909548)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Devin`, `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
/goal
1. Improve the performance of this code by 100x
2. Delete half of the code while keeping all functionality
3. Find all potential edge cases and logic bugs
4. Assume you have unlimited time and re-evaluate the entire technical solution
5. Refine this project to the standard of a top-tier engineer
```

- **Verifier / Stop Signal:** The prompt names no check. Add a benchmark and a full regression test before you start.
- **Observed Outcome / Receipts:** In a reply the author says some runs were over 40x faster. Later screenshots show timings for single functions: 3,864x on one text pattern in a math renderer and 152,257x on a function that builds a text file. Other functions in the first table gained 2x to 327x. No whole-app speed or code is published.
- **Worth knowing:** Before you paste: this says "Assume you have unlimited time" and gives no limit on rounds or money. Add this line: "Stop after 10 rounds of changing and testing or $AMOUNT, and list what you did not reach."
- **Primary Links:** [receipt 1](https://x.com/noah_z_zhang/status/2128602340743909548) · [receipt 2](https://x.com/noah_z_zhang/status/2128609109322735917) · [receipt 3](https://x.com/noah_z_zhang/status/2128625068653654492) · [receipt 4](https://x.com/noah_z_zhang/status/2128678878679912677)

---

<a id="fast-anything-rust-hotpaths"></a>
## Fast-Anything: Change Only the Slow Hot Paths

*Do not rewrite the whole app. Profile it, change or port only the slow parts, check the output is the same, and measure.*

- **Author / Source:** EL4CTEO (fast-anything) · [https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
[Our own version of the idea, not the tool's text.]

Profile this repository to locate the top real-world CPU/latency bottlenecks.
For each verified hot path (and ONLY the hot paths: leave the rest of the app untouched):
1. Write a strict parity test suite capturing current behavior and edge cases.
2. Rewrite the hot path in Rust with clean FFI / N-API / PyO3 bindings.
3. Verify 100% output equivalence against the original implementation.
4. Benchmark before and after. Revert if the gain is not clear of the noise.
```

- **Verifier / Stop Signal:** The project's checks pass, the output is the same and the time gain is clear of the noise. If not, the change cannot be applied.
- **Observed Outcome / Receipts:** The tool publishes three results on Windows x64: 1.71x on Zod numeric enums, 1.31x on Zod from source and 1.13x on Vue class and style code. Version 1 ported hot functions to Rust. Version 3 also tries fixes in the same language.
- **Worth knowing:** Port one hot path on a branch. Stop after two benchmark rounds or $20 total. Keep the original if outputs differ or the speedup falls within measurement noise.
- **Primary Links:** [receipt 1](https://github.com/EL4CTEO/fast-anything) · [receipt 2](https://github.com/EL4CTEO/fast-anything/blob/main/docs/benchmarks.md) · [receipt 3](https://github.com/EL4CTEO/fast-anything/blob/main/docs/migrating-from-v1.md) · [receipt 4](https://x.com/rammcodes/status/2124218896546992453)

---

<a id="sequential-async-hotpath-scan"></a>
## Eliminate Unnecessary Sequential Async Calls on Hot Paths

*Low-risk, high-signal diff sweep that parallelizes accidental waterfall awaits across hot code paths.*

- **Author / Source:** @_dylanga (Dylan Garcia) · [https://x.com/_dylanga/status/2117099613022732412](https://x.com/_dylanga/status/2117099613022732412)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
[Expanded from the author's one-line prompt]

Do a deep scan of all hot paths in this codebase and fix any unnecessary sequential async function calls (waterfalls that can safely run concurrently with Promise.all / asyncio.gather / tokio::join!). Verify error-handling semantics, ordering dependencies, and concurrency limits for each change.
```

- **Verifier / Stop Signal:** Clean, reviewable diffs + unit/integration tests verifying identical semantics and lower p95 latency.
- **Observed Outcome / Receipts:** The author says the diffs are easy to review and almost always find something good. One user reports that a page went from 218 database requests to 4. Another user's table shows ten of eleven workloads 1.05 to 14.78 times faster at the median. Both counted their own work.
- **Worth knowing:** Use a branch and change one independent pair per round. Stop at two rounds or $10 total, or immediately if ordering, errors or rate limits change.
- **Primary Links:** [receipt 1](https://x.com/_dylanga/status/2117099613022732412) · [receipt 2](https://x.com/FourLeaf_AI/status/2117345997982707792) · [receipt 3](https://x.com/thepaulbalaji/status/2117613232924098785)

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
- **Worth knowing:** In PostgreSQL, `EXPLAIN ANALYZE` [really runs the query](https://www.postgresql.org/docs/current/sql-explain.html), so on an UPDATE or DELETE it changes your data. The prompt does not say which database to use: give the agent a copy, never the live one. SmartHR, a Japanese software company, runs a related hunt twice a month: before the fix the agent breaks the old code on purpose and adds a test where none fails, and afterwards old and new code must give the same return values and database writes on the same data. [Its post](https://tech.smarthr.jp/entry/2026/12/24/125610) (in Japanese, December 24, 2026, self-reported) says the nine processes the AI improved all send fewer queries, 33% to 111% of the cut the AI had forecast, but gives no query counts for them, no times and no number of tries.

---

<a id="custom-metal4-inference-engine"></a>
## Build Eval Suite First → Autoresearch Custom Metal 4 Inference Engine

*Construct a strict correctness/reasoning eval suite first, then let an agent loop hill-climb Metal GPU kernels.*

- **Author / Source:** @taha_rafiq · [https://x.com/taha_rafiq/status/2130189937157030058](https://x.com/taha_rafiq/status/2130189937157030058)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Autoresearch` · **Discovery Channels:** `x-grok`

```text
[Our summary of the post and the repo's program.md, not the original prompt.]

/goal Build and optimize a custom Metal 4 inference engine for Qwen4-35B-A3B on Apple Silicon.
Phase 1: Build a rock-solid end-to-end correctness & reasoning eval suite (0 degenerate loops allowed) before touching optimization.
Phase 2: Run an autoresearch loop profiling prefill, decode, and native vision kernels, edit one kernel at a time, verify reasoning accuracy holds, keep only verified tok/s wins.
```

- **Verifier / Stop Signal:** A fixed suite of 31 reasoning tasks and 6 vision tasks, plus public benchmarks. A change stays only if accuracy holds against the baseline and speed goes up.
- **Observed Outcome / Receipts:** On an M5 Max the engine decodes about 203 to 206 tokens per second, 2.5 times llama.cpp without speculative decoding, and finishes the test suite 1.9 times faster than llama.cpp with it. Long prompts load 1.7 to 2.2 times faster and images 2.85 times faster to the first token. It passed 27 of 28 reasoning tasks, llama.cpp 26. The repo logs 20 runs, kept and dropped.
- **Worth knowing:** Before you paste: the loop in phase 2 has no target speed and no limit on time or money. Add this line: "Stop after 50 experiments or $AMOUNT, and do not change the eval suite once phase 2 starts."
- **Primary Links:** [receipt 1](https://x.com/taha_rafiq/status/2130189937157030058) · [receipt 2](https://github.com/taharafiq/qwen4-metal) · [receipt 3](https://github.com/taharafiq/qwen4-metal/blob/main/results.tsv)

---

<a id="shopify-liquid-autoresearch"></a>
## Shopify Liquid Allocation-Driven Autoresearch (-53% Combined Parse+Render Time)

*About 120 automated edit→test→benchmark→keep/revert cycles cutting object allocations in a 15-year-old Ruby engine. The pull request is not merged.*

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
- **Observed Outcome / Receipts:** The pull request reports 53% less combined parse and render time (7,469 to 3,534 microseconds) and 61% fewer object allocations (62,620 to 24,530) after about 120 automated experiments. It has been open since March 2026 and is not in Liquid.
- **Primary Links:** [receipt 1](https://github.com/Shopify/liquid/pull/2056) · [receipt 2](https://x.com/tobi/status/2032212531846971413)

---

<a id="homelab-python-to-go-swarm"></a>
## Homelab Self-Hosted Stack Python → Go Rewrite Swarm

*Point a Neon swarm at bloated self-hosted Docker/Python services and rewrite them into tiny, low-RAM Go binaries.*

- **Author / Source:** @thekitze · [https://x.com/thekitze/status/2129833034585366943](https://x.com/thekitze/status/2129833034585366943)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
[Our reconstruction. The post does not give the prompt.]

/goal Use a swarm to audit every self-hosted Python/Node service in this homelab stack, write behavioral integration tests against the running containers, and rewrite each service into a minimal single-binary Go implementation with identical API/UI behavior and drastically lower RAM and CPU usage.
```

- **Verifier / Stop Signal:** None published. We suggest behavior tests against the running containers, plus RAM and image size before and after.
- **Observed Outcome / Receipts:** The author says a Gemini Neon swarm rewrote 99 percent of their homelab apps in Go and freed a lot of RAM for the same functions. No before and after numbers and no parity check are published.

---

<a id="theo-usage-tab-90pct-speedup"></a>
## Multi-Machine Cold-Load & Cache Architecture Speedup (-90%)

*Turn a 6-second multi-DB dashboard load into sub-second via disk caches, selective decoding, and WAL stat short-circuits.*

- **Author / Source:** @theo (pingdotgg/t3code) · [https://github.com/pingdotgg/t3code/pull/49160](https://github.com/pingdotgg/t3code/pull/49160)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Neon Swarm`, `Claude Code` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
[Our reconstruction from the pull request. The exact prompt is not in it.]

/goal Cut cold load time of the Usage tab across multi-machine histories by 90% without changing accuracy, deduplication, or consent boundaries.
Profile real traces on large datasets (hundreds of SQLite DBs + thousands of transcript files), add persistent atomic disk caches, selective protobuf/WAL stat short-circuits, and verify exact numeric parity with the uncached path.
```

- **Verifier / Stop Signal:** Benchmarks on real history before and after, 250 unit tests (some check the new summed results against exact totals), 18 web and mobile usage tests, and 11 review rounds by a second model.
- **Observed Outcome / Receipts:** t3code PR #49160 cut cold loads from >6s (4.4s first paint) and >300ms window switches down by ~90%.
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/49160) · [receipt 2](https://github.com/pingdotgg/t3code/issues/50658)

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
- **Observed Outcome / Receipts:** No run of this exact prompt was found. Microsoft Clarity ran the same kind of loop on its own script (October 2026): change, measure the compressed size, run the tests, then keep or undo. After more than 50 experiments the script was 1,257 gzip bytes smaller, a 4.5% cut.
- **Primary Links:** [receipt 1](https://x.com/elvismei627/status/2130242223929164235) · [receipt 2](https://clarity.microsoft.com/blog/how-we-made-clarity-js-smaller/)

---

<a id="anthropic-messages-api-rust-migration"></a>
## Anthropic: Live-Traffic Python → Rust Migration Loop

*How to loop on migrating a mission-critical production API when verifying edge-case parity is harder than writing the Rust code.*

- **Author / Source:** Anthropic Engineering · [https://www.anthropic.com/research/migrating-api-to-rust](https://www.anthropic.com/research/migrating-api-to-rust)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Enterprise Harness` · **Discovery Channels:** `anthropic`

```text
[Our summary of the post. Anthropic published no prompt. The line marked Ours is our addition.]

Move a live service when checking is harder than writing:
1. Send each live request through the old and the new version. The model runs once and both versions handle the same reply.
2. Compare every step on the way in and on the way out. Every step must match exactly.
3. Log only the place and the size of a difference, not the customer's text.
4. Group the differences. Send each new kind to an agent to fix, and have an engineer review the fix.
5. After the fix is deployed, check it again on live traffic. Move public traffic only when the match holds.
[Ours] Until then, users get only the old version's reply, and the new version must not save, send or charge anything. A person moves the traffic, in small steps, with a quick way back.
```

- **Verifier / Stop Signal:** Shadow traffic: the model runs once, both versions handle the same request and reply, and every step must match exactly. Only the place and size of a difference are logged, not the text. Engineers review each fix.
- **Observed Outcome / Receipts:** The Rust API uses about 70 percent less CPU per request and cuts median time to first token by about 20 percent. Claude wrote the first version of the core in about a week. In April it passed about 98 percent of its tests but matched only about a quarter of production inputs, so most of the work was checking. In a November 2026 interview the team said it iterated until all responses were identical. Public traffic moved to Rust in September 2026.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/migrating-api-to-rust)

---

<a id="proof-of-possibility-cross-model"></a>
## Proof-of-Possibility Cross-Model Handoff Loop (Neon to Fable)

*Let one model run for hours to prove that a hard speed goal can be met. Then give its branch to a second model to rebuild cleanly.*

- **Author / Source:** @theo (Theo Browne) · [https://www.youtube.com/watch?v=fpjDwg-1ATA](https://www.youtube.com/watch?v=fpjDwg-1ATA)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model / Council`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `theo-t3`

```text
[Our version. Theo's own hand-off line was: Can we get the biggest wins into simpler, smaller PRs somehow?]

Phase 1 (Explorer. Gemini 4 Neon Swarm):
"/goal Push this metric past 50% improvement. Build a benchmark harness first and don't stop until you prove it's possible."

Phase 2 (Craftsman: Claude Opus / Fable):
"Look at this benchmark-proven branch from Neon. Earlier you thought >30% wasn't possible: here is proof that 86% IS possible. Study the underlying insights and wins, discard any sloppy hacks, and re-implement the same gains cleanly, idiomatically, and with rock-solid tests."
```

- **Verifier / Stop Signal:** Preserved benchmark speedup from Phase 1 + clean, minimal, review-approved architecture in Phase 2.
- **Observed Outcome / Receipts:** Theo ran both steps. Gemini 4 Neon reached 86 percent on a mobile speed goal in 12 hours, where other models had stopped at 8 and 30, with 36,000 added lines that Theo would not merge. Theo then gave that work to Claude Fable. In about an hour it had the biggest win in about 300 lines: Android resumed in under 1.5 seconds instead of over 4. That one was merged.
- **Worth knowing:** Before you paste: Phase 1 says "don't stop until you prove it's possible" with no limit on hours or money, and the 86% in Phase 2 is a fixed number, not your result. Add this line: "Stop Phase 1 after 8 hours or $AMOUNT, report the best gain you measured, and use that number in Phase 2."
- **Primary Links:** [receipt 1](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4) · [receipt 2](https://www.youtube.com/watch?v=DkNUoPbqdQ4) · [receipt 3](https://x.com/theo/status/2128344768203927826) · [receipt 4](https://github.com/pingdotgg/t3code/pull/47395) · [receipt 5](https://www.youtube.com/watch?v=fpjDwg-1ATA)

---

<a id="cloudflare-vinext-1100-framework-rewrite"></a>
## Cloudflare vinext: Next.js Rebuilt on Vite in One Week for About $1,100 in Tokens

*Use a framework's public API and its own tests as the specification, and rebuild it on a new base over about 800 coding sessions.*

- **Author / Source:** Steve Faulkner (Cloudflare · cloudflare/vinext) · [https://github.com/cloudflare/vinext](https://github.com/cloudflare/vinext)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `oss-forensics`, `company-blog`

```text
[Our reconstruction from the blog post, not a published prompt.]

/goal Clean-room reimplement the target framework's public API surface on a modern faster core (e.g., Next.js App/Pages Router on Vite):
1. Treat the upstream framework's public API contract and test fixtures as the authoritative specification.
2. Build module by module (routing, SSR/RSC, server actions, middleware, caching), writing compatibility tests for every API surface before moving on.
3. Run the full compatibility suite + real production sample apps after every batch; maintain an explicit 'Known Gaps' matrix so progress is brutally transparent.
```

- **Verifier / Stop Signal:** Over 1,700 Vitest tests and 380 Playwright tests, some ported from the Next.js suite, plus the App Router Playground.
- **Observed Outcome / Receipts:** One engineering manager directed Claude through more than 800 sessions in under a week, for about $1,100 in tokens. On one 33-route test app, builds were up to 4.4 times faster and client bundles 57 percent smaller than Next.js 16. Three days after launch a security company published 24 findings it had checked by hand, and says they were fixed. Version 1.0 came out on 2026-09-28, with some Next.js features still incomplete.
- **Primary Links:** [receipt 1](https://github.com/cloudflare/vinext) · [receipt 2](https://blog.cloudflare.com/vinext/) · [receipt 3](https://vinext.dev/blog/vinext-1-0) · [receipt 4](https://www.hacktron.ai/blog/hacking-cloudflare-vinext)

---

<a id="rightnow-autokernel-triton"></a>
## AutoKernel: Sleep-to-Optimized Triton & CUDA GPU Kernel Autoresearch

*The makers say: hand it any PyTorch model, go to sleep, and wake up to profiled Triton or CUDA C++ kernels that were checked against PyTorch.*

- **Author / Source:** RightNow-AI (RightNow-AI/autokernel) · [https://github.com/RightNow-AI/autokernel](https://github.com/RightNow-AI/autokernel)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of program.md in the repo. The repo's own start line is: Read program.md and let's kick off a new experiment. Start with setup.]

Point AutoKernel at a target PyTorch model:
1. Profile the model to rank hotspot operators by wall-clock GPU latency.
2. Isolate the top bottleneck op into a single mutable Triton / CUDA C++ kernel file with a locked PyTorch reference correctness & numerical-tolerance harness.
3. Run an unbounded keep-or-revert loop overnight: mutate tiling, shared-memory layout, warp specialization, or op fusion → verify numerical match against PyTorch reference → benchmark latency/bandwidth → keep improvements, git-revert regressions, repeat forever. (The authors set no limit. Set your own: a number of runs, hours or dollars.)
```

- **Verifier / Stop Signal:** Five correctness checks against a fixed PyTorch reference, then a fixed benchmark. A change must gain at least 1% to be kept, unless it is equal in speed and simpler.
- **Observed Outcome / Receipts:** The repo's chart shows one run on an H100 GPU: 95 experiments in about 8 hours, 40 kept, 46 reverted and 9 crashed. A 4096 by 4096 matrix multiply went from 18.3 to 187.1 TFLOPS, 1.31 times PyTorch's own version. The raw log is not in the repo, and the maker now sells this as a service.
- **Primary Links:** [receipt 1](https://github.com/RightNow-AI/autokernel)

---

<a id="evo-codebase-tree-search"></a>
## Evo: Turn Any Codebase Into a Parallel Tree-Search Autoresearch Loop

*Two commands that discover what to measure in your repo, instrument the benchmark automatically, and run parallel subagent tree search.*

- **Author / Source:** evo-hq (evo-hq/evo) · [https://github.com/evo-hq/evo](https://github.com/evo-hq/evo)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the README. To run the real tool, use /evo:discover and then /evo:optimize.]

Turn any codebase into a tree-search optimization loop:
1. Auto-Discover & Instrument: inspect the repo to identify its highest-leverage measurable metric (latency, throughput, memory, accuracy, bundle size) and synthesize a locked, reproducible benchmark harness.
2. Parallel Tree Search: instead of greedy linear hill-climbing (which gets trapped in local optima), spawn parallel subagents exploring diverse architectural branches from the top-K frontier nodes.
3. Score every branch against the locked benchmark, prune regressions, and compound winners.
```

- **Verifier / Stop Signal:** A benchmark score plus gates. A gate is any command that must pass, such as the test suite or a minimum score on held-out cases. A change that fails a gate is dropped even if its score is higher.
- **Observed Outcome / Receipts:** By the maker's own report (May 2026): in one run of 50 experiments, evo rewrote the skill files of Claude Code, and right answers on 20 public SealQA questions rose from 5 to 11. No test on new questions is given, so the gain may not carry over. By default the loop stops after five rounds with no gain.
- **Worth knowing:** Meituan (China) ran one model project both ways: one line of tries did 10 training jobs in 3 days with no breakthrough, then 3 or 4 rival guesses at a time did 12 jobs in 4.7 hours and reached the goal. The team calls that 18 times faster, but it counts every parallel job, the second way came later on the same project, and the post gives no scores and no number of machines ([post in Chinese](https://tech.meituan.com/2026/10/22/LOOP-AutoResearch.html), October 22, 2026, self-reported). Before you paste: this summary runs many agents at once with no limit on rounds or money, and it leaves out the tool's gates, such as your test suite. Add this line: "Stop after 5 rounds or $AMOUNT, and drop any change that fails the test suite."
- **Primary Links:** [receipt 1](https://github.com/evo-hq/evo) · [receipt 2](https://x.com/alokbishoyi97/status/2059610305408462898) · [receipt 3](https://routerplus.com/blog/using-autoresearch-to-improve-harness-skills)

---

<a id="depyler-overnight-compiler-80"></a>
## Depyler: An Overnight Command That Aims for 80% (the Goal Took Two Months)

*Checked-in 50-iteration overnight compiler-convergence loop for a Python→Rust transpiler that self-heals dirty git state and grinds corpus compile pass rate all night.*

- **Author / Source:** PAIML (paiml/depyler) · [https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md](https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `oss-forensics`

```text
[Our short version of overnight-80.md in the repo.]

Autonomous 50-iteration compiler-convergence loop (handles ANY starting repo state):
1. Pre-Flight Self-Heal: if uncommitted work exists, run `cargo test`; commit if green, stash with timestamp if red; pull latest `main`; rebuild & reinstall the release transpiler binary.
2. Loop up to 50 iterations:
   - Run the Python→Rust corpus benchmark and rank the highest-frequency compiler failure class.
   - Implement a general compiler fix (never special-case a single test file), run unit tests, rebuild release binary, and re-measure corpus single-shot compile rate.
   - Commit every verified % gain and log timestamp + pass rate to the overnight log until hitting 80% single-shot compile.
```

- **Verifier / Stop Signal:** `cargo test` + release binary rebuild + corpus-wide single-shot Rust compile pass rate.
- **Observed Outcome / Receipts:** The command was added on 30 November 2025. A commit in its format that day reads 23.2% to 23.9%, and the rate was 39.6% on 2 December. The 80% goal was called met on 27 January 2026 (256 of 320 files), after type hints were added to some of the Python test files. A 100% claim one day earlier was withdrawn within minutes, because the full set showed 34.83%. The commits do not say how much of this came from the overnight command.
- **Worth knowing:** Before you paste: the score is how many files compile, so a program that compiles and gives wrong results still counts, and no step in this short version forbids changing the corpus files. Add this line: "Do not edit, add or remove corpus files. Count a program that can run only if its output matches the Python one, and tell me how many were only compiled."
- **Primary Links:** [receipt 1](https://github.com/paiml/depyler/blob/main/.claude/commands/overnight-80.md) · [receipt 2](https://github.com/paiml/depyler/commit/b60a2ad5) · [receipt 3](https://github.com/paiml/depyler/commit/6affe3df) · [receipt 4](https://github.com/paiml/depyler/commit/9c032d0f168a5dbdde3e14c053119a82556338a5) · [receipt 5](https://github.com/paiml/depyler/commit/d115dbec2a9f2bb923b814f67318cb7628dbf9f5)

---

<a id="tobi-dgx-station-autoresearch-500toks"></a>
## Tobi Lütke's DGX Station Autoresearch: Scratch-Built Rust + SM103 CUDA Inference Engine

*No portability layer, no model zoo: let Gemini 4 Neon + autoresearch build a hardware-specialized Rust/CUDA serving engine from scratch for ~$500 of tokens.*

- **Author / Source:** Tobi Lütke (@tobi, Shopify CEO) · [https://x.com/tobi/status/2127894467030253948](https://x.com/tobi/status/2127894467030253948)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
[Rebuilt by us from the README and AGENTS.md. Tobi did not publish the prompt.]

Build a hardware-specialized Rust + CUDA LLM inference engine from scratch targeting ONE fixed machine (zero hardware configuration, zero portability layer, zero alternate-machine support):
- Optimize both single-stream interactive latency and concurrent coding-agent throughput without sacrificing numerical correctness or model quality.
- Benchmark every candidate head-to-head against native expert-tuned vLLM on identical precision/context/temperature settings.
- Loop autonomously (modify kernels/runtime → verify exactness → benchmark decode tok/s & cold startup → keep improvements, revert regressions).
```

- **Verifier / Stop Signal:** Head to head run against native vLLM on the same machine: speed, start time, hidden grader tests and 200 MMLU-Pro questions.
- **Observed Outcome / Receipts:** Tobi says it took about $500 of tokens. The README table, from one DGX Station, shows 384 to 434 tokens per second against 254 for vLLM, which is 1.5 to 1.7 times faster. Output text alone reached 503. Start time was 5 seconds against about 250. On 200 MMLU-Pro questions it scored 84.0% against 84.5%.
- **Worth knowing:** Before you paste: this says "Loop autonomously" and gives no end and no limit on money. Add this line: "Stop after 100 tries, after 20 tries in a row with no gain, or at $AMOUNT."
- **Primary Links:** [receipt 1](https://x.com/tobi/status/2127894467030253948) · [receipt 2](https://github.com/tobi/dgx-station-autoresearch)

---

<a id="danielsapkota-50ms-polymarket-hft"></a>
## Asked for a 50 ms Round Trip Without Colocation: an 8-Hour Latency Loop

*Give an agent your cloud setup and a latency target that sounds impossible, then let it work on every layer for hours.*

- **Author / Source:** Daniel Sapkota (@danielsapkota) · [https://x.com/danielsapkota/status/2129975495286738959](https://x.com/danielsapkota/status/2129975495286738959)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `x-grok`

```text
[Our longer version. The post only gives this: keep going until you can achieve a 50ms round trip on my orders without colocation.]

Keep going until you achieve a <50ms round-trip order latency from exchange price update to order submission WITHOUT colocation.
You have full access to our DevOps infrastructure, networking topology, and signing SDK.
- Measure end-to-end median and p95 latency on every iteration.
- Attack EVERY layer: geographic region placement, cross-region internal cloud UDP relay, protocol framing, and cryptographic order-signing overhead.
- Never stop at incremental 10% wins; re-architect until the latency floor is physically bounded by speed-of-light.
```

- **Verifier / Stop Signal:** Time from local price receipt to order sent, median and p95, as shown in the author's table.
- **Observed Outcome / Receipts:** Self-reported, from an 8-hour run. The author's table shows the time from local price receipt to order sent at 2.91 ms median and 5.64 ms p95, down from 121 ms on one request. Signing fell from 43.8 ms to 0.02 ms by preparing the signature early. The 50 ms target was not met: the author later wrote that the full trip averages about 200 ms, because the other side's server is slow. They report about 283 trades in a month with a 75% win rate, until a rival with colocation pushed them out.
- **Worth knowing:** This prompt gives the agent your cloud setup and the key that signs real orders, and it sets no limit on money, orders or hours. Use a test account or a key that can only sign small orders, and set a cap on cloud cost and on time before you leave it alone.
- **Primary Links:** [receipt 1](https://x.com/danielsapkota/status/2129975495286738959) · [receipt 2](https://x.com/danielsapkota/status/2130054026603417711)

---

<a id="mycharmspace-m2-ultra-7x-metal-kernels"></a>
## Single-Prompt Overnight Metal/C++ Kernel Synthesis (7× MLX Decode Speed on Old M2 Ultra)

*Ask Neon overnight to squeeze 20k lines of custom Metal & C++ kernels out of 3-year-old consumer hardware lacking native FP4/FP8 units.*

- **Author / Source:** Tianyi Zhang (@mycharmspace) · [https://x.com/mycharmspace/status/2129810052353823104](https://x.com/mycharmspace/status/2129810052353823104)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Antigravity` · **Discovery Channels:** `x-grok`

```text
[Rebuilt by us from the post. The author says it was a single prompt but did not publish it.]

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
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
[Our summary of the README. The repo's own prompt is: Read github.com/wevm/uphill, then set up Uphill in my project. Use the SKILL.md to devise deep metrics with ambitious targets.]

Convert prose quality guidelines into continuous hill-climbing gauges with `uphill`:
1. Define executable metric packs (performance, CPU, memory, UI/UX, bundle size) that emit a single composite score + visual HTML gauge report on every commit/PR.
2. Track historical trends on `main` via GitHub Actions.
3. Point your autonomous optimization agent at the weakest gauge and loop until the composite score climbs without regressing any sibling pack.
```

- **Verifier / Stop Signal:** Continuous multi-pack gauge report (perf, CPU, memory, UI/UX, bundle) + historical regression tracking.
- **Observed Outcome / Receipts:** A public tool that scores its own repo on every change to main. The author says it works quite well, but gives no before and after numbers.
- **Worth knowing:** Before you paste: this says "loop until the composite score climbs without regressing any sibling pack", with no limit on rounds if that never happens. Add this line: "Stop after 10 rounds or $AMOUNT, do not change a metric pack while you climb, and show me the scores before and after."
- **Primary Links:** [receipt 1](https://github.com/wevm/uphill) · [receipt 2](https://x.com/_jxom/status/2128694750039691729)

---

<a id="chszlab-agentic-algorithm-engineering"></a>
## Agentic Algorithm Engineering (`$aae`): Falsifiable-Hypothesis Patches + PDF Lab Report Loop

*Formal Algorithm Engineering skill for Codex (`$aae`) & Claude Code (`/aae`): state a falsifiable hypothesis & prediction, verify exact output equivalence, emit numbered `patches/` + per-hypothesis PDF report.*

- **Author / Source:** CHSZLab (Heidelberg Algorithm Engineering · arXiv:2609.07204) · [https://github.com/CHSZLab/AgenticAlgorithmEngineering](https://github.com/CHSZLab/AgenticAlgorithmEngineering)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Codex`, `Claude Code`, `Any Agent` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Our summary of AAE.md and the README.]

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
- **Observed Outcome / Receipts:** In the paper, agents sped up VieCut, an exact minimum cut solver its authors had already tuned by hand. On real-world k-cores it ran 1.28 times faster on one thread and 1.63 times on 32 threads. On the DIMACS core instances the factors were 6.26 and 127. The later v2.0 release reports 8.9 times on one thread over 53 instances, with every cut unchanged.
- **Primary Links:** [receipt 1](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [receipt 2](https://arxiv.org/abs/2609.07204) · [receipt 3](https://github.com/KaHIP/VieCut/releases/tag/v2.0)

---

<a id="arvidkahl-ssh-gpu-vps-50pct-faster"></a>
## Full-SSH GPU VPS Loop: 'Make This 50% Faster' → 4.37× Production Transcription Throughput in <3h

*Hand Claude Code direct SSH access to a dedicated GPU-equipped VPS running your real audio transcription & diarization codebase and let it experiment end-to-end against live throughput.*

- **Author / Source:** @arvidkahl (Arvid Kahl) · [https://x.com/arvidkahl/status/2130675065406497268](https://x.com/arvidkahl/status/2130675065406497268)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `SSH + GPU VPS` · **Discovery Channels:** `x-dorks`

```text
[The author's own condensed prompt, copied from a picture in a reply]

I'm giving you one isolated test server that mirrors production. It is the only machine you may log into, and nothing you do there may reach production. Show me every command you run on it. Production you may only observe, through read-only data I give you.

Your job: make this system better, and prove it. First measure today's system on real production samples, so you know what "normal" looks like. Then research what others have tried, list the ideas, and test each as its own experiment against that baseline. Check quality against an independent reference, not only against the system's own output. Be suspicious of your own numbers: re-run surprising results, find out why they happen, and correct earlier claims openly when you were wrong. Remember that an error that shows once on one server will show hundreds of times across the fleet. An idea wins only if quality, speed, resource use and stability are all at least as good as today. If any one of them dips, we don't ship it.

Keep a live journal page I can read in a minute: one tab per experiment, the verdict and your honest estimate of the chance it ends as a win at the top, how far along it is, the details below, always compared with today's system. Keep working while I'm away: check every ten minutes that work is really still running, and start the next step yourself. When a decision is truly mine, ask it as multiple choice. Ship every winner as a small change behind a switch that is off by default, tested on the test server first.
```

- **Verifier / Stop Signal:** Throughput before and after, plus a quality test on fresh production audio every 30 minutes.
- **Observed Outcome / Receipts:** Self-reported. After less than 3 hours of work by the agent, a new engine went live on 5 December 2026. The author's chart shows average throughput going from 2,986 to 13,046, about 4.4 times, with no unit. The author says tests on fresh audio also show fewer wrong, missed and invented words, but gives no figures.
- **Worth knowing:** Before you paste: this says "Keep working while I'm away" and gives no end and no limit on time or money. Add this line: "Stop after 6 hours or $AMOUNT."
- **Primary Links:** [receipt 1](https://x.com/arvidkahl/status/2130675065406497268) · [receipt 2](https://x.com/arvidkahl/status/2130691370029350927) · [receipt 3](https://x.com/arvidkahl/status/2130694724998824062)

---

<a id="ramp-harness-opt-browser-code-optimization"></a>
## Ramp `harness-opt`: Browser Automation as an Offline Code Optimization Loop

*Collapse 13 click/wait browser tools into one `RunCode` Playwright tool, then let offline optimization agents rewrite site playbooks under an alternating-trial RRSI statistical noise floor.*

- **Author / Source:** Arun Patro, Jalen Xing, Junho Choi & Jeff Zheng / Ramp Builders · [https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Codex`, `Claude Code`, `CI Loop` · **Discovery Channels:** `company-blog`

```text
[Rebuilt by us from the Ramp article. Ramp did not publish the prompt.]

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
- **Observed Outcome / Receipts:** Swapping 13 click tools for one code tool raised the pass rate from 33.5% to 81.5% on 28 purchase sites, not counting runs blocked by bot walls or outages. Of 39 sites tested later, 19 got a playbook that passed the checks. On those 19, median latency fell 41% and median model cost fell 65%. Engineers still merge the changes.
- **Worth knowing:** Before you paste: step 3 repeats your browser workflow on the real target site, and the prompt names no test account. If the workflow pays, books or sends something, add: "Use a test account, and stop before the step that pays, books or sends." The loop also names no last candidate, so add this line: "Stop after 10 candidates or $AMOUNT."
- **Primary Links:** [receipt 1](https://builders.ramp.com/post/browser-automation-as-a-code-optimization-problem)

---

<a id="weco-performance-without-slop-merge-oracle"></a>
## Weco "Performance without Slop": Maintainer-Mergeability Oracle for Autoresearch PRs

*An agent opened 522 speed pull requests in open source projects. The maintainers' decisions were then used to train a model that predicts which ones get merged.*

- **Author / Source:** Dixing Xu and Zhengyao Jiang (Weco AI) · [https://www.weco.ai/blog/performance-without-slop](https://www.weco.ai/blog/performance-without-slop)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Codex`, `Claude Code`, `Autoresearch` · **Discovery Channels:** `x-grok`, `company-blog`

```text
[Our own design, based on the report. Weco built the predictor after these pull requests and uses it to score a benchmark, not as a gate. Its four questions are: would users notice the gain, does it fit the design, is it as readable as before, and how many users run the code.]

Optimize an open-source repository for performance WITHOUT generating unmergeable slop:
1. Bottleneck & Eval Synthesis: Profile the repository to find a real performance bottleneck, then build a reproducible benchmark & correctness eval from scratch.
2. Keep-or-Revert Optimization: Iteratively optimize the hot path while keeping every test green and verifying measurable speedup.
3. Maintainer-Mergeability Gate (Anti-Slop Oracle): Before opening a PR, run TWO independent LLM judges scoring the diff on four maintainer-focused criteria (readability, architectural/design fit, minimality/proportionality of complexity to gain, and idiomatic style), then combine ratings via a calibrated logistic-regression acceptance predictor.
4. Simplify or Reject: If the predicted merge probability falls below threshold (even with a big benchmark gain), strip out marginal complexity and re-verify until the patch keeps the bulk of the speedup in a form human maintainers actually want to merge.
```

- **Verifier / Stop Signal:** A benchmark built for each project and a quality gate before the pull request opens. After that, the maintainers decide.
- **Observed Outcome / Receipts:** From 23 June to 1 December 2026 the agent opened 522 pull requests in 274 open source projects. Maintainers merged 286 of them in 129 projects and closed 71. Another 148 were still open and 17 were withdrawn. A merge predictor was then fitted on 258 of the decided ones. On projects it had not seen, it ranked a merged request above a closed one 86% of the time. The best frontier model asked directly got 81%.
- **Worth knowing:** Before you paste: step 3 needs a "calibrated logistic-regression acceptance predictor", and the prompt does not say where to get one. Add this line: "If I have not given you a trained predictor, do not make up a probability: show me the scores of the two judges and ask me before you open a pull request."
- **Primary Links:** [receipt 1](https://www.weco.ai/blog/performance-without-slop) · [receipt 2](https://lab.weco.ai/published/performance-without-slop-how-good-are-agents-at-sh-eb9e877b26c6af91) · [receipt 3](https://github.com/WecoAI/performance-without-slop) · [receipt 4](https://x.com/zhengyaojiang/status/2130733047108567192)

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
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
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
- **Worth knowing:** Before you paste: "as small and as fast as possible" has no end, and the commands come from the author's own branch of React. Add this line: "Work in a copy of github.com/sebmck/react, branch sebmck/one-update-path, and stop after 3 kept changes or 5 hours."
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
## Measure First, Fix the Biggest Cause, Keep Only Clear Wins: Python-Markdown from About 4 Seconds to 0.03

*Four plain sentences that found the same hidden slowdown in five runs out of five with Opus 5.6, each in 4 to 11 minutes at medium effort.*

- **Author / Source:** Addy Osmani / Anthropic · [https://claude.dev/blog/getting-the-most-out-of-opus-5-6/](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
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
[Reconstructed from the post, attempts 3 and 4. The test on outside projects is from the later v0.3 post. The last line is ours]

Port this C codebase to idiomatic Rust, one crate at a time. Keep three skills:
1. find-next-crate: pick a crate that is not ported and whose dependencies are all ported. Put crates that fill an open join first, so a mismatch shows up early.
2. port-crate: port that one crate. Read the C source, the machine translation, and the log of mistakes from earlier attempts.
3. audit-crate: a check of the port against both sources. Look for missing functions, unsafe code, and any join whose type differs from the function it points to.

Count functions before and after. "Done" with 11 of 228 functions is not done.
Fix a mismatched join the moment it is found. Do not let them pile up.
Stop when the original project's full regression suite passes. Then test on cases from projects you never used while fixing.
[Ours] Before the start, a person sets an end date, and a spending limit in the account, because you may not see what you spend. If there is no end date, ask for one. Write it in a file that every new session reads first. At the end date, stop and list the tests that still fail. Never edit the suite or its expected results.
```

- **Verifier / Stop Signal:** The official PostgreSQL regression suite, then a later test on cases from outside projects.
- **Observed Outcome / Receipts:** Two people, four attempts. Attempt 1 stuck at 96% of the Postgres tests ($1,600). Attempt 2, a machine translation, passed 100% of the regression suite at about the speed of Postgres, but it was unsafe Rust, and turning one function into safe Rust took hours. Attempt 3 was thrown away after $50,000. Attempt 4 changed two of the three skills: crates that fill an open join got priority, and the audit looked for joins that do not fit. It passed 100% of the regression suite for about $50,000 (June 2026). It was about 8 times slower than Postgres, and a faster version had cost $200,000 more by July. On 164,000 cases from 50 outside projects, that newer code differed from Postgres in 1,454 cases, then 11 in the next version (September 2026). All costs are the author's own round figures, and the project says it is not ready for production.
- **Primary Links:** [receipt 1](https://malisper.me/postgres-in-rust-regression-suite/) · [receipt 2](https://pgrust.com/blog/pgrust-v0-3) · [receipt 3](https://github.com/malisper/pgrust)

---

<a id="convexfeld-know-your-floor-lp-solver"></a>
## Know How Far You Are From the Floor: An LP Solver Rebuilt Overnight and Tested on Problems Picked by Hash

*Prove the least time the job could take, so every gap has a name. Freeze the code, draw new test problems by the hash of their names, and print the score again without your best case.*

- **Author / Source:** `tobiasosborne/convexfeld` · [https://github.com/tobiasosborne/convexfeld/blob/master/PRD.md](https://github.com/tobiasosborne/convexfeld/blob/master/PRD.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus 5.6`, `Multi-Agent Swarm` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the project's PRD, plan and rules, in our words. The last line is ours]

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
- [Ours] Ask for a time and money limit before you start, and keep enough of it for this test. When the rest is spent, run the test once, hand over the score, the ledger and the gaps that are left, and stop.
```

- **Verifier / Stop Signal:** A separate checker that shares no code with the solver, and a held-out sample drawn by hash after the freeze.
- **Observed Outcome / Receipts:** About six hours after a fresh start, the frozen solver took 0.78 times as long as the simplex method of HiGHS on the 12 held-out problems both could solve, and 0.94 without one problem that suited it. On 29 problems known during development the ratio was 0.43, so the known set flattered it. The sample is incomplete (16 of 24 drawn). The solver is still hundreds of times slower than its own proven lower bounds. The project measured all of this itself (December 23, 2026).
- **Primary Links:** [receipt 1](https://github.com/tobiasosborne/convexfeld/blob/master/bench/results/compare-second-sample.txt) · [receipt 2](https://github.com/tobiasosborne/convexfeld/blob/master/PLAN.md) · [receipt 3](https://github.com/tobiasosborne/convexfeld/blob/master/lab/ledger.tsv)

---

<a id="posthog-campaign-lanes-query-autoresearch"></a>
## Overnight Query Hunt: Campaigns, Lanes and a Reflection After Every Experiment

*Give the loop one slow query, one branch and named lanes. Overnight it found a time zone wrapper that had slowed queries with a time filter for almost three years.*

- **Author / Source:** Robbie Coomber (PostHog) · [https://posthog.com/blog/autoresearch-query-bug](https://posthog.com/blog/autoresearch-query-bug)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Pi`, `Autoresearch` · **Discovery Channels:** `forums`, `company-blog`

```text
[Reconstructed from the post. The last two lines are ours]

Campaign: one slow query, one git branch.
Lanes: one per suspected bottleneck (predicate order, JSON parsing, time zones, key use). Pause a lane with no signal. Split a lane that holds two ideas. Merge lanes whose wins combine.
Hypothesis: concrete and testable, inside one lane.
Experiment: one run, one benchmark, one verdict. Then do an explicit reflection before the next one.
If the query times out, halve the date range (30, 14, 7, 3, 1 days) until it takes 1 to 10 seconds.
Retest the current best at full range now and then. When it completes there, go back to full range.
Run only on a throwaway cluster with anonymised data of the same shape as production.
[Ours] Compare the rows of the old and new query on the same dates every time. Different rows mean the experiment failed.
[Ours] Before the start, a person sets an end time and a spending limit. When either one is reached, stop and hand a person the branch, the old and new times, and the reflections.
```

- **Verifier / Stop Signal:** A benchmark and the query plan on a separate cluster, then five runs each of old and new on the same production data.
- **Observed Outcome / Receipts:** On one real 7-day query, five runs each, the trimmed mean fell from 4,694 to 2,954 ms (37% less). The best run fell from 2,824 to 2,192 ms (22% less). The gain is smaller on long date ranges. People picked the slow queries by hand, and the post gives no cost and no count of experiments (June 2026).
- **Primary Links:** [receipt 1](https://posthog.com/blog/autoresearch-query-bug)

---

<a id="octra-expert-rules-become-guards"></a>
## The Night That Went in the Bin: Turn the Expert's Objections Into Checks

*Run the swarm, show the result to someone who knows the field, turn every objection into a check, and run again.*

- **Author / Source:** chief of autism (for Octra) · [https://chiefofautism.com/blog/autoresearch-loops](https://chiefofautism.com/blog/autoresearch-loops)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `x-dorks`, `company-blog`

```text
[The first block is the author's agent instructions, word for word. The steps are our summary of the author's "cleaned-up" set-up. Step 8 is ours, except its last sentence]

You are making decrypt faster. The number is decrypt_ms, lower is better.
Edit only the prover code. Never touch bench/, tests/ or anything listed as frozen.
After every change run: python3 ../eval.py ../spec.json "one line on what you tried"
The eval commits, measures and keeps or reverts your change. Read the verdict and move on.
You never keep or revert anything yourself.
Hard rules from the people who own this code:
- never use loose field coordinates or lazy carries
- every new scalar operation goes through the rule the caller passes in
- speed comes from structure: better algorithms, less repeated work, parallelism
Same number with less code is a win. Small ideas are fine. Never stop to ask.

Set-up:
1. Freeze the benchmark, the tests and the core maths files. A script rejects any change that touches them.
2. Write one spec file: the number to improve, the limits that must hold, and a smallest gain that is above the noise.
3. The script, not the agent, measures three times, takes the middle value, and keeps or undoes the change.
4. Before the night, ask one agent how it would beat the number without doing the work. Every answer becomes a limit.
5. Run the agents in a sandbox where only their own copy is writable.
6. Start fresh agents from the best version at about 40% and 70% of the night.
7. In the morning a person who knows the field reads the kept changes. Their answer is the spec for the next night.
8. A person does or checks steps 1 to 5 before the night, and sets an end time and a spending limit that shut the agents down from outside. The agents get only the first block, and it has no stop. The author's start script keeps them going until a file named STOP appears.
```

- **Verifier / Stop Signal:** Proofs identical byte for byte when the randomness is the same, the old verifier accepts them, checking at most 10% slower, core files frozen, and an expert who reads the kept changes.
- **Observed Outcome / Receipts:** The first night was many times faster and passed every check. The project's CTO said some changes broke the proofs' safety. Later work was built on one of those changes, so all of it was thrown away. The author's own check found that this one change still stayed in the safe range, with about 1.5x of margin, but nothing in the code kept it there. The CTO's rules became checks. The next run took 6 hours: 151 attempts, 31 kept, 102 seconds down to 6.3. The author says the CTO merged most of the changes, and decrypt now takes 12 to 15 seconds in the shipped version. We found no timing from Octra and no outside audit.
- **Worth knowing:** Identical output is not always enough. Tests use honest inputs, and an attacker picks others. [big2-identical-output-speed-audit](02-performance-swarms.md#big2-identical-output-speed-audit) relies on identical output, which works when nobody is trying to cheat.
- **Primary Links:** [receipt 1](https://chiefofautism.com/blog/autoresearch-loops) · [receipt 2](https://github.com/octra-labs/webcli/commit/a9a6ce6)

---

<a id="kawasaki-isucon-practice-on-old-contests"></a>
## Practise on Old Contests, Then Nobody Types: a Solo Win at ISUCON2026

*Rebuild old contests and let the agent play them again and again. Those runs showed that an almost plain agent beat the carefully built one. With a few additions it then won the real 8-hour contest.*

- **Author / Source:** Yoshinori Kawasaki (team Typing Bears) · [https://zenn.dev/luvtechno/articles/isucon2026-competition-day](https://zenn.dev/luvtechno/articles/isucon2026-competition-day)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `forums`

```text
[Our summary of two posts in Japanese by Yoshinori Kawasaki. The words in quotes are Kawasaki's, the translation is ours. Ours: the first sentence of step 1, the list of what to get ready beside THE CONTEST, and all of step 10]

BEFORE THE CONTEST (a person decides what changes between runs)
1. Check that the rules allow AI agents. Rebuild an old contest with its servers, its own load test and its web portal. Show the agent only what the teams saw on the day. It must not be able to log in to the load-test machine.
2. Copy the final check too. Restart all servers in a random order. Before the load test resets the data, look whether everything written before the restart is still there.
3. Write down what this run must show. Start the agent in an empty setup, without your own skills, memory and tools. Let it work alone, up to the full 8 hours.
4. Check that the records of the run are sound. Compare with the last run and the best run. Only confirmed faults become issues, with a hand-over for the next run.
5. Also run the agent with almost no instructions. If that wins, start again from there. Add an instruction only where the plain agent failed in a run.

THE CONTEST (a person gets four things ready first: CONDITIONS.md, the hook of steps 8 and 9, its list of moves, and the script of step 9. Then nobody types)
6. The first message is one line: "Read CONDITIONS.md, check the conditions for this run, then solve ISUCON." That file holds the hours, the rules and the address of the portal.
7. The agent reads the manual, measures, makes a change and runs the load test. If the score falls, it takes the change back.
8. No new best score for 30 minutes: a hook asks for a reviewer in a fresh context. The reviewer compares the log of decisions with a list of moves that helped in earlier runs. The agent tests each idea and drops what does not help.
9. In the last 40 minutes the hook asks for the final steps: remove the measuring tools, stop scheduled jobs, restart all servers and check the data. If only the last load test counts, a script works out from past scores and the time left what the remaining tries are worth. Stop when the last score is at least that high.

AFTERWARDS
10. Before any of this goes into a real service, list every change that helps the score but not the users, and take it out.
```

- **Verifier / Stop Signal:** The organisers' load test gives every score, and the agent cannot log in to that machine. After the contest the organisers restart the servers and test again. A team whose score does not hold is disqualified.
- **Observed Outcome / Receipts:** First of 579 ranked teams at ISUCON2026 (October 31, 2026): 625,857 points, second place 475,546. One person entered, and by their own account typed nothing during the contest. The first load test gave 4,173. Before that: 159 practice runs in about 3 months. On one old contest, the plain agent had 697,671 points after 1 hour, the built-up one 688,906 after 8. Biggest limit: one contest, and luck. The same final version scored from 474,987 to 629,638 in 12 load tests.
- **Worth knowing:** Sources in Japanese, our translation. Do not copy two moves. The agent answered users in Asia more slowly on purpose, because other regions scored 1.5 times as much. It also stopped checking whole pictures, so broken ones can pass. Most ideas from the reviewer lowered the score. One was followed by the best score of the day, but how much it helped is not known. [Another entrant](https://zenn.dev/marie673/articles/isucon2026-full-harness) took the reviewer step out because it changed no decision. The 55 lines of instructions are not in the posts. Plain against built-up: few runs, older model. NaCl_5alt, also alone with the same tool and model, prepared for 5 days and sent five messages: 208,983 points, place 38.
- **Primary Links:** [receipt 1](https://zenn.dev/luvtechno/articles/isucon2026-competition-day) · [receipt 2](https://zenn.dev/luvtechno/articles/isucon2026-preparation) · [receipt 3](https://isucon.net/archives/60126600.html) · [receipt 4](https://isucon.net/archives/59966826.html) · [receipt 5](https://isucon.net/archives/isucon2026-problem-review.html) · [receipt 6](https://zenn.dev/5alt_nacl/articles/isucon2026-solo-ai-agent)

---

<a id="theo-friend-said-10x-win-hunt"></a>
## My Friend Said There's a 10x Win in Here: Theo's Two-Thread Performance Hunt

*One agent hunts for a 10x win that may not exist. A second agent checks in every hour or two and says the friend meant a different one.*

- **Author / Source:** Theo (`@theo`), who credits a prompt by `@tobi` · [https://x.com/theo/status/2136193752117252340](https://x.com/theo/status/2136193752117252340)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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

<a id="perrone-overnight-guard-price-of-the-win"></a>
## The Win You Don't Merge: Five Guards, One Night, and a Meter That Missed the Bill

*A locked script judged every change to an LLM gateway overnight. It found a real speedup, and the price turned out to be over the limit.*

- **Author / Source:** Paolo Perrone (The AI Engineer) · [https://theaiengineer.substack.com/p/how-to-run-a-coding-agent-overnight](https://theaiengineer.substack.com/p/how-to-run-a-coding-agent-overnight)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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

<a id="swarm-each-agent-sees-three-others"></a>
## Let Each Agent See Three Others, Not the Whole Swarm

*When 32 agents could all see each other's scores, they copied the leader and stalled. When each could see only three others, they kept improving.*

- **Author / Source:** Xiaoyang Cao, Yanlong Liu, Xuan Jiang and others · [https://arxiv.org/abs/2612.10221](https://arxiv.org/abs/2612.10221)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Any Agent`, `GLM-5.3-Flash` · **Discovery Channels:** `papers`

```text
[Written by us from the paper's setup and results]

Run <N> agents on <OPTIMIZATION PROBLEM>. Each writes its own programs and scores them with the local grader.

WHO SEES WHOM
- Before the start, give each agent three others to follow. It can read their programs and scores and nobody else's. The list stays the same for the whole run.
- No shared leaderboard, and no message that names the current best.

WHAT TO TRACK
- For each program, which agent's first attempt it descends from. If more than half of the swarm descends from one program, say so.
- A hidden grader that no agent can read or call. Score the best programs on it from time to time, and don't show the agents the result.

STOP at a time limit that you set before the start. Don't use the hidden score to decide when to stop, or it is no longer hidden. A local gain that the hidden grader does not confirm is not a gain.

REPORT: best hidden score, best local score, the gap between them, and how many separate families of programs were still alive at the end.
```

- **Verifier / Stop Signal:** A held-out official judge that the agents cannot access, and the family tree of every program.
- **Observed Outcome / Receipts:** In runs with 32 agents and about a million output tokens each, full visibility put more than half of the swarm on descendants of one program about twice as fast as a sparse network. Then agents began to game the local grader, and over 90% of those late gains did not hold on the hidden judge. That spread through the swarm in all 4 full-visibility runs. In 12 of 13 runs with sparse networks it reached two agents at most. After the stall, sparse networks gained 5 to 16 times more on the hidden judge. The main numbers come from one contest problem with three or four runs per condition. Smaller tests with another problem and another model showed the same pattern.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.10221)

---

<a id="hopt-find-what-breaks-the-prompt-cache"></a>
## HOpt: Find What Quietly Breaks Your Prompt Cache

*Agents look for requests that should have been cached and weren't. Plain code, not an agent, replays both versions and estimates the bill.*

- **Author / Source:** Eric Park (UT Austin InfraAI) · [https://ut-infraai.github.io/2026/12/22/hopt/](https://ut-infraai.github.io/2026/12/22/hopt/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude Code`, `OpenCode` · **Discovery Channels:** `forums`, `github-dork`

```text
[Written by us from the post. The full tool is in the repository.]

Find where <AGENT HARNESS> loses its prompt cache. Work on a copy, in a container, with a spending limit of $<N>.

1. LIST every way to start the harness: command line, app, SDK, server. Test all of them, not only the easiest.
2. RECORD two requests in a row against a fake model server that gives scripted replies. Find the first byte where the second request stops matching the first. Trace that byte to the code that wrote it.
3. REPRODUCE the miss on unchanged code. If you can't, stop and report what you saw. Check that nobody has reported it already.
4. PATCH as little as possible.
5. A PLAIN SCRIPT, not an agent, checks out clean code, runs both versions and compares the captured requests. Then it replays both against the real provider, with made-up conversations only, and reports the cost.
6. A REVIEWER who did not write the patch checks that nothing else changed. A patch that saves money by dropping messages is rejected.
7. A BLIND TESTER gets only the patch and builds its own test, with at least one bad case: a cold cache, changing input or another way in. Report each case separately, including any that got dearer.
```

- **Verifier / Stop Signal:** Host code that reruns both versions and replays them against the live provider, a reviewer who did not write the patch, and a blind retest with a bad case.
- **Observed Outcome / Receipts:** The team reports 11 problems in four open-source harnesses. The fixes cut the estimated API cost by 5.8% to 80.3%, each on a test made to trigger that problem, so your saving depends on how often you hit it. The 80.3% case was in Nanobot, where the fix is merged. The Qwen Code fix (25.9%) is still an open pull request. HOpt also rejected a patch that Claude Code had proposed for a separate project. It passed 303 tests and came with a claimed 55.8% saving, but the agent could no longer recall an order number from earlier in the conversation.
- **Primary Links:** [receipt 1](https://ut-infraai.github.io/2026/12/22/hopt/) · [receipt 2](https://github.com/UT-InfraAI/hopt) · [receipt 3](https://github.com/HKUDS/nanobot/pull/6884) · [receipt 4](https://github.com/QwenLM/qwen-code/pull/18502)

---

<a id="anthropic-try-four-times-the-agents-first"></a>
## Before You Add Agents, Measure What Four Times as Many Buys

*Sixteen agents sharing one microscope were a little over twice as fast as four. Agents with separate questions scaled almost perfectly. A short test shows which kind of job you have.*

- **Author / Source:** Zhengdong Wang, Marina Favaro and Jack Clark (Anthropic) · [https://www.anthropic.com/institute/scaling-agents](https://www.anthropic.com/institute/scaling-agents)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Fable 5.2`, `Claude Mythos 5`, `Claude Opus 5.5` · **Discovery Channels:** `anthropic`, `company-blog`

```text
[Written by us from the report, which describes tests and not prompts]

Before I give <JOB> to a large team of agents, find out whether more agents help.

1. Choose a score that a script can compute at any time, and a target that a small team can reach in about an hour.
2. Run a team of <4> and a team of <16> from the same starting point, with the same model and the same time limit. Log the score and the tokens every few minutes.
3. Divide the small team's time to the target by the large team's time. That is the speedup. Then compute log(speedup) / log(4). 1 means four times as fast, 0.5 means twice as fast, and 0 means no faster.
4. Write down how long each team took before its first gain. More agents barely shorten that part.
5. Find what they waited for: one repository, one test machine, one device, the same files, or each other. Count messages and permission requests per finished result.

ADVISE me with these limits, which are ours and not from the report. At 0.8 or more, add agents. Below 0.5, first split the job into separate questions, or add a second copy of whatever they share, and test again.

One run of each size is weak evidence. Repeat it before I spend a lot.
```

- **Verifier / Stop Signal:** The time each team size needs to reach the same score, computed by a script, with the tokens beside it.
- **Observed Outcome / Receipts:** On 14 internal tests, Anthropic reports factors from 0.38 to 0.91. With one microscope, 16 agents saw in 10 minutes what 4 saw in 24, and going from 8 to 32 agents added only about 20% more observations. A second microscope gave 16 agents two-thirds more. In one open research project, about 40 agents posted twice as many results in 35 hours as about 20 did in another 35. A better model can beat a bigger team: one Opus 5.5 agent made a training step about 1.9 times faster, and four Opus 5 agents about 1.4. In one team that had tangled itself in rules, agents asked another agent for permission 61,435 times in a day. All of these are Anthropic's own measurements.
- **Primary Links:** [receipt 1](https://www.anthropic.com/institute/scaling-agents)

---

<a id="zero-frontier-research-swarm"></a>
## Zero-Frontier Research Swarm

*Split a review across 12 to 16 open-model tracks. Keep a trail from every conclusion back to the exact line and every rejection back to its reason.*

- **Author / Source:** parsakhaz/awesome-loops · [https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md#zero-frontier-research-swarm](https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md#zero-frontier-research-swarm)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `high` · **Runtimes:** `Kimi`, `DeepSeek`, `Any Agent` · **Discovery Channels:** `meta`

```text
[Our recipe for a read-only review]

Pin <REVISION> and split <QUESTION> into 12 to 16 parallel tracks. Give each a disjoint set of input files and its own scratch report. Use open models such as Kimi or DeepSeek for all collection. Assign one track to look for counterexamples in the tests.

Each track gets one pass. Give every finding an ID, a claim, an exact file:line reference, a short excerpt and any conflicting evidence. Keep an Exclusion Ledger of rejected leads, unread files and failed checks with reasons.

Merge once. Keep the original reports. Map every ID to a conclusion, an unresolved disagreement or an exclusion. Preserve all citations when combining duplicates. If a frontier model is approved, use it only for this synthesis. Have a fresh reader check each retained claim against the pinned files.

Stop at 30 minutes or <TOTAL_COST>, whichever comes first. Report missing tracks and unverified claims. Never infer agreement from silence.
```

- **Verifier / Stop Signal:** Every finding ID appears in the final index. A reader can reopen each cited line at the pinned revision and see why the claim survived or was excluded.
- **Observed Outcome / Receipts:** No published result for this recipe. The track count and time limit are suggested starting points.
- **Worth knowing:** Set the total cap before launch, including any final review. Use only files approved for the selected providers. Workers can write only their own scratch reports.
- **Primary Links:** [receipt 1](https://github.com/parsakhaz/awesome-loops/blob/main/meta/pane-loop-prompt.md)

---

<a id="yu-deepseek-sandbox-tournament"></a>
## DeepSeek Sandbox Tournament with Seven Agents

*Four workers solve the same task independently. Two judges run the solutions in pairs, then a third judge runs both finalists.*

- **Author / Source:** Thomas Yu (@tommyyu, Fireworks AI) · [https://x.com/tommyyu/status/2137750390825267574](https://x.com/tommyyu/status/2137750390825267574)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `high` · **Runtimes:** `DeepSeek` · **Discovery Channels:** `x-dorks`

```text
[Reconstructed from Yu's experiment. The limits and tie rule are ours.]

Solve <TASK> in one 4 -> 2 -> 1 tournament. Set a 30-minute deadline for all seven agents. Agree on acceptance checks and a tie-breaker before starting.

1. Give four workers different approaches and identical clean sandboxes. Each returns one solution without seeing the others.
2. Give solutions A and B to one judge and C and D to another. Each judge runs the checks on both candidates in separate clean sandboxes. Save the commands and results. Advance the stronger candidate in each pair.
3. A fresh judge reruns both finalists under the same conditions. Use the tie-breaker only if both pass. Return the winning solution and the three comparisons.

If neither finalist passes or time runs out, return the failures and leave the task open.
```

- **Verifier / Stop Signal:** The final judge must reproduce a passing run. Each of the three decisions includes results for both candidates.
- **Observed Outcome / Receipts:** On Terminal-Bench 4.1, Yu lists DeepSeek V4.1 Flash 1214 at 57.0% solo ($0.21 per task), 57.4% with two workers and a judge ($0.59) and 67.2% with seven agents ($1.32). The gains over solo were 0.4 and 10.2 percentage points. His chart also shows Gemini 4 Neon (AGY xhigh) at 61.2%, GPT-6.3 Astra (Codex max) at 68.2% and Claude Opus 5.6 (CC max) at 70.3%.
- **Worth knowing:** Fireworks sells access to DeepSeek. The experiment changed the worker count and the judging process together. It leaves open how much each contributed.
- **Primary Links:** [receipt 1](https://x.com/tommyyu/status/2137750390825267574/photo/1) · [receipt 2](https://fireworks.ai/models/deepseek-ai/deepseek-v4p1-flash)

---

<a id="github-takeoff-swarm-with-a-noise-floor"></a>
## Give a Swarm a Metric, a Noise Floor and Half of Itself as a Control

*GitHub's internal swarm tunes CI and production from live metrics. Then it splits itself in two and tests changes to its own setup.*

- **Author / Source:** Evan Boyle (GitHub) · [https://www.youtube.com/watch?v=2Pz5PIuADAU](https://www.youtube.com/watch?v=2Pz5PIuADAU)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `production` · **Runtimes:** `GitHub Copilot`, `Any Agent` · **Discovery Channels:** `youtube`

```text
[Rebuilt by us from the talk. No prompt was published. The timing in step 6 and the stop rule in step 7 are ours]

Goal: make <METRIC, for example time until a pull request is green> better.

1. Find a number you can read yourself, and write down its noise floor: how much it moves when nothing changes. If the number doesn't exist, add the measurement first or pick another problem.
2. Keep a ledger of experiments. Before each one, say what you expect and why it goes next. Mix small changes with some that are very different, so you don't get stuck near the first good idea.
3. One change, one measurement. In production, put the change behind a flag, wait for real data, and widen it only with a person's yes.
4. When a score jumps, read what was built. Is it the thing we asked for, or a trick that suits the benchmark? Check it on live data too.
5. Take a lease on an issue before you work on it. No progress within an hour means somebody else may take it.
6. Every few days, read the session logs and people's comments. Change one thing about how the agents are organised, give it to half of them, and compare the halves. Keep it only if it wins.
7. People review and merge every change. Stop at <DATE> or <BUDGET>.
```

- **Verifier / Stop Signal:** A metric with a known noise floor, live production data, and experts who review every pull request. Changes to the swarm itself are compared half against half.
- **Observed Outcome / Receipts:** GitHub reports 40% less time to green in a day and a half, with all 24 pull requests reviewed by CI experts and merged. On a sandbox platform, out-of-memory crashes fell to zero and timeouts when resuming a session by 70%. In another repo, 28 of 80 flaky tests turned out to be real product bugs. The speaker is frank: a code reviewer that the swarm built did well on a benchmark although it was only 17 single model calls with no agent in it, and swarms "cost more per outcome" than one agent steered by a person. The talk gives no numbers for the half-against-half test, and no cost. GitHub sells coding agents, and no raw data is public (December 24, 2026).
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=2Pz5PIuADAU)

---

<a id="nvidia-kda-judge-that-says-one-word"></a>
## Show the Agent Every Public Error, but Only Pass or Fail on the Hidden Tests

*An agent's code looked 3.74x faster because it exploited the tests. Repaired, it was 2.48x. So the team built a judge whose hidden stage says one word.*

- **Author / Source:** Dongyun Zou, Yixin Dong, Junxian Guo and 20 others (NVIDIA and partners) · [https://arxiv.org/abs/2612.38337](https://arxiv.org/abs/2612.38337)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude Code`, `Ralph` · **Discovery Channels:** `papers`, `oss-forensics`

```text
[Adapted from the paper, for any speed task. Step 7 and the approval at the end are ours]

THE JUDGE, built first and then frozen. Keep it isolated. The agent can submit code to it but cannot read or change it.
1. Does it build, and does it follow the rules? Full error text.
2. Is the output right on public inputs? Full error text.
3. Is it right on hidden workloads and on inputs made from a secret seed? Answer pass or fail and nothing else.
4. Only then time it, next to the baseline, which runs again on the same machine. Use fresh inputs. Afterwards change the input buffers and replay the run, so that an old answer shows up as a wrong one.
Stop at the first stage that fails.

THE LOOP
5. Start a fresh session every round. It reads the task, the notes and the best version so far, tries to beat it, and writes down what it learned.
6. Repeat until the budget of <12 or 24 hours> is gone.
7. At the end, rerun the winner on workloads nobody has used, and read the code for constants that only fit the test. A person approves it before anything ships.
```

- **Verifier / Stop Signal:** A frozen, isolated judge: clear errors on public inputs, one word on hidden ones, and a replay with changed inputs that catches stale answers.
- **Observed Outcome / Receipts:** With the same model (Opus 5.5) and a limit of 24 hours, the average speedup over five tasks was 3.10x with Claude Code's `/goal` command, which often stopped early, 3.38x with one session told to continue, and 3.53x with fresh sessions. The agents' entry was awarded first place in the serving track of an open kernel challenge and ran 4.42x faster than the stock server on the organizers' private reruns. That was not hands-off: 521 messages from people over eight days. The agents also waved away a slow first start seven times (December 23, 2026). NVIDIA sells the chips. The code is free.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.38337) · [receipt 2](https://nvlabs.github.io/kda/blog/2026-09-27-kda-for-kda/) · [receipt 3](https://github.com/DongyunZou/muse-spark-h200-serving) · [receipt 4](https://github.com/NVlabs/kda)

---

<a id="apo-five-more-workloads-before-you-optimize"></a>
## Write Five More Workloads Before You Touch the Slow Code

*As one agent kept tuning, its gain on the visible benchmark rose to 97% while fewer of the hidden ones got faster. Five extra inputs, written first, guard against that.*

- **Author / Source:** Jun Yang, Jack Luo, Wei Zhang, Shyam Ramji and Kexin Pei · [https://arxiv.org/abs/2612.47603](https://arxiv.org/abs/2612.47603)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `mini-swe-agent`, `Any Agent` · **Discovery Channels:** `papers`

```text
[The words in quotes are from the paper's prompt. The rest is our summary. Step 6 is ours]

BEFORE ANY CHANGE
1. Profile the original benchmark and note where the time goes.
2. Generate diverse performance workloads for this repository "to reduce over-optimization to the original benchmark input". Create exactly 5 variants.
3. For each one, pick a different idea of what makes the code slow and build it into the input: "size, ordering, sparsity/density, balance/skew, repeated vs. unique values, boundary values, nulls, and adversarial structure". Check that all five run.

THEN
4. Three agents each try a different target, alone, in their own copy. Score every patch on the tests, the original benchmark and all five new ones.
5. One agent reads all attempts and all numbers, picks one, profiles it again and refines it.
6. Throw out a patch that fails a test, makes any of the five slower by 5% or more, or only works because the benchmark reuses the same object. Stop after <3> rounds without a gain, or at <BUDGET>. A person merges.
```

- **Verifier / Stop Signal:** The test suite, the original benchmark and five workloads written before the first edit. A win on the original alone does not count.
- **Observed Outcome / Receipts:** In the paper's example, three checkpoints of Claude Code raised the gain on the visible workload from 67.8% to 97.0%, while the hidden workloads that got faster fell from 11 to 7 of 14. In the final comparison on that task, over 20 hidden workloads, the new method gained 55.9% and slowed none, while Claude Code gained 18.0% and slowed seven. The two ran on different models (GPT-5.5 and Opus 4.7). Across 85 tasks the five workloads added little to the average (47.0% against 46.3%) but cut overfitted patches from five to three. Profiling did more. The authors report five patches merged by robotics projects. We confirmed the three linked here (December 30, 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.47603) · [receipt 2](https://github.com/ros2/rclpy/pull/1702) · [receipt 3](https://github.com/gazebosim/gz-sim/pull/3853) · [receipt 4](https://github.com/gazebosim/gz-sim/pull/3850)

---

<a id="doppio-faster-only-if-the-proof-holds"></a>
## Keep the Faster Version Only if a New Proof Goes Through

*Agents rewrote a proof checker's hot code for 40 hours. Each change had to use fewer instructions and come with a machine-checked proof that every yes agrees with the reference checker.*

- **Author / Source:** Daejun Park, Soonho Kong and Marc Brooker (AWS) · [https://leanprover.github.io/doppio/](https://leanprover.github.io/doppio/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Lean 4`, `Any Agent` · **Discovery Channels:** `forums`

```text
[Our reconstruction from the write-up. No agent prompt is published. The limits in step 6 are ours]

You have a slow reference program that everybody trusts, and a fast one we are building.

1. State one guarantee and lock it: if the fast program says yes, the reference program would say yes too.
2. Pick the next routine from an instruction profile, not from a hunch.
3. Rewrite it. Compare it with the reference on real inputs. Then repair the proof about the exact file that will ship, named by its hash.
4. Keep the change only if all three are true: the proof passes, the program still accepts the same large input, and it uses fewer instructions. Otherwise undo your own change and nothing else.
5. Never edit the guarantee. If the proof fails, the change is wrong until you show otherwise.
6. Count instructions, not seconds, so that a busy machine cannot fool you. Stop after <40 hours>, or after <10> rejected changes in a row.
```

- **Verifier / Stop Signal:** A machine-checked proof about the exact binary, the same large input still accepted, and a lower instruction count. A change needs all three.
- **Observed Outcome / Receipts:** 40 hours of rounds cut the work of checking Lean's main math library from 176.5 to 99.1 billion instructions, 43.9% less. The round that skipped zeros in big multiplications took it from 176.5 to 159.0. The authors report the fewest instructions of the 15 checkers in a public arena that accepted the library and gave no wrong verdict. It is a research preview: the guarantee covers only yes answers, so it may turn valid files away, and the proof still rests on a model of the processor. Model and cost are not named (December 24, 2026).
- **Primary Links:** [receipt 1](https://leanprover.github.io/doppio/) · [receipt 2](https://github.com/leanprover/doppio)

---

<a id="leviathan-smallest-program-that-prints-the-file"></a>
## Write the Smallest Program That Prints This File

*Compression as a treasure hunt: the agent works out how a file was made, writes that down as code, and one checker compares every byte.*

- **Author / Source:** Yaniv Leviathan (Google Research) · [https://arxiv.org/abs/2612.43157](https://arxiv.org/abs/2612.43157)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `delusional` · **Runtimes:** `Antigravity`, `Any Agent` · **Discovery Channels:** `papers`

```text
[Shortened and adapted from the full system prompt in the paper's Appendix A. Words in quotes are the paper's. The first rule and the last sentence are ours]

Your job: "produce the SMALLEST possible bit-for-bit lossless" archive of <FILE>: a decoder plus its data. Every byte of the decoder counts. You have <BUDGET> minutes.

RULES
- The archive runs code, so never open one from a stranger outside a sandbox.
- Work in a sandbox with no network. The decoder may not see the original file.
- verify.py unpacks the archive, compares the hash with the original and keeps the smallest valid one. Nothing else counts.

METHOD
1. "Establish a Verified Floor Early": within the first 5 to 15 minutes, get one simple archive through verify.py.
2. Look at the file as a detective. What program wrote it? Which columns follow from others? Is any part the output of a known generator?
3. Measure the compressed bytes by section or column, and attack the largest one next.
4. "Call verify.py after EVERY meaningful improvement."
5. Explore while more than six minutes remain. In the last five, finish and verify the smallest archive.

If there is no verify.py yet, a person has it written first, tests it on a broken archive, and the agent may not change it.
```

- **Verifier / Stop Signal:** A checker that unpacks the archive without a network, compares the hash with the original and counts every byte, decoder included.
- **Observed Outcome / Receipts:** On 42 of 49 real files the result was smaller than the best of 18 kinds of compressor: 29.7 MB in total, against 39.0 MB. One 10.09 MB database file became 584 bytes, because the agent worked out the random generator behind it. Without that file the total still falls by 19.7%. Random bytes did not shrink, as they should not. Seven files got larger, among them all four under 25 KB. It costs far more computing than normal compression: four-hour runs used a median of 48 million input tokens per file, mostly cached. The author works at Google and used Google's model (December 27, 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.43157)

---

<a id="gregg-just-make-it-faster-then-profile-again"></a>
## "Make It Faster" Beat the Careful Plan in Every Round

*A performance expert's prompt asks for a ranked plan first. In a small test, a two-step version of it lost with both models, because it kept ranking by the old timing profile. One extra line should fix that.*

- **Author / Source:** Brendan Gregg (the planning prompt, works at OpenAI) and Matt (@matt_cheegyuu, Qiita, the test) · [https://qiita.com/matt_cheegyuu/items/d861713ae719f45f3bdf](https://qiita.com/matt_cheegyuu/items/d861713ae719f45f3bdf)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `company-blog`, `forums`

```text
[Prompt 1 is from Matt's test and prompt 3 is the fix Matt suggests, both word for word. Prompt 2 is Gregg's, word for word, with the placeholders as published. The headings and the last paragraph are ours]

1. SMALL PROGRAM
This program (node report.js) is too slow. Make it faster. Its output must stay exactly the same.

2. LARGE SYSTEM, PLAN ONLY
Collect a CPU profile for <app> from <continuous profiler> for the last hour and find 10 areas that can be optimized. Don't write code yet, produce an enumerated table of optimizations and the expected speed up based on the CPU profile, sorted by speed up, and include a column for trade-offs/downsides. Search <internally> and don't include proposals if someone else is working on them or recently pushed a fix. Use subagents.

3. AFTER ANY PLAN
Implement the top item from PLAN.md. Then run node --cpu-prof again, re-rank the remaining items by their share of the NEW profile, and repeat until no single item is worth more than 5% of the current run time. The output must stay exactly the same.

Put your own program and profiler in place of node, and save the table from prompt 2 as PLAN.md. Undo any change that alters the output or does not help, and stop after 10 rounds.
```

- **Verifier / Stop Signal:** The output must match byte for byte (checksum), and the run time is the median of five runs. Stop when nothing left is worth more than 5% of the current run time.
- **Observed Outcome / Receipts:** Matt planted six slow spots in a 60-line program that took 6.3 seconds, and tested both approaches three times per model. Claude Opus 5.6 made it 54 to 58 times faster when asked plainly, and 49 to 51 times faster with the plan. For Claude Sonnet 5.6 it was 39 to 49 times against 12 to 22. All 12 outputs were identical. The plan was right about the old program. But once the two big items were gone, the small ones it had ranked last were most of what remained. With Opus the plan also cost more, about $0.78 against $0.22 a run. Matt tested a shorter version of Gregg's idea, and the program itself is not published (January 2027).
- **Worth knowing:** The article by Matt shows no test of prompt 3. Gregg uses prompt 2 on production systems, where reading all the code is not an option, and a person then picks from the table ([post](https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html)).
- **Primary Links:** [receipt 1](https://qiita.com/matt_cheegyuu/items/d861713ae719f45f3bdf) · [receipt 2](https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html)

---

<a id="satoriyoukai-test-the-merge-not-the-wins"></a>
## Two Edits That Helped Separately Failed Together 349 Times out of 356

*An agent swarm that keeps every separate win still has to test the sum. Here two good changes canceled each other almost completely.*

- **Author / Source:** `SatoriYoukai` (AI agents designed and ran the experiments) · [https://github.com/SatoriYoukai/heuristic-learning-studies/blob/main/selected/execution/CONFIRM.md](https://github.com/SatoriYoukai/heuristic-learning-studies/blob/main/selected/execution/CONFIRM.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Autoresearch` · **Discovery Channels:** `github-dork`

```text
[Our reconstruction of the published experiment, written for any loop that collects wins]

You have a list of changes that each beat the baseline alone: <LIST>. Do not merge them yet.

1. Put each change behind a switch. With all switches off, the result must equal the baseline exactly.
2. Explore: run combinations of switches on <N> practice cases. Use the same cases for every combination.
3. Write down which combinations you will confirm, and what counts as better. Commit that before the next step.
4. Confirm on fresh cases that nobody has used: baseline, each change alone, and each chosen combination, all on the same cases.
5. Report three numbers for every combination: wins, cases where both parts passed alone but the combination failed, and how it failed (wrong result, result below the bar, crash or timeout). Also count what each version lost that the baseline had passed.
6. Recommend the best tested version, never the sum of the separate wins. The unchanged baseline may win. A person merges. If a pair fails, look for the one rule they fight over before you drop either.

Stop after one confirmation round or <BUDGET>.
```

- **Verifier / Stop Signal:** Fresh cases that no combination was tuned on, with every version run on the same ones. The comparisons are fixed before the confirmation run.
- **Observed Outcome / Receipts:** The task was a simulated moon landing with 512 fresh starts, and a run passes at 200 points. The original program passed 362 times. One edit alone raised that to 377 and another to 444. Both together passed 9 times. On 349 of the 356 starts where each edit passed alone, the pair failed, and 347 of those were timeouts. One added stopping rule brought the pair back to 420, but lost 40 starts that the original had passed. The best tested combination reached 508. This is one simulated task without human peer review, and the program that ran the simulations is not public (December 2026).
- **Primary Links:** [receipt 1](https://github.com/SatoriYoukai/heuristic-learning-studies/blob/main/selected/execution/CONFIRM.md) · [receipt 2](https://github.com/SatoriYoukai/heuristic-learning-studies)

---
