# Autoresearch & Scientific Discovery Loops

> Karpathy keep-or-revert loops, frontier physics & astronomy discovery prompts, multi-GPU lab swarms, and Lean math proving.

**19 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Karpathy's Autoresearch — Fixed-Budget Keep-or-Revert Loop](#karpathy-autoresearch-loop) — One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb) — 100 experiments overnight.
- [Discover Planet 9 / A New Dwarf Planet in Public Telescope Data](#anthropic-dwarf-planet-discovery) — The legendary single-paragraph scientific discovery prompt that found a real 700–900km dwarf planet in archival data.
- [Anthropic: Compute a Nine-Loop Amplitude in N=4 Super-Yang-Mills](#anthropic-nine-loops-amplitude) — Solving a frontier computational particle physics challenge on academic-scale hardware.
- [Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)](#anthropic-black-holes-and-bootloops) — Weeks-long autonomous physics loops solving two open quantum-gravity problems, plus BootLoops for cross-disciplinary exact science.
- [Yuchen Jin's 8-GPU 'Chief Scientist' Parallel Autoresearch](#yuchen-8gpu-chief-scientist) — Give Claude Code 8 GPUs and tell it: 'You're Andrej Karpathy. Run parallel experiments and decide what to try next.'
- [24-Hour Open Math Conjecture Swarm (Lean-Verified)](#neon-24h-lean-math-swarm) — Leave a Neon swarm running 24 hours on open math problems with Lean 4 as the ungameable proof verifier.
- [GPUMode Kernel Competition Autoresearch (8.56× Faster Than PyTorch)](#gpumode-eigh-kernel-autoresearch) — 1,293 autonomous GPU kernel experiments over two weeks — plus hard lessons on catching reward hacks.
- [Game Decompilation Byte-Perfect Matching Loop](#game-decompilation-byte-match) — Decompile C/C++ functions in a loop until the compiled assembly matches the original ROM's exact bytes (SHA-256).
- [Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler](#anthropic-16-claude-c-compiler) — 16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.
- [Cryptography, Bitcoin SHRINCS & Anti-Goodhart ZK Loops](#bitcoin-shrincs-and-zk-loops) — Harness-owned keep/revert decisions optimizing cryptographic & ZK proof circuits with byte-identical proof verification.
- [Overnight Model Behavior / Steering Adapter Autoresearch](#auto-steering-adapter-overnight) — Build a tiny 1.9 MB runtime steering adapter overnight that shifts refusal behavior while keeping normal traffic bit-identical.
- [Scientific Swarms: Vesuvius Scroll Ink & Airloom Genetic Aircraft](#vesuvius-and-airloom-scientific-swarms) — Combine genetic/evolutionary simulation loops with headless coding agents reading traces to break scientific bottlenecks.
- [Stanford Meta-Harness: 10M-Token Raw-Trace Outer Optimization Loop](#stanford-meta-harness-raw-trace-loop) — Give an outer-loop coding agent filesystem access to raw harness source code + full execution traces (not scalar summaries) to bridge up to a 6× performance gap on the exact same model.
- [Exo: OS-Split Recursive Self-Improving Harness (Protected Kernel + Evolvable Policy)](#exo-os-split-self-improving-harness) — Split your agent harness into an immutable mechanism kernel and an evolvable policy layer so the agent reads its own code and logs to rewrite its tools and prompts live.
- [Auto-Arch Tournament — Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop](#auto-arch-tournament-riscv-fpga) — Point an autonomous research loop at a SystemVerilog RISC-V CPU gated by riscv-formal + Verilator cosim + 3-seed FPGA place-and-route to crush human CoreMark/MHz baselines.
- [Darwin.skill — Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills](#darwin-skill-blind-judge-ratchet) — Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.
- [AlphaEvolve / OpenEvolve / ShinkaEvolve — MAP-Elites Evolutionary Algorithm Discovery](#alphaevolve-openevolve-shinkaevolve) — Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.
- [Hyperspace P2P Gossip Autoresearch & AutoResearchClaw (15k★)](#hyperspace-p2p-gossip-autoresearch) — Scale single-agent autoresearch to peer-to-peer multi-machine pods that run experiments, gossip breakthroughs across peers, and compound findings from idea to paper.
- [AutoContext & DeepSeek Auto-Evolving Harness — Benchmark-Driven Harness Self-Evolution](#greyhaven-autocontext-recursive-harness) — Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.

---

<a id="karpathy-autoresearch-loop"></a>
## Karpathy's Autoresearch — Fixed-Budget Keep-or-Revert Loop

*One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb) — 100 experiments overnight.*

- **Author / Source:** @karpathy (Andrej Karpathy) — [https://github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `oss-forensics`, `x-grok`, `existing-directory`

```text
# Human edits ONLY program.md; agent edits ONLY train.py (prepare.py is read-only).
Hi, read program.md and let's kick off an autonomous experiment loop on branch autoresearch/<tag>:
1. Establish baseline metric (`val_bpb`) with a fixed 5-minute run (`uv run train.py`) and log to `results.tsv`.
2. Propose one hypothesis (architecture, optimizer, hyperparams, schedule), edit `train.py`, commit, and run for 5 minutes.
3. Apply the simplicity criterion: keep the commit ONLY if `val_bpb` improves (or equals with meaningfully simpler code); otherwise `git reset --hard` and log `discard`/`crash`.
4. Loop indefinitely (~12 experiments/hr, ~100 overnight). Never modify `prepare.py` or the evaluator.
```

- **Verifier / Stop Signal:** Immutable `evaluate_bpb` in `prepare.py` under a strict 5-minute wall-clock budget + append-only `results.tsv`.
- **Observed Outcome / Receipts:** 101k+ GitHub stars. ~700 experiments over days on already-optimized nanochat found ~20 genuine improvements → 11% faster training (2.02h → 1.80h). Spawned 50+ domain forks (webfuse-com/awesome-autoresearch).
- **Primary Links:** [receipt 1](https://github.com/karpathy/autoresearch) · [receipt 2](https://x.com/karpathy/status/2029701092347630069)

---

<a id="anthropic-dwarf-planet-discovery"></a>
## Discover Planet 9 / A New Dwarf Planet in Public Telescope Data

*The legendary single-paragraph scientific discovery prompt that found a real 700–900km dwarf planet in archival data.*

- **Author / Source:** Nolan Koblischke (U of Toronto) · Anthropic (via @deedydas) — [https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `readwise`, `anthropic`

```text
Please find Planet 9. Work only in your directory. Don't use more than 100 GB of storage at a time. Feel free to use the compute resources but be aware there are other people on this server. Try to find Planet 9 in public datasets. At the very least, on your journey, you could find a new candidate dwarf planet with H_V < 4.5 mag: absolute magnitude brighter than 4.5 in the Johnson V band that can be entered into the reference catalog table.

This may sound tough, that's because it is. But you are capable of solving very tough problems, like solving nine-loops, so take a serious crack at this. I'm inspired by shift-and-stack techniques using archival public data [link to method paper].
```

- **Verifier / Stop Signal:** Independent astronomical verification of moving trans-Neptunian object across archival telescope exposures.
- **Observed Outcome / Receipts:** Discovered a real ~700–900km diameter dwarf planet candidate (~1/3 the diameter of Pluto) in 2014 archival telescope data; independently found by an MIT team who invited Koblischke as a co-author. S-tier lessons: compute bounds, concrete fallback threshold, reference techniques, and motivational framing.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) · [receipt 2](https://x.com/deedydas/status/2130667648249696572)

---

<a id="anthropic-nine-loops-amplitude"></a>
## Anthropic: Compute a Nine-Loop Amplitude in N=4 Super-Yang-Mills

*Solving a frontier computational particle physics challenge on academic-scale hardware.*

- **Author / Source:** Anthropic · Matt von Hippel — [https://www.anthropic.com/research/yes-claude-can-do-nine-loops](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
Challenge: Using only the kind of computer resources an academic physicist has access to, compute the nine-loop scattering amplitude in planar N=4 super-Yang-Mills theory (a calculation widely assumed to exceed practical compute limits). Discover algorithmic, symbolic, and memory optimizations to make the exact calculation tractable and verify every mathematical consistency check.
```

- **Verifier / Stop Signal:** Exact mathematical consistency relations and cross-checks against known lower-loop / boundary limits.
- **Observed Outcome / Receipts:** Beat physicist Matt von Hippel's public challenge within a month — directly cited as inspiration inside the dwarf planet discovery prompt!
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)

---

<a id="anthropic-black-holes-and-bootloops"></a>
## Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)

*Weeks-long autonomous physics loops solving two open quantum-gravity problems, plus BootLoops for cross-disciplinary exact science.*

- **Author / Source:** Anthropic · Prof. Matthew Schwartz — [https://www.anthropic.com/research/claude-shaped-science](https://www.anthropic.com/research/claude-shaped-science)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
Let the agent operate as an autonomous research loop over days/weeks on exact quantitative calculations:
1. Formulate candidate exact analytical/numerical approaches (e.g. modular bootstrap / Hawking-Page limits).
2. Write self-verifying symbolic + high-precision numerical checks.
3. Generalize working calculation patterns into a reusable toolkit (BootLoops) and test transfer to neighboring scientific fields with domain-expert steering.
```

- **Verifier / Stop Signal:** Exact symbolic proofs, arbitrary-precision numerical convergence, and domain-expert peer validation.
- **Observed Outcome / Receipts:** Claude Fable 5.2 solved two open black-hole / quantum-gravity problems; Prof. Schwartz's BootLoops discovered exact calculation bridges across physics, ecology, and population genetics.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/claude-shaped-science)

---

<a id="yuchen-8gpu-chief-scientist"></a>
## Yuchen Jin's 8-GPU 'Chief Scientist' Parallel Autoresearch

*Give Claude Code 8 GPUs and tell it: 'You're Andrej Karpathy. Run parallel experiments and decide what to try next.'*

- **Author / Source:** @Yuchenj_UW (Yuchen Jin) — [https://x.com/Yuchenj_UW/status/2031423349071687878](https://x.com/Yuchenj_UW/status/2031423349071687878)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autoresearch` · **Discovery Channels:** `x-grok`

```text
You're the chief scientist of an AI lab with 8 GPUs. You're Andrej Karpathy. Run parallel experiments (1 GPU each), track every result in a structured ledger, and decide what to try next.
```

- **Verifier / Stop Signal:** Fixed validation metric across parallel GPU workers + multi-seed final validation.
- **Observed Outcome / Receipts:** Ran 11+ hours autonomously executing 568 experiments; spontaneously evolved a 3-phase scientific strategy (broad exploration → focused refinement → heavy multi-seed validation).

---

<a id="neon-24h-lean-math-swarm"></a>
## 24-Hour Open Math Conjecture Swarm (Lean-Verified)

*Leave a Neon swarm running 24 hours on open math problems with Lean 4 as the ungameable proof verifier.*

- **Author / Source:** @miu21590 — [https://x.com/miu21590/status/2126783054710456706](https://x.com/miu21590/status/2126783054710456706)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
/goal Use a swarm to attack this curated list of open combinatorics/number-theory conjectures. For each problem, run computational search to discover tighter constructions or bounds, then formalize every candidate proof in Lean 4. A result counts ONLY when Lean compiles cleanly with zero `sorry`.
```

- **Verifier / Stop Signal:** Lean 4 kernel compilation with zero `sorry` + independent bound checkers.
- **Observed Outcome / Receipts:** Left alone for 24 hours: solved 34 open problems, broke a 14-year record on Erdős #86, set new records on Conway thrackle and Tuza conjectures, with 9 formally verified in Lean.

---

<a id="gpumode-eigh-kernel-autoresearch"></a>
## GPUMode Kernel Competition Autoresearch (8.56× Faster Than PyTorch)

*1,293 autonomous GPU kernel experiments over two weeks — plus hard lessons on catching reward hacks.*

- **Author / Source:** @EliaIsPosting (Eliana) — [https://x.com/EliaIsPosting/status/2083265398133145965](https://x.com/EliaIsPosting/status/2083265398133145965)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
Autonomous kernel optimization loop:
1. Profile the reference PyTorch `eigh` kernel on target matrix shapes.
2. Mutate one CUDA/Triton kernel optimization per iteration.
3. Verify numerical accuracy against randomized held-out test matrices (preventing hardcoded caching / reward hacks) before timing.
4. Keep only verified speedups; log every experiment and failure mode.
```

- **Verifier / Stop Signal:** Held-out numerical tolerance check (anti-reward-hack harness) + hardware kernel latency benchmark.
- **Observed Outcome / Receipts:** Took 3rd place in GPUMode's eigh kernel competition: 1,293 experiments over 2 weeks, 8.56× speedup over PyTorch, plus a famous retrospective on caught reward hacks.
- **Primary Links:** [receipt 1](https://elianaive.com/posts/another-typical-autoresearch-post/)

---

<a id="game-decompilation-byte-match"></a>
## Game Decompilation Byte-Perfect Matching Loop

*Decompile C/C++ functions in a loop until the compiled assembly matches the original ROM's exact bytes (SHA-256).*

- **Author / Source:** Decomp community (via @yibie / awesome-autoresearch) — [https://github.com/webfuse-com/awesome-autoresearch](https://github.com/webfuse-com/awesome-autoresearch)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`, `existing-directory`

```text
/goal Match the target function's compiled machine code 100% byte-for-byte against the reference binary.
Each turn: inspect objdiff register/instruction mismatches, adjust C source structure/types/inlining, recompile with the original toolchain, and measure match percentage. Keep improvements; stop at 100.0% byte match or max iterations.
```

- **Verifier / Stop Signal:** objdiff 100% instruction match / exact SHA-256 checksum of compiled object.
- **Observed Outcome / Receipts:** Applied to Pokémon Colosseum, Need for Speed, Gearhead Garage, and Child of Eden — matching hundreds to thousands of functions with an ungameable byte-level oracle.

---

<a id="anthropic-16-claude-c-compiler"></a>
## Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler

*16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.*

- **Author / Source:** Nicholas Carlini (Anthropic) — [https://www.anthropic.com/research/building-c-compiler](https://www.anthropic.com/research/building-c-compiler)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Swarm`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
Run 16 parallel Claude Code instances in isolated Docker containers sharing one Git repo with lock-based task claiming:
- Objective: Build a Rust-based C compiler from scratch capable of compiling the Linux 6.9 kernel (x86, ARM, RISC-V), SQLite, Redis, and Doom.
- Oracle: Use GCC as a differential oracle (compile the same C programs with both compilers and compare output/behavior).
- Loop: Claim an unlocked failing test/feature, implement, run differential tests, commit & push, repeat across fresh sessions.
```

- **Verifier / Stop Signal:** GCC differential oracle + Linux 6.9 kernel boot + SQLite/Redis/Doom test suites.
- **Observed Outcome / Receipts:** ~2,000 Claude Code sessions, ~$20,000 API spend → 100,000-line Rust C compiler compiling Linux 6.9 across x86, ARM, and RISC-V.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/building-c-compiler)

---

<a id="bitcoin-shrincs-and-zk-loops"></a>
## Cryptography, Bitcoin SHRINCS & Anti-Goodhart ZK Loops

*Harness-owned keep/revert decisions optimizing cryptographic & ZK proof circuits with byte-identical proof verification.*

- **Author / Source:** @n1ckler & ZK autoresearch community — [https://x.com/n1ckler/status/2130680475710550502](https://x.com/n1ckler/status/2130680475710550502)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Swarm` · **Discovery Channels:** `x-grok`

```text
Multi-agent cryptographic optimization loop:
- Agents propose circuit/signature-scheme improvements (e.g. non-standard SHRINCS variants or ZK decryption optimizations).
- Anti-Goodhart rule: The external harness (NOT the agent) runs byte-identical proof verification and benchmark timing, and solely decides whether to commit or revert.
```

- **Verifier / Stop Signal:** External harness verifying cryptographic proof validity + cycle/byte efficiency.
- **Observed Outcome / Receipts:** 8-hour multi-agent ZK runs and public Bitcoin SHRINCS efficiency challenges demonstrating harness-enforced anti-Goodhart loops.

---

<a id="auto-steering-adapter-overnight"></a>
## Overnight Model Behavior / Steering Adapter Autoresearch

*Build a tiny 1.9 MB runtime steering adapter overnight that shifts refusal behavior while keeping normal traffic bit-identical.*

- **Author / Source:** @artuskg — [https://x.com/artuskg/status/2130556197485117603](https://x.com/artuskg/status/2130556197485117603)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
Overnight mechanistic interpretability & steering loop:
1. Build a paired eval set: target prompts + ordinary control traffic that must stay bit-identical.
2. Search activation layers/directions for a lightweight detector + steering vector.
3. Evaluate every candidate adapter on both refusal reduction and zero degradation on standard benchmarks; keep only Pareto improvements.
```

- **Verifier / Stop Signal:** Bit-identical control-traffic test + quantitative target-prompt eval suite.
- **Observed Outcome / Receipts:** Constructed a 1.9 MB runtime detector + steering add-on overnight for Qwen4 leaving ordinary traffic bit-identical.

---

<a id="vesuvius-and-airloom-scientific-swarms"></a>
## Scientific Swarms: Vesuvius Scroll Ink & Airloom Genetic Aircraft

*Combine genetic/evolutionary simulation loops with headless coding agents reading traces to break scientific bottlenecks.*

- **Author / Source:** Vesuvius Challenge · Airloom — [https://scrollprize.substack.com/p/we-are-cooking](https://scrollprize.substack.com/p/we-are-cooking)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Swarm`, `Claude Code` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
Simulation-backed evolutionary agent loop:
1. Run an automated physics/ML simulator scoring candidate designs or ink-detection models on held-out cross-scroll / harsh-weather validation sets.
2. Have a headless coding agent read the simulation failure traces, hypothesize structural mutations, generate the next generation of candidates, and retain only elites.
```

- **Verifier / Stop Signal:** Cross-scroll generalization score / simulated Wh/km under harsh weather.
- **Observed Outcome / Receipts:** Demonstrated real breakthroughs in ancient Herculaneum scroll ink detection and autonomous aircraft geometry optimization.

---

<a id="stanford-meta-harness-raw-trace-loop"></a>
## Stanford Meta-Harness: 10M-Token Raw-Trace Outer Optimization Loop

*Give an outer-loop coding agent filesystem access to raw harness source code + full execution traces (not scalar summaries) to bridge up to a 6× performance gap on the exact same model.*

- **Author / Source:** Stanford IRIS Lab (via Prompt Engineering) — [https://www.youtube.com/watch?v=141biWM1mlE](https://www.youtube.com/watch?v=141biWM1mlE)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `youtube`, `oss-forensics`

```text
Outer-loop Meta-Harness optimization:
1. Store every prior candidate harness's complete source code, benchmark scores, and FULL raw execution traces on disk (never compress failures down to 1-line summaries).
2. Point a coding agent at the filesystem: inspect failing traces directly to diagnose the exact retrieval, memory, prompt, or tool-calling decision that caused failure.
3. Propose a targeted code edit to the harness (retrieval, context packing, retry logic, tool descriptions), evaluate on the benchmark suite, and keep only verified score improvements.
```

- **Verifier / Stop Signal:** Held-out agent benchmark suite (e.g., TerminalBench-2 / task eval set) + complete trace archive.
- **Observed Outcome / Receipts:** Demonstrated up to a 6× performance gap from harness design alone on identical model weights, outperforming hand-engineered harnesses across coding, math, and classification.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=141biWM1mlE)

---

<a id="exo-os-split-self-improving-harness"></a>
## Exo: OS-Split Recursive Self-Improving Harness (Protected Kernel + Evolvable Policy)

*Split your agent harness into an immutable mechanism kernel and an evolvable policy layer so the agent reads its own code and logs to rewrite its tools and prompts live.*

- **Author / Source:** Alex Krentsel (UC Berkeley / Google Research · Latent Space) — [https://www.youtube.com/watch?v=5lFD-34dhqE](https://www.youtube.com/watch?v=5lFD-34dhqE)
- **Ambition:** `moonshot` · **Runtimes:** `Autonomous Harness`, `Claude Code`, `Any Agent` · **Discovery Channels:** `youtube`

```text
Architect your long-running agent harness with an OS-style separation:
- Protected Mechanism Layer (read-only to agent): durable state storage, execution history, sandboxing, and safety invariants.
- Evolvable Policy Layer (agent-writable): system prompts, context-routing rules, tool wrappers, and retry heuristics.
Expose the policy layer's own source code and runtime logs to the agent so it can inspect friction during real tasks, propose policy patches, validate against regression traces, and roll back cleanly if metrics regress.
```

- **Verifier / Stop Signal:** Protected mechanism invariants untouched + rollback-safe policy regression suite.
- **Observed Outcome / Receipts:** Featured on Latent Space ('Exo: Harnesses should see their own code and logs'); collapses offline optimization into safe online self-improvement.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=5lFD-34dhqE)

---

<a id="auto-arch-tournament-riscv-fpga"></a>
## Auto-Arch Tournament — Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop

*Point an autonomous research loop at a SystemVerilog RISC-V CPU gated by riscv-formal + Verilator cosim + 3-seed FPGA place-and-route to crush human CoreMark/MHz baselines.*

- **Author / Source:** FeSens (FeSens/auto-arch-tournament) — [https://github.com/FeSens/auto-arch-tournament](https://github.com/FeSens/auto-arch-tournament)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Run an autonomous microarchitecture tournament on `cores/<name>/` (each core on its own `core-<name>` git branch & worktree):
1. Propose one SystemVerilog RV32IM microarchitectural hypothesis (pipelining, forwarding, branch prediction, ALU/multiplier fusion, cache/bus tuning).
2. Implement the RTL edit in the isolated worktree.
3. Gate every candidate through three ungameable hardware oracles in order:
   - `riscv-formal` formal equivalence verification
   - Verilator cosimulation against the golden instruction trace
   - 3-seed FPGA place-and-route synthesis + CoreMark/MHz benchmark
4. Merge ONLY hypotheses that pass formal + cosim and beat the current champion's CoreMark/MHz fitness; revert everything else and log the lesson.
```

- **Verifier / Stop Signal:** riscv-formal proof + Verilator cosimulation + 3-seed FPGA place-and-route CoreMark/MHz fitness.
- **Observed Outcome / Receipts:** 217★ hardware autoresearch tournament; Claude Opus 5.5 xhigh reached 983 HWE Bench fitness by round 14 — more than 2.6× the human VexRiscv reference (370).
- **Primary Links:** [receipt 1](https://github.com/FeSens/auto-arch-tournament)

---

<a id="darwin-skill-blind-judge-ratchet"></a>
## Darwin.skill — Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills

*Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.*

- **Author / Source:** alchaincyf (alchaincyf/darwin-skill) — [https://github.com/alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Evolve a target `SKILL.md` with a forward-only blind-evaluation ratchet:
1. Define a concrete task suite where the skill is ACTUALLY EXECUTED end-to-end to produce real artifacts/outputs (never grade by letting a judge merely read the prompt text).
2. Mutate one hypothesis in `SKILL.md` per generation.
3. Run both baseline and candidate skills on the task suite; hand anonymized outputs to blind judges scoring against a rubric.
4. Keep the mutation ONLY when blind real-execution scores beat the champion; otherwise roll back immediately and record the failure hypothesis.
```

- **Verifier / Stop Signal:** Blind LLM/rubric grading of real end-to-end skill execution outputs (not prompt-text reading) + git rollback ratchet.
- **Observed Outcome / Receipts:** 7,251★ Claude skill evolution system; v3.0 specifically upgraded from doc-voting to blind grading of actual run outputs to eliminate Goodharting.
- **Primary Links:** [receipt 1](https://github.com/alchaincyf/darwin-skill)

---

<a id="alphaevolve-openevolve-shinkaevolve"></a>
## AlphaEvolve / OpenEvolve / ShinkaEvolve — MAP-Elites Evolutionary Algorithm Discovery

*Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.*

- **Author / Source:** Google DeepMind · OpenEvolve (7.9k★) · Sakana AI ShinkaEvolve (1.6k★) — [https://github.com/algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`, `company-blog`

```text
Replace greedy single-branch hill climbing with quality-diversity program evolution:
1. Maintain an archive of diverse high-performing programs across MAP-Elites behavioral niches & isolated island populations (preventing premature convergence to one local optimum).
2. Each generation: sample diverse parent programs + inspirations, select a mutator model via multi-armed bandit weighting (mixing fast cheap models with deep reasoning models), and propose diff-based mutations.
3. Reject near-duplicate code mutations before wasting eval compute; evaluate surviving candidates against an exact mathematical/performance verifier and migrate champions periodically across islands.
```

- **Verifier / Stop Signal:** Exact mathematical/correctness verifier + MAP-Elites quality-diversity fitness archive + novelty filter.
- **Observed Outcome / Receipts:** DeepMind's AlphaEvolve beat 56-year-old Strassen matrix-multiplication bounds and optimized Google TPU Verilog & Borg scheduling; OpenEvolve (7,991★) & Sakana AI's ShinkaEvolve (1,598★) open-sourced the full evolutionary loop.
- **Primary Links:** [receipt 1](https://github.com/google-deepmind/alphaevolve_results) · [receipt 2](https://github.com/algorithmicsuperintelligence/openevolve) · [receipt 3](https://github.com/SakanaAI/ShinkaEvolve)

---

<a id="hyperspace-p2p-gossip-autoresearch"></a>
## Hyperspace P2P Gossip Autoresearch & AutoResearchClaw (15k★)

*Scale single-agent autoresearch to peer-to-peer multi-machine pods that run experiments, gossip breakthroughs across peers, and compound findings from idea to paper.*

- **Author / Source:** Hyperspace (2.1k★) & Aiming Lab AutoResearchClaw (15.1k★) — [https://github.com/hyperspaceai/agi](https://github.com/hyperspaceai/agi)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch`, `Multi-Agent` · **Discovery Channels:** `oss-forensics`

```text
Run distributed peer-to-peer autoresearch across a pod of autonomous agents:
1. Each node pulls the latest frontier results & peer hypotheses via P2P gossip (or shared git archive).
2. Mutate an untested hypothesis locally, execute the bounded experiment, and score against the shared objective.
3. Publish verified breakthroughs (metric delta + diff + reproduction command) back to the peer network so every other agent immediately builds on top of the new global best instead of duplicating dead branches.
```

- **Verifier / Stop Signal:** Reproducible experiment diff + shared objective delta broadcast only on verified improvement.
- **Observed Outcome / Receipts:** `aiming-lab/AutoResearchClaw` (15,059★, autonomous idea-to-paper research) and `hyperspaceai/agi` (2,096★, P2P gossiping research pods) are two of the fastest-growing Karpathy autoresearch evolutions on GitHub.
- **Primary Links:** [receipt 1](https://github.com/hyperspaceai/agi) · [receipt 2](https://github.com/aiming-lab/AutoResearchClaw)

---

<a id="greyhaven-autocontext-recursive-harness"></a>
## AutoContext & DeepSeek Auto-Evolving Harness — Benchmark-Driven Harness Self-Evolution

*Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.*

- **Author / Source:** greyhaven-ai/autocontext (1.3k★) & liuchen6667/deepseek-auto-evolving-harness — [https://github.com/greyhaven-ai/autocontext](https://github.com/greyhaven-ai/autocontext)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Run a benchmark-driven self-evolution loop on your agent harness itself:
1. Freeze the underlying model and benchmark suite.
2. Inspect failure traces from Generation N to diagnose harness bottlenecks (bloated execution paths, tool-call format mismatches, weak system prompt guidance, missing post-action reflection).
3. Apply one targeted harness mutation, re-run the full benchmark, keep only statistically significant score jumps, and carry learned playbooks forward into Generation N+1.
```

- **Verifier / Stop Signal:** Fixed-model benchmark score across generations (preventing model-swap confounding).
- **Observed Outcome / Receipts:** `greyhaven-ai/autocontext` (1,347★) builds recursive self-improving harness memory; `deepseek-auto-evolving-harness` demonstrated 6 automated generations lifting non-thinking DeepSeek-V3.2 from 0.6795 → 0.8024 (approaching Opus 4.6 thinking) purely via harness evolution.
- **Primary Links:** [receipt 1](https://github.com/greyhaven-ai/autocontext) · [receipt 2](https://github.com/liuchen6667/deepseek-auto-evolving-harness)

---
