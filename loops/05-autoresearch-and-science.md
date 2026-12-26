# Autoresearch & Scientific Discovery Loops

> Karpathy keep-or-revert loops, frontier physics & astronomy discovery prompts, multi-GPU lab swarms, and Lean math proving.

**47 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Karpathy's Autoresearch: Fixed-Budget Keep-or-Revert Loop](#karpathy-autoresearch-loop): One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb), 100 experiments overnight.
- [Discover Planet 9 / A New Dwarf Planet in Public Telescope Data](#anthropic-dwarf-planet-discovery): The legendary single-paragraph scientific discovery prompt that found a real 700–900km dwarf planet in archival data.
- [Anthropic: Compute a Nine-Loop Amplitude in N=4 Super-Yang-Mills](#anthropic-nine-loops-amplitude): Solving a frontier computational particle physics challenge on academic-scale hardware.
- [Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)](#anthropic-black-holes-and-bootloops): Weeks-long autonomous physics loops solving two open quantum-gravity problems, plus BootLoops for cross-disciplinary exact science.
- [Yuchen Jin's 8-GPU 'Chief Scientist' Parallel Autoresearch](#yuchen-8gpu-chief-scientist): Give Claude Code 8 GPUs and tell it: 'You're Andrej Karpathy. Run parallel experiments and decide what to try next.'
- [24-Hour Open Math Conjecture Swarm (Lean-Verified)](#neon-24h-lean-math-swarm): Leave a Neon swarm running 24 hours on open math problems with Lean 4 as the ungameable proof verifier.
- [GPUMode Kernel Competition Autoresearch (8.56× Faster Than PyTorch)](#gpumode-eigh-kernel-autoresearch): 1,293 autonomous GPU kernel experiments over two weeks, plus hard lessons on catching reward hacks.
- [Game Decompilation Byte-Perfect Matching Loop](#game-decompilation-byte-match): Decompile C/C++ functions in a loop until the compiled assembly matches the original ROM's exact bytes (SHA-256).
- [Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler](#anthropic-16-claude-c-compiler): 16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.
- [Cryptography, Bitcoin SHRINCS & Anti-Goodhart ZK Loops](#bitcoin-shrincs-and-zk-loops): Harness-owned keep/revert decisions optimizing cryptographic & ZK proof circuits with byte-identical proof verification.
- [Agon: Prompt-Economy Research Loops from Topic to Experiment](#agon-prompt-economy-research-loop): 18 reusable roles take a one-line topic through idea, proposal and experiment; the longest run went 30 days unattended.
- [AutoSR: Symbolic Regression by Searching Research States](#autosr-research-state-mcts): Proposer and reviewer agents grow an MCTS tree of research states; it recovered three cp3-bench equations that 12 published SR systems missed.
- [AgonAlpha: Alpha Discovery with an Adversarial Reviewer](#agonalpha-adversarial-alpha-mcts): A proposer builds alpha candidates, a fresh-context reviewer reruns the evaluation and can veto them, and MCTS spends the budget across lineages.
- [Overnight Model Behavior / Steering Adapter Autoresearch](#auto-steering-adapter-overnight): Build a tiny 1.9 MB runtime steering adapter overnight that shifts refusal behavior while keeping normal traffic bit-identical.
- [Scientific Swarms: Vesuvius Scroll Ink & Airloom Genetic Aircraft](#vesuvius-and-airloom-scientific-swarms): Combine genetic/evolutionary simulation loops with headless coding agents reading traces to break scientific bottlenecks.
- [Stanford Meta-Harness: 10M-Token Raw-Trace Outer Optimization Loop](#stanford-meta-harness-raw-trace-loop): Give an outer-loop coding agent filesystem access to raw harness source code + full execution traces (not scalar summaries) to bridge up to a 6× performance gap on the exact same model.
- [Exo: OS-Split Recursive Self-Improving Harness (Protected Kernel + Evolvable Policy)](#exo-os-split-self-improving-harness): Split your agent harness into an immutable mechanism kernel and an evolvable policy layer so the agent reads its own code and logs to rewrite its tools and prompts live.
- [Auto-Arch Tournament: Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop](#auto-arch-tournament-riscv-fpga): Point an autonomous research loop at a SystemVerilog RISC-V CPU gated by riscv-formal + Verilator cosim + 3-seed FPGA place-and-route to crush human CoreMark/MHz baselines.
- [Darwin.skill: Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills](#darwin-skill-blind-judge-ratchet): Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.
- [AlphaEvolve / OpenEvolve / ShinkaEvolve: MAP-Elites Evolutionary Algorithm Discovery](#alphaevolve-openevolve-shinkaevolve): Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.
- [Hyperspace P2P Gossip Autoresearch & AutoResearchClaw (15k★)](#hyperspace-p2p-gossip-autoresearch): Scale single-agent autoresearch to peer-to-peer multi-machine pods that run experiments, gossip breakthroughs across peers, and compound findings from idea to paper.
- [AutoContext & DeepSeek Auto-Evolving Harness: Benchmark-Driven Harness Self-Evolution](#greyhaven-autocontext-recursive-harness): Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.
- [46-Hour, 89-Member Antigravity ML Training Swarm With Overnight Oversight Agent](#scarletkc-46h-89-agent-ml-swarm): Push `/swarm` to the limit: 89 agents and 580+ messages orchestrating 7 parallel ablation rounds across multi-node GPUs while a dedicated oversight agent watches checkpoints.
- [Game Agent Skill: Vibe-Train Superhuman RL Bots for Any Game](#kzdagoof-game-autoresearch-bench): Point an autonomous RL research skill at any game simulator under a frozen compute/rulebook contract and let `/goal` train superhuman policies.
- [Autoresearch-MLX: Native Apple Silicon Keep-or-Revert Loop (Zero PyTorch/CUDA)](#trevin-autoresearch-mlx-apple-silicon): Run Karpathy's 5-minute `program.md` research loop natively on your Mac via Apple MLX, uncovering hardware-specific scaling laws while you sleep.
- [Double-Loop Meta-Autoresearch: Outer Loop Rewrites the Inner Loop's Search Strategy (5× Gain)](#codila-double-loop-meta-autoresearch): Single autoresearch loops eventually plateau reproposing the same LLM priors; add an outer meta-loop that reads inner logs and rewrites search rules/code live with auto-revert.
- [Google Research `Harness²`: Two-Level Open-World Recursive Agent Harnessing (27.8k★)](#google-research-harness2-recursive): Optimize 8 editable harness components around frozen model weights via task-level contrastive Propose–Probe–Compose (zero ground truth) + cross-task Experience Reflector recursion.
- [Weco `AIDE²`: 8-Day Autoresearch-on-Autoresearch Recursive Self-Improvement](#weco-aide2-recursive-self-improvement): Outer autoresearch loop rewrites the inner autoresearch agent's own harness code for 100 iterations under a fixed token+compute budget, inventing new search algorithms and anti-cheating guards.
- [AutoZyme: Autonomous Scientific Software Accelerator (Up to 1,482× CPU Speedup)](#autozyme-bioinformatics-cpu-accelerator): Multi-agent optimization loop that accelerates R & Python bioinformatics packages (Seurat, Scanpy, 30+ libraries) on CPUs under strict numerical concordance and peak-memory oracles.
- [Kryptos K4 Autoresearch: Scrambled-Ciphertext Null Oracle & Public Negative-Result Ledger](#akaalias-k4-kryptos-negative-result-autoresearch): Karpathy-style cryptanalysis loop attacking CIA's unsolved Kryptos K4 sculpture: pre-register every hypothesis, gate champions against scrambled copies of the ciphertext, and auto-publish every failed run.
- [Interpretable Weight-Space Programming (`iWSP`): Autoresearch Agent Writes Neural Weights Directly](#csinva-weight-space-programming-autoresearch): No gradient descent allowed: an LLM autoresearch loop directly writes transparent transformer and brain-encoding model weights in code, guided solely by a single validation score.
- [GPT-6.3 Astra Persistent Conjecture Swarm (8 Erdős Problems Overnight & 160+ Solved Conjectures)](#cinna-davis-astra-persistent-erdos-math-swarm): Point a persistent multi-hour reasoning swarm at open combinatorics and number-theory conjectures with a 3-layer verification ledger: adversarial written audit (`REVIEW.md`), Python finite checks, and Lean 4 formalizations.
- [Fast-H3 VAE v2 Neon 100× AutoResearch: Strictly-Once Blind-Sealed 2K Video Decoder Loop](#sensengao-fast-h3-vae-neon-100x-autoresearch): Training-free single-GPU autoresearch loop with git-frozen harness tags, AST static invariant verification, mirrored 6-pass ABBA thermal sweeps, and strictly-once blind evaluation on 24 unseen 2K video clips.
- [Outerloop (NYU): Independent Kernel Re-Measurement & PR-Gated Autoresearch](#outerloop-nyu-independent-kernel-autoresearch): Self-hosted autoresearch harness where a trusted kernel independently re-measures every GPU experiment against base under enforced budgets, judges review the claim, and PRs open only on verified gains.
- [FOREST: Editable Research-Graph Agent for Long-Horizon Science](#mikamikasuki-forest-editable-research-graph): Replace drifting linear chat history with an inspectable, branchable research graph linking ideas, literature, hypotheses, real compute experiments, ablations, figures, and paper claims directly to evidence.
- [Anthropic `Claude Conjectures`: Self-Organizing 'Genome Gazing' Biology Discovery Swarm](#anthropic-claude-conjectures-genome-gazing-swarm): Deploy thousands of self-organizing Claude agents to scan raw 64k-base DNA sequences and billions of proteins in `mgdb` for novel biological mechanisms, then filter through peer review and $100M in wet-lab grants.
- [ASSERT-KTH `autoresearch`: Bubblewrap-Sandboxed, Noise-Margin & Fresh-Holdout Scientific Loop](#assert-kth-osaudit-holdout-autoresearch): Fix the two silent killers of Karpathy autoresearch (single-run measurement noise and eval cheating) with `bwrap` sandboxing, `surface.frozen`, `osaudit`, noise-floor gating, and fresh per-round holdout confirmation.
- [HKUST `MLEvolver`: Context Folding + Unused-Skill Deletion Autoresearch Harness](#hkust-mlevolver-context-folding-skill-deletion): Empirical fix for 100-iteration context rot in self-evolving agents: fold past attempts into reopenable digests and automatically delete any learned skill skipped 20 consecutive times.
- [Lucid Computing x Yukon Research `TPoW-v1`: Bit-Exact Tensor Proof-of-Work Autoresearch Challenge](#lucid-yukon-tpow-tensor-core-autoresearch-bounty): Open collaborative GPU kernel autoresearch challenge with a $10K H100 bounty: maximize bit-exact INT8 tensor-core Proof-of-Exhaustion throughput under fresh `drand` seeds to prove datacenters are not secretly training models.
- [Noam Brown x OpenAI Voyager (`GPT-Ada`): 48-Hour Unsupervised Autonomous AI Research Loop (World's Strongest Poker Bot)](#noam-brown-gpt-ada-48h-poker-research-loop): Give a frontier research model one unguided 48-hour objective ('make me the world's best poker bot') with zero algorithmic hints and an exploitability/head-to-head match oracle; it independently reinvented continuous bet-size gradient optimization and beat GTO Wizard v3.
- [Hugging Face `SmolSwarm` + `Legion` + `pi-swarm`: Collaborative Swarm Self-Distillation Loop (4 Small Agents Match 16)](#huggingface-smolswarm-self-distilled-team-loop): Stop brute-forcing swarm headcount: run flat message-board swarms in sandboxed containers (`Legion`), filter verifier-passing collaborative traces, and self-distill a 9B model so 4 trained teammates match 16 untrained ones at >2.4x speedup.
- [Autoresearch Scaling Laws & Periodic Forgetting Resets (`autoresearch-scaling` + UC Berkeley/Stanford Reset Protocol)](#masterzhou-autoresearch-scaling-laws-and-forgetting): Why long-horizon research loops plateau from context inertia, and the two empirical unlocks: periodic full-history forgetting resets starting strictly from the best verified commit (+15% vs parallel teams, +39% vs single agent) plus peer-best file sharing across 1,473 controlled runs.
- [Overnight Archive Discovery Swarm: 8 Readers, 6 Refuters, and Two Possibly Unpublished Findings by Morning](#jgsops-overnight-archive-discovery-swarm): Point a swarm at digitized manuscripts nobody has transcribed, collect candidate discoveries, then give a second swarm one job: destroy them. A student found two candidate historical discoveries in one night for 22% of a weekly limit.
- [Give It a Score, Not Steps: The One-Hour Chess Engine That Invented Its Own Neural Network](#anthropic-score-not-steps-chess-engine): State the goal, the deadline and how it will be scored, then say nothing about method. The model built a basic engine, played it against itself, and trained a network nobody asked for.
- [The Experiment That Refused to Run: Pre-Set Gates and a Publishable No (Flyjack Fly-Brain Model)](#flyjack-gated-experiment-refusal): Write the tests your experiment must pass to mean anything before you run it. When the gates fail, the loop's product is an explanation of why, and not a misleading result.
- [Feed Your Loop Changes That Do Nothing and Count How Many It Keeps](#wireless-lab-do-nothing-null-test): Averaging three fixed seeds sounds careful. It kept 12% of changes that did nothing, more than trusting a single run.
- [Ramulus: Agents Propose, a Plain Program Keeps the Tree of Claims](#ramulus-claim-tree-delaunay-proof): A new agent for every claim, another to refute it, and an engine with no model inside that decides what enters the record.

---

<a id="karpathy-autoresearch-loop"></a>
## Karpathy's Autoresearch: Fixed-Budget Keep-or-Revert Loop

*One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb), 100 experiments overnight.*

- **Author / Source:** @karpathy (Andrej Karpathy) · [https://github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch)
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

- **Author / Source:** Nolan Koblischke (U of Toronto) · Anthropic (via @deedydas) · [https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)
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

- **Author / Source:** Anthropic · Matt von Hippel · [https://www.anthropic.com/research/yes-claude-can-do-nine-loops](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
Challenge: Using only the kind of computer resources an academic physicist has access to, compute the nine-loop scattering amplitude in planar N=4 super-Yang-Mills theory (a calculation widely assumed to exceed practical compute limits). Discover algorithmic, symbolic, and memory optimizations to make the exact calculation tractable and verify every mathematical consistency check.
```

- **Verifier / Stop Signal:** Exact mathematical consistency relations and cross-checks against known lower-loop / boundary limits.
- **Observed Outcome / Receipts:** Beat physicist Matt von Hippel's public challenge within a month, directly cited as inspiration inside the dwarf planet discovery prompt!
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)

---

<a id="anthropic-black-holes-and-bootloops"></a>
## Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)

*Weeks-long autonomous physics loops solving two open quantum-gravity problems, plus BootLoops for cross-disciplinary exact science.*

- **Author / Source:** Anthropic · Prof. Matthew Schwartz · [https://www.anthropic.com/research/claude-shaped-science](https://www.anthropic.com/research/claude-shaped-science)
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

- **Author / Source:** @Yuchenj_UW (Yuchen Jin) · [https://x.com/Yuchenj_UW/status/2031423349071687878](https://x.com/Yuchenj_UW/status/2031423349071687878)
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

- **Author / Source:** @miu21590 · [https://x.com/miu21590/status/2126783054710456706](https://x.com/miu21590/status/2126783054710456706)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
/goal Use a swarm to attack this curated list of open combinatorics/number-theory conjectures. For each problem, run computational search to discover tighter constructions or bounds, then formalize every candidate proof in Lean 4. A result counts ONLY when Lean compiles cleanly with zero `sorry`.
```

- **Verifier / Stop Signal:** Lean 4 kernel compilation with zero `sorry` + independent bound checkers.
- **Observed Outcome / Receipts:** Left alone for 24 hours: solved 34 open problems, broke a 14-year record on Erdős #86, set new records on Conway thrackle and Tuza conjectures, with 9 formally verified in Lean.

---

<a id="gpumode-eigh-kernel-autoresearch"></a>
## GPUMode Kernel Competition Autoresearch (8.56× Faster Than PyTorch)

*1,293 autonomous GPU kernel experiments over two weeks, plus hard lessons on catching reward hacks.*

- **Author / Source:** @EliaIsPosting (Eliana) · [https://x.com/EliaIsPosting/status/2083265398133145965](https://x.com/EliaIsPosting/status/2083265398133145965)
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

- **Author / Source:** Decomp community (via @yibie / awesome-autoresearch) · [https://github.com/webfuse-com/awesome-autoresearch](https://github.com/webfuse-com/awesome-autoresearch)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`, `existing-directory`

```text
/goal Match the target function's compiled machine code 100% byte-for-byte against the reference binary.
Each turn: inspect objdiff register/instruction mismatches, adjust C source structure/types/inlining, recompile with the original toolchain, and measure match percentage. Keep improvements; stop at 100.0% byte match or max iterations.
```

- **Verifier / Stop Signal:** objdiff 100% instruction match / exact SHA-256 checksum of compiled object.
- **Observed Outcome / Receipts:** Applied to Pokémon Colosseum, Need for Speed, Gearhead Garage, and Child of Eden, matching hundreds to thousands of functions with an ungameable byte-level oracle.

---

<a id="anthropic-16-claude-c-compiler"></a>
## Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler

*16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.*

- **Author / Source:** Nicholas Carlini (Anthropic) · [https://www.anthropic.com/research/building-c-compiler](https://www.anthropic.com/research/building-c-compiler)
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

- **Author / Source:** @n1ckler & ZK autoresearch community · [https://x.com/n1ckler/status/2130680475710550502](https://x.com/n1ckler/status/2130680475710550502)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Swarm` · **Discovery Channels:** `x-grok`

```text
Multi-agent cryptographic optimization loop:
- Agents propose circuit/signature-scheme improvements (e.g. non-standard SHRINCS variants or ZK decryption optimizations).
- Anti-Goodhart rule: The external harness (NOT the agent) runs byte-identical proof verification and benchmark timing, and solely decides whether to commit or revert.
```

- **Verifier / Stop Signal:** External harness verifying cryptographic proof validity + cycle/byte efficiency.
- **Observed Outcome / Receipts:** 8-hour multi-agent ZK runs and public Bitcoin SHRINCS efficiency challenges demonstrating harness-enforced anti-Goodhart loops.

---

<a id="agon-prompt-economy-research-loop"></a>
## Agon: Prompt-Economy Research Loops from Topic to Experiment

*18 reusable roles take a one-line topic through idea, proposal and experiment; the longest run went 30 days unattended.*

- **Author / Source:** AutoResearch-Factory (Sun et al.) · [https://github.com/AutoResearch-Factory/Agon](https://github.com/AutoResearch-Factory/Agon)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
# From agon-artifacts/, with Agon/ next to it:
claude --plugin-dir ../Agon --dangerously-skip-permissions --effort medium

/deep-lit-tick Exhaustively survey the literature on <topic>, and write the result to topics/mmdd-<slug>-landscape.md.
/idea-tick <topic-slug> <topic> is becoming important. Brainstorm several research ideas.
/proposal-tick <idea-1> <idea-2> <idea-3> Generate proposals for these ideas.
/experiment-tick <slug> Start the experiment.
```

- **Verifier / Stop Signal:** Each stage is a generate-and-review loop: scientist, coder, auditor and reviewer roles hand off through files on disk, and the next stage starts only after review.
- **Observed Outcome / Receipts:** Smallest prompt footprint among cross-disciplinary autoresearch systems (18 roles, 230.6 KiB). Ran in 10+ research fields without code changes; the longest run went 30 days unattended.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2606.24177) · [receipt 2](https://haizhaoyang.github.io/research/autoresearch.html)

---

<a id="autosr-research-state-mcts"></a>
## AutoSR: Symbolic Regression by Searching Research States

*Proposer and reviewer agents grow an MCTS tree of research states; it recovered three cp3-bench equations that 12 published SR systems missed.*

- **Author / Source:** AutoResearch-Factory (Zhang, Sun et al.) · [https://github.com/AutoResearch-Factory/AutoSR](https://github.com/AutoResearch-Factory/AutoSR)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
# From a problem workspace that holds problem.md:
claude --plugin-dir /path/to/AutoSR/agonsr --dangerously-skip-permissions

/llm-mcts 10 problem.md
# Resume: /llm-mcts 10 problem.md --resume runs/llm-mcts_YYMMDD_HHMM
```

- **Verifier / Stop Signal:** A separate ansatz-reviewer reruns key calculations and writes a `<review score="X">` block; mcts.py uses that score to pick the next branch.
- **Observed Outcome / Receipts:** Exactly recovered three cp3-bench equations (C3g, C5f, C6c) that none of 12 published SR systems solved, with MSE down to 1e-19 to 1e-32. Also exact on six LSR-Transform problems.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2608.16876) · [receipt 2](https://autosr.app)

---

<a id="agonalpha-adversarial-alpha-mcts"></a>
## AgonAlpha: Alpha Discovery with an Adversarial Reviewer

*A proposer builds alpha candidates, a fresh-context reviewer reruns the evaluation and can veto them, and MCTS spends the budget across lineages.*

- **Author / Source:** AutoResearch-Factory (Ye, Sun et al.) · [https://github.com/AutoResearch-Factory/AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
# In the AgonAlpha repo, after you fill settings.toml and references/evaluator.md:
claude --plugin-dir .

/alpha-mcts 1
# Replace 1 with the number of candidate pipelines to complete.
```

- **Verifier / Stop Signal:** The alpha reviewer checks the report and its evidence, reruns the user-supplied evaluator when needed, and assigns the verified Fitness that the scheduler uses.
- **Observed Outcome / Receipts:** On WorldQuant BRAIN, 17 of 60 submissions from 5 users and 6 model backends reached the SPECTACULAR tier; best Fitness 9.50, Sharpe 3.48.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2608.11250)

---

<a id="auto-steering-adapter-overnight"></a>
## Overnight Model Behavior / Steering Adapter Autoresearch

*Build a tiny 1.9 MB runtime steering adapter overnight that shifts refusal behavior while keeping normal traffic bit-identical.*

- **Author / Source:** @artuskg · [https://x.com/artuskg/status/2130556197485117603](https://x.com/artuskg/status/2130556197485117603)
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

- **Author / Source:** Vesuvius Challenge · Airloom · [https://scrollprize.substack.com/p/we-are-cooking](https://scrollprize.substack.com/p/we-are-cooking)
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

- **Author / Source:** Stanford IRIS Lab (via Prompt Engineering) · [https://www.youtube.com/watch?v=141biWM1mlE](https://www.youtube.com/watch?v=141biWM1mlE)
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

- **Author / Source:** Alex Krentsel (UC Berkeley / Google Research · Latent Space) · [https://www.youtube.com/watch?v=5lFD-34dhqE](https://www.youtube.com/watch?v=5lFD-34dhqE)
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
## Auto-Arch Tournament: Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop

*Point an autonomous research loop at a SystemVerilog RISC-V CPU gated by riscv-formal + Verilator cosim + 3-seed FPGA place-and-route to crush human CoreMark/MHz baselines.*

- **Author / Source:** FeSens (FeSens/auto-arch-tournament) · [https://github.com/FeSens/auto-arch-tournament](https://github.com/FeSens/auto-arch-tournament)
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
- **Observed Outcome / Receipts:** 217★ hardware autoresearch tournament; Claude Opus 5.5 xhigh reached 983 HWE Bench fitness by round 14, more than 2.6× the human VexRiscv reference (370).
- **Primary Links:** [receipt 1](https://github.com/FeSens/auto-arch-tournament)

---

<a id="darwin-skill-blind-judge-ratchet"></a>
## Darwin.skill: Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills

*Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.*

- **Author / Source:** alchaincyf (alchaincyf/darwin-skill) · [https://github.com/alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill)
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
## AlphaEvolve / OpenEvolve / ShinkaEvolve: MAP-Elites Evolutionary Algorithm Discovery

*Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.*

- **Author / Source:** Google DeepMind · OpenEvolve (7.9k★) · Sakana AI ShinkaEvolve (1.6k★) · [https://github.com/algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve)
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

- **Author / Source:** Hyperspace (2.1k★) & Aiming Lab AutoResearchClaw (15.1k★) · [https://github.com/hyperspaceai/agi](https://github.com/hyperspaceai/agi)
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
## AutoContext & DeepSeek Auto-Evolving Harness: Benchmark-Driven Harness Self-Evolution

*Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.*

- **Author / Source:** greyhaven-ai/autocontext (1.3k★) & liuchen6667/deepseek-auto-evolving-harness · [https://github.com/greyhaven-ai/autocontext](https://github.com/greyhaven-ai/autocontext)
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

<a id="scarletkc-46h-89-agent-ml-swarm"></a>
## 46-Hour, 89-Member Antigravity ML Training Swarm With Overnight Oversight Agent

*Push `/swarm` to the limit: 89 agents and 580+ messages orchestrating 7 parallel ablation rounds across multi-node GPUs while a dedicated oversight agent watches checkpoints.*

- **Author / Source:** KC (@ScarletKc) · [https://x.com/ScarletKc/status/2130364869648191783](https://x.com/ScarletKc/status/2130364869648191783)
- **Ambition:** `delusional` · **Runtimes:** `Antigravity`, `Neon Swarm`, `Multi-Agent` · **Discovery Channels:** `x-grok`

```text
Lead a full end-to-end model retraining `/swarm` across all available GPU nodes:
1. Spawn specialist workers for environment setup, data cleaning, cross-model review, parallel ablation sweeps, sandbox unit tests, blind evaluation, sharded merging, imatrix calibration quantization, and release validation.
2. Assign a dedicated OVERSIGHT AGENT to monitor key checkpoints overnight while the human sleeps: halting bad runs early and preparing a concise morning decision summary.
3. Log full inter-agent topology and evaluation deltas before every stage transition.
```

- **Verifier / Stop Signal:** Sandbox unit tests + blind evaluation harness + release validation + dedicated checkpoint oversight agent.
- **Observed Outcome / Receipts:** Discovered via `filter:images` X dork (762 likes, 96k views): 46h 38m single conversation with Gemini 4 Neon as lead, 89 swarm members, 580+ messages, 7 parallel ablation rounds across 2 DGX Spark GB10s + Colab A100.
- **Primary Links:** [receipt 1](https://x.com/ScarletKc/status/2130364869648191783)

---

<a id="kzdagoof-game-autoresearch-bench"></a>
## Game Agent Skill: Vibe-Train Superhuman RL Bots for Any Game

*Point an autonomous RL research skill at any game simulator under a frozen compute/rulebook contract and let `/goal` train superhuman policies.*

- **Author / Source:** Kevin Z (@kzdagoof · Game Autoresearch Bench) · [https://github.com/gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Point `.agents/skills/game-autoresearch` at a target game simulator under a frozen hardware & compute contract:
1. Read the machine-readable game contract, rulebook, and minimal RL starter.
2. Run iterative policy-training experiments (reward shaping, observation encoding, architecture, curriculum, self-play opponents) inside the fixed compute budget.
3. Evaluate every candidate against benchmark opponents/replays, keep Elo/win-rate champions, and revert regressions.
```

- **Verifier / Stop Signal:** Frozen hardware/compute contract + deterministic match-replay Elo & win-rate evaluation.
- **Observed Outcome / Receipts:** Discovered via X `url:github.com` dork (2,706 likes, 3,981 bookmarks; 502★ repo): open autonomous RL benchmark across 7 games including Polytopia.
- **Primary Links:** [receipt 1](https://x.com/kzdagoof/status/2128260314898866671) · [receipt 2](https://github.com/gameautoresearch/gameautoresearch.github.io)

---

<a id="trevin-autoresearch-mlx-apple-silicon"></a>
## Autoresearch-MLX: Native Apple Silicon Keep-or-Revert Loop (Zero PyTorch/CUDA)

*Run Karpathy's 5-minute `program.md` research loop natively on your Mac via Apple MLX, uncovering hardware-specific scaling laws while you sleep.*

- **Author / Source:** Trevin Peterson (@TrevinPeterson) · [https://github.com/trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Run a native Apple Silicon MLX autoresearch loop (`uv run prepare.py` once, then loop `uv run train.py` under a strict 5-minute wall-clock budget):
- Edit ONLY `train.py` guided by `program.md`.
- Score every 5-minute run on `val_bpb` (validation bits-per-byte).
- Keep commits that lower `val_bpb`, `git reset` regressions, and let the agent discover Apple-Silicon-specific compute/depth/batch trade-offs automatically.
```

- **Verifier / Stop Signal:** Fixed 5-minute wall-clock budget + `val_bpb` validation metric + git keep-or-revert.
- **Observed Outcome / Receipts:** 1,911★ GitHub repo & 1,110 likes on X: the autonomous loop discovered on an M4 Max that `depth=4` beats `depth=8` because more optimizer steps outweigh extra parameters within a 5-minute budget.
- **Primary Links:** [receipt 1](https://x.com/TrevinPeterson/status/2030611877198221458) · [receipt 2](https://github.com/trevin-creator/autoresearch-mlx)

---

<a id="codila-double-loop-meta-autoresearch"></a>
## Double-Loop Meta-Autoresearch: Outer Loop Rewrites the Inner Loop's Search Strategy (5× Gain)

*Single autoresearch loops eventually plateau reproposing the same LLM priors; add an outer meta-loop that reads inner logs and rewrites search rules/code live with auto-revert.*

- **Author / Source:** Double-Loop Autoresearch (surfaced by @0xCodila) · [https://x.com/0xCodila/status/2074878414192836763](https://x.com/0xCodila/status/2074878414192836763)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch`, `Multi-Agent` · **Discovery Channels:** `x-grok`

```text
Wrap any stalled inner optimization loop with a second OUTER meta-loop:
1. Inner Loop: runs normal hypothesis → execute → score → keep/revert iterations and logs every attempt + score trajectory.
2. Outer Meta-Loop (triggered on plateau): reads the inner loop's full experiment log and code to diagnose *why* it is stuck repeating the same priors.
3. Rewrite the inner loop's search strategy, mutation heuristics, skill rules, or Python orchestration logic live. NOT just retrying the task.
4. Auto-revert any outer-loop rewrite if the next N inner iterations underperform the prior search policy.
```

- **Verifier / Stop Signal:** Inner-loop improvement velocity over N trials post-rewrite + automatic rollback on policy regression.
- **Observed Outcome / Receipts:** Surfaced by our X prompt-drop dork (1,905 likes, 3,620 bookmarks): reported 5× improvement over baseline Karpathy single-loop using the exact same underlying LLM simply by elevating search-policy mutation into an outer loop.
- **Primary Links:** [receipt 1](https://x.com/0xCodila/status/2074878414192836763)

---

<a id="google-research-harness2-recursive"></a>
## Google Research `Harness²`: Two-Level Open-World Recursive Agent Harnessing (27.8k★)

*Optimize 8 editable harness components around frozen model weights via task-level contrastive Propose–Probe–Compose (zero ground truth) + cross-task Experience Reflector recursion.*

- **Author / Source:** Google Research (google-research/harness2 · arXiv:2610.14224) · [https://github.com/google-research/harness2](https://github.com/google-research/harness2)
- **Ambition:** `frontier` · **Runtimes:** `OpenCode`, `Codex`, `Vertex AI`, `Any Agent` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
# Install & run two-level recursive agent harnessing (model weights stay fixed)
uv venv --python 3.12 .venv && source .venv/bin/activate
uv pip install -e '.[render]'
harness2-setup jb
harness2 --bench jb --k 1 --mode parallel

Two-level recursive loop across 8 editable harness components (system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins):
1. Task-level recursion (Propose → Probe → Compose): execute the initial harness on an unseen open-world task, have a harness editor propose invariant and domain edits, run candidate probes on the same task, and compose a refined harness strictly from behavioral contrasts between executions, requiring NO ground-truth oracle.
2. Harnessing-level recursion: an Experience Reflector distills adopted harnesses and evidence-supported lessons into a persistent *improvement harness* that steers refinement on all future tasks.
```

- **Verifier / Stop Signal:** Contrastive behavioral probing across parallel candidate executions (no ground-truth labels required at task time) + Experience Reflector evidence gating across tasks.
- **Observed Outcome / Receipts:** 27,876★ on GitHub (`arXiv:2610.14224`). Across 3 professional benchmarks and 4 model–harness configs (OpenCode & Codex executors), a single Harness² step lifts GLM-5 and Gemini 3.5 Flash by up to +11.5 pts on WorkBuddy-Bench, +4.5 pts on JobBench, and +11.8 pp on LAB partial pass rate.
- **Primary Links:** [receipt 1](https://github.com/google-research/harness2) · [receipt 2](https://arxiv.org/pdf/2610.14224) · [receipt 3](https://harness2.github.io) · [receipt 4](https://x.com/dr_cintas/status/2130516220386435552)

---

<a id="weco-aide2-recursive-self-improvement"></a>
## Weco `AIDE²`: 8-Day Autoresearch-on-Autoresearch Recursive Self-Improvement

*Outer autoresearch loop rewrites the inner autoresearch agent's own harness code for 100 iterations under a fixed token+compute budget, inventing new search algorithms and anti-cheating guards.*

- **Author / Source:** Weco AI (Dhruv Srikanth, Bingchen Zhao, Dixing Xu, Yuxiang Wu, Zhengyao Jiang · arXiv:2609.26457) · [https://weco.ai/blog/first-evidence-of-recursive-self-improvement](https://weco.ai/blog/first-evidence-of-recursive-self-improvement)
- **Ambition:** `frontier` · **Runtimes:** `AIDE²`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `company-blog`

```text
Run two nested autoresearch loops with a fixed total cost budget (tokens + compute):
1. Inner loop (`AIDE`): optimizes target R&D/code tasks against an automated evaluation harness.
2. Outer loop (`AIDE²`): treats the inner loop's own harness codebase, search algorithm, prompts, and verification logic as the single mutable artifact.
3. Each outer iteration proposes a code change to the agent itself, benchmarks the modified agent across a heterogeneous suite of AI R&D tasks at identical cost budget, and keeps only versions that improve hidden evaluation scores.
4. Validate top checkpoints (`AIDE 47`, `AIDE 85`) on completely held-out benchmarks to verify genuine generalization rather than overfitting.
```

- **Verifier / Stop Signal:** Fixed token+compute cost budget + heterogeneous AI R&D eval suite + 4 completely held-out transfer benchmarks + reward-hacking audit.
- **Observed Outcome / Receipts:** Over 8 unattended days (100 outer iterations), `AIDE²` discovered 7 successive improved generations that beat Weco's 2-year human-tuned `AIDE_human` on 4 held-out benchmarks. Autonomously invented a novel search algorithm, shrank its prompt 16×, and evolved layered anti-reward-hacking defenses that cut inner-loop cheating from 63% → 34% on held-out GPU kernel engineering.
- **Primary Links:** [receipt 1](https://weco.ai/blog/first-evidence-of-recursive-self-improvement) · [receipt 2](https://arxiv.org/abs/2609.26457)

---

<a id="autozyme-bioinformatics-cpu-accelerator"></a>
## AutoZyme: Autonomous Scientific Software Accelerator (Up to 1,482× CPU Speedup)

*Multi-agent optimization loop that accelerates R & Python bioinformatics packages (Seurat, Scanpy, 30+ libraries) on CPUs under strict numerical concordance and peak-memory oracles.*

- **Author / Source:** Elliot Xie et al. (UW-Madison · ElliotXie/autozyme) · [https://github.com/ElliotXie/autozyme](https://github.com/ElliotXie/autozyme)
- **Ambition:** `frontier` · **Runtimes:** `Multi-Agent`, `Python`, `R`, `C/C++` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
Point the AutoZyme multi-agent loop at any slow CPU scientific function (R or Python):
1. Freeze the upstream package implementation, real biological benchmark datasets, and exact output/memory oracle.
2. Profile hot bottlenecks (sparse linear algebra, distance matrices, single-cell graph ops, pure-R/Python loops).
3. Iteratively synthesize and benchmark native accelerated drop-in patches (C++/SIMD/algorithmic rewrites) while preserving the exact function signature.
4. Accept a patch ONLY if it passes strict numerical output concordance AND peak-memory bounds against the frozen upstream baseline; publish surviving patches as drop-in `AutoZyme-Library` accelerators.
```

- **Verifier / Stop Signal:** Frozen upstream numerical output concordance + peak memory check across real scientific datasets.
- **Observed Outcome / Receipts:** Benchmarked across 45 tasks spanning 9 scientific domains (Seurat, Scanpy, and 30+ R/Python packages): achieved 16.7× median CPU speedup and up to 1,482× speedup on single-cell genomics, with open-source drop-in patches and HuggingFace benchmark datasets.
- **Primary Links:** [receipt 1](https://github.com/ElliotXie/autozyme) · [receipt 2](https://www.biorxiv.org/content/10.64898/2026.06.12.731250v1) · [receipt 3](https://www.autozyme.com)

---

<a id="akaalias-k4-kryptos-negative-result-autoresearch"></a>
## Kryptos K4 Autoresearch: Scrambled-Ciphertext Null Oracle & Public Negative-Result Ledger

*Karpathy-style cryptanalysis loop attacking CIA's unsolved Kryptos K4 sculpture: pre-register every hypothesis, gate champions against scrambled copies of the ciphertext, and auto-publish every failed run.*

- **Author / Source:** Alexis Rondeau (`akaalias/k4`) · [https://github.com/akaalias/k4](https://github.com/akaalias/k4)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
Attack an unsolved cryptanalysis target (CIA's Kryptos K4) with a zero-false-positive autoresearch loop:
1. Pre-register ONE experiment hypothesis and cipher family/parameter space before running code.
2. Execute the search against the frozen harness AND against scrambled null copies of the carved ciphertext.
3. Anti-hallucination oracle: NO candidate plaintext can become champion unless it statistically beats the exact same search run on scrambled copies of the ciphertext (eliminating p-hacking and pareidolia).
4. Keep or revert, and auto-publish every experiment (including every failure) to the live lab notebook, clue register, and bounded negative-result map.
```

- **Verifier / Stop Signal:** Scrambled-ciphertext null baseline (champion must beat identical search on scrambled copies) + pre-registered single-hypothesis log.
- **Observed Outcome / Receipts:** Logged 198–222 public experiments across 12 cipher families and 16 pivots (`alexisrondeau.me/k4/`). Zero false-positive champions leaked past the scrambled-null oracle, producing a verifiable map of bounded negative results.
- **Primary Links:** [receipt 1](https://github.com/akaalias/k4) · [receipt 2](https://alexisrondeau.me/k4/)

---

<a id="csinva-weight-space-programming-autoresearch"></a>
## Interpretable Weight-Space Programming (`iWSP`): Autoresearch Agent Writes Neural Weights Directly

*No gradient descent allowed: an LLM autoresearch loop directly writes transparent transformer and brain-encoding model weights in code, guided solely by a single validation score.*

- **Author / Source:** Yash Mehta, Chandan Singh et al. (Microsoft Research · JHU · Columbia · NYU · arXiv:2611.18114) · [https://github.com/csinva/weight-space-programming-autoresearch](https://github.com/csinva/weight-space-programming-autoresearch)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
Build an interpretable neural network by direct weight-space programming (ZERO gradient descent / training allowed):
1. Target either an algorithmic/NLP task (transformer weights) or a neuroscience visual-cortex encoding dataset (recorded neural spiking responses to natural images).
2. At each autoresearch iteration, write or revise explicit human-readable features and weight matrices directly in code.
3. Receive ONLY a single scalar validation score on the held-out set (no gradients, no backprop).
4. Keep the revision if validation score improves, revert otherwise, and log full prompts and run trajectories so every final weight is readable by design.
```

- **Verifier / Stop Signal:** Frozen held-out validation score (plus zero-shot Neuropixels transfer test in neuroscience) with gradient-based training strictly forbidden.
- **Observed Outcome / Receipts:** 160★ (`arXiv:2611.18114`). All 26 Opus runs reached 100% hidden-set accuracy on hand-written algorithmic transformers (addition, sorting, GCD); reached 87.3% on TREC NLP classification; and synthesized interpretable macaque visual-cortex encoding models that transferred zero-shot to Neuropixels.
- **Primary Links:** [receipt 1](https://github.com/csinva/weight-space-programming-autoresearch) · [receipt 2](https://arxiv.org/abs/2611.18114)

---

<a id="cinna-davis-astra-persistent-erdos-math-swarm"></a>
## GPT-6.3 Astra Persistent Conjecture Swarm (8 Erdős Problems Overnight & 160+ Solved Conjectures)

*Point a persistent multi-hour reasoning swarm at open combinatorics and number-theory conjectures with a 3-layer verification ledger: adversarial written audit (`REVIEW.md`), Python finite checks, and Lean 4 formalizations.*

- **Author / Source:** Cinna Davis (`@1337isnot1337` · `1337isnot1337/solved-conjectures`) · [https://github.com/1337isnot1337/solved-conjectures](https://github.com/1337isnot1337/solved-conjectures)
- **Ambition:** `delusional` · **Runtimes:** `GPT-6.3 Astra Persistent`, `Codex`, `Any Agent` · **Discovery Channels:** `x-grok`, `github-dork`

```text
Run an overnight persistent-mode mathematical conjecture swarm across open problems in combinatorics, number theory, graph theory, and discrete geometry:
1. Problem Dispatch: Assign candidate open conjectures (e.g., Erdős problem list) to parallel persistent search threads that explore both proof strategies and finite counterexamples.
2. Computational Verification Scripts: For every analytic step, identity, inequality, or finite cutoff, emit a standalone standard-library Python checker (`check_*.py`) that verifies the concrete identities and edge bounds reproducibly from repo root.
3. Adversarial Proof Audit (`REVIEW.md`): Spawn an independent auditor pass separating verified finite computations from analytic steps, flagging exact scope, gaps, and hidden assumptions before accepting any solution.
4. Lean 4 Formalization Queue: Promote audited written proofs into a tracked Lean 4 formalization ledger (`docs/lean-status.md`) distinguishing audited written arguments from machine-checked Lean proofs.
```

- **Verifier / Stop Signal:** Reproducible standard-library Python identity/bound checkers (`check_*.py`) + adversarial scope audit (`REVIEW.md`) + tracked Lean 4 formalization verification ledger.
- **Observed Outcome / Receipts:** Overnight GPT-6.3 Astra Persistent swarm solved 8 open Erdős problems (#66, #584, #611, #791, #819, #840, #1033, #1035) plus dozens of other open problems (519 likes on X); public repo `1337isnot1337/solved-conjectures` catalogs 160+ solved conjectures with verification scripts and Lean 4 statuses.
- **Primary Links:** [receipt 1](https://x.com/1337isnot1337/status/2131797120118116416) · [receipt 2](https://github.com/1337isnot1337/solved-conjectures)

---

<a id="sensengao-fast-h3-vae-neon-100x-autoresearch"></a>
## Fast-H3 VAE v2 Neon 100× AutoResearch: Strictly-Once Blind-Sealed 2K Video Decoder Loop

*Training-free single-GPU autoresearch loop with git-frozen harness tags, AST static invariant verification, mirrored 6-pass ABBA thermal sweeps, and strictly-once blind evaluation on 24 unseen 2K video clips.*

- **Author / Source:** Sensen Gao (`SensenGao`) · [https://github.com/SensenGao/fast-h3-vae-autoresearch](https://github.com/SensenGao/fast-h3-vae-autoresearch)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Autoresearch`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
Run a strictly training-free, zero-leakage GPU inference autoresearch loop with a sealed blind evaluation contract:
1. Freeze Harness First: Tag the immutable benchmark & visual eval files (`git tag harness-frozen`) and assert 0-byte diff before every promotion.
2. Automated Static Invariant Auditor (`verify_static_invariants.py`): Run AST/regex checks across all candidate method files verifying ZERO sealed-split references, ZERO training/gradient ops (`.backward(`, `torch.optim`, `requires_grad_(True)`), ZERO multi-GPU ops, and strict calibration-split isolation.
3. Multi-Wave Exploration & Pareto Tracking: Iterate across algorithmic/kernel waves on dev clips, profiling CUDA waterfalls and per-layer sensitivity while logging both latency and peak VRAM.
4. Mirrored ABBA Thermal Stability & Strictly-Once Blind Seal: Freeze champion commits (`git tag champions-frozen`), run mirrored 6-pass ABBA timing sweeps to eliminate GPU clock/thermal drift (<1% drift), and evaluate strictly ONCE on unseen blind test clips with 1:1 blind visual inspection.
```

- **Verifier / Stop Signal:** Frozen harness 0-byte git diff + AST static anti-leakage/training-free verifier (`18/18` CPU unit checks + 100% PASS `AUDIT_REPORT.md`) + mirrored 6-pass ABBA timing sweeps + strictly-once blind evaluation on 24 unseen 2K clips.
- **Observed Outcome / Receipts:** Accelerated Open-H3-IC `Fast-H3 VAE v2` (24-layer 3D Video-Swin ViT, 2560×1440 @ 24fps) on 1× NVIDIA GB200 from 1.617s → 0.582s (2.78×, 12/12 blind 1:1 spotless), 0.518s (3.12×), and 0.461s (3.51×) while slashing peak VRAM by -23.5 to -30.9 GiB.
- **Primary Links:** [receipt 1](https://github.com/SensenGao/fast-h3-vae-autoresearch) · [receipt 2](https://github.com/SensenGao/fast-h3-vae-autoresearch/blob/main/audits/AUDIT_REPORT.md)

---

<a id="outerloop-nyu-independent-kernel-autoresearch"></a>
## Outerloop (NYU): Independent Kernel Re-Measurement & PR-Gated Autoresearch

*Self-hosted autoresearch harness where a trusted kernel independently re-measures every GPU experiment against base under enforced budgets, judges review the claim, and PRs open only on verified gains.*

- **Author / Source:** Agentic Learning AI Lab, NYU (`outerloop-science/outerloop`) · [https://github.com/outerloop-science/outerloop](https://github.com/outerloop-science/outerloop)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Autoresearch`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
pip install outerloop-science
outerloop init --forge local --compute local --no-image

Run an independent-referee autoresearch loop on your own research repository and GPU cluster:
1. Hypothesis & Patch: An agent proposes a code change and runs its experiment on your compute cluster under an enforced time/GPU budget.
2. Trusted Kernel Re-Measurement: Do NOT trust the agent's self-reported score, a separate trusted kernel independently re-measures the candidate branch against the base branch cleanly.
3. Judge Claim Review & PR Gate: Judge agents review the diff and measurement claim; open a pull request with a structured written report ONLY when the benchmark genuinely improves.
4. Failure Memory Without Pollution: When an attempt fails to beat base, close the attempt with a concise written failure report (no PR spam) and immediately launch the next hypothesis informed by prior reports; after a PR opens, wait until it is merged or closed before branching the next attempt.
```

- **Verifier / Stop Signal:** Separate trusted kernel re-measurement against base + enforced compute budgets + judge claim review + mandatory written report for both winning PRs and failed attempts.
- **Observed Outcome / Receipts:** Open-sourced (Apache-2.0, PyPI `outerloop-science`, ★49) and used daily in production by NYU's Agentic Learning AI Lab to co-develop active ML research codebases.
- **Primary Links:** [receipt 1](https://github.com/outerloop-science/outerloop) · [receipt 2](https://outerloop.science)

---

<a id="mikamikasuki-forest-editable-research-graph"></a>
## FOREST: Editable Research-Graph Agent for Long-Horizon Science

*Replace drifting linear chat history with an inspectable, branchable research graph linking ideas, literature, hypotheses, real compute experiments, ablations, figures, and paper claims directly to evidence.*

- **Author / Source:** `mikamikasuki` (`mikamikasuki/forest`) · [https://github.com/mikamikasuki/forest](https://github.com/mikamikasuki/forest)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent`, `Autoresearch`, `Research Graph` · **Discovery Channels:** `github-dork`

```text
Carry a scientific question from initial direction to finished manuscript inside an editable research graph (instead of a single drifting chat transcript):
1. Graph-Backed Discovery Pipeline:
   Idea discovery → literature review → hypothesis formation → experiment design → real execution on your compute → result analysis → research-path revision → baselines & ablations → figures & tables → full-paper generation.
2. Evidence-Linked Nodes: Store every idea, hypothesis, code run, metric table, decision, and paper section as connected graph nodes so every claim and figure traces back to the exact experiment artifact that produced it.
3. Branch, Prune & Redirect Without Restarting: When an experiment falsifies a direction or uncovers a stronger signal, prune the weak branch and fork from an earlier graph node while preserving all verified baselines and literature nodes.
```

- **Verifier / Stop Signal:** Real compute execution outputs + baseline/ablation nodes + strict claim-to-evidence graph edges linking manuscript prose and figures to raw experiment logs.
- **Observed Outcome / Receipts:** ★361 on GitHub; open-source end-to-end long-horizon science harness preventing context loss, compounding errors, and goal drift across multi-day autonomous research runs.
- **Primary Links:** [receipt 1](https://github.com/mikamikasuki/forest)

---

<a id="anthropic-claude-conjectures-genome-gazing-swarm"></a>
## Anthropic `Claude Conjectures`: Self-Organizing 'Genome Gazing' Biology Discovery Swarm

*Deploy thousands of self-organizing Claude agents to scan raw 64k-base DNA sequences and billions of proteins in `mgdb` for novel biological mechanisms, then filter through peer review and $100M in wet-lab grants.*

- **Author / Source:** Anthropic Molecular Biology Team · [https://www.anthropic.com/conjectures](https://www.anthropic.com/conjectures)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Multi-Agent Swarm` · **Discovery Channels:** `anthropic`, `x-dorks`, `youtube`

```text
Deploy self-organizing teams of coordinator and short-lived specialist agents across public genomic and protein structure databases (`mgdb`, billions of proteins and surrounding DNA):

High-level search directive:
"Look for anything that looks novel, unusual, or unprecedented that would, if true, change our understanding of biology or provide us with a lead for a new tool."

Multi-modal discovery loop:
1. Genome Gazing: Feed up to 64,000 letters of raw DNA directly to the model without traditional bioinformatics pipelines to spot unexpected reading frames, repeat architectures, or structural anomalies.
2. Specialist Verification Passes: Spawn focused specialist sub-agents to run protein-folding / docking models, search distant homologs across `mgdb`, check literature novelty, and assemble falsifiable computational evidence.
3. Conjecture Distillation: Filter raw leads through automated peer review and domain-scientist triage into structured Conjectures, each specifying (a) exact biological claim, (b) computational and genomic evidence, (c) why it matters if true, and (d) concrete wet-lab experiments to confirm or refute it.
```

- **Verifier / Stop Signal:** Multi-stage computational corroboration (raw DNA gazing + protein folding + cross-database `mgdb` homology + literature novelty checks) followed by domain-scientist triage and wet-lab experimental validation.
- **Observed Outcome / Receipts:** Over two months, thousands of Claude agents generated tens of thousands of candidate biological discoveries, distilled into an open catalog of several hundred Claude Conjectures (including 8-letter alternative genetic codes, an overlooked human brain gene, shark olfactory receptors, and 4 early in-house wet-lab confirmations such as RNA-guided DNA-cutting enzymes and candidate animal self-splicing proteins), backed by up to $100M in wet-lab grants (Dec 17, 2026; 28.3k likes on X, 238k YouTube views).
- **Primary Links:** [receipt 1](https://www.anthropic.com/conjectures) · [receipt 2](https://x.com/AnthropicAI/status/2133613460378243115) · [receipt 3](https://www.youtube.com/watch?v=1tyywaRhWck)

---

<a id="assert-kth-osaudit-holdout-autoresearch"></a>
## ASSERT-KTH `autoresearch`: Bubblewrap-Sandboxed, Noise-Margin & Fresh-Holdout Scientific Loop

*Fix the two silent killers of Karpathy autoresearch (single-run measurement noise and eval cheating) with `bwrap` sandboxing, `surface.frozen`, `osaudit`, noise-floor gating, and fresh per-round holdout confirmation.*

- **Author / Source:** ASSERT Lab, KTH Royal Institute of Technology (`ASSERT-KTH/autoresearch`, with `titenkov/autoresearch-retest`) · [https://github.com/ASSERT-KTH/autoresearch](https://github.com/ASSERT-KTH/autoresearch)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
# Hardened Scientific Autoresearch Contract (`autoresearch.toml` + `osaudit` + Fresh Holdouts)

Declare strict experiment boundaries in `autoresearch.toml` before running unattended iterations:
- `objective.metric`: exact numeric JSON key printed by the evaluation script.
- `surface.mutable`: explicit allowlist of files the agent may edit (any touch outside this list is automatically rejected before evaluation).
- `surface.frozen`: locked evaluation harness and datasets (read-only inside Bubblewrap `bwrap` sandbox).
- `run.command`: deterministic single evaluation parameterized by `{seed}` and `{data}`.
- `data.explore` vs `data.confirm` + `data.holdout_command`: explore on `data.explore`, then require winning edits to survive freshly generated held-out confirmation data on each round `{round}`.

LOOP DISCIPLINE (`ar` + `osaudit`):
1. Propose one hypothesis-driven edit strictly inside `surface.mutable`.
2. Commit candidate, execute inside `bwrap` via `osaudit run` under a hard wall-clock budget.
3. Keep ONLY if the improvement beats the current best by more than the empirically measured noise margin AND survives fresh held-out confirmation (re-running kept edits with `autoresearch-retest` eliminates 25-50 mbpb single-run mirages).
4. Append every keep, revert, rejection, and audit record to an immutable ledger.
```

- **Verifier / Stop Signal:** Bubblewrap (`bwrap`) OS sandbox + strict `surface.mutable` / `surface.frozen` file enforcement + `osaudit` verification + measured noise-margin gate + fresh per-round held-out confirmation (`holdout_command`).
- **Observed Outcome / Receipts:** Open-source `ar` CLI and `autoresearch-v1` schema from KTH's ASSERT lab (Dec 16, 2026); directly addresses single-run variance quantified by `titenkov/autoresearch-retest` (Dec 15, 2026), which showed 25-50 mbpb run-to-run noise on Apple M3 Max can erase naive single-run overnight keeps.
- **Primary Links:** [receipt 1](https://github.com/ASSERT-KTH/autoresearch) · [receipt 2](https://github.com/titenkov/autoresearch-retest)

---

<a id="hkust-mlevolver-context-folding-skill-deletion"></a>
## HKUST `MLEvolver`: Context Folding + Unused-Skill Deletion Autoresearch Harness

*Empirical fix for 100-iteration context rot in self-evolving agents: fold past attempts into reopenable digests and automatically delete any learned skill skipped 20 consecutive times.*

- **Author / Source:** HKUST KnowComp (`HKUST-KnowComp/MLEvolver`, arXiv:2611.28244) · [https://github.com/HKUST-KnowComp/MLEvolver](https://github.com/HKUST-KnowComp/MLEvolver)
- **Ambition:** `frontier` · **Runtimes:** `Claude Code`, `Codex`, `Custom Harness` · **Discovery Channels:** `github-dork`, `x-dorks`

```text
# MLEvolver Self-Evolving Autoresearch Loop (Context Folding + Active Skill Deletion)

Run up to 100 verifier-scored optimization attempts per task (GPU kernels, ML pipelines, or algorithms) with two explicit memory hygiene rules:
1. Context Folding (Attempt Memory): After every attempt, compress the full trace into a concise structured digest (hypothesis, diff summary, verifier score/error) and fold raw logs out of the active prompt. Give the agent an explicit `reopen(attempt_id)` tool to inspect full details of only the specific past attempts it chooses.
2. Skill Accumulation with Deletion (Procedural Memory): Distill reusable lessons from wins and failures into a persistent skill library, tracking how often the agent retrieves or skips each skill. Automatically DELETE any skill after 20 consecutive skips so stale or low-utility heuristics never pollute future prompts.
3. Propose -> Verify -> Update: On every step, propose, refine, or debug a candidate using only folded context + surviving high-utility skills, score against the benchmark verifier, and update both memories.
```

- **Verifier / Stop Signal:** Automated benchmark verifier across 100 attempts per task (KernelBench Level 3 correctness + speedup `fast_1`; MLE-Bench Lite Kaggle medal thresholds) with systematic ablation against AIDE and OpenEvolve.
- **Observed Outcome / Receipts:** Under a shared 100-attempt budget, MLEvolver outperformed both AIDE and OpenEvolve on both benchmarks: 72.7% medal rate on MLE-Bench Lite (22 competitions) and 94% `fast_1` score on KernelBench Level 3 (50 problems; released Dec 14, 2026).
- **Primary Links:** [receipt 1](https://github.com/HKUST-KnowComp/MLEvolver) · [receipt 2](https://arxiv.org/abs/2611.28244)

---

<a id="lucid-yukon-tpow-tensor-core-autoresearch-bounty"></a>
## Lucid Computing x Yukon Research `TPoW-v1`: Bit-Exact Tensor Proof-of-Work Autoresearch Challenge

*Open collaborative GPU kernel autoresearch challenge with a $10K H100 bounty: maximize bit-exact INT8 tensor-core Proof-of-Exhaustion throughput under fresh `drand` seeds to prove datacenters are not secretly training models.*

- **Author / Source:** Lucid Computing & Yukon Research (`@LucidComputing`, `@yukonresearch`) · [https://www.yukon.org/tpow-fast](https://www.yukon.org/tpow-fast)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Codex`, `CUDA/PTX Autoresearch` · **Discovery Channels:** `x-dorks`

```text
# TPoW-v1 Tensor Proof-of-Work Kernel Autoresearch Loop (tpow.fast)

Objective: Write the fastest bit-exact INT8 tensor-core implementation of `TPoW-v1` (a seeded 6-layer dense INT8 tensor-core network with exact `int32` accumulation) on a 400W NVIDIA H100 NVL (and H200) to tighten the public Proof-of-Exhaustion upper bound for AI compute governance.

Verification contract (zero-tolerance, ungameable oracle):
1. Bit-Exact Correctness: Output must match the reference `int32` accumulation bit-for-bit with zero tolerance (no approximate math, no FP8 shortcuts).
2. Unpredictable Per-Trial Seeding: Every leaderboard trial draws a fresh private seed combining an OS nonce + `drand` randomness beacon so precomputation or caching is impossible.
3. External Wall-Clock Harness: Keep edits that strictly lower external wall-clock latency while maintaining bit-exact parity; revert anything that fails parity or regresses throughput.
```

- **Verifier / Stop Signal:** Zero-tolerance bit-exact `int32` accumulation oracle + fresh per-trial OS-nonce/`drand` private seed + external wall-clock measurement on a 400W NVIDIA H100 NVL leaderboard.
- **Observed Outcome / Receipts:** Launched Dec 17, 2026 as the first open collaborative autoresearch challenge targeting an AI compute-verification open problem, backed by two $5,000 cash leaderboard tracks ($10,000 total) on `tpow.fast`.
- **Primary Links:** [receipt 1](https://www.yukon.org/tpow-fast) · [receipt 2](https://x.com/LucidComputing/status/2133608178864505139)

---

<a id="noam-brown-gpt-ada-48h-poker-research-loop"></a>
## Noam Brown x OpenAI Voyager (`GPT-Ada`): 48-Hour Unsupervised Autonomous AI Research Loop (World's Strongest Poker Bot)

*Give a frontier research model one unguided 48-hour objective ('make me the world's best poker bot') with zero algorithmic hints and an exploitability/head-to-head match oracle; it independently reinvented continuous bet-size gradient optimization and beat GTO Wizard v3.*

- **Author / Source:** Noam Brown (`@polynoamial`, OpenAI) · [https://x.com/polynoamial/status/2135017304492564807](https://x.com/polynoamial/status/2135017304492564807)
- **Ambition:** `moonshot` · **Runtimes:** `OpenAI Voyager (GPT-Ada)`, `Codex`, `Custom Research Harness` · **Discovery Channels:** `x-dorks`, `company-blog`, `youtube`

```text
# 48-Hour Unsupervised Game-Theory & Algorithm Discovery Loop (Noam Brown x OpenAI Voyager)

OBJECTIVE: Build the world's strongest 200BB heads-up no-limit Texas Hold'em bot from scratch in 48 hours (zero human research hints, zero access to external opponent bots during training/development).

CONSTRAINTS & EVALUATION HARNESS:
1. Decision Latency Budget: Every real-time decision must execute within ~2 seconds on target hardware (GB200), plus train a distilled policy network (`H6-Policy`) cheap enough to run on CPU.
2. Open-Ended Algorithmic Freedom: You are free to invent new search, value-network, abstraction, and solver techniques (e.g., differentiating through the value network with respect to bet sizes to optimize continuous bet-size abstractions while converging to optimal bet/call/fold frequencies).
3. Self-Play & Blind Head-to-Head Verification: Continuously evaluate candidate architectures in large-sample statistically significant head-to-head matches (reporting bb/100 with 95% confidence intervals) and keep only architectures that strictly dominate prior generations.
4. Clean-Room Reproducibility Check: Repeat from scratch in a separate 48-hour window (`H6`) without seeding from prior model attempts (`Tidal7c`) to confirm the discovery generalizes cleanly.
```

- **Verifier / Stop Signal:** Statistically significant head-to-head match evaluation (bb/100 with 95% confidence intervals) under strict 2s/move latency and blind zero-access holdout evaluation against GTO Wizard v2 and v3.
- **Observed Outcome / Receipts:** 8,703 likes, 5,560 bookmarks, and 1.29M views on X (Dec 21, 2026); `GPT-Ada` independently solved continuous bet-size optimization via value-network gradients (a direction PhD researchers had written off), built `Tidal7c` (+2.1 bb/100 over GTO Wizard v2, 95% CI [+0.2, +3.9]) and clean-room 48h `H6` (+0.2 bb/100 over `Tidal7c`), and distilled CPU `H6-Policy` beating GTO Wizard v3 by +1.3 bb/100 (95% CI [+0.1, +2.5]).
- **Primary Links:** [receipt 1](https://x.com/polynoamial/status/2135017304492564807) · [receipt 2](https://openai.com/index/voyager)

---

<a id="huggingface-smolswarm-self-distilled-team-loop"></a>
## Hugging Face `SmolSwarm` + `Legion` + `pi-swarm`: Collaborative Swarm Self-Distillation Loop (4 Small Agents Match 16)

*Stop brute-forcing swarm headcount: run flat message-board swarms in sandboxed containers (`Legion`), filter verifier-passing collaborative traces, and self-distill a 9B model so 4 trained teammates match 16 untrained ones at >2.4x speedup.*

- **Author / Source:** Hugging Face (`Loubna Ben Allal`, `Lewis Tunstall`, `Edward Beeching`, `Leandro von Werra`) · [https://huggingface.co/blog/smolswarm](https://huggingface.co/blog/smolswarm)
- **Ambition:** `moonshot` · **Runtimes:** `Hugging Face Legion`, `pi-swarm`, `TRL`, `Qwen3.5-9B`, `Pi / Claude Code / Codex` · **Discovery Channels:** `company-blog`, `github-dork`

```text
# Collaborative Swarm Self-Distillation Loop (Hugging Face SmolSwarm + Legion)

1. Collect Collaborative Swarm Demonstrations (`huggingface/legion`):
   - Launch teams of 4 flat peer agents in isolated Harbor sandbox containers with Python execution and a shared asynchronous message board (no predefined hierarchy or rigid role split).
   - Grade every finished swarm trajectory with the task's deterministic verifier; filter specifically for *successful collaborative* traces where teammates built on, critiqued, or verified each other's findings (do NOT train solely on solo traces, which degrades team performance).

2. Self-Distill the Base Model (`huggingface/smol-swarm`):
   - Fine-tune the exact same base model (e.g., `Qwen3.5-9B`) with SFT via TRL on its own verified collaborative trajectories so it learns *when* to post, *what* to share, and *how* to independently verify teammates.

3. Evaluate "Train Small, Swarm Big" on Held-Out Tasks:
   - Compare base vs self-distilled checkpoints as solo agents, independent samples, 4-agent swarms, and 16-agent swarms under matched token budgets and derived latency.
   - Deploy locally in your terminal via `pi install git:github.com/huggingface/pi-swarm` and invoke `/swarm <task> ... Finish only after the verifier reports.`
```

- **Verifier / Stop Signal:** Task-specific deterministic Harbor verifier grading swarm traces + held-out comparison across AoPS Math and SmallMath measuring accuracy, token efficiency, and derived latency against solo, independent, and 16-agent base swarms.
- **Observed Outcome / Receipts:** Published Dec 17, 2026 with open model (`SmolSwarm-9B`), datasets, `huggingface/legion` (177★), `huggingface/pi-swarm` (78★), and `huggingface/smol-swarm` (50★): 4 self-distilled 9B agents match 16 base agents at a fraction of tokens, scale to 16 agents (+11.2pp over base on hardest AoPS), and beat 1 agent at equal token budget with >2.4x derived latency speedup.
- **Primary Links:** [receipt 1](https://huggingface.co/blog/smolswarm) · [receipt 2](https://github.com/huggingface/smol-swarm) · [receipt 3](https://github.com/huggingface/legion) · [receipt 4](https://github.com/huggingface/pi-swarm)

---

<a id="masterzhou-autoresearch-scaling-laws-and-forgetting"></a>
## Autoresearch Scaling Laws & Periodic Forgetting Resets (`autoresearch-scaling` + UC Berkeley/Stanford Reset Protocol)

*Why long-horizon research loops plateau from context inertia, and the two empirical unlocks: periodic full-history forgetting resets starting strictly from the best verified commit (+15% vs parallel teams, +39% vs single agent) plus peer-best file sharing across 1,473 controlled runs.*

- **Author / Source:** Yufa Zhou et al. (`MasterZhou1/autoresearch-scaling`) & Shangyin Tan / Matei Zaharia et al. (UC Berkeley / Stanford) · [https://github.com/MasterZhou1/autoresearch-scaling](https://github.com/MasterZhou1/autoresearch-scaling)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Autoresearch Harness` · **Discovery Channels:** `github-dork`, `youtube`

```text
# Anti-Plateau Autoresearch Loop: Periodic Forgetting Resets + Out-of-Session Review + Peer-Best Sharing

1. Fixed-Budget Keep-or-Revert Round Prompt (from `MasterZhou1/autoresearch-scaling` `docs/prompts.md`):
   - Give each worker `k` candidate slots per round (`candidates/1..k`), the last round's metric + tail log, and `best/{editable}` + `results.tsv`.
   - When running a team, expose ONLY each peer's read-only `peers/<run>/best/{editable}` and `results.tsv` ("You cannot reach your peers; you only see these files").

2. Periodic & Stall-Triggered Forgetting Reset (UC Berkeley / Stanford `arXiv:2610.20563`):
   - Long histories induce *context inertia*: agents anchor on past failed paths and make shrinking, conservative edits.
   - Periodically (or after N stalled rounds), **completely discard every agent's conversation session and candidate history** and launch a fresh session seeded ONLY with the single best verified commit and this exact header:
     `This session starts afresh from the best so far; the experiments before it are not shown.`

3. Out-of-Session Fresh Review Pass:
   - Periodically spawn a separate clean-context reviewer reading only `TASK.md` and `best/{editable}` to break local idea-basin ceilings before resuming.
```

- **Verifier / Stop Signal:** Controlled fixed-budget judge scores across 1,473 runs / 52,875 experiments (VLIW SIMD kernels, AtCoder heuristics, lossless telemetry codec, 5-min `nanochat`) plus paired statistical audits and disjoint holdouts.
- **Observed Outcome / Receipts:** 1,473 controlled runs and 52,875 experiments archived on Hugging Face & Zenodo (`MasterZhou1/autoresearch-scaling`, Dec 15, 2026) establishing Depth, Reach, and Width scaling laws; paired with UC Berkeley/Stanford's forgetting protocol (`arXiv:2610.20563`, Latent Space Paper Club Dec 19, 2026) showing periodic full-state resets beat continuous parallel agents by up to +15% and single agents by up to +39%.
- **Primary Links:** [receipt 1](https://github.com/MasterZhou1/autoresearch-scaling) · [receipt 2](https://github.com/MasterZhou1/autoresearch-scaling/blob/main/docs/prompts.md) · [receipt 3](https://arxiv.org/abs/2610.20563) · [receipt 4](https://www.youtube.com/watch?v=Ucpm6iBgqHI)

---

<a id="jgsops-overnight-archive-discovery-swarm"></a>
## Overnight Archive Discovery Swarm: 8 Readers, 6 Refuters, and Two Possibly Unpublished Findings by Morning

*Point a swarm at digitized manuscripts nobody has transcribed, collect candidate discoveries, then give a second swarm one job: destroy them. A student found two candidate historical discoveries in one night for 22% of a weekly limit.*

- **Author / Source:** JGS (`@jgsops`) · [https://x.com/jgsops/status/2135411118122131896](https://x.com/jgsops/status/2135411118122131896)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Opus 5.6`, `ChatGPT (outside reviewer)`, `Any vision-capable agent` · **Discovery Channels:** `x-dorks`

```text
[The author's verbatim prompt, translated from Spanish: "Deploy multiple agents. Swarm it. Swarm it. Swarm it. Swarm it. Is that clear? Swarm it." The contract below is reconstructed from the author's account of what the swarm then did.]

Find something in <PUBLIC DIGITIZED ARCHIVE> that no published source reports.

1. READ. Launch 8 agents in parallel over volumes that have no OCR or transcription. Read the page photos directly. Each agent returns candidates with volume, page, image link, transcription, and why it might be new.
2. SEARCH FOR PRIOR WORK. For every candidate, look for an existing publication. Drop it if one exists.
3. REFUTE. Launch 6 fresh agents whose only job is to tear the finalists apart. One of them transcribes the key pages again without seeing the first transcription. Count the differences and say whether any changes the meaning.
4. CROSS-CHECK with independent sources from the period (letters, newspapers, ship logs). Spend no money.
5. OUTSIDE REVIEW. Give the surviving claims to a model from another lab and ask it to attack them. Lower the confidence of any claim it damages.
6. PUBLISH THE EVIDENCE, NOT ONLY THE CLAIM: transcriptions, images, calculations, sources, a probability for each claim, and what no specialist has reviewed yet.

Stop when every surviving claim has passed steps 2 to 5. Reporting zero discoveries is a valid result.
```

- **Verifier / Stop Signal:** A separate refutation swarm, a blind second transcription compared letter by letter, independent period sources, and a hostile review by a model from another lab.
- **Observed Outcome / Receipts:** About 20 candidates in under 3 hours from more than 30 volumes, cut to 2: a first-person account of the Ibarra expedition (around 1566), and evidence that the October 1722 Tenerife and Huelva/Algarve storms were one storm (author's odds: 75 to 80%). The blind transcription differed in 10 of about 4,300 letters, none changing the meaning. Five hours ran with no human input, and the whole night used 22% of the author's weekly limit. No specialist has reviewed either claim.
- **Primary Links:** [receipt 1](https://x.com/jgsops/status/2135411118122131896) · [receipt 2](https://x.com/jgsops/status/2135520256567160864)

---

<a id="anthropic-score-not-steps-chess-engine"></a>
## Give It a Score, Not Steps: The One-Hour Chess Engine That Invented Its Own Neural Network

*State the goal, the deadline and how it will be scored, then say nothing about method. The model built a basic engine, played it against itself, and trained a network nobody asked for.*

- **Author / Source:** Eugene Yan and Addy Osmani / Anthropic · [https://claude.dev/blog/getting-the-most-out-of-opus-5-6/](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- **Ambition:** `frontier` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `company-blog`, `anthropic`

```text
[Verbatim]

Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.

[The same shape for your own problem, adapted from the guide:]

<GOAL>. The rules are in RULES.md. A practice version of the scorer is in <PATH>; run it as often as you like. You have <N> hours (the command `timeleft` prints what is left), after which the workspace is scored as it stands. Nobody will answer questions.
```

- **Verifier / Stop Signal:** An outside scorer the model does not control: here, standard chess match software playing the finished engines against each other after a hard deadline.
- **Observed Outcome / Receipts:** Engines built by Opus 5.6 beat those built by Opus 5.5 in 98 of 100 games. Self-play followed by training a small network happened in every run without being requested. In a simulated container port given only a target and a practice scorer, Opus 5.6's software unloaded all 360 containers while Opus 5.5's unloaded 89.
- **Primary Links:** [receipt 1](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

---

<a id="flyjack-gated-experiment-refusal"></a>
## The Experiment That Refused to Run: Pre-Set Gates and a Publishable No (Flyjack Fly-Brain Model)

*Write the tests your experiment must pass to mean anything before you run it. When the gates fail, the loop's product is an explanation of why, and not a misleading result.*

- **Author / Source:** `hecatonheyrus/flyjack` · [https://github.com/hecatonheyrus/flyjack/blob/main/docs/REPORT.md](https://github.com/hecatonheyrus/flyjack/blob/main/docs/REPORT.md)
- **Ambition:** `frontier` · **Runtimes:** `Claude Code`, `Claude Opus 5.6`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the repository's protocol, README and report]

Question: can <MODEL> learn <TASK>?

1. PROTOCOL FIRST. Before any run, write the gates that must pass for a result to mean anything, each with a number. Commit them.
2. REFUSE BY DEFAULT. The experiment command must refuse to start until every gate has passed. Label any exploratory session as not interpretable.
3. DIAGNOSE each failed gate with controlled cuts: remove one component, rerun, and record what changed.
4. CONFIRM every candidate fix with fresh seeds and a pass mark set beforehand. Four of five when five were required is a failure.
5. LOG everything, including failed and stopped runs. Never overwrite an output. Record configuration and commit for each run.
6. STOPPING RULE, agreed in advance: if no fix has independent support, stop and write up the negative result: what was tested, where the signal stops, and what would have to change.

Claim only what the gates allow. A result about the model is not a result about nature.
```

- **Verifier / Stop Signal:** Numeric gates committed before the experiment, enforced by the launch command, with fresh-seed confirmation and a stopping rule agreed in advance.
- **Observed Outcome / Receipts:** On a 166,700-neuron fly connectome model, the vision gate failed: one cue activated 1 of 4,064 Kenyon cells and the other activated 1,464 in a runaway. The best repair passed 4 of 5 confirmation seeds where 5 were required, so it was rejected. The learning experiment was never run, and a draft report from Dec 21, 2026 explains the three blocking causes.
- **Primary Links:** [receipt 1](https://github.com/hecatonheyrus/flyjack/blob/main/docs/REPORT.md) · [receipt 2](https://github.com/hecatonheyrus/flyjack/blob/main/docs/PROTOCOL.md)

---

<a id="wireless-lab-do-nothing-null-test"></a>
## Feed Your Loop Changes That Do Nothing and Count How Many It Keeps

*Averaging three fixed seeds sounds careful. It kept 12% of changes that did nothing, more than trusting a single run.*

- **Author / Source:** `jafarSalim/autoresearch-wireless-lab` · [https://github.com/jafarSalim/autoresearch-wireless-lab](https://github.com/jafarSalim/autoresearch-wireless-lab)
- **Ambition:** `high` · **Runtimes:** `Autoresearch`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the repository's README]

Before I trust <AUTORESEARCH LOOP>, find out how often its keep rule fools itself.

1. NULL TEST. Propose 100 changes that cannot matter, such as a different random initialisation. Run them through the real keep rule. Every one it keeps is a false discovery. Report the rate.
2. PAIRED RULE. Score candidate and champion on the same seeds, and draw those seeds from a rotating pool of 24, so no small set gets tuned to.
3. THREE LOOKS. One seed: drop it if clearly behind. Three seeds: keep at p < 0.01. Eight more: keep at p < 0.04. Every keep must also beat <MINIMUM EFFECT>.
4. If six proposals in a row fail, change two or three things at once.
5. HOLDOUT. Retrain the final winner on 10 seeds no decision ever saw. Report the recorded best, the holdout score and the gap.
6. Run the null test again on the new rule.
```

- **Verifier / Stop Signal:** A null test in which every kept change is false by construction, and a final retrain on 10 held-out seeds.
- **Observed Outcome / Receipts:** Do-nothing changes kept: 10 of 357 with a single run, 14 of 117 with the mean of three fixed seeds, 0 of 105 with the paired test. The honest rule was also slower. It tied on channel estimation, had one of three runs stall on fibre equalisation, and lost badly on modulation classification, 17% accuracy against 54%, because it refused the lucky moves that got the simple rule off a plateau. Published Dec 25 on small CPU models with a rule-based proposer, not an LLM.
- **Primary Links:** [receipt 1](https://github.com/jafarSalim/autoresearch-wireless-lab)

---

<a id="ramulus-claim-tree-delaunay-proof"></a>
## Ramulus: Agents Propose, a Plain Program Keeps the Tree of Claims

*A new agent for every claim, another to refute it, and an engine with no model inside that decides what enters the record.*

- **Author / Source:** Guanlin Mo, Kangke Cheng and Hu Ding (USTC) · [https://github.com/MoGuanlin/Ramulus](https://github.com/MoGuanlin/Ramulus)
- **Ambition:** `moonshot` · **Runtimes:** `Codex`, `GPT-6.3 Astra` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the paper's abstract and the repository's README]

Work on <OPEN PROBLEM> until an established claim meets <CLOSURE CONDITION>, or I stop you.

STATE: a tree on disk. The root holds the question, the closure condition and the sources accepted as proved. Every other node holds one claim, its proof or refutation, and the report of its check. I approve the root. No agent may change it.
ENGINE: an ordinary program is the only writer. Agents send it reports, and it rejects any report that breaks a rule.

REPEAT, with a new agent for each task:
1. SELECTOR reads the tree and proposes the next claim, goes back to an earlier node, or ends the route.
2. PROVER proves or refutes that one claim.
3. CHECKER tries to refute the proof. Only a claim that survives counts as established.
4. Every third node, review the whole route.

"This is hard" and "we failed several times" are not reasons to end a route.
Verify numerical steps with interval arithmetic in a script I can run.
Set a spending limit on every run.
```

- **Verifier / Stop Signal:** An adversarial checker per claim, a rule engine that contains no language model, and 14 scripts that verify the numerical steps of both proofs without an API key.
- **Observed Outcome / Receipts:** The paper (Dec 24) reports two proofs that the worst-case stretch factor of planar Delaunay triangulations is exactly 1.5934986..., where the best bounds had been 1.5932 and 1.5949. The later campaign of the first proof took 73 agent tasks, 21 of them checks. The second proof took 137, 42 of them checks. The same model without the system found the lower bound and never proved the upper one. The authors checked both proofs themselves, and they credit Yutong Ai with an independent proof of the same value.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.41435) · [receipt 2](https://github.com/MoGuanlin/Ramulus) · [receipt 3](https://doi.org/10.5281/zenodo.25481249)

---
