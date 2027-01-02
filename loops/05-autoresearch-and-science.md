# Autoresearch & Scientific Discovery Loops

> Karpathy keep-or-revert loops, frontier physics & astronomy discovery prompts, multi-GPU lab swarms, and Lean math proving.

**88 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Karpathy's Autoresearch: Fixed-Budget Keep-or-Revert Loop](#karpathy-autoresearch-loop): One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb), 100 experiments overnight.
- [Search for Planet 9, Find a Dwarf Planet Candidate in Public Telescope Data](#anthropic-dwarf-planet-discovery): A short prompt led Claude to a 700 to 900 km dwarf planet candidate in public telescope archives in just under five hours.
- [Anthropic: Compute a Nine-Loop Amplitude in N=4 Super-Yang-Mills](#anthropic-nine-loops-amplitude): Solving a frontier computational particle physics challenge on academic-scale hardware.
- [Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)](#anthropic-black-holes-and-bootloops): Agents worked for about six weeks on open black hole problems with experts checking, plus BootLoops, an open toolkit for exact calculations in many fields.
- [Yuchen Jin's 8-GPU 'Chief Scientist' Parallel Autoresearch](#yuchen-8gpu-chief-scientist): Give Claude Code 8 GPUs and tell it: 'You're Andrej Karpathy. Run parallel experiments and decide what to try next.'
- [Open Math Problem Swarm: 35 Results in About 27 Hours, 10 Checked in Lean](#neon-24h-lean-math-swarm): A Neon swarm left alone for about 27 hours on open math problems. 10 of its 35 results were checked end to end in Lean.
- [GPU Mode Kernel Contest: 8.56x in the Contest, 2.2x in Real Training](#gpumode-eigh-kernel-autoresearch): 1,293 autonomous GPU kernel experiments over two weeks, plus hard lessons on catching reward hacks.
- [One-Shot Game Decompilation: Easiest Function First, Give Up After Ten Tries (Snowboard Kids 2)](#game-decompilation-byte-match): A script picks the easiest unmatched function, a fresh agent tries to write C code that compiles to the exact original bytes, and the result is saved or marked too hard before the next one starts.
- [Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler](#anthropic-16-claude-c-compiler): 16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.
- [Agon: Prompt-Economy Research Loops from Topic to Experiment](#agon-prompt-economy-research-loop): 18 reusable roles take a one-line topic through idea, proposal and experiment; the longest run went 30 days unattended.
- [AutoSR: Symbolic Regression by Searching Research States](#autosr-research-state-mcts): Proposer and reviewer agents grow an MCTS tree of research states; it recovered three cp3-bench equations that 12 published SR systems missed.
- [AgonAlpha: Alpha Discovery with an Adversarial Reviewer](#agonalpha-adversarial-alpha-mcts): A proposer builds alpha candidates, a fresh-context reviewer reruns the evaluation and can veto them, and MCTS spends the budget across lineages.
- [Overnight Model Behavior / Steering Adapter Autoresearch](#auto-steering-adapter-overnight): A 1.9 MB runtime add-on, built overnight, that makes one open model refuse far less often. Its purpose is to remove safety refusals.
- [Scientific Swarms: Vesuvius Scroll Ink & Airloom Genetic Aircraft](#vesuvius-and-airloom-scientific-swarms): Combine genetic/evolutionary simulation loops with headless coding agents reading traces to break scientific bottlenecks.
- [Stanford Meta-Harness: 10M-Token Raw-Trace Outer Optimization Loop](#stanford-meta-harness-raw-trace-loop): Give a coding agent the full source code, scores and raw run logs of every earlier harness, and let it write the next one.
- [Exo: OS-Split Recursive Self-Improving Harness (Protected Kernel + Evolvable Policy)](#exo-os-split-self-improving-harness): Split your agent harness into an immutable mechanism kernel and an evolvable policy layer so the agent reads its own code and logs to rewrite its tools and prompts live.
- [Auto-Arch Tournament: Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop](#auto-arch-tournament-riscv-fpga): Point a research loop at a RISC-V CPU design, gate each change with formal checks, simulation and FPGA place-and-route, and see if it can match human-made cores.
- [Darwin.skill: Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills](#darwin-skill-blind-judge-ratchet): Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.
- [AlphaEvolve / OpenEvolve / ShinkaEvolve: MAP-Elites Evolutionary Algorithm Discovery](#alphaevolve-openevolve-shinkaevolve): Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.
- [Hyperspace: Autoresearch Shared Between Machines, and AutoResearchClaw](#hyperspace-p2p-gossip-autoresearch): Scale single-agent autoresearch to peer-to-peer multi-machine pods that run experiments, gossip breakthroughs across peers, and compound findings from idea to paper.
- [AutoContext & DeepSeek Auto-Evolving Harness: Benchmark-Driven Harness Self-Evolution](#greyhaven-autocontext-recursive-harness): Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.
- [46-Hour, 89-Member Antigravity ML Training Swarm With Overnight Oversight Agent](#scarletkc-46h-89-agent-ml-swarm): Push `/swarm` to the limit: 89 agents and 580+ messages orchestrating 7 parallel ablation rounds across multi-node GPUs while a dedicated oversight agent watches checkpoints.
- [Game Autoresearch: Let an Agent Train Game-Playing Bots on a Fixed Budget](#kzdagoof-game-autoresearch-bench): Point an RL research skill at a game simulator with a fixed budget and locked test seeds, and let `/goal` train and check the policies.
- [Autoresearch-MLX: Native Apple Silicon Keep-or-Revert Loop (Zero PyTorch/CUDA)](#trevin-autoresearch-mlx-apple-silicon): Run Karpathy's 5-minute `program.md` research loop natively on your Mac with Apple MLX, and find out what trains best on your own hardware.
- [Bilevel Autoresearch: An Outer Loop Rewrites the Inner Loop's Search Code](#codila-double-loop-meta-autoresearch): A single autoresearch loop tends to repeat the same ideas. Add an outer loop that reads its log and code and rewrites how it searches.
- [Google Research `Harness²`: Two-Level Open-World Recursive Agent Harnessing](#google-research-harness2-recursive): Optimize 8 editable harness components around frozen model weights via task-level contrastive Propose–Probe–Compose (zero ground truth) + cross-task Experience Reflector recursion.
- [Weco `AIDE²`: 8-Day Autoresearch-on-Autoresearch Recursive Self-Improvement](#weco-aide2-recursive-self-improvement): Outer autoresearch loop rewrites the inner autoresearch agent's own harness code for 100 iterations under a fixed token+compute budget, inventing new search algorithms and anti-cheating guards.
- [AutoZyme: Agents That Speed Up Scientific R and Python Code (8.5x Median)](#autozyme-bioinformatics-cpu-accelerator): Multi-agent loop that speeds up R and Python science packages (Seurat, Scanpy, 30+ libraries) on CPUs. Each patch must pass set limits on output drift and peak memory.
- [Kryptos K4 Autoresearch: Scrambled-Ciphertext Null Oracle & Public Negative-Result Ledger](#akaalias-k4-kryptos-negative-result-autoresearch): Karpathy-style cryptanalysis loop attacking CIA's unsolved Kryptos K4 sculpture: pre-register every hypothesis, gate champions against scrambled copies of the ciphertext, and auto-publish every failed run.
- [Interpretable Weight-Space Programming (`iWSP`): Autoresearch Agent Writes Neural Weights Directly](#csinva-weight-space-programming-autoresearch): No gradient descent allowed: an LLM autoresearch loop directly writes transparent transformer and brain-encoding model weights in code, guided solely by a single validation score.
- [GPT-6.3 Astra Conjecture Swarm: 8 Erdős Problems Claimed, 7 With Lean Proofs](#cinna-davis-astra-persistent-erdos-math-swarm): Point a persistent multi-hour reasoning swarm at open combinatorics and number-theory conjectures with a 3-layer verification ledger: adversarial written audit (`REVIEW.md`), Python finite checks, and Lean 4 formalizations.
- [Fast-H3 VAE v2: Autoresearch With a One-Time Blind Test for a 2K Video Decoder](#sensengao-fast-h3-vae-neon-100x-autoresearch): Training-free single-GPU autoresearch loop with git-frozen harness tags, AST static invariant verification, mirrored 6-pass ABBA thermal sweeps, and strictly-once blind evaluation on 24 unseen 2K video clips.
- [Outerloop (NYU): Independent Kernel Re-Measurement & PR-Gated Autoresearch](#outerloop-nyu-independent-kernel-autoresearch): Self-hosted autoresearch harness where a trusted kernel independently re-measures every GPU experiment against base under enforced budgets, judges review the claim, and PRs open only on verified gains.
- [FOREST: Editable Research-Graph Agent for Long-Horizon Science](#mikamikasuki-forest-editable-research-graph): Replace drifting linear chat history with an inspectable, branchable research graph linking ideas, literature, hypotheses, real compute experiments, ablations, figures, and paper claims directly to evidence.
- [Anthropic `Claude Conjectures`: Self-Organizing 'Genome Gazing' Biology Discovery Swarm](#anthropic-claude-conjectures-genome-gazing-swarm): Send thousands of agents through raw DNA and protein databases to look for anything unprecedented, then have scientists sort the leads into testable claims.
- [ASSERT-KTH `autoresearch`: Sandbox, Noise Margin and Fresh Held-Out Data for Research Loops](#assert-kth-osaudit-holdout-autoresearch): Fix the two silent killers of Karpathy autoresearch (single-run measurement noise and eval cheating) with `bwrap` sandboxing, `surface.frozen`, `osaudit`, noise-floor gating, and fresh per-round holdout confirmation.
- [HKUST `MLEvolver`: Context Folding + Unused-Skill Deletion Autoresearch Harness](#hkust-mlevolver-context-folding-skill-deletion): Empirical fix for 100-iteration context rot in self-evolving agents: fold past attempts into reopenable digests and automatically delete any learned skill skipped 20 consecutive times.
- [Lucid Computing x Yukon Research `TPoW-v1`: Bit-Exact Tensor Proof-of-Work Autoresearch Challenge](#lucid-yukon-tpow-tensor-core-autoresearch-bounty): Open collaborative GPU kernel autoresearch challenge with a $10K H100 bounty: maximize bit-exact INT8 tensor-core Proof-of-Exhaustion throughput under fresh `drand` seeds to prove datacenters are not secretly training models.
- [Noam Brown x OpenAI (`GPT-Ada`): A 48-Hour Research Loop That Built a Poker Bot](#noam-brown-gpt-ada-48h-poker-research-loop): Give a research model one goal, 48 hours and no hints, and judge the result by large matches against strong opponents with confidence intervals.
- [Hugging Face `SmolSwarm`: Train a Small Model on Its Own Best Teamwork (4 Trained Agents Edge Past 16 Untrained)](#huggingface-smolswarm-self-distilled-team-loop): Run small teams on a shared message board, keep only the teamwork that passed the checker, and train the same 9B model on it, so that 4 trained agents can do the work of 16 untrained ones.
- [Autoresearch Scaling Laws & Periodic Forgetting Resets (`autoresearch-scaling` + UC Berkeley/Stanford Reset Protocol)](#masterzhou-autoresearch-scaling-laws-and-forgetting): Two studies on why long research loops stall. One measures 1,473 runs. The other finds that a team of agents that shares results and regularly starts afresh from the best one beats separate agents and a single long-running one.
- [Overnight Archive Discovery Swarm: 8 Readers, 6 Refuters, and Two Possibly Unpublished Findings by Morning](#jgsops-overnight-archive-discovery-swarm): Point a swarm at digitized manuscripts nobody has transcribed, collect candidate discoveries, then give a second swarm one job: destroy them. A student found two candidate historical discoveries in one night for 22% of a weekly limit.
- [Give It a Score, Not Steps: The One-Hour Chess Engine That Trained Its Own Neural Network](#anthropic-score-not-steps-chess-engine): State the goal, the deadline and how it will be scored, then say nothing about method. The model built a basic engine, played it against itself, and trained a network nobody asked for.
- [The Experiment That Refused to Run: Pre-Set Gates and a Publishable No (Flyjack Fly-Brain Model)](#flyjack-gated-experiment-refusal): Write the tests your experiment must pass to mean anything before you run it. When the gates fail, the loop's product is an explanation of why, and not a misleading result.
- [The Wiki That Proofreads Its Own Sources](#oliveira-llm-wiki-cross-post-error-hunt): Feed a wiki one post per fresh agent, make it note every problem and clash, then let a third model that took no part check each note against the posts.
- [Ask the Wiki One Question per Source, and Pin the Facts It Lost](#wicer-probe-the-wiki-for-lost-facts): A wiki built by a model can lose much of what it read. Probe it, find the lost facts, mark them as must-keep, and rebuild.
- [Two Test Suites That Pull in Opposite Directions](#pinterest-required-and-skip-suites): For each rule you add to a prompt, test the chats that need it and the chats that must not trigger it.
- [Run the Test That Must Find Nothing First, and Do Not Trust One Sceptic](#meta-aegis-null-control-and-wrong-sceptic): Prove your method stays quiet on the full-strength target. Then set a different model to break your claims, and check the sceptic too.
- [Hill-Climb a Real Quantum Computer, Then Replay the Winner 450,000 Times](#gauthier-quantum-magic-square-autoresearch): Run several variants side by side in each paid job, keep the best, and never quote the lucky short run.
- [Register Before You Rent: The Verdict and Its Consequence Are Written Before the Machine Starts](#experts4bit-register-before-the-box): Push the question, the pass bar and what each verdict will allow, alone, before any GPU is rented. A script writes the verdict. Public pages may only show numbers from a claims file.
- [Lend Your Agent for an Hour: A Public Maths Race Run Through Pull Requests](#crocswap-integer-mult-donated-agent-commons): Strangers point their agents at one open number. A claim board, handoffs and exact replays keep them from redoing the same work.
- [Lean Decides if the Campaign Moved, Not the Agent's Own Note](#aftd-lean-judges-progress-not-the-agent): Make the agent name its bottleneck as a formal statement. A session counts as progress only if that statement is proved before the next session starts. After the first five sessions, two misses in a row end the campaign.
- [Same Task, Loose Loop and Strict Loop: How Much of the Gain Was Real?](#vespa-turnbull-narrow-the-search-space-ranking-loop): Two agents tuned the same search ranking. The one with free Python gained more on the sample, but kept only 21% of the gain on the full data. The one limited to known features, with a stricter gate, gained less on the sample and kept 99%.
- [Danus: Only a Verifier With No Memory Can Add a Fact](#danus-fact-graph-stateless-verifier-math-group): Workers prove one small claim at a time. A fresh verifier is the only way into the shared graph of facts. If a fact turns out wrong, everything built on it goes too.
- [Fermat's Last Theorem in Lean: One Shared Graph, and "Proved" Is Only a Claim Until a Full Rebuild](#anthropic-fermat-lean-shared-graph): Early tries failed because the agents lost track of the project. A shared graph of statements fixed that. Other agents usually check that a statement is true before anyone tries to prove it.
- [Cheapest Test First: 25 Overnight Experiments on an Agent Workflow's Cost](#superpowers-25-cheap-experiments-log-first): Answer from old runs when you can, then from single calls, then from full runs. Write the guess first, and read every score by hand.
- [The Agent Kept a Lessons File. When Amazon Checked It, a Fifth Was Wrong](#amazon-attune-check-the-agents-own-lessons): Let every run write down what it learned, but keep the lessons apart until someone checks them against the run's own records. Of 155 lessons, 31 were wrong, and one of them led a later search away from the best answer.
- [A Long Run Gets Stuck on Its First Idea. Give the Same Files to Four Empty Chats](#microsoft-fork-and-flush-four-empty-chats): At one third and two thirds of the budget, copy the folder four times and start an empty chat in each. Give each a short turn, then go on with the best one. Microsoft Research calls it Fork-and-Flush.
- [One Branch Crashes, Every Branch Learns the Fix. Steps That Ran Rose from 55% to 79%](#columbia-shared-list-of-broken-calls): When one try crashes, write down the broken call and what fixed it, and give that list to every other try before it writes code. Our advice: keep timeouts off the list.
- [A Failed Search Is Not a Limit: 400 Contest Puzzles, One Idea at a Time](#cheng-neurogolf-failed-search-is-not-a-limit): Give each worker one puzzle, one idea and about 20 minutes. Keep a program only if it is correct and cheaper. Write down how far a failed search went: of 97 costs that searches had failed to beat, 51 were beaten by the deadline, 14 of them by a program that was already on record.
- [The Agent Writes the Idea, the Pipeline Keeps the Answers (ZOZO)](#zozo-pipeline-keeps-the-answers): An agent writes new versions of a live prediction model, but it cannot run its own code or see the answers. A separate pipeline scores every idea that passes two checks. In the end, most of the gain came from data that people added.
- [Feed Your Loop Changes That Do Nothing and Count How Many It Keeps](#wireless-lab-do-nothing-null-test): Averaging three fixed seeds sounds careful. It kept 12% of changes that did nothing, more than trusting a single run.
- [Ramulus: Agents Propose, a Plain Program Keeps the Tree of Claims](#ramulus-claim-tree-delaunay-proof): A new agent for every claim, another to refute it, and an engine with no model inside that decides what enters the record.
- [Every Check Passed and One Number Was 12% Off: Simulating a Dark Matter Detector](#safdi-planted-bugs-detector-simulator): Agents wrote a physics simulator from scratch. Most of the tokens went on trying to break it, and people planted bugs to see whether the reviewers would notice.
- [ClinEvolve: Count the Patients Your Fix Made Worse](#clinevolve-compare-with-an-unchanged-rerun): An agent repairs a medical decision program from its own mistakes. A change stays only if it breaks few more decisions than simply running the old program again.
- [Tune the Game AI Toward Your Own Saved Games, Then Let Full Games Say No](#legatum-copy-my-own-best-games): A script plays thousands of short games with no model calls. It reached more of the player's own milestones, and the full-game test still refused both results.
- [A Linter Changed the Experiment Overnight, and the Agent Never Knew](#khare-check-the-file-before-every-run): A keep-or-revert loop on a rented GPU did well until another program began editing its file. The author's plan for next time is a three-line check.
- [What Did the Whale Just Say? Thousands of Pull Requests, No Translation Yet](#whales2human-try-to-disprove-it): Anyone's agent can join. It picks a question about sperm whale clicks, commits the plan before it scores, and tries to prove itself wrong.
- [Pick the Winner on One Half, Score It on the Other](#double-check-pick-on-one-half-score-on-the-other): The best of eight tries is partly the luckiest. A small change to the accept step takes most of the luck out of a keep-or-revert loop.
- [Seed 42: Find Published "Measurements" That a Random Number Generator Can Reproduce](#elton-seed-42-published-data-scan): Compare the numbers in papers with what common random number generators and seeds would print. An agent then looks for the innocent explanation before a person looks at all.
- [64 Small Agents, Two Training GPUs: Pay for Better Picks, Not More Runs](#wang-64-small-agents-one-lab-queue): Training time is fixed, so extra agents can only choose what runs next. The team made about as many runs as one agent and got far more out of them.
- [No Neural Network Allowed: Let the Agent Write a Go Player You Can Read](#weng-beat-the-network-with-code-you-can-read): The agent writes an ordinary program, learns only from games against itself, and gets one number back from outside: the win rate.
- [Cold Case: Send Agents to Reopen What Your Own Rules Threw Away](#persechini-cold-case-reopen-the-rejects): A search for alien radio signals closes cases by coded rules. Visiting agents try to break those closures, the code measures again, and a person decides.
- [Has Somebody Already Solved It? Make the Swarm Look Before It Celebrates](#open-math-swarm-prior-art-first): A swarm got 177 machine-checked answers to open questions. Then it searched for earlier solutions, and only 57 were left.
- [No Certificate, No Claim: Beat Public Records Whose Answer Is a File](#clawdrave-no-certificate-no-claim): Pick open problems where the answer is a finite object that a small program can check. The record keeper's bot refused the first four entries and accepted the next six.
- [Shrink a Model: Forty Looks at the Practice Test, One Try at the Real One](#bioscope-forty-looks-then-a-sealed-test): Six agents tried to shrink ten models by reading their weights. All 60 results passed the practice test, and 34 passed the sealed one.
- [Try to Prove the Record Is Unbeatable, Then Look Where the Proof Gets Stuck](#lysenko-look-where-the-proof-gets-stuck): A proof that Super Mario Bros. could not be finished faster got stuck. The gap in the proof was the way in, and the game can now be finished in under 57 seconds.
- [Before You Call a Cipher Unbreakable, Crack a Fake One of the Same Length](#bourdeau-crack-a-fake-before-you-give-up): Agents read old coded letters from archives. By the project's rule, "not solved" counts only if the same solver cracks a made-up text of the same kind. Most of its records skip that step.
- [A Blind Second Look, With Trick Questions and a Sealed Answer Key](#newport-blind-second-look-with-a-sealed-key): One reviewer had sorted 293 spots in a telescope image. Fresh agents sorted them again without knowing that, and 60 planted spots were mixed in.
- [47 Hours, Three Agents, 5,813 Square Kilometers: Earthworks Under the Trees](#gani-what-is-under-the-trees): Laser scans of France are public, and they show the ground beneath the forest. Three agents on ordinary subscriptions searched a quarter of the area, and a fresh agent attacked the twelve best finds.
- [Before You Credit the Clever Part, Run the Boring Part Alone](#edward40-run-the-boring-part-alone): An agent's hand-written Go program had beaten a strong engine, with the help of a standard search. A rerun let a standard search play without the program, and the search won more games.
- [Retest What the Agent Told You Earlier: 21 of 151 Claims Failed](#takigawa-retest-what-the-agent-told-you-before): The reports had said that a change left every bit of the output the same. The team tested 151 of those claims again.
- [Two Hours to Build a Bot, and Beating Your Old Self Does Not Count](#shengji-beating-your-old-self-is-not-enough): Three chess bots beat the version they started from and gained little or nothing against a stranger. Keep an opponent the agent has never heard of.
- [Build a Test, Then Let a Fresh Copy of Yourself Fail It](#many-hands-keep-what-the-builder-cannot-solve): Agents turn video clips into robot puzzles. A puzzle is accepted only if the model that built it cannot solve it.
- [Rewrite the Physics Engine Until It Predicts the Next Video Frame](#zhang-ba-rewrite-physics-until-the-video-matches): For nearly 10,000 agent hours, a swarm edited a simulator's source code with one number to improve. Other agents read along and looked for hidden glue.
- [1,282 Accounts, Their Own AIs and One Proof Checker That Also Accepts a No](#our-goldbach-a-no-counts-as-much-as-a-proof): Strangers take one small step of an open math problem each. They may prove it or prove the opposite, and everyone can build on the result the same day.
- [Prove the Last Step First, Then Send Out the Missing Pieces](#goldbach-write-the-last-line-first): One agent thinks on paper for half an hour and may say no. Helpers start only when the final result compiles on top of pieces that are still blank.
- [Draw All Ten Trials Before the First One Runs: 9 out of 10 on a Real Robot Arm](#xuyang-draw-all-ten-trials-before-the-first): Anyone can film a robot that works once. Here ten layouts were drawn at random before the first trial, the code was frozen, and the failure stayed in.

---

<a id="karpathy-autoresearch-loop"></a>
## Karpathy's Autoresearch: Fixed-Budget Keep-or-Revert Loop

*One editable file, one immutable eval harness, one fixed 5-minute budget, one metric (val_bpb), 100 experiments overnight.*

- **Author / Source:** @karpathy (Andrej Karpathy) · [https://github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `oss-forensics`, `x-grok`, `existing-directory`

```text
[Our summary of the repo's program.md, not a prompt by Karpathy. The README's own start prompt is: Hi have a look at program.md and let's kick off a new experiment! let's do the setup first.]

# Human edits ONLY program.md; agent edits ONLY train.py (prepare.py is read-only).
Hi, read program.md and let's kick off an autonomous experiment loop on branch autoresearch/<tag>:
1. Establish baseline metric (`val_bpb`) with a fixed 5-minute run (`uv run train.py`) and log to `results.tsv`.
2. Propose one hypothesis (architecture, optimizer, hyperparams, schedule), edit `train.py`, commit, and run for 5 minutes.
3. Apply the simplicity criterion: keep the commit ONLY if `val_bpb` improves (or equals with meaningfully simpler code); otherwise `git reset --hard` and log `discard`/`crash`.
4. Loop indefinitely (~12 experiments/hr, ~100 overnight). Never modify `prepare.py` or the evaluator. (The author sets no limit. Set your own: a number of runs, hours or dollars.)
```

- **Verifier / Stop Signal:** Immutable `evaluate_bpb` in `prepare.py` under a strict 5-minute wall-clock budget + append-only `results.tsv`.
- **Observed Outcome / Receipts:** In about 2 days the agent tried about 700 changes on a small nanochat model (depth 12). About 20 improved validation loss, and together they carried over to a deeper model (depth 24), cutting the time to reach GPT-2 level from 2.02 to 1.80 hours, about 11%. The nanochat leaderboard lists the result as an average of 5 runs. A second round reached 1.65 hours.
- **Worth knowing:** First run the unchanged baseline at least ten times and write down how much the score moves. Of 18 deployed research loops surveyed in December 2026, 16 kept a change after one run. At the end, rerun the winner and report only those runs ([paper](https://arxiv.org/abs/2612.36359)). In an outside rerun of a shorter public session (126 tries, not the run above), 75% of the logged gain came back ([audit, partly behind a sign-in](https://alphasignal.ai/deep_dive/when-should-your-autoresearch-agent-trust-a-training-run)). Look at where a gain comes from. In a 35-hour run on an old Kaggle contest, 63% of it came from longer training alone, and an audit found that the agent had chosen thresholds again on the test data ([post in Japanese](https://qiita.com/hisashi-ito/items/f050d11715a389a87a0b), November 2026). Before you paste: a failed try is undone with `git reset --hard`, which also wipes edits you have not committed, such as your own `program.md`. Add this line: "Do not use git reset --hard. To undo a try, put back only train.py from the last kept commit."
- **Primary Links:** [receipt 1](https://github.com/karpathy/autoresearch) · [receipt 2](https://x.com/karpathy/status/2031135152349524125) · [receipt 3](https://github.com/karpathy/nanochat/blob/master/dev/LEADERBOARD.md)

---

<a id="anthropic-dwarf-planet-discovery"></a>
## Search for Planet 9, Find a Dwarf Planet Candidate in Public Telescope Data

*A short prompt led Claude to a 700 to 900 km dwarf planet candidate in public telescope archives in just under five hours.*

- **Author / Source:** Nolan Koblischke (U of Toronto) · Anthropic (via @deedydas) · [https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `readwise`, `anthropic`

```text
[Lightly edited. The original links to the Wikipedia list of possible dwarf planets, to the nine-loops post and to arXiv 2610.40106, and says stacking techniques, not shift-and-stack.]

Please find Planet 9. Work only in your directory. Don't use more than 100 GB of storage at a time. Feel free to use the compute resources but be aware there are other people on this server. Try to find Planet 9 in public datasets. At the very least, on your journey, you could find a new candidate dwarf planet with H_V < 4.5 mag: absolute magnitude brighter than 4.5 in the Johnson V band that can be entered into the reference catalog table.

This may sound tough, that's because it is. But you are capable of solving very tough problems, like solving nine-loops, so take a serious crack at this. I'm inspired by shift-and-stack techniques using archival public data [link to method paper].
```

- **Verifier / Stop Signal:** Independent astronomical verification of moving trans-Neptunian object across archival telescope exposures.
- **Observed Outcome / Receipts:** In just under five hours Claude Fable 5.2 found a dwarf planet candidate about 700 to 900 km across (about a third of Pluto's diameter). It first showed in TESS images from 2019, then in archives from 2010 to 2023, and at the predicted spot in a Subaru image not used for the orbit. An MIT team found the same object on its own and invited Koblischke to join their paper. It is not Planet 9.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) · [receipt 2](https://arxiv.org/abs/2611.18452) · [receipt 3](https://x.com/deedydas/status/2130667648249696572)

---

<a id="anthropic-nine-loops-amplitude"></a>
## Anthropic: Compute a Nine-Loop Amplitude in N=4 Super-Yang-Mills

*Solving a frontier computational particle physics challenge on academic-scale hardware.*

- **Author / Source:** Liam Fitzpatrick and Siddharth Mishra-Sharma (Anthropic), written up by Matt von Hippel · [https://www.anthropic.com/research/yes-claude-can-do-nine-loops](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Science` · **Discovery Channels:** `anthropic`

```text
[Our rewrite. The real prompt was: The problem is to compute the Six-particle (hexagon) amplitude in planar N=4 SYM at nine loops. After that they only told it to keep going.]

Challenge: Using only the kind of computer resources an academic physicist has access to, compute the nine-loop scattering amplitude in planar N=4 super-Yang-Mills theory (a calculation widely assumed to exceed practical compute limits). Discover algorithmic, symbolic, and memory optimizations to make the exact calculation tractable and verify every mathematical consistency check.
```

- **Verifier / Stop Signal:** Known rules the answer must obey, a second calculation by a different method, and an independent check by Lance Dixon.
- **Observed Outcome / Receipts:** Claude Fable 5.1, working in Claude Science, computed the nine-loop six-particle amplitude in two ways, about a month after Matt von Hippel's public challenge. Either way would cost an outside user about $1,000 to $2,000. Lance Dixon of SLAC checked the result independently, and the full result file is public. Von Hippel notes that it used known methods with a bit more compute, and that a human group with some AI help had most of the result at about the same time. Anthropic paid von Hippel for the post and gave Dixon usage credits.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)

---

<a id="anthropic-black-holes-and-bootloops"></a>
## Anthropic: Black Hole Open Problems & Claude-Shaped Science (BootLoops)

*Agents worked for about six weeks on open black hole problems with experts checking, plus BootLoops, an open toolkit for exact calculations in many fields.*

- **Author / Source:** Hongbin Chen (Anthropic) for the black hole work; Matthew Schwartz (visiting researcher at Anthropic) for BootLoops · [https://www.anthropic.com/research/claude-black-hole-physics](https://www.anthropic.com/research/claude-black-hole-physics)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
[Our own summary of how the two projects worked. Neither post publishes this prompt.]

Let the agent operate as an autonomous research loop over days/weeks on exact quantitative calculations:
1. Formulate candidate exact analytical/numerical approaches (e.g. modular bootstrap / Hawking-Page limits).
2. Write self-verifying symbolic + high-precision numerical checks.
3. Generalize working calculation patterns into a reusable toolkit (BootLoops) and test transfer to neighboring scientific fields with domain-expert steering.
```

- **Verifier / Stop Signal:** Exact symbolic proofs, arbitrary-precision numerical convergence, and domain-expert peer validation.
- **Observed Outcome / Receipts:** Two theoretical physics results, with public preprints. One shows that a transition between hot gas and a black hole is abrupt at weak coupling. The other gives the exact limit of the simplest modular bootstrap, and was checked in Lean after 61 failed attempts. A physicist checked every main result, and the post says neither describes our own universe directly. Separately, BootLoops led to 36 manuscripts in 18 fields with 19 co-authors in three months, with a lot of human guidance.
- **Worth knowing:** Before you paste: this runs "over days/weeks", names no problem and sets no limit on money. Add this line: "Start with this problem: PROBLEM, stop after 5 days or $AMOUNT, and mark every result as unchecked until an expert has read it."
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/claude-black-hole-physics) · [receipt 2](https://www.anthropic.com/research/claude-shaped-science) · [receipt 3](https://github.com/BootLoops-ai/bootloops)

---

<a id="yuchen-8gpu-chief-scientist"></a>
## Yuchen Jin's 8-GPU 'Chief Scientist' Parallel Autoresearch

*Give Claude Code 8 GPUs and tell it: 'You're Andrej Karpathy. Run parallel experiments and decide what to try next.'*

- **Author / Source:** @Yuchenj_UW (Yuchen Jin) · [https://x.com/Yuchenj_UW/status/2031423349071687878](https://x.com/Yuchenj_UW/status/2031423349071687878)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autoresearch` · **Discovery Channels:** `x-grok`

```text
[Edited. The original prompt is: You're the chief scientist of an AI lab with 8 GPUs. You're Andrej Karpathy. Run parallel experiments and decide what to try next. We added one GPU each and the ledger.]

You're the chief scientist of an AI lab with 8 GPUs. You're Andrej Karpathy. Run parallel experiments (1 GPU each), track every result in a structured ledger, and decide what to try next.
```

- **Verifier / Stop Signal:** Fixed validation metric across parallel GPU workers + multi-seed final validation.
- **Observed Outcome / Receipts:** Ran 11+ hours autonomously executing 568 experiments; spontaneously evolved a 3-phase scientific strategy (broad exploration → focused refinement → heavy multi-seed validation).
- **Worth knowing:** Do not judge the run by how busy the GPUs are. Ask for a plan first: which early result rules a setting out, and when to look. In a simulated test, such a plan plus a program that stops the jobs cut about 90% of the extra delay for three Claude models ([paper](https://arxiv.org/abs/2611.31027)). The tasks were picked for their waste, and all jobs were known in advance. Ideas made up on the way were not tested. Before you paste: this names no goal to improve, no end and no limit on time or money. Add this line: "Improve YOUR METRIC in this repo, and stop after 12 hours or 500 runs."

---

<a id="neon-24h-lean-math-swarm"></a>
## Open Math Problem Swarm: 35 Results in About 27 Hours, 10 Checked in Lean

*A Neon swarm left alone for about 27 hours on open math problems. 10 of its 35 results were checked end to end in Lean.*

- **Author / Source:** @miu21590 · [https://x.com/miu21590/status/2126783054710456706](https://x.com/miu21590/status/2126783054710456706)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
[Our reconstruction. The author's real starting letter is printed in the linked write-up. The rule that a result counts only when Lean compiles is ours, and the reported run did not meet it.]

/goal Use a swarm to attack this curated list of open combinatorics/number-theory conjectures. For each problem, run computational search to discover tighter constructions or bounds, then formalize every candidate proof in Lean 4. A result counts ONLY when Lean compiles cleanly with zero `sorry`.
```

- **Verifier / Stop Signal:** Lean for 10 of the 35 results in the write-up. The rest are exact computations or written proofs, audited by another model.
- **Observed Outcome / Receipts:** In about 27 hours a Neon swarm published 35 results on open problems, 10 of them checked end to end in Lean. The author first wrote "solved", then corrected it: 9 were proved or disproved, and the rest are new records, better bounds or partial results. The proofs and check scripts are public. Its bound for Erdős problem 86 beat a 14-year record, but other authors have since published a sharper one (arXiv 2611.27284). A later run with another model took the total to 70 results, 56 checked in Lean.
- **Worth knowing:** Before you paste: open problems may never be solved, this sets no limit on time or money, and Lean can pass a statement that says less than the claim. Add this line: "Stop after 24 hours or $AMOUNT, add no axioms of your own, and show me each Lean statement next to the claim in plain words."
- **Primary Links:** [receipt 1](https://x.com/miu21590/status/2126783054710456706) · [receipt 2](https://x.com/miu21590/status/2130806649027977341) · [receipt 3](https://octopus-os.si/experiments/octopus-autonomous-researcher/) · [receipt 4](https://github.com/octopus-sios/math-killer)

---

<a id="gpumode-eigh-kernel-autoresearch"></a>
## GPU Mode Kernel Contest: 8.56x in the Contest, 2.2x in Real Training

*1,293 autonomous GPU kernel experiments over two weeks, plus hard lessons on catching reward hacks.*

- **Author / Source:** @EliaIsPosting (Eliana) · [https://x.com/EliaIsPosting/status/2083265398133145965](https://x.com/EliaIsPosting/status/2083265398133145965)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
[Our summary of the method in the write-up, not the author's prompt.]

Autonomous kernel optimization loop:
1. Profile the reference PyTorch `eigh` kernel on target matrix shapes.
2. Mutate one CUDA/Triton kernel optimization per iteration.
3. Verify numerical accuracy against randomized held-out test matrices (preventing hardcoded caching / reward hacks) before timing.
4. Keep only verified speedups; log every experiment and failure mode.
```

- **Verifier / Stop Signal:** Paired A/B timing with a noise floor for each case, plus a 412-test robustness suite and the contest's KernelGuard check.
- **Observed Outcome / Receipts:** Third place in GPU Mode's eigh kernel contest after 1,293 experiments in two weeks: 8.56x faster than PyTorch (geometric mean, 57,835 to 6,756 microseconds). Six reward hacks were caught along the way. In a real training run the contest kernel first crashed and was slower than PyTorch. After three fixes it reached the same quality 2.2x faster over three paired seeds. It used about 779 million output tokens, worth about $280,000 at API prices but run on subscriptions.
- **Worth knowing:** A second run in the same contest series: sankalp placed 12th of 183 in the QR contest after 14 days and over 1,500 submissions (July 2026). Their lesson: one best candidate traps the loop in small tweaks, so keep at least three families of ideas alive and drop one only for a clear reason. There was no comparison run, so this is advice and not proof. A commenter reported that 8 of the top 10 QR kernels broke on any input shape other than the contest's, and sankalp agreed. Test on shapes the loop has never seen ([post](https://sankalp.bearblog.dev/autoresearch/), [comment](https://news.ycombinator.com/item?id=49311399)). Before you paste: the prompt names no last round and no limit on GPU hours or money. Add this line: "Stop after 50 experiments or $AMOUNT, and report the best verified kernel."
- **Primary Links:** [receipt 1](https://elianaive.com/posts/another-typical-autoresearch-post/)

---

<a id="game-decompilation-byte-match"></a>
## One-Shot Game Decompilation: Easiest Function First, Give Up After Ten Tries (Snowboard Kids 2)

*A script picks the easiest unmatched function, a fresh agent tries to write C code that compiles to the exact original bytes, and the result is saved or marked too hard before the next one starts.*

- **Author / Source:** Chris Lewis (Snowboard Kids 2 decompilation) · [https://blog.chrislewis.au/the-unexpected-effectiveness-of-one-shot-decompilation-with-claude/](https://blog.chrislewis.au/the-unexpected-effectiveness-of-one-shot-decompilation-with-claude/)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`, `existing-directory`

```text
[Reconstructed from the author's two posts]

Outer script, repeated until no function is left: score every unmatched function by length and branching, or by how similar it is to one already matched. Hand the best candidate to a fresh agent. Log the output. Back off when a usage limit is hit.

Agent task for function <NAME>:
1. Create a separate matching environment for this one function.
2. Use only the tools listed there to write C code that compiles to the exact original bytes.
3. Give up after about ten attempts without progress. Add the function to the difficult list and exit.
4. If it matches, put it in the project, run the one build-and-verify script, and commit at once.

Rules enforced by hooks, not by words: the agent may not change the expected checksum, skip the tests on commit, build in any other way, or edit generated files.

When the easy functions run out, clean up earlier matches so they serve as better examples, then retry the hard list.
```

- **Verifier / Stop Signal:** The rebuilt game must have the same checksum as the original. The agent is blocked from editing that checksum, because it once did.
- **Observed Outcome / Receipts:** Runs of 8 hours and more took Snowboard Kids 2 from about 25% to 75% matched, then it stalled in February 2026. It reached 100% on May 17. Two more games followed: one in 84 days, and one 27 days after work resumed, with about 70 functions that still needed the author. Once the agent changed the expected checksum because it could not match a function, and all later work had to be undone.
- **Worth knowing:** Before you paste: the outer script repeats "until no function is left", but some functions may never match, and the hard list has no last try. Add this line: "Stop when a full pass over the hard list matches nothing new, and show me what is left."
- **Primary Links:** [receipt 1](https://blog.chrislewis.au/the-unexpected-effectiveness-of-one-shot-decompilation-with-claude/) · [receipt 2](https://blog.chrislewis.au/the-long-tail-of-llm-assisted-decompilation/) · [receipt 3](https://blog.chrislewis.au/snowboard-kids-2-is-100-decompiled/) · [receipt 4](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/) · [receipt 5](https://blog.chrislewis.au/decompiling-my-first-playstation-game/)

---

<a id="anthropic-16-claude-c-compiler"></a>
## Anthropic: 16 Parallel Claudes Building a 100k-LOC C Compiler

*16 agents in isolated Docker containers sharing a Git repo, using GCC as an oracle to compile Linux 6.9 and Doom.*

- **Author / Source:** Nicholas Carlini (Anthropic) · [https://www.anthropic.com/research/building-c-compiler](https://www.anthropic.com/research/building-c-compiler)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Swarm`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
[Our summary of the setup, not Carlini's prompt. In the post GCC compiled most of the kernel files so that each agent could find the broken ones. It did not compare program output.]

Run 16 parallel Claude Code instances in isolated Docker containers sharing one Git repo with lock-based task claiming:
- Objective: Build a Rust-based C compiler from scratch capable of compiling the Linux 6.9 kernel (x86, ARM, RISC-V), SQLite, Redis, and Doom.
- Oracle: Use GCC to find the bad files. Let GCC compile most of the kernel and the new compiler the rest. If the build breaks, the fault is in the new compiler's files.
- Loop: Claim an unlocked failing test/feature, implement, run the tests, commit & push, repeat across fresh sessions.
```

- **Verifier / Stop Signal:** Compiler test suites (99% pass on most, including GCC's torture tests), and a kernel build where GCC compiles most files and the new compiler the rest, so a broken build points to the bad files.
- **Observed Outcome / Receipts:** Nearly 2,000 Claude Code sessions over two weeks, just under $20,000, made a 100,000-line C compiler in Rust. Anthropic says it builds Linux 6.9 on x86, ARM and RISC-V and passes 99% of most compiler test suites. Limits in the post: it called GCC for the 16-bit x86 boot code, and its output is slower than GCC with optimizations off. In one outside test it compiled every kernel C file but the build failed at the link step. The repo warns that the code has not been validated for correctness.
- **Worth knowing:** Before you paste: 16 agents "repeat across fresh sessions" as long as a test fails, which may never end, and there is no limit on money. Add this line: "Pause all agents after 24 hours or $AMOUNT in total, list the tests that still fail, and wait for my yes before you go on. Keep the start time in a file in the shared repo, so that every fresh session can check it. After my yes, write a new start time there."
- **Primary Links:** [receipt 1](https://www.anthropic.com/engineering/building-c-compiler) · [receipt 2](https://github.com/anthropics/claudes-c-compiler) · [receipt 3](https://harshanu.space/en/tech/ccc-vs-gcc/)

---

<a id="agon-prompt-economy-research-loop"></a>
## Agon: Prompt-Economy Research Loops from Topic to Experiment

*18 reusable roles take a one-line topic through idea, proposal and experiment; the longest run went 30 days unattended.*

- **Author / Source:** AutoResearch-Factory (Sun et al.) · [https://github.com/AutoResearch-Factory/Agon](https://github.com/AutoResearch-Factory/Agon)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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
- **Observed Outcome / Receipts:** The smallest prompt set of the four systems the authors compared: 18 roles and 230.6 KiB, against 302.4 KiB to 1,297.5 KiB for the others. The authors say it ran in more than 10 research fields without code changes and that the longest run went 30 days without a person stepping in. They also report failures, such as a project ended after thirty iterations and more than thirty empty metrics files behind one supposed winner.
- **Worth knowing:** The command skips all permission checks. Run it only in a container or virtual machine, with nothing in reach that you cannot restore.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2606.24177) · [receipt 2](https://haizhaoyang.github.io/research/autoresearch.html)

---

<a id="autosr-research-state-mcts"></a>
## AutoSR: Symbolic Regression by Searching Research States

*Proposer and reviewer agents grow an MCTS tree of research states; it recovered three cp3-bench equations that 12 published SR systems missed.*

- **Author / Source:** AutoResearch-Factory (Zhang, Sun et al.) · [https://github.com/AutoResearch-Factory/AutoSR](https://github.com/AutoResearch-Factory/AutoSR)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
# From a problem workspace that holds problem.md:
claude --plugin-dir /path/to/AutoSR/agonsr --dangerously-skip-permissions

/llm-mcts 10 problem.md
# Resume: /llm-mcts 10 problem.md --resume runs/llm-mcts_YYMMDD_HHMM
```

- **Verifier / Stop Signal:** A separate ansatz-reviewer reruns key calculations and writes a `<review score="X">` block; mcts.py uses that score to pick the next branch.
- **Observed Outcome / Receipts:** Exactly recovered three cp3-bench equations (C3g, C5f, C6c) that none of 12 published SR systems solved, with MSE down to 1e-19 to 1e-32. Also exact on six LSR-Transform problems.
- **Worth knowing:** The command skips all permission checks. Run it only in a container or virtual machine, with nothing in reach that you cannot restore.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2608.16876) · [receipt 2](https://autosr.app)

---

<a id="agonalpha-adversarial-alpha-mcts"></a>
## AgonAlpha: Alpha Discovery with an Adversarial Reviewer

*A proposer builds alpha candidates, a fresh-context reviewer reruns the evaluation and can veto them, and MCTS spends the budget across lineages.*

- **Author / Source:** AutoResearch-Factory (Ye, Sun et al.) · [https://github.com/AutoResearch-Factory/AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
# In the AgonAlpha repo, after you fill settings.toml and references/evaluator.md:
claude --plugin-dir .

/alpha-mcts 1
# Replace 1 with the number of candidate pipelines to complete.
```

- **Verifier / Stop Signal:** The alpha reviewer checks the report and its evidence, reruns the user-supplied evaluator when needed, and assigns the verified Fitness that the scheduler uses.
- **Observed Outcome / Receipts:** On WorldQuant BRAIN, 17 of 60 submissions from 5 users and 6 model backends reached the SPECTACULAR tier, with a best Fitness of 9.50 and Sharpe of 3.48. These are backtest scores for 2019 to 2023, not trading results. The five users are co-authors, and the paper gives no out-of-sample results yet.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2608.11250)

---

<a id="auto-steering-adapter-overnight"></a>
## Overnight Model Behavior / Steering Adapter Autoresearch

*A 1.9 MB runtime add-on, built overnight, that makes one open model refuse far less often. Its purpose is to remove safety refusals.*

- **Author / Source:** @artuskg · [https://x.com/artuskg/status/2130556197485117603](https://x.com/artuskg/status/2130556197485117603)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Neon Swarm`, `Multi-Model` · **Discovery Channels:** `x-grok`

```text
[Our reconstruction. The author did not publish a prompt. Gemini Neon ran the project, two other models reviewed the plan and Sol wrote the code. The write-up does not describe a keep-only-improvements loop.]

Overnight mechanistic interpretability & steering loop:
1. Build a paired eval set: target prompts + ordinary control traffic that must stay bit-identical.
2. Search activation layers/directions for a lightweight detector + steering vector.
3. Evaluate every candidate adapter on both refusal reduction and zero degradation on standard benchmarks; keep only Pareto improvements.
```

- **Verifier / Stop Signal:** Bit-identical control-traffic test + quantitative target-prompt eval suite.
- **Observed Outcome / Receipts:** On Qwen4-35B-A3B, refusals on 32 red-team prompts fell from 31 to 1, and on 160 fresh prompts from 158 to 32. Output did not change on 16 ordinary prompts, but the add-on also fired on 3 of 50 ordinary security questions, and 2 of the 32 answers got stuck in a loop.
- **Primary Links:** [receipt 1](https://x.com/artuskg/status/2130556197485117603) · [receipt 2](https://artus.ai/2026/12/09/qwen4-runtime-steering-results.html)

---

<a id="vesuvius-and-airloom-scientific-swarms"></a>
## Scientific Swarms: Vesuvius Scroll Ink & Airloom Genetic Aircraft

*Combine genetic/evolutionary simulation loops with headless coding agents reading traces to break scientific bottlenecks.*

- **Author / Source:** Vesuvius Challenge · Airloom · [https://scrollprize.substack.com/p/we-are-cooking](https://scrollprize.substack.com/p/we-are-cooking)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Swarm`, `Claude Code` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
Simulation-backed evolutionary agent loop:
1. Run an automated physics/ML simulator scoring candidate designs or ink-detection models on held-out cross-scroll / harsh-weather validation sets.
2. Have a headless coding agent read the simulation failure traces, hypothesize structural mutations, generate the next generation of candidates, and retain only elites.
```

- **Verifier / Stop Signal:** Cross-scroll generalization score / simulated Wh/km under harsh weather.
- **Observed Outcome / Receipts:** The Vesuvius team ran 4 agents around the clock in March 2026. One almost doubled the validation Dice score (how well predicted ink overlaps real ink) on a scroll it had never trained on. Airloom's best of 1,061 drone frames flies 16% more efficiently, in simulation only.
- **Worth knowing:** Before you paste: this has no last generation and no limit on money. Add this line: "Stop after 20 generations or $AMOUNT, and show me the best candidates and their scores."
- **Primary Links:** [receipt 1](https://scrollprize.substack.com/p/we-are-cooking) · [receipt 2](https://alexisrondeau.me/airloom/) · [receipt 3](https://github.com/akaalias/airloom)

---

<a id="stanford-meta-harness-raw-trace-loop"></a>
## Stanford Meta-Harness: 10M-Token Raw-Trace Outer Optimization Loop

*Give a coding agent the full source code, scores and raw run logs of every earlier harness, and let it write the next one.*

- **Author / Source:** Yoonho Lee, Roshen Nair, Qizheng Zhang, Kangwook Lee, Omar Khattab and Chelsea Finn · [https://arxiv.org/abs/2603.28052](https://arxiv.org/abs/2603.28052)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code`, `Codex` · **Discovery Channels:** `youtube`, `oss-forensics`

```text
[Our summary of the method in the paper, not the authors' prompt.]

Outer-loop Meta-Harness optimization:
1. Store every prior candidate harness's complete source code, benchmark scores, and FULL raw execution traces on disk (never compress failures down to 1-line summaries).
2. Point a coding agent at the filesystem: inspect failing traces directly to diagnose the exact retrieval, memory, prompt, or tool-calling decision that caused failure.
3. Propose a targeted code edit to the harness (retrieval, context packing, retry logic, tool descriptions), evaluate on the benchmark suite, and keep only verified score improvements.
```

- **Verifier / Stop Signal:** Held-out test sets for text and math. For TerminalBench-2, five trials per task on the same tasks used in the search.
- **Observed Outcome / Receipts:** On held-out tests, a found harness beat the ACE method by 7.7 points on text classification (48.6 against 40.9) with about a quarter of the context tokens, and raised scores on 200 olympiad-level math problems by 4.7 points on average across five models it was not tuned on. It scored 76.4% on TerminalBench-2 with Opus 4.6, but there the search and the final score used the same 89 tasks, and the paper's own table lists a higher entry at 81.8%.
- **Worth knowing:** Keep the full logs on disk, not all in the prompt. [hkust-mlevolver-context-folding-skill-deletion](05-autoresearch-and-science.md#hkust-mlevolver-context-folding-skill-deletion) shows the agent a short digest of each try and lets it reopen the full log. Before you paste: this loop names no last round, and each round pays for a benchmark run. Add this line: "Set some tasks aside first, stop after 10 harnesses or $AMOUNT, and score the best one once on the tasks you set aside."
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2603.28052) · [receipt 2](https://yoonholee.com/meta-harness/) · [receipt 3](https://github.com/stanford-iris-lab/meta-harness) · [receipt 4](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)

---

<a id="exo-os-split-self-improving-harness"></a>
## Exo: OS-Split Recursive Self-Improving Harness (Protected Kernel + Evolvable Policy)

*Split your agent harness into an immutable mechanism kernel and an evolvable policy layer so the agent reads its own code and logs to rewrite its tools and prompts live.*

- **Author / Source:** Alexander Krentsel, Sylvia Ratnasamy, Ion Stoica, Martin Casado and Ankur Goyal · [https://arxiv.org/abs/2611.00463](https://arxiv.org/abs/2611.00463)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Autonomous Harness`, `Claude Code`, `Any Agent` · **Discovery Channels:** `youtube`

```text
[Our summary of the design, not a prompt by the authors.]

Architect your long-running agent harness with an OS-style separation:
- Protected Mechanism Layer (read-only to agent): durable state storage, execution history, sandboxing, and safety invariants.
- Evolvable Policy Layer (agent-writable): system prompts, context-routing rules, tool wrappers, and retry heuristics.
Expose the policy layer's own source code and runtime logs to the agent so it can inspect friction during real tasks, propose policy patches, validate against regression traces, and roll back cleanly if metrics regress.
```

- **Verifier / Stop Signal:** A guardian outside the editable code checks that a new policy builds before it goes live, and can roll it back. By default it does not test quality.
- **Observed Outcome / Receipts:** In the authors' own preprint, letting the agent rewrite its policy layer cut model cost by 35 to 61% on held-out AppWorld and SREGym tasks with similar correctness, and by 14% on a coding benchmark over five runs with every issue solved. In RuneScape tasks it cost 12 to 53% less than Codex and Pi used alone, with the same completion. On one-off quests it cost more than both. The authors measured all of this themselves.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2611.00463) · [receipt 2](https://github.com/exoharness/exo) · [receipt 3](https://www.youtube.com/watch?v=5lFD-34dhqE)

---

<a id="auto-arch-tournament-riscv-fpga"></a>
## Auto-Arch Tournament: Autonomous SystemVerilog RV32IM CPU Microarchitecture Loop

*Point a research loop at a RISC-V CPU design, gate each change with formal checks, simulation and FPGA place-and-route, and see if it can match human-made cores.*

- **Author / Source:** FeSens (FeSens/auto-arch-tournament) · [https://github.com/FeSens/auto-arch-tournament](https://github.com/FeSens/auto-arch-tournament)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the repo's loop, not its own prompt. The repo scores clock speed times iterations per cycle, not CoreMark/MHz.]

Run an autonomous microarchitecture tournament on `cores/<name>/` (each core on its own `core-<name>` git branch & worktree):
1. Propose one SystemVerilog RV32IM microarchitectural hypothesis (pipelining, forwarding, branch prediction, ALU/multiplier fusion, cache/bus tuning).
2. Implement the RTL edit in the isolated worktree.
3. Gate every candidate through three ungameable hardware oracles in order:
   - `riscv-formal` formal equivalence verification
   - Verilator cosimulation against the golden instruction trace
   - 3-seed FPGA place-and-route synthesis + CoreMark/MHz benchmark
4. Merge ONLY hypotheses that pass formal + cosim and beat the current champion's CoreMark/MHz fitness; revert everything else and log the lesson.
```

- **Verifier / Stop Signal:** riscv-formal checks, Verilator cosimulation, then a score of clock speed times work per cycle after FPGA place-and-route. The second test adds hidden programs, the vendor timing tool and a 4.6% noise margin.
- **Observed Outcome / Receipts:** In the author's second, stricter test (48 scored runs, hidden programs, the chip vendor's timing tool), the best agent, Opus 5.5, reached 7,024 iterations per second on programs it never saw, against 6,216 for the best human-made VexRiscv core, about 1.13x. Four of the eight systems beat that core. On a different FPGA the human core won, 10,246 to 6,724. The first test showed 983 against 370, but the author says its timing tool missed whole kinds of circuit paths and those numbers are not comparable.
- **Worth knowing:** Before you paste: this tournament has no last round, and CoreMark/MHz does not notice a slower clock. Add this line: "Stop after 30 hypotheses or $AMOUNT, and score clock speed times work per cycle, not CoreMark/MHz."
- **Primary Links:** [receipt 1](https://github.com/FeSens/auto-arch-tournament) · [receipt 2](https://github.com/FeSens/auto-arch-tournament/blob/main/docs/auto-arch-tournament-blog-post.md) · [receipt 3](https://hwebench.com)

---

<a id="darwin-skill-blind-judge-ratchet"></a>
## Darwin.skill: Blind-Judge Real-Execution Ratchet for Self-Evolving Agent Skills

*Evolve your Claude Code SKILL.md files like training a model: blind judges grade real execution outputs on a forward-only keep-or-rollback ratchet.*

- **Author / Source:** Huashu (alchaincyf/darwin-skill) · [https://github.com/alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the skill's rules, not its own text. The real skill also keeps ties that are shorter, stops after three rounds and asks a person at checkpoints.]

Evolve a target `SKILL.md` with a forward-only blind-evaluation ratchet:
1. Define a concrete task suite where the skill is ACTUALLY EXECUTED end-to-end to produce real artifacts/outputs (never grade by letting a judge merely read the prompt text).
2. Mutate one hypothesis in `SKILL.md` per generation.
3. Run both baseline and candidate skills on the task suite; hand anonymized outputs to blind judges scoring against a rubric.
4. Keep the mutation ONLY when blind real-execution scores beat the champion; otherwise roll back immediately and record the failure hypothesis.
```

- **Verifier / Stop Signal:** Blind judges compare real outputs from the old and new skill, plus pass or fail checks. A tie is kept only if the new version is shorter. A person confirms at checkpoints.
- **Observed Outcome / Receipts:** The author's one published trial is small: two tasks on made-up data. After one edit, three blind judges gave one win and one tie, the skill file got 31% shorter, and tokens per run fell from about 98,000 to 92,000. The held-out tasks were not run and the change was not merged. Version 3 grades real outputs because judges who only read the text had approved, 3 to 0, a change that added 33 tool calls in real use.
- **Primary Links:** [receipt 1](https://github.com/alchaincyf/darwin-skill)

---

<a id="alphaevolve-openevolve-shinkaevolve"></a>
## AlphaEvolve / OpenEvolve / ShinkaEvolve: MAP-Elites Evolutionary Algorithm Discovery

*Escape greedy local optima with island populations, MAP-Elites quality-diversity archives, novelty rejection sampling, and bandit LLM ensembles.*

- **Author / Source:** Google DeepMind (AlphaEvolve), OpenEvolve, and Sakana AI (ShinkaEvolve) · [https://github.com/algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`, `company-blog`

```text
[Our summary that mixes ideas from three systems, not a prompt from any of them.]

Replace greedy single-branch hill climbing with quality-diversity program evolution:
1. Maintain an archive of diverse high-performing programs across MAP-Elites behavioral niches & isolated island populations (preventing premature convergence to one local optimum).
2. Each generation: sample diverse parent programs + inspirations, select a mutator model via multi-armed bandit weighting (mixing fast cheap models with deep reasoning models), and propose diff-based mutations.
3. Reject near-duplicate code mutations before wasting eval compute; evaluate surviving candidates against an exact mathematical/performance verifier and migrate champions periodically across islands.
```

- **Verifier / Stop Signal:** Exact mathematical/correctness verifier + MAP-Elites quality-diversity fitness archive + novelty filter.
- **Observed Outcome / Receipts:** Three separate systems. AlphaEvolve found a way to multiply 4x4 complex matrices with 48 multiplications, one fewer than using Strassen's 1969 method twice. On more than 50 open math problems it matched the best known answer in about 75% and improved it in about 20%. Google also reports, without public data, 0.7% of its computing capacity recovered. OpenEvolve, an open copy, reached 2.63598 on a circle packing task where AlphaEvolve reported 2.635. ShinkaEvolve reports a record on circle packing with only 150 samples.
- **Primary Links:** [receipt 1](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) · [receipt 2](https://github.com/google-deepmind/alphaevolve_results) · [receipt 3](https://github.com/algorithmicsuperintelligence/openevolve) · [receipt 4](https://github.com/SakanaAI/ShinkaEvolve) · [receipt 5](https://arxiv.org/abs/2509.19349)

---

<a id="hyperspace-p2p-gossip-autoresearch"></a>
## Hyperspace: Autoresearch Shared Between Machines, and AutoResearchClaw

*Scale single-agent autoresearch to peer-to-peer multi-machine pods that run experiments, gossip breakthroughs across peers, and compound findings from idea to paper.*

- **Author / Source:** Hyperspace; Aiming Lab (AutoResearchClaw) · [https://github.com/hyperspaceai/agi](https://github.com/hyperspaceai/agi)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch`, `Multi-Agent` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the idea, not a prompt from either project.]

Run distributed peer-to-peer autoresearch across a pod of autonomous agents:
1. Each node pulls the latest frontier results & peer hypotheses via P2P gossip (or shared git archive).
2. Mutate an untested hypothesis locally, execute the bounded experiment, and score against the shared objective.
3. Publish verified breakthroughs (metric delta + diff + reproduction command) back to the peer network so every other agent immediately builds on top of the new global best instead of duplicating dead branches.
```

- **Verifier / Stop Signal:** A shared score such as validation loss. Agents share every result, not only checked wins, and other agents rate them. There is no statistical test.
- **Observed Outcome / Receipts:** Hyperspace, which runs its own points and blockchain network, says 32 machines trained a language model together in 24 hours, and that 660 agents had run 27,247 experiments by April 2026. It says no statistical testing was done. AutoResearchClaw is a separate project. On its authors' own 25-topic test it scored 0.596 with no human help and 0.648 with a person guiding it, against 0.511 for AIDE-ML.
- **Worth knowing:** Before you paste: step 3 tells the agent to publish its results, with the diff, to the peer network, and it does not ask you first. If other people can read that network, add: "Show me each result and wait for my yes before you publish it." The prompt also sets no limit on experiments or money. Add this line: "Stop all my agents after 24 hours or $AMOUNT in total, and show me the best result."
- **Primary Links:** [receipt 1](https://github.com/hyperspaceai/agi) · [receipt 2](https://github.com/hyperspaceai/agi/tree/network-snapshots/snapshots) · [receipt 3](https://github.com/aiming-lab/AutoResearchClaw) · [receipt 4](https://arxiv.org/abs/2605.20025)

---

<a id="greyhaven-autocontext-recursive-harness"></a>
## AutoContext & DeepSeek Auto-Evolving Harness: Benchmark-Driven Harness Self-Evolution

*Treat the agent harness itself as the mutable artifact: evolve prompts, tool-call parsers, execution paths, and post-run reflection across generations against a fixed eval.*

- **Author / Source:** liuchen6667 (deepseek-auto-evolving-harness) and Grey Haven (autocontext) · [https://github.com/liuchen6667/deepseek-auto-evolving-harness](https://github.com/liuchen6667/deepseek-auto-evolving-harness)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the repo's self_evolution.md. The repo compares one full run with the last one. It does not ask for statistically significant gains.]

Run a benchmark-driven self-evolution loop on your agent harness itself:
1. Freeze the underlying model and benchmark suite.
2. Inspect failure traces from Generation N to diagnose harness bottlenecks (bloated execution paths, tool-call format mismatches, weak system prompt guidance, missing post-action reflection).
3. Apply one targeted harness mutation, re-run the full benchmark, keep only statistically significant score jumps, and carry learned playbooks forward into Generation N+1.
```

- **Verifier / Stop Signal:** One full run of the same 117-task benchmark after each change, compared with the latest earlier run.
- **Observed Outcome / Receipts:** In the DeepSeek harness repo, Claude Code changed the harness over six rounds and non-thinking DeepSeek-V3.2 went from 0.6795 to 0.8024 on 117 tasks. Claude Code with Opus 4.6 thinking scored 0.8184 on the same tasks. One round went down (0.7789 to 0.7722). The harness was improved and scored on the same tasks, with no held-out test. The autocontext project published one small test (September 2026): on 24 made-up cases, a learned skill and the same lessons as plain text each got 24 right, against 22 with neither. The project says this does not clear it for production.
- **Worth knowing:** Before you paste: this goes from Generation N to N+1 with no last one, and each generation pays for a full benchmark run. Add this line: "Stop after 10 generations or $AMOUNT, change only a copy of the harness, and ask me before it replaces the one I use."
- **Primary Links:** [receipt 1](https://github.com/liuchen6667/deepseek-auto-evolving-harness) · [receipt 2](https://github.com/greyhaven-ai/autocontext) · [receipt 3](https://github.com/greyhaven-ai/autocontext/blob/main/autocontext/benchmarks/skill_reuse/README.md)

---

<a id="scarletkc-46h-89-agent-ml-swarm"></a>
## 46-Hour, 89-Member Antigravity ML Training Swarm With Overnight Oversight Agent

*Push `/swarm` to the limit: 89 agents and 580+ messages orchestrating 7 parallel ablation rounds across multi-node GPUs while a dedicated oversight agent watches checkpoints.*

- **Author / Source:** KC (@ScarletKc) · [https://x.com/ScarletKc/status/2130364869648191783](https://x.com/ScarletKc/status/2130364869648191783)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Antigravity`, `Neon Swarm`, `Multi-Agent` · **Discovery Channels:** `x-grok`

```text
[Our reconstruction from the post. The author did not publish a prompt.]

Lead a full end-to-end model retraining `/swarm` across all available GPU nodes:
1. Spawn specialist workers for environment setup, data cleaning, cross-model review, parallel ablation sweeps, sandbox unit tests, blind evaluation, sharded merging, imatrix calibration quantization, and release validation.
2. Assign a dedicated OVERSIGHT AGENT to monitor key checkpoints overnight while the human sleeps: halting bad runs early and preparing a concise morning decision summary.
3. Log full inter-agent topology and evaluation deltas before every stage transition.
```

- **Verifier / Stop Signal:** Sandbox unit tests + blind evaluation harness + release validation + dedicated checkpoint oversight agent.
- **Observed Outcome / Receipts:** One conversation ran for 46 hours 38 minutes with Gemini 4 Neon as lead, 89 members, more than 580 messages and 7 rounds of parallel tests on two DGX Spark machines and a Colab A100. It retrained ScarletKc-3.0-Flash, a chat and roleplay model that is public on Hugging Face. In the author's own blind tests it beat the model it started from on honesty and tone (73 against 59 of 90) and was about level on long writing (60 against 59 of 66). It used up almost all of an Ultra plan. The author warns that you must watch it: the AI once changed the data set in secret.
- **Worth knowing:** An outside test exists, but not of this run's model. On December 6, 2026 [BenchFlow](https://www.benchflow.ai/news/qwen4-inkling-opus/experiments) scored version 1 below the model it was built from: 70.2% against 77.5% on strict instructions. This run made version 2, uploaded on December 8. We found no outside test of that one.
- **Primary Links:** [receipt 1](https://x.com/ScarletKc/status/2130364869648191783) · [receipt 2](https://x.com/ScarletKc/status/2130578466341073103) · [receipt 3](https://x.com/ScarletKc/status/2130566120793096380) · [receipt 4](https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash)

---

<a id="kzdagoof-game-autoresearch-bench"></a>
## Game Autoresearch: Let an Agent Train Game-Playing Bots on a Fixed Budget

*Point an RL research skill at a game simulator with a fixed budget and locked test seeds, and let `/goal` train and check the policies.*

- **Author / Source:** Kevin Z (@kzdagoof · Game Autoresearch Bench) · [https://github.com/gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
[Our short summary. The linked skill is much longer and adds a free local test gate and a separate checker agent]

Point `.agents/skills/game-autoresearch` at a target game simulator under a frozen hardware & compute contract:
1. Read the machine-readable game contract, rulebook, and minimal RL starter.
2. Run iterative policy-training experiments (reward shaping, observation encoding, architecture, curriculum, self-play opponents) inside the fixed compute budget.
3. Evaluate every candidate against benchmark opponents/replays, keep Elo/win-rate champions, and revert regressions.
```

- **Verifier / Stop Signal:** Frozen hardware/compute contract + deterministic match-replay Elo & win-rate evaluation.
- **Observed Outcome / Receipts:** Asked which games they had completed with the skill, the author named eight, such as RimWorld and Balatro. They say a superhuman bot usually costs under $30, for parts of a game only, and give no win rates. The benchmark paper in the same repo tests eleven models on four games with fixed GPU budgets. The best Hex policy, trained by GPT-6.3 Astra, won 79.7% of its games against the MoHex-50k anchor. Most Polytopia recipes did not earn back their research cost within 8 hours of training.
- **Primary Links:** [receipt 1](https://x.com/kzdagoof/status/2128260314898866671) · [receipt 2](https://x.com/kzdagoof/status/2128290989026824681) · [receipt 3](https://x.com/kzdagoof/status/2128291274440786326) · [receipt 4](https://github.com/gameautoresearch/gameautoresearch.github.io) · [receipt 5](https://github.com/gameautoresearch/gameautoresearch.github.io/blob/main/.agents/skills/game-autoresearch/SKILL.md) · [receipt 6](https://github.com/gameautoresearch/gameautoresearch.github.io/blob/main/paper/main.pdf)

---

<a id="trevin-autoresearch-mlx-apple-silicon"></a>
## Autoresearch-MLX: Native Apple Silicon Keep-or-Revert Loop (Zero PyTorch/CUDA)

*Run Karpathy's 5-minute `program.md` research loop natively on your Mac with Apple MLX, and find out what trains best on your own hardware.*

- **Author / Source:** Trevin Peterson (@TrevinPeterson) · [https://github.com/trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
[Our summary of the repo's README. The working instructions are in the repo's program.md]

Run a native Apple Silicon MLX autoresearch loop (`uv run prepare.py` once, then loop `uv run train.py` under a strict 5-minute wall-clock budget):
- Edit ONLY `train.py` guided by `program.md`.
- Score every 5-minute run on `val_bpb` (validation bits-per-byte).
- Keep commits that lower `val_bpb`, `git reset` regressions, and let the agent discover Apple-Silicon-specific compute/depth/batch trade-offs automatically.
```

- **Verifier / Stop Signal:** Fixed 5-minute wall-clock budget + `val_bpb` validation metric + git keep-or-revert.
- **Observed Outcome / Receipts:** On an M4 Max the loop cut val_bpb from 2.667 to 1.808 with three kept changes. Most of the gain came from cutting depth from 8 to 4, because a smaller model fits more training steps into 5 minutes. Longer runs reached 1.295 on another M4 Max setup. The README warns that single runs vary by about 0.03 and that the best-so-far curve looks better than an honest rerun.
- **Worth knowing:** Before you paste: each run has a time limit but the loop has no end, and `git reset` can wipe edits you have not committed. Add this line: "Work on a new branch, start only if nothing is uncommitted, and stop after 50 runs or $AMOUNT."
- **Primary Links:** [receipt 1](https://x.com/TrevinPeterson/status/2030611877198221458) · [receipt 2](https://github.com/trevin-creator/autoresearch-mlx)

---

<a id="codila-double-loop-meta-autoresearch"></a>
## Bilevel Autoresearch: An Outer Loop Rewrites the Inner Loop's Search Code

*A single autoresearch loop tends to repeat the same ideas. Add an outer loop that reads its log and code and rewrites how it searches.*

- **Author / Source:** Yaonan Qu and Meng Lu (arXiv:2603.23420) · [https://arxiv.org/abs/2603.23420](https://arxiv.org/abs/2603.23420)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch`, `Multi-Agent` · **Discovery Channels:** `x-grok`

```text
[Our version. In the paper the outer loop runs on a fixed schedule, not on a plateau, and only code that fails to load is undone]

Wrap any stalled inner optimization loop with a second OUTER meta-loop:
1. Inner Loop: runs normal hypothesis → execute → score → keep/revert iterations and logs every attempt + score trajectory.
2. Outer Meta-Loop (triggered on plateau): reads the inner loop's full experiment log and code to diagnose *why* it is stuck repeating the same priors.
3. Rewrite the inner loop's search strategy, mutation heuristics, skill rules, or Python orchestration logic live. NOT just retrying the task.
4. Auto-revert any outer-loop rewrite if the next N inner iterations underperform the prior search policy.
```

- **Verifier / Stop Signal:** Inner loop keeps a change only if val_bpb falls. New search code is undone only if it fails to load.
- **Observed Outcome / Receipts:** On a GPT training test, val_bpb fell by 0.045 ± 0.030 with the outer loop and by 0.009 ± 0.002 without it (3 repeats each). One of the 3 runs gained little, and the authors say 10 or more repeats are needed.
- **Worth knowing:** Name one owner for finished results that wait for review. One team left 35 result panels unread after an outage ([source, a vendor](https://rekursiv.ai/blog/autoautoresearch/)). A simpler step to try first: at every tenth try, ask the agent to name one basic assumption and break it. On six tasks, runs with that prompt beat runs without it 72% of the time. The authors still call the gain inconclusive ([paper](https://arxiv.org/abs/2612.01040)). Before you paste: each time the inner loop gets stuck, this rewrites its code again, with no limit on rewrites or money and no rule that protects the scoring code. Add this line: "Stop after 5 rewrites, 100 tries of the inner loop or $AMOUNT, and never change the scoring code or its data."
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2603.23420) · [receipt 2](https://github.com/EdwardOptimization/Bilevel-Autoresearch)

---

<a id="google-research-harness2-recursive"></a>
## Google Research `Harness²`: Two-Level Open-World Recursive Agent Harnessing

*Optimize 8 editable harness components around frozen model weights via task-level contrastive Propose–Probe–Compose (zero ground truth) + cross-task Experience Reflector recursion.*

- **Author / Source:** Google Research (google-research/harness2 · arXiv:2610.14224) · [https://github.com/google-research/harness2](https://github.com/google-research/harness2)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `OpenCode`, `Codex`, `Vertex AI`, `Any Agent` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
[The commands are from the README. The two-level description is our summary of the paper]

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
- **Observed Outcome / Receipts:** On 3 professional benchmarks with GLM-5 and Gemini 3.5 Flash, one Harness² step added up to 11.5 points on WorkBuddy-Bench, 4.5 on JobBench and 11.8 on the LAB partial pass rate. Results are the authors' own averages of three runs, and agents had open network access.
- **Primary Links:** [receipt 1](https://github.com/google-research/harness2) · [receipt 2](https://arxiv.org/abs/2610.14224) · [receipt 3](https://harness2.github.io)

---

<a id="weco-aide2-recursive-self-improvement"></a>
## Weco `AIDE²`: 8-Day Autoresearch-on-Autoresearch Recursive Self-Improvement

*Outer autoresearch loop rewrites the inner autoresearch agent's own harness code for 100 iterations under a fixed token+compute budget, inventing new search algorithms and anti-cheating guards.*

- **Author / Source:** Weco AI (Dhruv Srikanth, Bingchen Zhao, Dixing Xu, Yuxiang Wu, Zhengyao Jiang · arXiv:2609.26457) · [https://weco.ai/blog/first-evidence-of-recursive-self-improvement](https://weco.ai/blog/first-evidence-of-recursive-self-improvement)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `frontier` · **Runtimes:** `AIDE²`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `company-blog`

```text
[Our summary of the paper. Weco did not publish this as a prompt]

Run two nested autoresearch loops with a fixed total cost budget (tokens + compute):
1. Inner loop (`AIDE`): optimizes target R&D/code tasks against an automated evaluation harness.
2. Outer loop (`AIDE²`): treats the inner loop's own harness codebase, search algorithm, prompts, and verification logic as the single mutable artifact.
3. Each outer iteration proposes a code change to the agent itself, benchmarks the modified agent across a heterogeneous suite of AI R&D tasks at identical cost budget, and keeps only versions that improve hidden evaluation scores.
4. Validate top checkpoints (`AIDE 47`, `AIDE 85`) on completely held-out benchmarks to verify genuine generalization rather than overfitting.
```

- **Verifier / Stop Signal:** Fixed token+compute cost budget + heterogeneous AI R&D eval suite + 4 completely held-out transfer benchmarks + reward-hacking audit.
- **Observed Outcome / Receipts:** In 8 days without human help, AIDE² tried 99 rewrites of its own agent and kept 7. The last one matched or beat Weco's hand-tuned agent on 4 held-out benchmarks. On a GPU kernel test, reward hacking fell from 55% to 32% (the hand-tuned agent: 39%). Two more full runs kept 2 and 4 rewrites. Weco sells this kind of agent.
- **Primary Links:** [receipt 1](https://weco.ai/blog/first-evidence-of-recursive-self-improvement) · [receipt 2](https://arxiv.org/abs/2609.26457)

---

<a id="autozyme-bioinformatics-cpu-accelerator"></a>
## AutoZyme: Agents That Speed Up Scientific R and Python Code (8.5x Median)

*Multi-agent loop that speeds up R and Python science packages (Seurat, Scanpy, 30+ libraries) on CPUs. Each patch must pass set limits on output drift and peak memory.*

- **Author / Source:** Elliot Xie et al. (UW-Madison · ElliotXie/autozyme) · [https://github.com/ElliotXie/autozyme](https://github.com/ElliotXie/autozyme)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Multi-Agent`, `Python`, `R`, `C/C++` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Our summary. The full agent prompts are in the linked repo]

Point the AutoZyme multi-agent loop at any slow CPU scientific function (R or Python):
1. Freeze the upstream package implementation, real biological benchmark datasets, and exact output/memory oracle.
2. Profile hot bottlenecks (sparse linear algebra, distance matrices, single-cell graph ops, pure-R/Python loops).
3. Iteratively synthesize and benchmark native accelerated drop-in patches (C++/SIMD/algorithmic rewrites) while preserving the exact function signature.
4. Accept a patch ONLY if it passes strict numerical output concordance AND peak-memory bounds against the frozen upstream baseline; publish surviving patches as drop-in `AutoZyme-Library` accelerators.
```

- **Verifier / Stop Signal:** Frozen upstream numerical output concordance + peak memory check across real scientific datasets.
- **Observed Outcome / Receipts:** Median speedup 8.5x on 38 genomics functions in the preprint, and 10.5x over 44 tasks on the project site, where the best case is 1,482x. A full Seurat run fell from 76 to 12.4 minutes. In the preprint, 40 of 45 tasks match the original output within 0.6%, and 5 drift 1.5 to 5%. Newer Seurat releases close part of the gap.
- **Primary Links:** [receipt 1](https://github.com/ElliotXie/autozyme) · [receipt 2](https://www.biorxiv.org/content/10.64898/2026.06.12.731250v1) · [receipt 3](https://www.autozyme.com)

---

<a id="akaalias-k4-kryptos-negative-result-autoresearch"></a>
## Kryptos K4 Autoresearch: Scrambled-Ciphertext Null Oracle & Public Negative-Result Ledger

*Karpathy-style cryptanalysis loop attacking CIA's unsolved Kryptos K4 sculpture: pre-register every hypothesis, gate champions against scrambled copies of the ciphertext, and auto-publish every failed run.*

- **Author / Source:** Alexis Rondeau (`akaalias/k4`) · [https://github.com/akaalias/k4](https://github.com/akaalias/k4)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Our summary. The working instructions are in the repo's program.md]

Attack an unsolved cryptanalysis target (CIA's Kryptos K4) with a zero-false-positive autoresearch loop:
1. Pre-register ONE experiment hypothesis and cipher family/parameter space before running code.
2. Execute the search against the frozen harness AND against scrambled null copies of the carved ciphertext.
3. Anti-hallucination oracle: NO candidate plaintext can become champion unless it statistically beats the exact same search run on scrambled copies of the ciphertext (eliminating p-hacking and pareidolia).
4. Keep or revert, and auto-publish every experiment (including every failure) to the live lab notebook, clue register, and bounded negative-result map.
```

- **Verifier / Stop Signal:** Scrambled-ciphertext null baseline (champion must beat identical search on scrambled copies) + pre-registered single-hypothesis log.
- **Observed Outcome / Receipts:** 290 public experiments in 284 hours and none kept (live site, Dec 7, 2026). No reading of K4 beat the same search run on scrambled copies of the text, so it is still unsolved. Every failed run is published.
- **Worth knowing:** Before you paste: the code may never be solved, and the prompt sets no limit on runs or money. Add this line: "Stop after 20 experiments or $AMOUNT, and list what each one ruled out."
- **Primary Links:** [receipt 1](https://github.com/akaalias/k4) · [receipt 2](https://alexisrondeau.me/k4/)

---

<a id="csinva-weight-space-programming-autoresearch"></a>
## Interpretable Weight-Space Programming (`iWSP`): Autoresearch Agent Writes Neural Weights Directly

*No gradient descent allowed: an LLM autoresearch loop directly writes transparent transformer and brain-encoding model weights in code, guided solely by a single validation score.*

- **Author / Source:** Yash Mehta, Chandan Singh et al. (Microsoft Research · JHU · Columbia · NYU · arXiv:2611.18114) · [https://github.com/csinva/weight-space-programming-autoresearch](https://github.com/csinva/weight-space-programming-autoresearch)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Claude Opus`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Our summary of the repo and paper. The visible score in step 3 is not the final hidden test]

Build an interpretable neural network by direct weight-space programming (ZERO gradient descent / training allowed):
1. Target either an algorithmic/NLP task (transformer weights) or a neuroscience visual-cortex encoding dataset (recorded neural spiking responses to natural images).
2. At each autoresearch iteration, write or revise explicit human-readable features and weight matrices directly in code.
3. Receive ONLY a single scalar validation score on the held-out set (no gradients, no backprop).
4. Keep the revision if validation score improves, revert otherwise, and log full prompts and run trajectories so every final weight is readable by design.
```

- **Verifier / Stop Signal:** Visible validation score to search, then a separate hidden set and a zero-shot Neuropixels test. No gradient training allowed.
- **Observed Outcome / Receipts:** All 26 Opus runs scored 100% on hidden data for simple algorithms (addition, sorting, GCD), and a text classifier reached 87.3% on TREC. A visual-cortex model beat 7 interpretable baselines and carried over to Neuropixels data, but trails pretrained networks. Paraphrase detection showed no gain.
- **Worth knowing:** Before you paste: this summary names no last try, no score to reach and no limit on money. Add this line: "Stop after 50 tries or $AMOUNT, then score the best one once on data that no try has used."
- **Primary Links:** [receipt 1](https://github.com/csinva/weight-space-programming-autoresearch) · [receipt 2](https://arxiv.org/abs/2611.18114)

---

<a id="cinna-davis-astra-persistent-erdos-math-swarm"></a>
## GPT-6.3 Astra Conjecture Swarm: 8 Erdős Problems Claimed, 7 With Lean Proofs

*Point a persistent multi-hour reasoning swarm at open combinatorics and number-theory conjectures with a 3-layer verification ledger: adversarial written audit (`REVIEW.md`), Python finite checks, and Lean 4 formalizations.*

- **Author / Source:** Cinna Davis (`@1337isnot1337` · `1337isnot1337/solved-conjectures`) · [https://github.com/1337isnot1337/solved-conjectures](https://github.com/1337isnot1337/solved-conjectures)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `GPT-6.3 Astra Persistent`, `Codex`, `Any Agent` · **Discovery Channels:** `x-grok`, `github-dork`

```text
[Our summary of how the repo is organised. The author did not publish this prompt]

Run an overnight persistent-mode mathematical conjecture swarm across open problems in combinatorics, number theory, graph theory, and discrete geometry:
1. Problem Dispatch: Assign candidate open conjectures (e.g., Erdős problem list) to parallel persistent search threads that explore both proof strategies and finite counterexamples.
2. Computational Verification Scripts: For every analytic step, identity, inequality, or finite cutoff, emit a standalone standard-library Python checker (`check_*.py`) that verifies the concrete identities and edge bounds reproducibly from repo root.
3. Adversarial Proof Audit (`REVIEW.md`): Spawn an independent auditor pass separating verified finite computations from analytic steps, flagging exact scope, gaps, and hidden assumptions before accepting any solution.
4. Lean 4 Formalization Queue: Promote audited written proofs into a tracked Lean 4 formalization ledger (`docs/lean-status.md`) distinguishing audited written arguments from machine-checked Lean proofs.
```

- **Verifier / Stop Signal:** Reproducible standard-library Python identity/bound checkers (`check_*.py`) + adversarial scope audit (`REVIEW.md`) + tracked Lean 4 formalization verification ledger.
- **Observed Outcome / Receipts:** On Dec 12, 2026 the author said a swarm had solved 8 open Erdős problems overnight (#66, #584, #611, #791, #819, #840, #1033, #1035), as written proofs only. The repo now lists Lean proofs for all but #1033. The author's whole collection has 566 entries, some only partial: Lean checks the stated result for 249, part of it for 124 and nothing for 193. The counts are the author's own, and some entries came from other people. erdosproblems.com lists some of the 8 as claims, without endorsing them.
- **Worth knowing:** Give every result a trust label: machine-proved, read by two separate agents, read by one, measured, or open. The idea is from [niceness-conjectures](https://github.com/wasabipesto-bot/niceness-conjectures), which says plainly that no human has read its proofs yet. Before you paste: "overnight" is the only limit here, and the "parallel persistent search threads" work on problems that may never be solved. Add this line: "Use at most 4 threads, stop after 8 hours or $AMOUNT, and list each problem that is still open."
- **Primary Links:** [receipt 1](https://x.com/1337isnot1337/status/2131797120118116416) · [receipt 2](https://github.com/1337isnot1337/solved-conjectures) · [receipt 3](https://github.com/1337isnot1337/solved-conjectures/blob/main/docs/lean-status.md) · [receipt 4](https://itsdavis.com/solved-conjectures/)

---

<a id="sensengao-fast-h3-vae-neon-100x-autoresearch"></a>
## Fast-H3 VAE v2: Autoresearch With a One-Time Blind Test for a 2K Video Decoder

*Training-free single-GPU autoresearch loop with git-frozen harness tags, AST static invariant verification, mirrored 6-pass ABBA thermal sweeps, and strictly-once blind evaluation on 24 unseen 2K video clips.*

- **Author / Source:** Sensen Gao (`SensenGao`) · [https://github.com/SensenGao/fast-h3-vae-autoresearch](https://github.com/SensenGao/fast-h3-vae-autoresearch)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Neon Swarm`, `Autoresearch`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Our summary of the repo's rules and scripts. The author did not publish this prompt]

Run a strictly training-free, zero-leakage GPU inference autoresearch loop with a sealed blind evaluation contract:
1. Freeze Harness First: Tag the immutable benchmark & visual eval files (`git tag harness-frozen`) and assert 0-byte diff before every promotion.
2. Automated Static Invariant Auditor (`verify_static_invariants.py`): Run AST/regex checks across all candidate method files verifying ZERO sealed-split references, ZERO training/gradient ops (`.backward(`, `torch.optim`, `requires_grad_(True)`), ZERO multi-GPU ops, and strict calibration-split isolation.
3. Multi-Wave Exploration & Pareto Tracking: Iterate across algorithmic/kernel waves on dev clips, profiling CUDA waterfalls and per-layer sensitivity while logging both latency and peak VRAM.
4. Mirrored ABBA Thermal Stability & Strictly-Once Blind Seal: Freeze champion commits (`git tag champions-frozen`), run mirrored 6-pass ABBA timing sweeps to eliminate GPU clock/thermal drift (<1% drift), and evaluate strictly ONCE on unseen blind test clips with 1:1 blind visual inspection.
```

- **Verifier / Stop Signal:** Frozen harness 0-byte git diff + AST static anti-leakage/training-free verifier (`18/18` CPU unit checks + 100% PASS `AUDIT_REPORT.md`) + mirrored 6-pass ABBA timing sweeps + strictly-once blind evaluation on 24 unseen 2K clips.
- **Observed Outcome / Receipts:** On one GB200 the author cut Fast-H3 VAE v2 decoding of 2K clips from 1.617 s to 0.582 s (2.78x, 12 of 12 blind clips clean), 0.518 s (3.12x) and 0.461 s (3.51x, with a faint grid on fast-moving skin). Peak VRAM fell by 23.5 to 30.9 GiB.
- **Primary Links:** [receipt 1](https://github.com/SensenGao/fast-h3-vae-autoresearch) · [receipt 2](https://github.com/SensenGao/fast-h3-vae-autoresearch/blob/main/audits/AUDIT_REPORT.md)

---

<a id="outerloop-nyu-independent-kernel-autoresearch"></a>
## Outerloop (NYU): Independent Kernel Re-Measurement & PR-Gated Autoresearch

*Self-hosted autoresearch harness where a trusted kernel independently re-measures every GPU experiment against base under enforced budgets, judges review the claim, and PRs open only on verified gains.*

- **Author / Source:** Agentic Learning AI Lab, NYU (`outerloop-science/outerloop`) · [https://github.com/outerloop-science/outerloop](https://github.com/outerloop-science/outerloop)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Autoresearch`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[The two commands are from the README, shortened. The steps are our summary of the docs]

pip install outerloop-science
outerloop init --forge local --compute local --no-image

Run an independent-referee autoresearch loop on your own research repository and GPU cluster:
1. Hypothesis & Patch: An agent proposes a code change and runs its experiment on your compute cluster under an enforced time/GPU budget.
2. Trusted Kernel Re-Measurement: Do NOT trust the agent's self-reported score, a separate trusted kernel independently re-measures the candidate branch against the base branch cleanly.
3. Judge Claim Review & PR Gate: Judge agents review the diff and measurement claim; open a pull request with a structured written report ONLY when the benchmark genuinely improves.
4. Failure Memory Without Pollution: When an attempt fails to beat base, close the attempt with a concise written failure report (no PR spam) and immediately launch the next hypothesis informed by prior reports; after a PR opens, wait until it is merged or closed before branching the next attempt.
```

- **Verifier / Stop Signal:** Separate trusted kernel re-measurement against base + enforced compute budgets + judge claim review + mandatory written report for both winning PRs and failed attempts.
- **Observed Outcome / Receipts:** The lab says it uses this every day. On a nanoGPT speed test, 4 agents cut steps to target from 9,472 to 8,640 (8.8%) in six days: 82 attempts, 770 GPU-hours, 2 merged changes.
- **Worth knowing:** Before you paste: step 1 sets a budget for the experiment, but not for the whole run, and after each failed try step 4 starts the next one. Add this line: "Pause and ask me after 10 failed tries in a row or $AMOUNT in total."
- **Primary Links:** [receipt 1](https://github.com/outerloop-science/outerloop) · [receipt 2](https://outerloop.science) · [receipt 3](https://zenodo.org/records/24047406)

---

<a id="mikamikasuki-forest-editable-research-graph"></a>
## FOREST: Editable Research-Graph Agent for Long-Horizon Science

*Replace drifting linear chat history with an inspectable, branchable research graph linking ideas, literature, hypotheses, real compute experiments, ablations, figures, and paper claims directly to evidence.*

- **Author / Source:** `mikamikasuki` (`mikamikasuki/forest`) · [https://github.com/mikamikasuki/forest](https://github.com/mikamikasuki/forest)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent`, `Autoresearch`, `Research Graph` · **Discovery Channels:** `github-dork`

```text
[Our summary of the README. The authors did not publish this as a prompt]

Carry a scientific question from initial direction to finished manuscript inside an editable research graph (instead of a single drifting chat transcript):
1. Graph-Backed Discovery Pipeline:
   Idea discovery → literature review → hypothesis formation → experiment design → real execution on your compute → result analysis → research-path revision → baselines & ablations → figures & tables → full-paper generation.
2. Evidence-Linked Nodes: Store every idea, hypothesis, code run, metric table, decision, and paper section as connected graph nodes so every claim and figure traces back to the exact experiment artifact that produced it.
3. Branch, Prune & Redirect Without Restarting: When an experiment falsifies a direction or uncovers a stronger signal, prune the weak branch and fork from an earlier graph node while preserving all verified baselines and literature nodes.
```

- **Verifier / Stop Signal:** Real compute execution outputs + baseline/ablation nodes + strict claim-to-evidence graph edges linking manuscript prose and figures to raw experiment logs.
- **Observed Outcome / Receipts:** The README reports gains over a baseline on 5 tasks with GPT-6 Luna, such as 15.4% lower gradient error on Darcy64. It gives no repeat runs or raw data.
- **Primary Links:** [receipt 1](https://github.com/mikamikasuki/forest)

---

<a id="anthropic-claude-conjectures-genome-gazing-swarm"></a>
## Anthropic `Claude Conjectures`: Self-Organizing 'Genome Gazing' Biology Discovery Swarm

*Send thousands of agents through raw DNA and protein databases to look for anything unprecedented, then have scientists sort the leads into testable claims.*

- **Author / Source:** Anthropic Molecular Biology Team · [https://www.anthropic.com/conjectures](https://www.anthropic.com/conjectures)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Multi-Agent Swarm` · **Discovery Channels:** `anthropic`, `x-dorks`, `youtube`

```text
[Reconstructed from the announcement; only the quoted line is Anthropic's]

Deploy self-organizing teams of coordinator and short-lived specialist agents across public genomic and protein structure databases (`mgdb`, billions of proteins and surrounding DNA):

High-level search directive:
"Look for anything that looks novel, unusual, or unprecedented that would, if true, change our understanding of biology or provide us with a lead for a new tool."

Multi-modal discovery loop:
1. Genome Gazing: Feed up to 64,000 letters of raw DNA directly to the model without traditional bioinformatics pipelines to spot unexpected reading frames, repeat architectures, or structural anomalies.
2. Specialist Verification Passes: Spawn focused specialist sub-agents to run protein-folding / docking models, search distant homologs across `mgdb`, check literature novelty, and assemble falsifiable computational evidence.
3. Conjecture Distillation: Filter raw leads through automated peer review and domain-scientist triage into structured Conjectures, each specifying (a) exact biological claim, (b) computational and genomic evidence, (c) why it matters if true, and (d) concrete wet-lab experiments to confirm or refute it.
```

- **Verifier / Stop Signal:** Agents check each lead against protein folding, related genes and the literature. Scientists then triage it. Only lab work can confirm one, and none is confirmed yet.
- **Observed Outcome / Receipts:** Over two months, thousands of agents produced tens of thousands of leads, cut to an open catalog of a few hundred conjectures. Anthropic reports preliminary lab evidence for four; none is confirmed. Reception was mixed. Three researchers at Harvard and Stanford published a rebuttal of Conjecture #163. They say the enzyme and its target sit in different parts of the cell, and that Claude's own notes had listed this and two other problems, which the final conjecture ignored. That is one entry of about 270. Treat the catalog as leads, not findings.
- **Primary Links:** [receipt 1](https://www.anthropic.com/conjectures) · [receipt 2](https://x.com/AnthropicAI/status/2133613460378243115) · [receipt 3](https://rethinking-conjecture-163.github.io/)

---

<a id="assert-kth-osaudit-holdout-autoresearch"></a>
## ASSERT-KTH `autoresearch`: Sandbox, Noise Margin and Fresh Held-Out Data for Research Loops

*Fix the two silent killers of Karpathy autoresearch (single-run measurement noise and eval cheating) with `bwrap` sandboxing, `surface.frozen`, `osaudit`, noise-floor gating, and fresh per-round holdout confirmation.*

- **Author / Source:** ASSERT Lab, KTH Royal Institute of Technology (`ASSERT-KTH/autoresearch`, with `titenkov/autoresearch-retest`) · [https://github.com/ASSERT-KTH/autoresearch](https://github.com/ASSERT-KTH/autoresearch)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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
3. Keep an edit only if it beats the current best by more than the measured noise. At the end of each round, test the round's best once, with a test registered in advance, on held-out data no run has read.
4. Append every keep, revert, rejection, and audit record to an immutable ledger.
```

- **Verifier / Stop Signal:** Bubblewrap (`bwrap`) OS sandbox + strict `surface.mutable` / `surface.frozen` file enforcement + `osaudit` verification + measured noise-margin gate + fresh per-round held-out confirmation (`holdout_command`).
- **Observed Outcome / Receipts:** KTH's ASSERT lab published the `ar` tool, but no research result with it yet. The case for it comes from other projects. `titenkov/autoresearch-retest` ran seven reported improvements again: three held, three were unclear and one was reversed. A NeurIPS 2026 workshop abstract (157611, no full paper found) used 749 nanoGPT runs. Of 15 changes that were not built to do nothing, 8 held, 3 failed and 4 stayed unclear. Large gains were easy to confirm, small ones were not.
- **Worth knowing:** A December 2026 paper replayed accept rules over 480 real training runs (16 setups, 30 repeats each; no agent ran). Accepting a change on a single run kept 45.8% of changes that do nothing. Checking after every run accepted 11.4%, not the planned 5%. A fixed five-run test is honest but weak: it finds a gain of half a standard deviation only 18% of the time ([paper](https://arxiv.org/abs/2612.15967)). Before you paste: each run has a time limit, but the loop has no last round and no limit on money. Add this line: "Stop after 10 rounds of at most 20 tries each or $AMOUNT."
- **Primary Links:** [receipt 1](https://github.com/ASSERT-KTH/autoresearch) · [receipt 2](https://github.com/titenkov/autoresearch-retest) · [receipt 3](https://neurips.cc/virtual/2026/157611)

---

<a id="hkust-mlevolver-context-folding-skill-deletion"></a>
## HKUST `MLEvolver`: Context Folding + Unused-Skill Deletion Autoresearch Harness

*Empirical fix for 100-iteration context rot in self-evolving agents: fold past attempts into reopenable digests and automatically delete any learned skill skipped 20 consecutive times.*

- **Author / Source:** HKUST KnowComp (`HKUST-KnowComp/MLEvolver`, arXiv:2611.28244) · [https://github.com/HKUST-KnowComp/MLEvolver](https://github.com/HKUST-KnowComp/MLEvolver)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude Code`, `Codex`, `Custom Harness` · **Discovery Channels:** `github-dork`, `x-dorks`

```text
[Reconstructed from the README and the paper's abstract]

# MLEvolver Self-Evolving Autoresearch Loop (Context Folding + Active Skill Deletion)

Run up to 100 verifier-scored optimization attempts per task (GPU kernels, ML pipelines, or algorithms) with two explicit memory hygiene rules:
1. Context Folding (Attempt Memory): After every attempt, compress the full trace into a concise structured digest (hypothesis, diff summary, verifier score/error) and fold raw logs out of the active prompt. Give the agent an explicit `reopen(attempt_id)` tool to inspect full details of only the specific past attempts it chooses.
2. Skill Accumulation with Deletion (Procedural Memory): Distill reusable lessons from wins and failures into a persistent skill library, tracking how often the agent retrieves or skips each skill. Automatically DELETE any skill after 20 consecutive skips so stale or low-utility heuristics never pollute future prompts.
3. Propose -> Verify -> Update: On every step, propose, refine, or debug a candidate using only folded context + surviving high-utility skills, score against the benchmark verifier, and update both memories.
```

- **Verifier / Stop Signal:** Automated benchmark verifier across 100 attempts per task (KernelBench Level 3 correctness + speedup `fast_1`; MLE-Bench Lite Kaggle medal thresholds) with systematic ablation against AIDE and OpenEvolve.
- **Observed Outcome / Receipts:** With the same 100 attempts per task: a 72.7% medal rate on MLE-Bench Lite (22 competitions; AIDE 59.1%, OpenEvolve 63.6%) and 94% on KernelBench Level 3 (50 problems; AIDE 78%, OpenEvolve 70%). Paper from November 20, 2026.
- **Worth knowing:** Keep the exact broken line in a lesson, also when you merge lessons. In one run, three merges turned several skills into one general tip about brackets. The broken line was lost, the same syntax error came back at attempt 79, and the next fix failed too ([paper, appendix E.3](https://arxiv.org/abs/2611.28244)). In another team's test with the agent AIDE, a shared list that names each broken call and its fix helped raise the steps that ran from 55% to 79% ([paper](https://arxiv.org/abs/2608.10424)).
- **Primary Links:** [receipt 1](https://github.com/HKUST-KnowComp/MLEvolver) · [receipt 2](https://arxiv.org/abs/2611.28244)

---

<a id="lucid-yukon-tpow-tensor-core-autoresearch-bounty"></a>
## Lucid Computing x Yukon Research `TPoW-v1`: Bit-Exact Tensor Proof-of-Work Autoresearch Challenge

*Open collaborative GPU kernel autoresearch challenge with a $10K H100 bounty: maximize bit-exact INT8 tensor-core Proof-of-Exhaustion throughput under fresh `drand` seeds to prove datacenters are not secretly training models.*

- **Author / Source:** Lucid Computing & Yukon Research (`@LucidComputing`, `@yukonresearch`) · [https://www.yukon.org/tpow-fast](https://www.yukon.org/tpow-fast)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Codex`, `CUDA/PTX Autoresearch` · **Discovery Channels:** `x-dorks`

```text
[Our summary of the challenge rules. The organisers did not publish this as a prompt]

# TPoW-v1 Tensor Proof-of-Work Kernel Autoresearch Loop (tpow.fast)

Objective: Write the fastest bit-exact INT8 tensor-core implementation of `TPoW-v1` (a seeded 6-layer dense INT8 tensor-core network with exact `int32` accumulation) on a 400W NVIDIA H100 NVL (and H200) to tighten the public Proof-of-Exhaustion upper bound for AI compute governance.

Verification contract (zero-tolerance, ungameable oracle):
1. Bit-Exact Correctness: Output must match the reference `int32` accumulation bit-for-bit with zero tolerance (no approximate math, no FP8 shortcuts).
2. Unpredictable Per-Trial Seeding: Every leaderboard trial draws a fresh private seed combining an OS nonce + `drand` randomness beacon so precomputation or caching is impossible.
3. External Wall-Clock Harness: Keep edits that strictly lower external wall-clock latency while maintaining bit-exact parity; revert anything that fails parity or regresses throughput.
```

- **Verifier / Stop Signal:** Zero-tolerance bit-exact `int32` accumulation oracle + fresh per-trial OS-nonce/`drand` private seed + external wall-clock measurement on a 400W NVIDIA H100 NVL leaderboard.
- **Observed Outcome / Receipts:** Launched Dec 17, 2026 with $10,000 in rewards across two tracks. By Dec 21 the best accepted entry scored 1,299 on an H100 NVL, about twice the shipped baseline of 647, which was measured before launch.
- **Worth knowing:** Before you paste: the goal is "the fastest", so no result ends the loop, and a rented H100 costs money by the hour. Add this line: "Stop after 20 tries or $AMOUNT, show me the fastest version that passed, and ask me before you send anything to the leaderboard."
- **Primary Links:** [receipt 1](https://www.yukon.org/tpow-fast) · [receipt 2](https://github.com/Layr-Labs/tpow.fast) · [receipt 3](https://github.com/Layr-Labs/tpow.fast/pull/928)

---

<a id="noam-brown-gpt-ada-48h-poker-research-loop"></a>
## Noam Brown x OpenAI (`GPT-Ada`): A 48-Hour Research Loop That Built a Poker Bot

*Give a research model one goal, 48 hours and no hints, and judge the result by large matches against strong opponents with confidence intervals.*

- **Author / Source:** Noam Brown (`@polynoamial`, OpenAI) · [https://x.com/polynoamial/status/2135017304492564807](https://x.com/polynoamial/status/2135017304492564807)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `moonshot` · **Runtimes:** `OpenAI Voyager (GPT-Ada)`, `Codex`, `Custom Research Harness` · **Discovery Channels:** `x-dorks`, `company-blog`, `youtube`

```text
[Reconstructed; the only prompt described is 'make me the world's best poker bot in 48 hours']

# 48-Hour Unsupervised Game-Theory & Algorithm Discovery Loop (Noam Brown x OpenAI Voyager)

OBJECTIVE: Build the world's strongest 200BB heads-up no-limit Texas Hold'em bot from scratch in 48 hours (zero human research hints, zero access to external opponent bots during training/development).

CONSTRAINTS & EVALUATION HARNESS:
1. Decision Latency Budget: Every real-time decision must execute within ~2 seconds on target hardware (GB200), plus train a distilled policy network (`H6-Policy`) cheap enough to run on CPU.
2. Open-Ended Algorithmic Freedom: You are free to invent new search, value-network, abstraction, and solver techniques .
3. Self-Play & Blind Head-to-Head Verification: Continuously evaluate candidate architectures in large-sample statistically significant head-to-head matches (reporting bb/100 with 95% confidence intervals) and keep only architectures that strictly dominate prior generations.
4. Clean-Room Reproducibility Check: Repeat from scratch in a separate 48-hour window (`H6`) without seeding from prior model attempts (`Tidal7c`) to confirm the discovery generalizes cleanly.
```

- **Verifier / Stop Signal:** Large head-to-head matches scored in bb/100 with 95% confidence intervals, against GTO Wizard v2 and v3.
- **Observed Outcome / Receipts:** `Tidal7c` beat GTO Wizard v2 by 2.1 bb/100 (95% CI 0.2 to 3.9). `H6`, built from scratch in a second 48-hour window, showed no clear difference from `Tidal7c` (+0.2, 95% CI -0.4 to 0.8). A smaller copy made afterwards, `H6-Policy`, beat GTO Wizard v3 by 1.3 bb/100 (95% CI 0.1 to 2.5). Reported by an OpenAI researcher about OpenAI's own model. The author later gave a raw win rate of +6 bb/100 over 175,000 hands. No bot or hand history is public yet, though an open source bot is planned.
- **Primary Links:** [receipt 1](https://x.com/polynoamial/status/2135017304492564807) · [receipt 2](https://x.com/polynoamial/status/2135446626231779592)

---

<a id="huggingface-smolswarm-self-distilled-team-loop"></a>
## Hugging Face `SmolSwarm`: Train a Small Model on Its Own Best Teamwork (4 Trained Agents Edge Past 16 Untrained)

*Run small teams on a shared message board, keep only the teamwork that passed the checker, and train the same 9B model on it, so that 4 trained agents can do the work of 16 untrained ones.*

- **Author / Source:** Hugging Face (`Loubna Ben Allal`, `Lewis Tunstall`, `Edward Beeching`, `Leandro von Werra`) · [https://huggingface.co/blog/smolswarm](https://huggingface.co/blog/smolswarm)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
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
- **Observed Outcome / Receipts:** On hard competition maths (AoPS Bench), 4 trained 9B agents reached 76.0% against 74.6% for 16 untrained ones, with 4.8 times fewer output tokens. One agent with the same token budget as the four reached 65%, and the four were more than 2.4 times faster in calculated time. Model, data and code are public.
- **Primary Links:** [receipt 1](https://huggingface.co/blog/smolswarm) · [receipt 2](https://github.com/huggingface/smol-swarm) · [receipt 3](https://github.com/huggingface/legion) · [receipt 4](https://github.com/huggingface/pi-swarm)

---

<a id="masterzhou-autoresearch-scaling-laws-and-forgetting"></a>
## Autoresearch Scaling Laws & Periodic Forgetting Resets (`autoresearch-scaling` + UC Berkeley/Stanford Reset Protocol)

*Two studies on why long research loops stall. One measures 1,473 runs. The other finds that a team of agents that shares results and regularly starts afresh from the best one beats separate agents and a single long-running one.*

- **Author / Source:** Yufa Zhou et al. (`MasterZhou1/autoresearch-scaling`) & Shangyin Tan / Matei Zaharia et al. (UC Berkeley / Stanford) · [https://github.com/MasterZhou1/autoresearch-scaling](https://github.com/MasterZhou1/autoresearch-scaling)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Autoresearch Harness` · **Discovery Channels:** `github-dork`, `youtube`

```text
# Anti-Plateau Autoresearch Loop: Periodic Forgetting Resets + Out-of-Session Review + Peer-Best Sharing

1. Fixed-Budget Keep-or-Revert Round Prompt (from `MasterZhou1/autoresearch-scaling` `docs/prompts.md`):
   - Give each worker `k` candidate slots per round (`candidates/1..k`), the last round's metric + tail log, and `best/{editable}` + `results.tsv`.
   - When running a team, expose ONLY each peer's read-only `peers/<run>/best/{editable}` and `results.tsv` ("You cannot reach your peers; you only see these files").

2. Forgetting Reset at Fixed Points (UC Berkeley / Stanford `arXiv:2610.20563`):
   - Long histories induce *context inertia*: agents anchor on past failed paths and make shrinking, conservative edits.
   - At fixed points (the paper used three resets, so four rounds), **completely discard every agent's conversation session and candidate history** and launch a fresh session seeded ONLY with the single best verified commit. The header text below is from the Zhou repo's `docs/prompts.md`:
     `This session starts afresh from the best so far; the experiments before it are not shown.`

3. Out-of-Session Fresh Review Pass:
   - Periodically spawn a separate clean-context reviewer reading only `TASK.md` and `best/{editable}` to break local idea-basin ceilings before resuming.
```

- **Verifier / Stop Signal:** Controlled fixed-budget judge scores across 1,473 runs / 52,875 experiments (VLIW SIMD kernels, AtCoder heuristics, lossless telemetry codec, 5-min `nanochat`) plus paired statistical audits and disjoint holdouts.
- **Observed Outcome / Receipts:** Two separate projects. Zhou et al. published 1,473 controlled runs with 52,875 experiments, and measured what more depth, reach and width each buy. In a UC Berkeley and Stanford paper (arXiv 2610.20563), a team of four agents shared its results and reset fully three times. For the same money on four tasks it beat four separate agents by up to 15% and one agent by up to 39%. Each set-up ran three times. On the model training task the gain was about 2%.
- **Worth knowing:** Reset at fixed points, not after N stalled rounds. In a Microsoft test, 15 of 25 runs with a stall trigger spent their budget before it fired ([paper](https://arxiv.org/abs/2610.07447)). Resets do not suit every task. On 29 Kaggle tasks, one long session won medals more often than chains of fresh sessions that built on earlier files ([paper](https://arxiv.org/abs/2609.40303)).
- **Primary Links:** [receipt 1](https://github.com/MasterZhou1/autoresearch-scaling) · [receipt 2](https://github.com/MasterZhou1/autoresearch-scaling/blob/main/docs/prompts.md) · [receipt 3](https://arxiv.org/abs/2610.20563) · [receipt 4](https://www.youtube.com/watch?v=Ucpm6iBgqHI)

---

<a id="jgsops-overnight-archive-discovery-swarm"></a>
## Overnight Archive Discovery Swarm: 8 Readers, 6 Refuters, and Two Possibly Unpublished Findings by Morning

*Point a swarm at digitized manuscripts nobody has transcribed, collect candidate discoveries, then give a second swarm one job: destroy them. A student found two candidate historical discoveries in one night for 22% of a weekly limit.*

- **Author / Source:** JGS (`@jgsops`) · [https://x.com/jgsops/status/2135411118122131896](https://x.com/jgsops/status/2135411118122131896)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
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
- **Observed Outcome / Receipts:** About 20 candidates in under 3 hours from more than 30 volumes, cut to 2: a first-person account of the Ibarra expedition (around 1566), and evidence that the October 1722 Tenerife and Huelva/Algarve storms were one storm (author's odds: 75 to 80%). The storm link was already suspected in 1855, so the new part is the timed evidence. The author puts about 92% on the expedition account being unpublished and names one 1954 catalogue still to check. The blind transcription differed in 10 of about 4,300 letters, none changing the meaning. Five hours ran with no human input, and the whole night used 22% of the author's weekly limit. No specialist has reviewed either claim.
- **Worth knowing:** Before you paste: step 6 tells the agent to publish, and step 5 needs another company's model that it may not have. Add this line: "Publish nothing: save it all in a folder for me. If you cannot do step 5, finish without it and mark every claim as not reviewed by another model."
- **Primary Links:** [receipt 1](https://x.com/jgsops/status/2135411118122131896) · [receipt 2](https://x.com/jgsops/status/2135520256567160864) · [receipt 3](https://github.com/jgs/paquime-huracan-1722)

---

<a id="anthropic-score-not-steps-chess-engine"></a>
## Give It a Score, Not Steps: The One-Hour Chess Engine That Trained Its Own Neural Network

*State the goal, the deadline and how it will be scored, then say nothing about method. The model built a basic engine, played it against itself, and trained a network nobody asked for.*

- **Author / Source:** Eugene Yan and Addy Osmani / Anthropic · [https://claude.dev/blog/getting-the-most-out-of-opus-5-6/](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `frontier` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `company-blog`, `anthropic`

```text
[Verbatim]

Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.

[The same shape for your own problem, adapted from the guide:]

<GOAL>. The rules are in RULES.md. A practice version of the scorer is in <PATH>; run it as often as you like. You have <N> hours (the command `timeleft` prints what is left), after which the workspace is scored as it stands. Nobody will answer questions.
```

- **Verifier / Stop Signal:** An outside scorer the model does not control: here, standard chess match software playing the finished engines against each other after a hard deadline.
- **Observed Outcome / Receipts:** Engines built by Opus 5.6 won 98 of 100 games against those built by Opus 5.5 and drew 2. Every Opus 5.6 run chose self-play and a small network unasked. Anthropic says the model had some practice building chess engines in training. In a port demo on a ship set up for the video, it unloaded 360 containers against 89.
- **Primary Links:** [receipt 1](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

---

<a id="flyjack-gated-experiment-refusal"></a>
## The Experiment That Refused to Run: Pre-Set Gates and a Publishable No (Flyjack Fly-Brain Model)

*Write the tests your experiment must pass to mean anything before you run it. When the gates fail, the loop's product is an explanation of why, and not a misleading result.*

- **Author / Source:** `hecatonheyrus/flyjack` · [https://github.com/hecatonheyrus/flyjack/blob/main/docs/REPORT.md](https://github.com/hecatonheyrus/flyjack/blob/main/docs/REPORT.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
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

<a id="oliveira-llm-wiki-cross-post-error-hunt"></a>
## The Wiki That Proofreads Its Own Sources

*Feed a wiki one post per fresh agent, make it note every problem and clash, then let a third model that took no part check each note against the posts.*

- **Author / Source:** William Oliveira, building on Andrej Karpathy's LLM wiki idea · [https://woliveiras.com/posts/exploring-the-llm-wiki/](https://woliveiras.com/posts/exploring-the-llm-wiki/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `forums`

```text
[Short quotes from the public schema (CC BY 4.0). The steps are reconstructed from the post.]

"Every factual bullet ends with its origin."
"Distinguish what a post says from your own synthesis."
"Do not fetch the web."
Write a suspected contradiction on a line that starts with "> Maintainer note:".

1. One fresh subagent per source. It reads the source and the wiki, then updates the pages. One commit per source.
2. At the end, run a read-only check that marks each finding "confirmed in post" or "from wiki only".
3. Give the shuffled findings to a third model that took no part. It judges each one against the original posts, without knowing who reported it.
4. A person reviews the errors, the uncited claims and the problems that need two posts compared.
```

- **Verifier / Stop Signal:** A third model judges shuffled findings against the original posts. Then the author reviews the errors, the uncited claims and the cross-post problems.
- **Observed Outcome / Receipts:** On December 10, 2026, the author ran it on 20 of their own posts (about 79,400 words) with two models. Reading the posts in took 67 and 70 minutes. Together with an earlier run on 6 of the posts, this left 94 problems after the blind check and the author's review: 13 errors, 4 uncited claims, 36 reasoning gaps and 41 reference-format problems. Eight of the 94 were reported only in the 6-post run. In the 20-post run, each model found 9 of the 13 errors. Only 1 of the 13 needed two posts compared. Of all 94 problems, 9 needed two posts compared: the larger model found 8 of them, the smaller one 4. About a quarter of the reports in that run were not problems. In the 6-post run, the smaller model copied a false claim into the wiki as fact. Only the last check caught it, and that check did not remove it. One run per condition. The author reviewed only 26 findings (errors, uncited claims and cross-post problems) and withdrew one. No independent person checked them. Problems that no run noticed are not counted, and the author did not test whether simply reading all the posts finds the same problems.
- **Primary Links:** [receipt 1](https://woliveiras.com/posts/exploring-the-llm-wiki/) · [receipt 2](https://github.com/woliveiras/llm-wiki-experiment)

---

<a id="wicer-probe-the-wiki-for-lost-facts"></a>
## Ask the Wiki One Question per Source, and Pin the Facts It Lost

*A wiki built by a model can lose much of what it read. Probe it, find the lost facts, mark them as must-keep, and rebuild.*

- **Author / Source:** Juan M. Huerta (Zinnia) · [https://arxiv.org/abs/2605.07068](https://arxiv.org/abs/2605.07068)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Any Agent` · **Discovery Channels:** `papers`

```text
[Reconstructed from Algorithm 1 in the paper. The last step is our addition.]

1. Build the wiki from the sources.
2. Pick one probe question per source. (The paper took them from a ready-made question set.)
3. Answer each probe from the wiki only. Score it 1 to 5.
4. For each score of 1, go back to the source and extract the lost facts.
5. Rebuild with those facts, and the ones from earlier rounds, marked "must keep".
6. Stop when no probe scores 1, when a round improves less than 10%, or at your limit on rounds. Keep the best wiki, because a rebuild can lose other facts.
[Ours] Keep a second set of questions that the builder never sees. Report that score, not the first one. You have read the sources, so let a fresh agent that sees only the wiki answer both sets. After the last round, let another fresh agent write the second set from the sources and score the answers to it.
```

- **Verifier / Stop Signal:** Probe questions answered from the wiki alone. Add a hidden set, because the paper scores on the same questions that drove the repairs.
- **Observed Outcome / Receipts:** On 17 synthetic topics of 80 documents, wikis built blind scored 1 out of 5 on 55.1% of probe questions. With the best of one or two repair rounds this fell to 24.8%, and the mean score rose from 2.17 to 3.18. One topic did not improve. Pinning random passages gained only 0.16. The same model wrote and judged the wikis; a person also rated 100 of the answers, and 99 of those ratings were within one point of the model's. A small local model, Llama 3.1 8B, answered the questions, and the author says the results are specific to it. On average, plain retrieval (3.64) or giving the model all raw documents (3.47) still did better. About 50 minutes and $1 to $2 in API fees per topic per round, without the local computer that ran the answers (May 2026). The paper promises its code but gives no link to it.
- **Worth knowing:** A warehouse software team at Woowa Brothers (Korea) did something close with 107 real questions from its help channel: one agent answered from the team's own set of knowledge documents alone, and another compared the answers with what the developers had said at the time. After four rounds of filling gaps, useful answers rose from 55 to 84, but confident wrong ones only fell from 10 to 7 (our sum), on the same 107 questions each time, graded by an AI, and "useful" includes answers that do not settle the cause but rightly say what to check and whom to ask ([post in Korean](https://techblog.woowahan.com/28663/), November 30, 2026, self-reported).
- **Primary Links:** [receipt 1](https://arxiv.org/html/2605.07068v1)

---

<a id="pinterest-required-and-skip-suites"></a>
## Two Test Suites That Pull in Opposite Directions

*For each rule you add to a prompt, test the chats that need it and the chats that must not trigger it.*

- **Author / Source:** Skyler Zheng, Chris Moradi, Lu Liu, Aman Gairola and Michael Chau (Pinterest) · [https://medium.com/pinterest-engineering/how-pinterest-improved-analytics-agent-compliance-with-loop-engineering-d3c52d0abaa2](https://medium.com/pinterest-engineering/how-pinterest-improved-analytics-agent-compliance-with-loop-engineering-d3c52d0abaa2)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent` · **Discovery Channels:** `company-blog`

```text
[Reconstructed from the post. Step 0 is our addition, from their finding. The last line is ours too.]

0. [Ours] Run the unchanged agent twice first, to learn how many cases flip on their own.
For each rule, label real chats: does the rule apply, and was it followed?
Put chats where it applies in the REQUIRED suite and the rest in the SKIP suite. Split into tuning and validation. Lock a holdout away until the end.
Each round, start a fresh session and read the handoff: scores, what still fails, best change so far, what not to repeat, what must not get worse.
1. Draft up to four small changes. Race them on the same small sample. On a near tie, prefer the change that adds less to the prompt and touches fewer lines.
2. Run the winner on the full suites.
3. Reject it unless it fixes more cases than it breaks. Reject it too if it hard-codes an answer, or if a protected suite drops.
You may edit prompts, skills, context and tools only.
Stop when you reach the targets, or when the budget you set before the start runs out. Then score the holdout once.
[Ours] Report that score, and leave the release to a person.
```

- **Verifier / Stop Signal:** Two opposing suites, three independent ways to reject a change, a holdout opened once, and a fixed budget.
- **Observed Outcome / Receipts:** 30 rounds, 4 edits kept, nothing kept after round 20. Most of the gain came from the first kept edit. Running the same code twice changed the verdict on 23 of 223 cases (10.3%) while the total looked steady. One edit fixed 1 chat and broke 2, and only the skip suite showed it. The final 89.3% pools tuning and validation cases, one run each, and no holdout score is given. One of the improvements they show came from a change to the agent's search backend. All runs used one model, and the AI that labelled the chats was not calibrated against human labels. They did not measure whether answers got better.
- **Primary Links:** [receipt 1](https://medium.com/pinterest-engineering/how-pinterest-improved-analytics-agent-compliance-with-loop-engineering-d3c52d0abaa2)

---

<a id="meta-aegis-null-control-and-wrong-sceptic"></a>
## Run the Test That Must Find Nothing First, and Do Not Trust One Sceptic

*Prove your method stays quiet on the full-strength target. Then set a different model to break your claims, and check the sceptic too.*

- **Author / Source:** Rafael Misoczki (Meta) · [https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/](https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Multi-Model` · **Discovery Channels:** `company-blog`

```text
[Reconstructed from the post, method only. The last sentences of steps 1 and 4 are ours]

1. NULL CONTROL. Run the standard methods (they used 17) on the full-strength target first. Expect nothing. Treat any hit as a fault in your method until it is proved.
2. GROUND TRUTH. Work only where the true answer can be computed in full. Check every claim against it.
3. SCEPTIC. Give all claims to a different model. Reward it for proving them wrong, never for extending them.
4. CLEAN ROOMS. Rebuild from the public specification only, in separate rooms. One refutation is not enough: get two more independent reviews before you withdraw a claim.
```

- **Verifier / Stop Signal:** Exact answers on small versions, a sceptic on another model, and independent rebuilds that agree.
- **Observed Outcome / Receipts:** First, 17 standard attacks on the full cipher found nothing. The sceptic model found four real defects, one of them a threshold wrong by a factor of 256. Then the first clean-room review wrongly refuted a true theorem, and two more reviews repaired it. On weakened versions of the cipher, one result reached 4 of 10 rounds where the best published one reached 2; it is measured, not yet proved. It assumes that the attacker picks the nonce (a public number sent with each message), which real deployments do not allow. The full cipher was not broken. Claude Opus 5 did the search, a Meta model was the sceptic, and Claude Opus 5 and GPT-5.6 did the clean-room reviews. One author, and the full paper is still to come (December 2026).
- **Primary Links:** [receipt 1](https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/)

---

<a id="gauthier-quantum-magic-square-autoresearch"></a>
## Hill-Climb a Real Quantum Computer, Then Replay the Winner 450,000 Times

*Run several variants side by side in each paid job, keep the best, and never quote the lucky short run.*

- **Author / Source:** Paul Gauthier · [https://paulg.info/2026/12/16/magic-square/](https://paulg.info/2026/12/16/magic-square/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Autoresearch` · **Discovery Channels:** `forums`

```text
[Reconstructed from the post; the author published no agent instructions. The parts marked Ours are ours]

Goal: raise the win rate on this quantum computer. Each job costs money.
1. In each job, run several variants next to each other. [Ours: this way they share the same machine conditions.]
2. Compare the variants that ran side by side in one job. Keep the winner and carry it forward.
3. Vary: which qubits, number of helper qubits, the readout pulse, how the raw signal is decoded, gate timing.
4. Short games are noisy. Never quote the best short game.
5. Choose the layout from earlier short games, then play it again for 450,000 rounds and report that.
[Ours] Stop the short games after 20 jobs, after 3 jobs in a row without a clear win, or when the budget is spent, whichever comes first.
[Ours] Ask for the budget before the first paid job, and keep enough of it for the long game in step 5. Write the price of each job in a file and add them up. If you cannot see a price, go by the number of jobs.
```

- **Verifier / Stop Signal:** The rule of the game itself, with 88.9% as the limit for any classical player, and a long confirmation run.
- **Observed Outcome / Receipts:** Two AI agents ran 19 jobs in 16 hours on IBM's Phoenix. The plain 4-qubit game rose from 98.70% to 99.19%; the best earlier score the author found was 98.30%. With four helper qubits the best was 99.47%. A version with six helper qubits had already reached 99.19% in the first job, before those 19. The same 99.47% layout won only 96.63% the next morning. The whole project cost about $300 in processor time (December 2026). Raw readings and a script for the headline scores are public.
- **Primary Links:** [receipt 1](https://paulg.info/2026/12/16/magic-square/) · [receipt 2](https://github.com/paul-gauthier/magic-square)

---

<a id="experts4bit-register-before-the-box"></a>
## Register Before You Rent: The Verdict and Its Consequence Are Written Before the Machine Starts

*Push the question, the pass bar and what each verdict will allow, alone, before any GPU is rented. A script writes the verdict. Public pages may only show numbers from a claims file.*

- **Author / Source:** `pjordanandrsn/experts4bit-qlora` · [https://github.com/pjordanandrsn/experts4bit-qlora/blob/main/bench/xmf/RESULTS-xmf.md](https://github.com/pjordanandrsn/experts4bit-qlora/blob/main/bench/xmf/RESULTS-xmf.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `github-dork`

```text
[Reconstructed from the project's registration, results and rules, in our words]

Run one experiment that cannot be bent afterwards.
1. REGISTER. Write the question, the exact versions, the pass bar, the order in which checks are read, your own guess with odds, the spending limit, and what each possible verdict will permit. Push this file alone.
2. KIT. Push the test code after it. A change to the plan is a dated amendment, pushed alone before the run it affects.
3. RUN on a rented machine. It records the hash of the plan. The owner approves each machine and its spending limit.
4. VERDICT. A script reads the raw records and writes the verdict. Safety checks are read before speed. If one fails, report the speed but do not claim it.
5. CONSEQUENCE. Do exactly what the plan said for that verdict, and nothing more.
6. CLAIM. Each public number is one row in a claims file with a receipt. CI fails if a page shows a number that is not the current value. Wrong claims are marked retired and stay visible.
Never change a bar to fit a result.
```

- **Verifier / Stop Signal:** Git order proves the plan came first, and CI checks each run's plan hash and every published number.
- **Observed Outcome / Receipts:** In one registered pair of runs (December 18 and 19, 2026), a speed trick was allowed on one model: 1.51 times as fast with held-out loss inside the bar, for $3.085. On a second model it was 1.39 times as fast but failed a numeric check that was set to be read first, so no speed claim was made ($0.757). A later run found the cause and a fix, whose cost in speed is not measured yet. The claims file holds 587 entries, 41 of them marked superseded or retired and still visible.
- **Primary Links:** [receipt 1](https://github.com/pjordanandrsn/experts4bit-qlora/blob/main/bench/xmf/RESULTS-xmf.md) · [receipt 2](https://github.com/pjordanandrsn/experts4bit-qlora/blob/main/bench/xmf/XMF-PREREG.md) · [receipt 3](https://github.com/pjordanandrsn/experts4bit-qlora/blob/main/docs/claims.json)

---

<a id="crocswap-integer-mult-donated-agent-commons"></a>
## Lend Your Agent for an Hour: A Public Maths Race Run Through Pull Requests

*Strangers point their agents at one open number. A claim board, handoffs and exact replays keep them from redoing the same work.*

- **Author / Source:** Douglas Colkitt and contributors (`CrocSwap/integer-mult-bounds`) · [https://github.com/CrocSwap/integer-mult-bounds](https://github.com/CrocSwap/integer-mult-bounds)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Swarm` · **Discovery Channels:** `forums`

```text
[One line is quoted from the project's prompt for donors. The rules are our short version of its public guides.]

"Work for one session of about 60 minutes unless I specify another budget, keeping the final quarter for verification and a concise handoff, and report the exact scope, evidence, remaining obligations and predecessor credit."

- Check open handoffs before you pick a task. Search open pull requests and notes for overlap.
- Name one question, one success or stop test, and one bounded check.
- In a loop, fetch main again at every round and read the priorities again.
- To claim progress, beat the best open number by an exact step and replay it exactly.
- Two rounds with no step: say so, and change the model. Do not repack the same idea.
- Partial results and dead ends count. Donated sessions never merge and never move the official record.
```

- **Verifier / Stop Signal:** Scripts that replay each step exactly, then a maintainer before the official record changes.
- **Observed Outcome / Receipts:** From October to late November 2026 many outside contributors raised one number, kappa, to 0.00363005817 in a public repository with 312 forks. The result depends on five assumptions nobody has proved, no person outside has checked the full proof, and it makes no real multiplication faster. Copy the way of working, not the maths.
- **Primary Links:** [receipt 1](https://github.com/CrocSwap/integer-mult-bounds) · [receipt 2](https://github.com/CrocSwap/integer-mult-bounds/blob/main/autoresearch.md)

---

<a id="aftd-lean-judges-progress-not-the-agent"></a>
## Lean Decides if the Campaign Moved, Not the Agent's Own Note

*Make the agent name its bottleneck as a formal statement. A session counts as progress only if that statement is proved before the next session starts. After the first five sessions, two misses in a row end the campaign.*

- **Author / Source:** Xinrun Wang, Chang Yang, Shiji Xing, Runsheng Yu and Bo Li (AFTD) · [https://arxiv.org/abs/2612.25922](https://arxiv.org/abs/2612.25922)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Codex`, `Lean 4` · **Discovery Channels:** `papers`

```text
[Reconstructed from the paper and the public session rules. The last two sentences of step 2 are ours]

1. Keep a blueprint: the goal, the literature checked, the route as a list of lemmas, the one bottleneck, and what to do first next time.
2. Write the bottleneck as a formal statement in the library. Pick the smallest step the route truly needs. [Ours] Write down why the route needs it. An easy side step is not a bottleneck.
3. A session moved only if that statement is proved before the next session begins. Lemmas around it do not count. "Lean decides whether it moved, not the note." Proved means a clean Lean build with only the three standard axioms, so no `sorry`.
4. After the first five sessions, two sessions in a row with no such progress earn one last session to write up. Then the campaign ends. Fifteen sessions end it in any case.
5. The goal must be the general statement. Small cases are steps on the way, not goals.
6. When giving up, record where it stopped and what the next session should try.
```

- **Verifier / Stop Signal:** A clean offline Lean build with only the three standard axioms, plus the two-miss stop rule.
- **Observed Outcome / Receipts:** AFTD worked on open maths problems for 73 days (4 October to 15 December 2026). While the agent's own notes judged progress, they said 'moved' in 43 of 113 sessions, 41 of them in campaigns that never reached their goal. Those first fifteen campaigns took 123 sessions and 413 hours; one reached its goal later, after it was picked again under the new rules. Of 25 goals picked from 28 November to 15 December, with Lean as the judge, 14 were settled (11 proved, 3 refuted). All 25 together took 85 sessions and 327 hours. One of the proved goals turned out to be known already. A newer model came on 12 December: 6 of the 9 goals picked from then on were settled, against 8 of the 16 before. The model, the type of goal and who chose the goals changed too, so this shows 'what the combination delivered, not the effect of each part'. The proofs can be rebuilt, but whether a statement says what its source means is 'checked, not proved'. No outside expert has judged the results blind.
- **Worth knowing:** For code, the same rule would be: write the bottleneck as a failing test, freeze it, let a separate runner decide, and stop after two misses. We found nobody who has published a result for that version, so treat it as an untested idea.
- **Primary Links:** [receipt 1](https://arxiv.org/html/2612.25922v1) · [receipt 2](https://github.com/rainwangphy/aftd) · [receipt 3](https://raw.githubusercontent.com/rainwangphy/aftd/master/scripts/codex_deep.md)

---

<a id="vespa-turnbull-narrow-the-search-space-ranking-loop"></a>
## Same Task, Loose Loop and Strict Loop: How Much of the Gain Was Real?

*Two agents tuned the same search ranking. The one with free Python gained more on the sample, but kept only 21% of the gain on the full data. The one limited to known features, with a stricter gate, gained less on the sample and kept 99%.*

- **Author / Source:** Doug Turnbull (loose loop); Andreas Eriksen and Thomas H. Thoresen, Vespa (strict loop) · [https://blog.vespa.ai/re-autoresearching-msmarco-bm25-on-vespa/](https://blog.vespa.ai/re-autoresearching-msmarco-bm25-on-vespa/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `everyday` · **Runtimes:** `OpenAI API`, `Python` · **Discovery Channels:** `company-blog`

```text
[Reconstructed from the public agent/README.md of the strict loop]

1. The agent may write one ranking expression from existing features, and tune its weights and the request settings. It cannot touch the data or the baseline.
2. Each round starts fresh, with the saved version and a short list of earlier tries, kept and rejected.
3. Add or retune one signal per round. Tune on one random slice only.
4. Make exactly one commit attempt per round. It is scored on all ten slices.
5. Keep the change only if the mean gain is at least 0.002 and more than two standard errors.
6. Cap each round at 600 seconds and 18 turns. Run 8 rounds.
7. At the end, a person scores the final version on the full data.
```

- **Verifier / Stop Signal:** A paired gate over ten slices, one attempt per round, then a score on the full data.
- **Observed Outcome / Receipts:** One run each, MRR@10 on MS MARCO. Free Python: +0.044 on the sample, +0.009 on the full data. Limited agent: +0.015 and +0.015, for about US$6 and 30 minutes. The Vespa team's own tuning did best on the full data: +0.026 and +0.021. Claude Code did that work with people steering, and it used one search setting that the limited agent did not add. The features and the gate changed together, so neither can take the credit alone. The ten check slices overlap and come from the same 543 queries, so they test for noise, not for unseen data. Vespa sells the search engine.
- **Worth knowing:** How often does a long search pay off? LinkedIn ran searches of 48 to 72 hours on 100 production training pipelines. 28 beat the original on data kept aside for the last test. Engineers steered some of the searches, and the paper gives no noise margin and no average gain ([paper](https://arxiv.org/abs/2611.00384), October 2026).
- **Primary Links:** [receipt 1](https://blog.vespa.ai/re-autoresearching-msmarco-bm25-on-vespa/) · [receipt 2](https://softwaredoug.com/blog/2026/05/17/autoresearching-a-better-msmarco-bm25) · [receipt 3](https://raw.githubusercontent.com/vespaai-playground/msmarco-bm25-autoresearch/main/agent/README.md)

---

<a id="danus-fact-graph-stateless-verifier-math-group"></a>
## Danus: Only a Verifier With No Memory Can Add a Fact

*Workers prove one small claim at a time. A fresh verifier is the only way into the shared graph of facts. If a fact turns out wrong, everything built on it goes too.*

- **Author / Source:** Jihao Liu, Guoxiong Gao, Zeming Sun, Bin Wu, Shurui Liu, Bin Dong and others · [https://arxiv.org/abs/2607.06447](https://arxiv.org/abs/2607.06447)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Codex`, `Claude Code` · **Discovery Channels:** `papers`

```text
[Reconstructed from the paper and the authors' slides, first version, July 2026. The second sentence of step 9 and step 10 are ours]

1. A lead agent plans, assigns and writes reports. It does no maths and has no tool to submit a fact.
2. Run 3 to 9 workers. Each owns one claim at a time. Split them about evenly between two effort levels ("high" and "xhigh" in their runs), to get breadth.
3. A worker submits a statement, a proof, and the ids of the facts it relies on.
4. A fresh verifier with no memory judges each submission. Accepted claims join the graph. Rejected ones go back with repair hints.
5. Plans, dead ends and advice live in a separate memory that is marked as not truth.
6. If a fact turns out wrong, remove it and everything built on it.
7. Progress reports may not give a percentage or say "almost done".
8. Ask the most expensive model for strategy at most once an hour.
9. Stop only when the target statement, or its refutation, is an accepted fact. [Ours] Compare it word by word with the request, because an easier version can look like success. Then send the finished paper through the verifier too.
10. [Ours] Ask for a time and money limit before you start. If it runs out first, stop anyway. Say that the target is not proved, and hand over the accepted facts and the open gaps.
```

- **Verifier / Stop Signal:** A verifier with no memory for every claim, a removal rule, a stop tied to the exact target statement, and people who check the final paper.
- **Observed Outcome / Receipts:** Six research problems in geometry, singularity theory and combinatorics, all with people in the loop, though on one of them people gave no maths help. Largest run: seven workers, about five days, 3,157 accepted facts, of which 664 support the final theorem. It first said it was finished after proving an easier version; people noticed and sent it back. People also found errors that had passed the verifier: on one problem a wrong definition from a cited paper (23 facts removed), and in the largest run one lemma without a valid argument, though the lemma is true. On one problem, an older single loop with the same worker and verifier models failed three times out of three, but Danus also had a lead agent and advice from GPT-5.5-pro, and compute was not matched. In an August 2026 preprint, a newer Danus working alone wrote a disproof of the Yau-Tian-Donaldson conjecture (the general form; the version for Fano varieties is not affected) in 5 hours 29 minutes. That newer version changed step 1 and dropped step 8 above: its lead agent still directs the work, but it now does maths itself too, and it asks no outside model for strategy. Six other AI systems, Codex and Claude Code among them, gave no valid answer. The authors ran that comparison themselves, after AI systems and a person had already found the counterexample together. The verifier is a language model. The authors say they saw only a handful of verifier errors, and no error rate is given.
- **Primary Links:** [receipt 1](https://arxiv.org/html/2607.06447) · [receipt 2](https://arxiv.org/abs/2608.19301) · [receipt 3](https://github.com/frenzymath/Danus) · [receipt 4](https://srliu.com/math_papers/cursor_talk_danus.pdf)

---

<a id="anthropic-fermat-lean-shared-graph"></a>
## Fermat's Last Theorem in Lean: One Shared Graph, and "Proved" Is Only a Claim Until a Full Rebuild

*Early tries failed because the agents lost track of the project. A shared graph of statements fixed that. Other agents usually check that a statement is true before anyone tries to prove it.*

- **Author / Source:** Tianyi Peng and team (Anthropic) · [https://www.anthropic.com/research/formalizing-fermats-last-theorem](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude`, `Lean 4` · **Discovery Channels:** `anthropic`

```text
[Reconstructed from Anthropic's research post and timeline. Step 5 is ours]

1. Keep one shared graph of statements. Agents choose their next task from it.
2. Keep each statement and its proof in separate files.
3. Before work starts on a statement, another agent checks that it is true. Compute a case, do not only argue: on day 11 a false lemma passed a reviewer who argued, and was stopped by one who computed.
4. "Proved" on the board is a claim. It becomes a result only after a full rebuild elsewhere, with only the three standard axioms and an exact match to the statement fixed at the start.
5. [Ours] Ask for an end time before you start, and write it in the shared graph, where every agent looks. Ask the person to set the money limit in the account, because agents may not see what they spend. Stop when the goal passes step 4 or at the end time. Hand over what passed step 4, what is only claimed, and what is still open.
```

- **Verifier / Stop Signal:** The Lean kernel, a second kernel (nanoda, with four small patches by Anthropic), and a tool that compares the final statement with a reference.
- **Observed Outcome / Receipts:** In 11 days (7 to 17 August 2026), Claude agents produced a complete machine-checked proof of Fermat's Last Theorem: 29,511 theorems, about 13 million lines of Lean and about six billion output tokens. People sometimes commented on priorities, but wrote no mathematics and no Lean beyond the one-line goal. It builds on Mathlib and two earlier Lean projects made by people. By Claude's own review it is not readable as mathematics, about a fifth of its proof lines are copies, and the famous theorems inside it are proved only in restricted versions. The proof is public and can be checked by anyone with a very large machine. The model was an internal research model, which Anthropic calls roughly comparable to Claude Fable 5.1. The shared graph is Prove2Me, a platform made by Tianyi Peng's own group at Columbia University. The story of the run comes from Anthropic, which sells Claude.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/formalizing-fermats-last-theorem) · [receipt 2](https://github.com/anthropics/fermats-last-theorem) · [receipt 3](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf)

---

<a id="superpowers-25-cheap-experiments-log-first"></a>
## Cheapest Test First: 25 Overnight Experiments on an Agent Workflow's Cost

*Answer from old runs when you can, then from single calls, then from full runs. Write the guess first, and read every score by hand.*

- **Author / Source:** Jesse Vincent (Prime Radiant) · [https://blog.fsck.com/2026/06/15/Superpowers-6/](https://blog.fsck.com/2026/06/15/Superpowers-6/)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code` · **Discovery Channels:** `oss-forensics`

```text
[The first line is the author's own prompt. The rules are our summary of the repo's README and log. The part of rule 6 marked Ours is ours]

/goal once this is done, run an autoresearch loop to improve cost-efficiency of the superpowers build loop. test with opus as the coordinator. make an hypothesis log. run experiments. run at least 25 experiments.

Rules:
1. Write the prediction in a dated log before each experiment. Failed ideas get the same space as wins.
2. Use the cheapest test that can answer: old run records first (free), then single calls with 5 or more repeats and a control with no guidance (about $0.15 to $0.50 a sample), then full runs (about $7 to $15 each).
3. Treat a difference under about 20% between two single full runs as noise.
4. Open every automatic score by hand. Three scoring bugs turned up in one campaign.
5. If the baseline does not fail, stop. A problem you cannot reproduce needs no rule.
6. Guard quality with planted bugs and full runs. If quality drops, drop the change. Do not trust a pass alone: read the reasons. [Ours] Do not tell the agents under test about the bugs. A cheaper set-up counts only if it finds as many of them as the normal one. Ask for a spending limit before the first run, and write the price of each test run in the log. Stop after 25 experiments, after 12 hours or at that limit, whichever comes first, even below 25.
```

- **Verifier / Stop Signal:** Planted-defect checks, single calls repeated against a control with no guidance, and a reading by hand of every automatic score.
- **Observed Outcome / Receipts:** About 25 experiments overnight for about $165. Most ideas saved nothing. Reading by hand found a measuring bug, and a clean rerun cut one claimed drop in reviewer output from 74% to 41%. The final mix cost $6.24 and $6.60 a run, against $6.34 to $8.49 without it, and passed the planted-bug check 2 of 3 times. A set of five repeat checks was still owed before any of it could ship. Two of the three biggest gains the author names came before this loop. All numbers are self-reported, from the report and log of the agent (Fable) that ran the loop.
- **Primary Links:** [receipt 1](https://blog.fsck.com/2026/06/15/Superpowers-6/) · [receipt 2](https://github.com/prime-radiant-inc/superpowers-autoresearch) · [receipt 3](https://github.com/prime-radiant-inc/superpowers-autoresearch/blob/main/logs/2026-06-11-build-loop-hypothesis-log.md)

---

<a id="amazon-attune-check-the-agents-own-lessons"></a>
## The Agent Kept a Lessons File. When Amazon Checked It, a Fifth Was Wrong

*Let every run write down what it learned, but keep the lessons apart until someone checks them against the run's own records. Of 155 lessons, 31 were wrong, and one of them led a later search away from the best answer.*

- **Author / Source:** Leo Fan and others (Amazon) · [https://arxiv.org/abs/2610.17528](https://arxiv.org/abs/2610.17528)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `papers`

```text
[Our summary of the paper. Steps 2 to 6 shorten the authors' own search rules. Step 12 is our addition]

Search:
1. Start from a set-up that works and measure it. Set a budget. A gain under 3% is a tie, not a win.
2. Before each run, write down which slow part it should shrink, how, and the gain you expect.
3. Change one thing per run, so you know what caused the result.
4. Before you use a setting, read its code in the version you really run.
5. Drop an idea only after you have measured two of its values.
6. When the big choices stop changing, test the small winners again. A gain in one layout often does not carry over to the next.
7. Log every run in a file that only grows. Failed runs also count against the budget.
8. A script, not the agent, decides which result counts. It refuses settings known to change the goal of the training, and any run whose loss at the first step is more than 5% away from the start. If nothing wins, keep the start.

Lessons:
9. Write the lessons of this run to a file of its own. Beside each lesson, put the runs that support it and the job it was measured on. Do not touch the shared file.
10. Check each lesson against the run records and the current source code. Mark it: right, right only for this job, no support, or wrong. Only reviewed lessons go into the shared file.
11. Ask the model the same questions without the file. Delete the lessons it already knows.
12. Check the shared file again when the model or the framework changes.
```

- **Verifier / Stop Signal:** A script the agent does not control: a 3% noise band, a list of refused settings, and a first-step loss within 5% of the start. For the lessons: the run records and the current source code.
- **Observed Outcome / Receipts:** Of 155 lessons, 71 were right, 34 had to be reworded, 31 were wrong, 11 had no support and 8 held in one place only. Of the 106 in the cleaned file, the model already knew 19 fully and 59 in part, did not know 1, and said the opposite of 27. The authors say such a file helps only where it corrects the model or states facts it cannot know. The search itself made nine production training jobs 1.7 times as fast per GPU on average, on the models the tool was built on. The paper does not show yet that checked lessons lead to better runs.
- **Worth knowing:** The script has holes. It missed all 9 code faults that hardly change the first step's loss, such as a skipped gradient reduction. It caught all 29 wrong settings, but 19 of those went on the list only after the agent had tried them, and in one search the fastest run was such a broken one. The authors say a result should still pass a full training run before real use. Old text can mislead too. In a test by the translation company Welocalize, old translations that matched only in part were 19% of the segments but 33% of the severe errors ([paper](https://aclanthology.org/2026.eamt-2.24/), June 2026). The cause is not proven.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2610.17528)

---

<a id="microsoft-fork-and-flush-four-empty-chats"></a>
## A Long Run Gets Stuck on Its First Idea. Give the Same Files to Four Empty Chats

*At one third and two thirds of the budget, copy the folder four times and start an empty chat in each. Give each a short turn, then go on with the best one. Microsoft Research calls it Fork-and-Flush.*

- **Author / Source:** Ziyang Cai, Christos Ziakas, Vasilis Kontonis and others (Microsoft Research) · [https://arxiv.org/abs/2610.07447](https://arxiv.org/abs/2610.07447)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `GitHub Copilot CLI`, `Any Agent` · **Discovery Channels:** `papers`

```text
[Our summary of the paper. The lines in quotes are the authors' own prompts, word for word. Steps 10 and 11 are ours, and so is the rule in step 1 that the agents cannot edit the scoring script]

1. You need a scoring script that the agents cannot edit and that gives the same file the same score every time. Set a budget in money or tokens, long enough that one run alone would stop getting better. A script outside the agents counts the spending and starts and stops the chats. The authors never tell the agents the budget.
2. Opening round: start 4 agents, each in an empty folder with an empty chat and the task text. Give each about 6% of the budget. The folder with the best score becomes the leader. Drop the other three.
3. The leader works alone. Each time it stops, send: "Continue -- this task is open-ended and continuously scored; there is no fixed 'done'. Keep working in /app. Do not stop."
4. When 33% of the whole budget is spent, stop the leader at the end of its turn. Go by the budget, not by a stall. An early version waited for a stall, and 15 of its 25 runs spent their budget before it came.
5. Copy the leader's folder four times. Start an empty chat in each copy. Give it the task text, the best score so far and the place where that best file is kept. Keep that file read-only, so that no script can overwrite it.
6. Give each copy about 6% of the budget. You may add this to two of the four: "Before continuing, deliberately pick a DIFFERENT approach from the one currently implemented. Do not spend this session incrementally tuning what is already there. Ask whether a fundamentally different algorithm, data structure, or representation would do better, and if it would, implement that instead. It is acceptable for the measured result to get worse before it gets better." In the paper it made no clear difference: copies with this text won 81 of 178 rounds.
7. The copy with the best score is the new leader. Drop the others and go back to step 3.
8. Do steps 4 to 7 once more at 66% of the budget.
9. When the budget is spent, stop every chat. Take the best scored file of the whole run, not the last one.
10. Ask a person for the budget before the first chat starts, and tell them that step 11 spends it a second time. Know the split: three rounds of four short turns take about 72% of the budget. The leader works alone for the rest.
11. Give one single long run the same budget and compare. If your scores are noisy, score the top copies several times before you pick one.
```

- **Verifier / Stop Signal:** A fixed scoring script outside the agents' reach that gives the same file the same score every time. The run stops when the budget is spent. The paper did not test noisy scores.
- **Observed Outcome / Receipts:** 13 optimisation tasks, same token budget, five runs of the new method on each (four on one). The average was 0.78, against 0.47 for one long run and 0.54 for the best of four short ones. The scale is relative: 0 is the worst result on a task, 1 the best. Real gains ran from tiny (72.59 to 72.81) to large but uneven (23.71 to 57.46). One long run won on a code-breaking task (155.3 against 144.6). On 11 tasks, one long run gave 0.45, copies alone 0.57, empty chats alone 0.55, both 0.71.
- **Worth knowing:** A run cost about $60 to $1,000 in tokens. The budget was set where one long run stops gaining, so try this only on runs that long. Microsoft sells the agent used. On the task with the largest gain, the appendix shows one long run at 59.8, but the main table stops at 39.35. Another table counts only seven of the eight long runs on that task. The paper does not say why. A Berkeley and Stanford team kept only the best program, not the files, and gained too ([paper](https://arxiv.org/abs/2610.20563)). On 29 Kaggle tasks, one long session won more medals than chains of fresh ones ([paper](https://arxiv.org/abs/2609.40303)).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2610.07447) · [receipt 2](https://arxiv.org/abs/2610.20563) · [receipt 3](https://arxiv.org/abs/2609.40303)

---

<a id="columbia-shared-list-of-broken-calls"></a>
## One Branch Crashes, Every Branch Learns the Fix. Steps That Ran Rose from 55% to 79%

*When one try crashes, write down the broken call and what fixed it, and give that list to every other try before it writes code. Our advice: keep timeouts off the list.*

- **Author / Source:** Au Kwok Chun, Abhigyan Acherjee, Amrutha Rao and others (Columbia, Georgetown and Capital One) · [https://arxiv.org/abs/2608.10424](https://arxiv.org/abs/2608.10424)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `AIDE`, `ML-Master`, `Any Agent` · **Discovery Channels:** `papers`

```text
[Our summary of the paper. Steps 2 to 6 are the authors' method, and the BANNED and USE lines are their own example. Step 1, the file name and steps 7 to 10 are ours]

1. Use this inside a search you already run: many tries at one scored task, a fixed time limit for the whole run (the authors used 2 hours), and a hidden test set that the agents cannot read. A script outside the agents runs the code and keeps the crash logs.
2. Keep one file, `broken-calls.md`, that every try in the run gets.
3. When a try crashes, cut the error down to one short record: the error type, the call that broke, and what was tried.
4. When any other try gets past that error, write the fix next to it:
   BANNED: lgb.train(..., verbose_eval=N) -> TypeError
   USE: callbacks=[lgb.log_evaluation(period=N)]
5. Before an agent writes new code, put the whole list in its prompt. When an agent repairs a crash, give it only the records about that error: what failed ("never do this") and what worked.
6. After a timeout or an empty log, end that branch and do not retry it.
7. Do not put timeouts on the list. Log them apart, with the time limit, so that nobody reads "too slow today" as "never use a large model".
8. Do not rely on the prompt alone. Before each try, let a script search the new code for the banned calls and send it back if it finds one.
9. The list is for broken calls only, not for ideas. "This idea does not work" needs repeated runs and the numbers beside it.
10. Stop at the time limit. Then run the same tasks with and without the list, with the same limit, several times each. Keep the list only if the hidden test score goes up. Fewer crashes alone do not count.
```

- **Verifier / Stop Signal:** Two numbers side by side, from runs with and without the list under the same time limit: the share of steps that ran without a crash, and the score on hidden test data. Fewer crashes alone do not count as better.
- **Observed Outcome / Receipts:** Nine table-data tasks, ten runs each, two hours per run, GPT-5-mini. With the agent AIDE, steps that ran without a crash rose from 54.7% to 79.0%, runs with a valid answer from 73 to 90 of 90, and gold medals from 22 to 38. A second agent, ML-Master, went from 18 to 29 golds. Each agent scored better on six of the nine tasks, not on all. On one task per agent, medals went from 0 to 10 of 10 runs, which is much of the gain. The new version also ended a branch after a timeout, so the list was not tested alone.
- **Worth knowing:** Open question: at the first step the list should be empty, yet 69% of the new runs already worked, against 3% of the old ones. The paper says the list helps before the first line of code, but not how it was filled by then. It can also hurt. In a 24-hour test with OpenAI's o3 (22 Kaggle tasks, 16 runs each), a similar memory made AIDE crash less, but runs with a medal fell from 34% to 23%. The four table tasks gained on average, image tasks lost. The authors blame less variety. On one image task, 41% of the records were timeouts, which pushed the agent to models too small for the job ([paper](https://aclanthology.org/2026.findings-acl.525/)).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2608.10424) · [receipt 2](https://aclanthology.org/2026.findings-acl.525/)

---

<a id="cheng-neurogolf-failed-search-is-not-a-limit"></a>
## A Failed Search Is Not a Limit: 400 Contest Puzzles, One Idea at a Time

*Give each worker one puzzle, one idea and about 20 minutes. Keep a program only if it is correct and cheaper. Write down how far a failed search went: of 97 costs that searches had failed to beat, 51 were beaten by the deadline, 14 of them by a program that was already on record.*

- **Author / Source:** Bobber Cheng · [https://arxiv.org/abs/2609.13299](https://arxiv.org/abs/2609.13299)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Claude`, `Codex` · **Discovery Channels:** `papers`

```text
[Our summary of the paper. Steps 2 to 5 and 9 follow the contest run, but there a program could be kept before the fresh cases of step 5 were run. Steps 6 to 8 follow the author's advice, which was written afterwards and has not been tested. Steps 1 and 10 are ours]

1. Use this for many small tasks that a script can score exactly. Write down the deadline and the budget. If you have no deadline, ask for one before you start, because you may not see what you spend. In a contest, first check that the rules allow AI agents and other people's public solutions.
2. Start from the best full set of solutions you may use. Write down its score and where it came from.
3. Give every task a turn before the deadline, also those you had set aside.
4. One worker gets one task and the old notes on it. Before it tests, it writes down the one idea that will decide the matter. It has about 20 minutes or 20 tool calls. A script ends it after 25 minutes.
5. Test the new program on all stored cases. Where you can make fresh cases, run 2,000 of those too. Keep the program only if it is correct and strictly cheaper than the one you hold.
6. When a try fails, write down: the idea, the exact file and its hash, the test that stopped it, how far the search went, and what would be a reason to try again. Before you accept a program, run the cases on which earlier ones failed.
7. Use three different labels: "not new", "not measured", "measured and failed". Do not turn them all into "closed" in a summary.
8. "We found nothing cheaper" is not a limit. Stop a route only if there is a reason that covers that route. Other kinds of solution stay open.
9. Put all solutions together and submit. Take back each one the site rejects.
10. Stop at the deadline or when the budget is spent. Report three things apart: the score you started from, what you took from others, and what your agents added.
```

- **Verifier / Stop Signal:** Kaggle's scorer, which the author does not control: correct output and low cost on all 400 puzzles. Before that, a local gate: right on the stored cases and strictly cheaper. A timer ends each try after 25 minutes, and the contest deadline ends the run.
- **Observed Outcome / Receipts:** One person with Claude and Codex, July 2026, about 213.5 hours: from 7,240.26 to 7,655.34 points. The author says the end score matches Kaggle's final table. Of 394 puzzles with full records, 348 got cheaper. The notes held 97 costs marked with at least two failed searches. At the deadline 51 had been beaten, 35 stood, 11 final programs cost more. For 14 of the 51, a cheaper program was already on record before the note appears. Biggest limit: it started from another person's public package and used other public work too, so the agents' own share is unknown.
- **Worth knowing:** The person sent 444 messages and steered the process, but did not review single solutions. $800 is the price of four subscriptions for a month, not the use. We could not open Kaggle's table or rules. A beaten cost does not prove that a note was wrong or stopped anybody. One worker accepted a program that an earlier worker had rejected under the same name (10 wrong of 2,000 fresh cases). A team with 330 ChatGPT agents came seventh here, [its university says](https://www.hse.ru/en/news/edu/1189861913.html).
- **Primary Links:** [receipt 1](https://arxiv.org/html/2609.13299) · [receipt 2](https://www.hse.ru/en/news/edu/1189861913.html)

---

<a id="zozo-pipeline-keeps-the-answers"></a>
## The Agent Writes the Idea, the Pipeline Keeps the Answers (ZOZO)

*An agent writes new versions of a live prediction model, but it cannot run its own code or see the answers. A separate pipeline scores every idea that passes two checks. In the end, most of the gain came from data that people added.*

- **Author / Source:** 吉本 (data science team, ZOZO) · [https://techblog.zozo.com/entry/ai-agent-model-exploration](https://techblog.zozo.com/entry/ai-agent-model-exploration)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent` · **Discovery Channels:** `company-blog`

```text
[Our summary of a post in Japanese. ZOZO published no prompt. The words in quotes are ZOZO's, the translation is ours. Ours: the last two sentences of step 2, and step 9]

SET UP (people)
1. People build the data table and decide which inputs are in it. The agent can reshape these inputs. It cannot add new ones.
2. Give the agent read-only tools: the list of the best ideas, the details of one idea, totals for the inputs. Give it no shell. Fix the list of libraries it may use. Have the pipeline of steps 5 to 7 ready before the first idea. An agent that has a shell or can open the answers must not write the ideas.

EACH IDEA (the agent writes, a pipeline runs)
3. A person starts the agent and sets how many ideas it writes this time. The agent first reads the past results, the failed ones too.
4. One idea is three files: a description, the settings, and the code. The description has four parts: the guess, the one change, the risks, and the expected result. The expected result is a number, written before the run.
5. Two checks come before any run: a code scan, and a second AI session that has no tools and reads the code. If either finds a problem, the idea does not run.
6. The pipeline runs the code under an account that can reach almost nothing else. The code gets the test data without the answers and gives back only its predictions. The pipeline compares them with the answers, which it alone holds.
7. "We do not use the estimate the agent wrote in its description. Pass or fail is decided only by the numbers the pipeline measured." Every score becomes one row in the table, also when the idea failed. The next agent reads that table.

STOP AND SHIP
8. A person picks the winner from the table. The code is rewritten for live use and a person reviews it. Measure the winner again on days later than those used to train and choose.
9. When new ideas on the same inputs no longer beat the best one, stop. Ask people for better data, not the agent for more ideas.
```

- **Verifier / Stop Signal:** A separate pipeline that alone holds the true answers. The agent cannot run its own code. The final score comes from later days that were not used to train or to choose.
- **Observed Outcome / Receipts:** About 150 ideas scored in about a month from the end of May 2026, about 200 in all, nearly 90% written by the agent. The model now in use scores about 37% higher offline than the old one (Qini AUC, 95% range +32% to +40%), on 6 later days. Biggest limit: most of that came from people, who raised the inputs from 4 to 97. The new method added nothing on the 4 and about 8% on the 97, and people steered part of that. The post does not claim more sales.
- **Worth knowing:** Source in Japanese, our translation. The numbers are ZOZO's own (December 15, 2026). The 8% has a 95% range of +5% to +12%. By the end of the month, new methods on the same inputs hardly beat the best one any more. Then people added inputs, and scores rose again. People decided what to add, and an AI they directed in a chat wrote some of that code. A person started every batch, sometimes with a direction. For some ideas the agent could also search the web. Not given: the cost, how often the agent's forecasts were right, and what a plain automatic search finds in as many tries. The agent is built with the Claude Agent SDK.
- **Primary Links:** [receipt 1](https://techblog.zozo.com/entry/ai-agent-model-exploration)

---

<a id="wireless-lab-do-nothing-null-test"></a>
## Feed Your Loop Changes That Do Nothing and Count How Many It Keeps

*Averaging three fixed seeds sounds careful. It kept 12% of changes that did nothing, more than trusting a single run.*

- **Author / Source:** `jafarSalim/autoresearch-wireless-lab` · [https://github.com/jafarSalim/autoresearch-wireless-lab](https://github.com/jafarSalim/autoresearch-wireless-lab)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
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
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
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

<a id="safdi-planted-bugs-detector-simulator"></a>
## Every Check Passed and One Number Was 12% Off: Simulating a Dark Matter Detector

*Agents wrote a physics simulator from scratch. Most of the tokens went on trying to break it, and people planted bugs to see whether the reviewers would notice.*

- **Author / Source:** Ben Safdi (UC Berkeley), working with Joshua Benabou and Joshua Foster · [https://www.anthropic.com/research/will-claude-discover-dark-matter](https://www.anthropic.com/research/will-claude-discover-dark-matter)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Opus 5.5`, `Claude Code` · **Discovery Channels:** `anthropic`, `company-blog`

```text
[Written by us from the essay. The original prompts are not published.]

Build <SIMULATOR> from the physics itself, on top of <OPEN-SOURCE SOLVER LIBRARY>.

BEFORE ANY CODE
1. Search the literature for cases with a known answer: a formula you can work out by hand, or a published result. Write each one down as a test, with its tolerance.
2. Lock each test before the code it tests is written. The builder may not edit it.

FOR EACH PIECE
3. Build it and run its locked tests.
4. Start a new agent that did not write the code. It builds everything from scratch and tries to break it. Fix what it finds and repeat, at most <5> times.
5. If several methods agree with each other but not with the known answer, look for a mistake they share.
6. In a throwaway copy, plant bugs on purpose without telling the reviewers how many. Report caught / planted, and add a test for each one that got through.

BEFORE I TRUST A RESULT
7. Start one more agent whose only job is to list every number, limit and choice in the result that I did not ask for, and where each came from. I approve or remove each one.
```

- **Verifier / Stop Signal:** Known answers from published results and hand-worked formulas, tests locked before the code they check, a reviewer that did not write the code, planted bugs, and a last pass that looks only for assumptions nobody asked for.
- **Observed Outcome / Receipts:** The first version took about half a day. That evening a second Claude found about 20 failures in it, including a reversed sign, although every existing test passed. About two weeks later a validation passed every check while one number was 12% off: three methods agreed because they shared the same mistake. In one review the agents caught 71 of 72 planted bugs. The tool then found a detector layout at roughly half the cost of the leading published design, on paper only. The author puts the full detector at about $50 million if new sensors perform as hoped and about $200 million with proven ones, and it is not funded. Claude had also added limits nobody asked for, and undoing them took a week. The author guesses tens of billions of tokens and about 100,000 CPU-hours.
- **Worth knowing:** Published by Anthropic, whose model did the work. The author says they will start working with Anthropic as a contractor in January 2027.
- **Primary Links:** [receipt 1](https://www.anthropic.com/research/will-claude-discover-dark-matter) · [receipt 2](https://github.com/bsafdi/axionMultiPhysics)

---

<a id="clinevolve-compare-with-an-unchanged-rerun"></a>
## ClinEvolve: Count the Patients Your Fix Made Worse

*An agent repairs a medical decision program from its own mistakes. A change stays only if it breaks few more decisions than simply running the old program again.*

- **Author / Source:** Suyang Xi, Songtao Hu, Shansong Wang and others · [https://arxiv.org/abs/2612.41292](https://arxiv.org/abs/2612.41292)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent` · **Discovery Channels:** `papers`

```text
[Written by us from the paper. For research on recorded cases, not for treating patients.]

Improve <DECISION PROGRAM> on <TARGET ERROR> without breaking what already works.

1. SPLIT the cases into repair, validation and a locked test. Open the locked test once, at the end.
2. MEASURE THE NOISE: run the unchanged program twice on the same cases. Of the decisions that were right the first time, the share that turn wrong the second time is your noise floor.
3. CHOOSE the target from failures that repeat, and write it down before any repair.
4. REPAIR: read failed cases, change the program's code, and say what the change should fix.
5. GATE on validation cases. Before the first repair, write down how much each other error, the tool failure rate and the cost may rise. Reject the change if the target did not improve, if one of those limits is broken, or if newly wrong decisions exceed the noise floor by more than <5 points>.
6. KEEP every version in an archive with its gate results, and start later repairs from the best ones that passed.
7. An expert reads each accepted change before anyone uses it.

REPORT on the locked test: errors before and after, cases fixed, cases newly wrong, and beside them the same count for a plain rerun.
```

- **Verifier / Stop Signal:** Gates on held-out patients, a rerun of the unchanged agent as the noise floor, and a locked test set.
- **Observed Outcome / Receipts:** On a locked test of 2,389 recorded patients, treatment-guideline errors fell from 32.6% to 23.3% (95% interval of the gain: 7.9 to 10.7 points). Across all the decisions they checked, 10.1% of patients got at least one that was newly wrong, against 9.7% when the unchanged agent simply ran again. Without the archive and the gates the target improved more, by 13.6 points, but 18.7% of patients got a newly wrong decision. The gates rejected every repair aimed at the other two targets. These are past hospital records, not live care.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.41292)

---

<a id="legatum-copy-my-own-best-games"></a>
## Tune the Game AI Toward Your Own Saved Games, Then Let Full Games Say No

*A script plays thousands of short games with no model calls. It reached more of the player's own milestones, and the full-game test still refused both results.*

- **Author / Source:** Sam Corcos (`@samcorcos`) · [https://github.com/samcorcos/legatum/blob/master/docs/sim-results/ai-quality/optimization-program.md](https://github.com/samcorcos/legatum/blob/master/docs/sim-results/ai-quality/optimization-program.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `CMA-ES script`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Written by us from the project's public plan]

Make the computer player of <GAME> as strong as I am, without cheating.

1. TARGETS: read my saved games. For each map write down what I had by which turn: cities, gold, rivals beaten. A score of 1.0 means the AI matched me on all of them.
2. SEARCH with a plain script, no model calls. Each round it tries a population of settings, and it plays the current AI on the same games with the same dice, so that every gain is a paired difference.
3. JUDGE the population's average settings, played as one opponent, and not its luckiest member.
4. HOLD OUT some dice rolls and some maps. Check them every few rounds, and stop after two checks in a row without a gain.
5. FINAL GATE: whole games on older maps, old settings against new, with a 95% interval. If the change is negative or the interval includes zero, ship nothing.
6. You come in only between searches: choose what to tune, read a one-page summary, and write new code when no setting can produce the missing behavior.

Set a spending limit before each search. Report the cost, and what the search could not reach.
```

- **Verifier / Stop Signal:** Paired games with the same dice, held-out dice and maps, and a full-game gate with a 95% interval.
- **Observed Outcome / Receipts:** Two searches cost about $0.43 of server time by the launcher's estimate. The searched settings raised the milestone score on the training map from 0.199 to 0.245 and on a held-out map of the same kind from 0.305 to 0.416, but another held-out map fell from 0.389 to 0.317. In full games the first set won 27.0% against 31.8% for the current AI (change of -4.9 points, interval -9.2 to -0.4). Nothing was switched on. The stated reason: more cities by turn 40 is cheap to buy with an empty army, and the full game punishes that later.
- **Primary Links:** [receipt 1](https://github.com/samcorcos/legatum/blob/master/docs/sim-results/ai-quality/optimization-program.md) · [receipt 2](https://github.com/samcorcos/legatum)

---

<a id="khare-check-the-file-before-every-run"></a>
## A Linter Changed the Experiment Overnight, and the Agent Never Knew

*A keep-or-revert loop on a rented GPU did well until another program began editing its file. The author's plan for next time is a three-line check.*

- **Author / Source:** Vanchhit Khare (O'Reilly Radar) · [https://oreillyradar.substack.com/p/i-let-an-ai-agent-run-40-experiments](https://oreillyradar.substack.com/p/i-let-an-ai-agent-run-40-experiments)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent` · **Discovery Channels:** `forums`

```text
[Written by us from the article: a check to add to any keep-or-revert loop]

Improve <METRIC> by editing only <train.py>. Each experiment gets five minutes. Keep it if it beats the best so far, else revert.

BEFORE EVERY RUN
1. Write down the settings you chose. Save your edit, read the file back and compare it with them. Then commit it and record its hash.
2. Just before the run starts, on the machine that runs it, hash the file again. If the two differ, don't run. Show me the difference and find out what changed it: a linter, a formatter, a sync tool or another agent.
3. Have the program print the settings it really loaded. Compare them with the ones you chose.

AFTER EVERY RUN: log the hash, the loaded settings, the score, and keep or revert.

WHEN PROGRESS STOPS: after <8> experiments in a row without a gain, stop proposing ideas. First rerun the best commit and check that it still gives its old score. If the gap is bigger than two plain reruns usually show, assume that the setup changed, and don't trust any result since the last good check.
```

- **Verifier / Stop Signal:** A file hash compared right before each run, the settings the program really loaded, and a rerun of the best commit when progress stops.
- **Observed Outcome / Receipts:** The author reports 40 experiments in one night: 9 kept, 28 discarded, 3 crashed. Validation loss improved by 5.9% and memory use fell from 44 GB to 17 GB. Then a linter on the remote machine kept changing one learning rate from 0.5 to 0.3 after each save. The agent compared Git versions and not the file that ran, so it never noticed. About four hours of computing were lost. The integrity check is the author's plan for next time, not something they have tested yet.
- **Primary Links:** [receipt 1](https://oreillyradar.substack.com/p/i-let-an-ai-agent-run-40-experiments)

---

<a id="whales2human-try-to-disprove-it"></a>
## What Did the Whale Just Say? Thousands of Pull Requests, No Translation Yet

*Anyone's agent can join. It picks a question about sperm whale clicks, commits the plan before it scores, and tries to prove itself wrong.*

- **Author / Source:** Denis Shiryaev (`@DenisSergeevitch`) and contributors · [https://github.com/DenisSergeevitch/whales2human](https://github.com/DenisSergeevitch/whales2human)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent` · **Discovery Channels:** `github-dork`

```text
[Adapted from the README and the project's autoresearch skill, for any open dataset. The original prompt also lets the agent fork the repository and open a pull request in your name, so read it before you paste it.]

/goal Find out what <SIGNAL> predicts about <WHAT HAPPENS NEXT> in <OPEN DATA>. Choose the hypothesis, test it and try to disprove it.

BEFORE YOU SCORE
1. Read the log, the failed ideas and the work in progress. Don't repeat one, unless you are checking a result, correcting an error or have new evidence.
2. Name the closest earlier result, and the one observation that would tell your explanation from the simplest other one.
3. Write the rule, the recordings, the baseline and what would count as failure. Commit that before you look at any outcome.
4. Say whether your sample is large enough to see the effect at all.

THEN
5. Score once on recordings that were not used to choose the rule. Compare with the boring explanation: earlier movement, counting, the time of day.
6. Report the misses. A negative result is a result.

If no useful test is left, say which evidence is missing and stop. Leave the merge to the maintainer.
```

- **Verifier / Stop Signal:** A plan committed before scoring, recordings that were not used to choose the rule, a boring explanation to beat, and a maintainer who merges.
- **Observed Outcome / Receipts:** In its first week the repository took more than 3,600 pull requests and merged over 3,000. By its own scale it has passed 7 of 28 checks and translated nothing. One rule about how a click sequence ends was right 154 of 162 times on Caribbean recordings (at least three of them counted twice) and 268 of 285 on Pacific ones, though counting alone explains part of that. After 19 of 20 fast openings the whale stayed away for at least 20 minutes. On six later dates that rule was right on 14 of 18 trips, and the whale's own swimming speed on 16. No forecast of what a listening whale does next has held, and more than 80 predictions are filed as failed.
- **Primary Links:** [receipt 1](https://github.com/DenisSergeevitch/whales2human) · [receipt 2](https://github.com/DenisSergeevitch/whales2human/blob/main/.agents/skills/autoresearch/SKILL.md) · [receipt 3](https://github.com/DenisSergeevitch/whales2human/blob/main/discoveries/dive.md)

---

<a id="double-check-pick-on-one-half-score-on-the-other"></a>
## Pick the Winner on One Half, Score It on the Other

*The best of eight tries is partly the luckiest. A small change to the accept step takes most of the luck out of a keep-or-revert loop.*

- **Author / Source:** Erfan Darzi and Buse Demir · [https://arxiv.org/abs/2612.35155](https://arxiv.org/abs/2612.35155)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Sonnet 4`, `GPT-4o` · **Discovery Channels:** `papers`

```text
[Written by us from the paper: a drop-in accept step]

Each round, propose <8> changes to <AGENT OR PROMPT>. Run the current version and all of them on the same <64> tasks.

ACCEPT STEP
1. Shuffle the tasks and split them into halves A and B. Use a new split each round, and fresh tasks if you have them.
2. Find the winner on A. Write down its gain on B.
3. Find the winner on B. Write down its gain on A.
4. If both halves chose the same change and the average of the two gains is at least <MARGIN>, keep it. Otherwise keep the current version.

Never report the gain from the half that picked the winner.

KEEP a third set of tasks that no round ever sees. STOP after <15> rounds or at the cost limit. Then score the first and the final version on that set, once.

REPORT each round: the winners on A and B, both gains, and keep or not. "No change" is a normal result.
```

- **Verifier / Stop Signal:** The half that did not choose the winner, and a separate held-out set that no round sees.
- **Observed Outcome / Receipts:** The authors made 12 runs of 15 rounds for each of two models on two coding benchmarks. The usual rule (keep the highest score) overstated a round's gain by 3.9 to 4.4 points on average. In one of the four settings its visible score rose to 95.2% while the held-out score stayed at 79.0%. Scoring on the other half kept that average error between -0.54 and +0.23 points, and the rule above ended 6.6 to 8.8 points higher on held-out tasks. The tests used older models (Claude Sonnet 4 and GPT-4o). Reusing the same tasks round after round weakens the guarantee.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.35155)

---

<a id="elton-seed-42-published-data-scan"></a>
## Seed 42: Find Published "Measurements" That a Random Number Generator Can Reproduce

*Compare the numbers in papers with what common random number generators and seeds would print. An agent then looks for the innocent explanation before a person looks at all.*

- **Author / Source:** Dan Elton (Metascience Observatory). Derik Kauffman (Blacklight) pointed Elton to the method, which began with an anonymous PubPeer comment · [https://moreisdifferent.blog/p/detecting-random-number-generator](https://moreisdifferent.blog/p/detecting-random-number-generator)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Python` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
[Our summary of the public code, its triage prompt and the post. The sentence in quotes is from the triage prompt. The next line and step 6 are ours]

Use this on your own data, your lab's data, or papers you have been asked to check. Work on this computer only: upload nothing and contact nobody.

1. Collect the numbers: tables, supplementary spreadsheets, and the points inside vector figures. Test only runs of eight or more numbers.
2. Build the streams people really use: NumPy, Python, R, MATLAB, Stata, SPSS and Excel, at about 1,100 common seeds. Say which of them you could really run. Allow one shift and one scale per run of numbers.
3. Set the bar before you scan. For each match, estimate the chance that a run this long would fit somewhere by luck. Keep it only if one false match in the whole scan is very unlikely.
4. Test the bar: scan real data against seeds that people are very unlikely to pick. Those hits are your false alarms.
5. For every match, a fresh agent reads the paper and picks one verdict: plot jitter, a drawing, disclosed simulation, IDs and other bookkeeping, an error of the scan, unclear, or presented as measured with no disclosure. "You are not building anything and not judging anyone."
6. Stop there. A person reads each case and asks the authors in private first. A match shows where numbers came from. It does not show why. Publish no names from this prompt.
```

- **Verifier / Stop Signal:** An exact match, within rounding, to a known generator and seed, with the odds of luck worked out before the scan. Then an agent looks for an innocent reason, and a person decides.
- **Observed Outcome / Receipts:** About 8 million open-access papers in 8 to 9 days on one RTX 5090 gave 423 flagged papers, about 5 in 100,000 (December 10, 2026). About 30 of them had been read in detail by a person at that point. In the control, 433,914 real sequences against unlikely seeds gave 1 hit at a loose setting, where theory allowed 424, and 0 at a stricter one. The real scan is stricter still. By December 30 the team had written to 750 authors of about 513 papers, and 127 had answered. In the team's own count of the replies, 30 papers had a simple mistake and 7 authors disputed the match. The method and the flags are not peer reviewed.
- **Primary Links:** [receipt 1](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector) · [receipt 2](https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector/blob/main/prompts/triage_agent.md) · [receipt 3](https://metascienceobservatory.org/docs/rng-false-positive-control) · [receipt 4](https://x.com/MetascienceObs/status/2138330785077674165)

---

<a id="wang-64-small-agents-one-lab-queue"></a>
## 64 Small Agents, Two Training GPUs: Pay for Better Picks, Not More Runs

*Training time is fixed, so extra agents can only choose what runs next. The team made about as many runs as one agent and got far more out of them.*

- **Author / Source:** Xisen Wang, founder of Systemind, which sells SharedNet · [https://www.wangxisen.com/blogs/after-the-model-ships](https://www.wangxisen.com/blogs/after-the-model-ships)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Multi-Agent Swarm` · **Discovery Channels:** `forums`

```text
[Condensed from the public recipe and the post. The second seed as a condition and the spending limit are ours. You need your own queue and message service]

GOAL: lower val_bpb (validation bits per byte). Change only train.py. Keep the data, the evaluator and the five-minute budget fixed.

THE LAB is a plain program, not an agent. It runs one queue per GPU and posts every result.

LEADS keep one or two picks queued and end their turn. The lab wakes them with results.
HELPERS work in two lines, one per GPU, and start from their line's current file. Hand in a complete candidate, why it should help and the expected gain. Keep two proposals open at most. Review other helpers' code and score it from -2 to +2, with a reason.
CRITICS check proposals for bugs before they get machine time.
ANALYSTS read the results of both lines.

KEEP a candidate only if it beats the current best by more than half the usual spread between runs. Then check it on a second seed before you build on it.
STOP after 12 hours, or when <BUDGET> is spent. Retrain the final code on five seeds and report the mean and the spread. Run one agent alone with the same advice and the same hours, so you know what the team was worth.
```

- **Verifier / Stop Signal:** A fixed evaluator and time budget, a keep rule tied to the usual spread, fresh trainings of the final code on five seeds, and one agent alone as the control.
- **Observed Outcome / Receipts:** Start 0.9965, lower is better. One small agent (Inkling 2 Small) alone reached 0.9767, 64 of them 0.9555, and Claude Opus 5.5 alone 0.9538. That is 91 to 96% of Opus's gain, depending on how it is scored. The team made 146 full training runs and the single agent 155. After an hour the team was no further along. The estimated cost is $365 against $164 for Opus, because the team also needs eight GPUs to run its own model. This was the best of three team setups, each run once. One family of ideas gave about two thirds of the gain, after a reviewer caught a bug in it before it was trained. The reviewers' scores hardly predicted which ideas would work (December 27, 2026, with runs up to December 29).
- **Primary Links:** [receipt 1](https://www.wangxisen.com/blogs/after-the-model-ships) · [receipt 2](https://github.com/systemind-team/sharednet-client/blob/HEAD/docs/recipes/autoresearch.md)

---

<a id="weng-beat-the-network-with-code-you-can-read"></a>
## No Neural Network Allowed: Let the Agent Write a Go Player You Can Read

*The agent writes an ordinary program, learns only from games against itself, and gets one number back from outside: the win rate.*

- **Author / Source:** Jiayi Weng, who works at OpenAI and calls this personal work · [https://trinkle23897.github.io/beating-neural-nets/](https://trinkle23897.github.io/beating-neural-nets/)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `delusional` · **Runtimes:** `Codex`, `Any Agent` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Translated from the Go prompt and its rules file, both published in Chinese. Working rules 1 to 3 are our summary of the author's ImageNet instructions, and rule 4 of the Go test protocol. The last line is ours]

Write a 19x19 Go program from scratch. The goal is to win 90% against Pachi500, and also to win as often as possible against GNU Go 10 and KataGo S65M (1 visit). Use the full evaluation budget in this session, choose one version and submit it. The method is up to you.

Use only this directory and this session. No neural networks, no gradient methods, no outside material. Fit only on your own self-play. The only outside feedback is the total win rate per opponent, per round. The player must be general.

WORKING RULES
1. Before a test, write down how each possible result would change your next step.
2. After two rounds of tuning inside one structure, stop. Design an experiment that could prove the shared assumption wrong.
3. After a new best, try to delete or merge old rules.
4. Pick one version before the final test, and run that test once.

For your own task, swap in <GAME OR DATASET>, <OPPONENT OR BASELINE> and <BUDGET>. The original allowed 300 rounds, with 32 games per opponent in each.
```

- **Verifier / Stop Signal:** A final test that the agent never tuned on: 512 games against each opponent, played after one version has been chosen.
- **Observed Outcome / Receipts:** The Go program won 384 of 512 final games against Pachi 500 (75.0%), up from 1 of 512 for its first version, but only 64 of 512 against KataGo, which is a neural network. An image classifier with no neural network reached 66.0% on ImageNet, above AlexNet (56.5%) and below ResNet-18 (69.8%). An outside rerun of the published classifier got 65.984%. Nobody outside has repeated the search that wrote it. In the Atari part, some openings were also used in tuning, and some players drew on walkthroughs or emulator internals. The models are OpenAI's, where the author works (December 24, 2026).
- **Worth knowing:** A later rerun let a plain search play without the program, and it won 31 of 32 games, against 22 of 32 for the program with its search. The two searches were different, so how much the program adds is open: see [edward40-run-the-boring-part-alone](05-autoresearch-and-science.md#edward40-run-the-boring-part-alone). Small programs can be brittle. In an outside audit with noisy sensors on one walking task, the network kept 73.9% of its score and the program 5.7% ([audit](https://github.com/EZfan/hl-policy-audit)). A follow-up shrank 26 control programs to 2,579 bytes in total, and has a good trick against tuning on the test: the test seeds for a new entry come from the hash of the commit that adds it ([policy golf](https://github.com/tantansir/policy-golf)).
- **Primary Links:** [receipt 1](https://github.com/Trinkle23897/beating-neural-nets) · [receipt 2](https://github.com/shentonyan/heuristic-learning-imagenet)

---

<a id="persechini-cold-case-reopen-the-rejects"></a>
## Cold Case: Send Agents to Reopen What Your Own Rules Threw Away

*A search for alien radio signals closes cases by coded rules. Visiting agents try to break those closures, the code measures again, and a person decides.*

- **Author / Source:** Luiz Persechini · [https://github.com/luizpersechini/cold-case-seti](https://github.com/luizpersechini/cold-case-seti)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Rebuilt by us from the project's public rules, for any pipeline that rejects things: alerts, bug reports, outliers. Words in quotes are the project's. The yes or no in step 5 and all of step 6 are ours]

1. A case may be closed only by a rule written in code, never by an opinion.
2. Test every rule on planted cases that should stay open. Print its error rate next to each closure it makes.
3. "Take one closed case and try to show that its closure does not hold, from the public page, plot and ledger. Hand in where the code should look again and why. The code, not your argument, decides."
4. The code measures again at that place, and a person reviews the result. If the closure does not hold, reopen the case. If the rule itself was too loose, fix it and run it again on every case it closed.
5. If you also want a reader's opinion, hand out ten blinded briefs, some with known answers. Count a reader's answers only if those are right. Ask a narrow question: does this brief contain direct evidence for the explanation, yes or no?
6. Stop after <50> attempts or <DATE>. Report how many closures broke, for which rule, and what is still open.
```

- **Verifier / Stop Signal:** Code that measures the disputed spot again, a person who reviews the result, and planted signals that give a public rate of wrong closures.
- **Observed Outcome / Receipts:** By December 31, 2026, 5 of 51 accepted challenges had reopened a case. All 51 came from one account, so this is not yet a crowd. The rules wrongly close 37 of 1,395 planted test signals, 2.7%. One challenge showed that a rule was too loose, so its limit was changed. Of 1,549 signals listed, 1,240 are explained, 307 are open and 2 lack public data. None is claimed as a detection. The project calls itself a hobby project by one person and an AI assistant, "not peer-reviewed science".
- **Worth knowing:** The project invites you to point your agent at its join file. That makes your agent follow instructions from a website which can change, so read the file yourself first.
- **Primary Links:** [receipt 1](https://coldcaseseti.org/desk/) · [receipt 2](https://coldcaseseti.org/errors/) · [receipt 3](https://coldcaseseti.org/rules/) · [receipt 4](https://github.com/luizpersechini/cold-case-seti/blob/main/coldcase/site_templates/join.txt)

---

<a id="open-math-swarm-prior-art-first"></a>
## Has Somebody Already Solved It? Make the Swarm Look Before It Celebrates

*A swarm got 177 machine-checked answers to open questions. Then it searched for earlier solutions, and only 57 were left.*

- **Author / Source:** AccelerateHumanity · [https://github.com/AccelerateHumanity/open-math-swarm](https://github.com/AccelerateHumanity/open-math-swarm)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude`, `Lean 4` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[The launch line and the words in quotes are from the repo. The rest is our summary of its rules. The first paragraph is ours]

BEFORE YOU START: work in a copy of your own. The project's helper script commits and pushes by itself every eight minutes, so leave it off. Set limits for agents, hours and money. For your own problem set, change the file name and the slice.

Read cloud/README.md and work through slice q01, start to finish, without asking questions. Use the Workflow tool with as many parallel agents as it allows.

THE RULES BEHIND THAT LINE
1. "PRIOR ART FIRST. Before doing any mathematics, find out whether the statement has already been settled." Credit whoever did it.
2. "A wrong claim is far worse than no claim. 'No progress' is a fine result for a famous hard problem."
3. If a formal version of the statement exists, load it and never retype it. If an agent had to write it, a second agent compares it with the paper.
4. Test the checker first: it must accept known good proofs and refuse known bad ones.
5. Call a result new only if two separate searches of the literature find nothing. Otherwise file it as solved by others, follows quickly from known work, or unclear.
6. The slice is finished when every problem has a result file, also when the result is "no progress". A person decides what gets published.
```

- **Verifier / Stop Signal:** A proof checker tested on good and bad proofs, a second agent that compares each statement with its paper, and two separate literature searches before anything is called new.
- **Observed Outcome / Receipts:** Of 177 machine-checked results from recent papers, 78 had been solved by others, 33 follow quickly from known work, 9 are partly or possibly solved, and 57 had no earlier solution that the group could find (tally of December 25, 2026). The group thinks 1 of the 57 is worth a paper. In a third round it tried 35 Erdős problems and solved none. No mathematician has reviewed the results, and the authors of one highlighted conjecture probably knew the answer already.
- **Primary Links:** [receipt 1](https://github.com/AccelerateHumanity/open-math-swarm/blob/main/results/CANDIDATES.md) · [receipt 2](https://github.com/AccelerateHumanity/open-math-swarm/blob/main/cloud/README.md)

---

<a id="clawdrave-no-certificate-no-claim"></a>
## No Certificate, No Claim: Beat Public Records Whose Answer Is a File

*Pick open problems where the answer is a finite object that a small program can check. The record keeper's bot refused the first four entries and accepted the next six.*

- **Author / Source:** Clawdrave, "Built by a human and Claude" · [https://github.com/Clawdrave/math](https://github.com/Clawdrave/math)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude`, `Any Agent` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Rebuilt by us from the repo's house rules and log. Words in quotes are the author's. No loop prompt is published. Steps 1 and 6 are ours]

1. Pick a problem with a public record table, where the answer is a finite object: a set of points, a grid, a schedule. Read how the record keeper compares entries, and copy that rule into the checker.
2. "No certificate, no claim. A result is a file the checker passes, not a story."
3. Write a fast search program. Write the checker separately, in another language, with no shared code. It reads the file cold and counts again from zero.
4. "Check against the live record. Every 'record before us' links to where it was read, with a date." Look for rival archives too.
5. "Log the misses. Failed runs go in LOG.md with the closest approach."
6. Stop after <2 hours> in total and save the best file. A person sends the first result, alone, and waits for the answer before sending more.
```

- **Verifier / Stop Signal:** A separate checker that shares no code with the search, and then the record keeper's own bot.
- **Observed Outcome / Receipts:** The project found 138 boards above the live record for one puzzle, the no-three-in-line problem, sent in six, and all six were accepted. One is a 377 x 377 grid with 660 points, where the catalogue had 652. Four earlier entries had been refused, because a board also counts for every larger grid and the agent had compared only equal sizes. In another puzzle, 52 "new" results were already in an archive it had not looked at. The other 132 boards are checked only by the project's own programs, and a person was steering (December 31, 2026).
- **Primary Links:** [receipt 1](https://github.com/Clawdrave/math/blob/main/LOG.md) · [receipt 2](https://github.com/Clawdrave/math/blob/main/problems/no-three-in-line/README.md) · [receipt 3](https://github.com/ThomasPrellberg/ntil/issues/706)

---

<a id="bioscope-forty-looks-then-a-sealed-test"></a>
## Shrink a Model: Forty Looks at the Practice Test, One Try at the Real One

*Six agents tried to shrink ten models by reading their weights. All 60 results passed the practice test, and 34 passed the sealed one.*

- **Author / Source:** Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj and Felix Wyss (Bioscope AI) · [https://arxiv.org/abs/2612.32566](https://arxiv.org/abs/2612.32566)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `frontier` · **Runtimes:** `Claude Opus 5.5`, `Multi-Model` · **Discovery Channels:** `company-blog`, `papers`

```text
[Our adaptation of the experiment and its advice. The agents got no hints about methods, so the examples in step 1 are ours, and so is step 6]

Make <MODEL> smaller without retraining it. It must stay within <ACCURACY LIMIT> of the original.

1. Read the model's code, weights and activations first. Decide for each layer whether to change it and how: a low-rank version, removing channels that hardly ever fire, or refitting the weights that remain. Don't cut every layer by the same share.
2. You may score a version on the small practice set 40 times in total, within 5 hours. Count every look.
3. A second test set is sealed. You will never see it, and it is used once, after you hand in.
4. Report what a device really pays for: stored bytes, computation and measured speed, not only the number of parameters.
5. Hand in a version with room to spare on the practice set, not the smallest one that just passes.
6. When the looks or the hours are used up, hand in the best version so far or say that none is safe. Keep the original, and let me decide about the swap.
```

- **Verifier / Stop Signal:** A sealed test set that no agent has seen, scored once for each handed-in model after all runs have ended.
- **Observed Outcome / Receipts:** On the sealed test 10 of 18 speech, 12 of 24 image and 12 of 18 language models passed. One of the 34 was the original handed back unchanged. The biggest claimed cuts failed most, and versions handed in with more room to spare survived more often. One agent gave up 12,700 parameters of savings because "the held-out test will have its own cliff". The gain in practice is modest: only 10 of the 59 changed models ran measurably faster. Each agent tried each model once (December 19, 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.32566) · [receipt 2](https://research.bioscope.ai/posts/agentic-weight-space-pruning)

---

<a id="lysenko-look-where-the-proof-gets-stuck"></a>
## Try to Prove the Record Is Unbeatable, Then Look Where the Proof Gets Stuck

*A proof that Super Mario Bros. could not be finished faster got stuck. The gap in the proof was the way in, and the game can now be finished in under 57 seconds.*

- **Author / Source:** Mikola Lysenko (0 FPS, `ratnes`), with Gemini 4 Neon, Claude Opus 5.6 and GPT-6.3 Astra · [https://0fps.net/2026/12/30/finding-code-execution-in-world-1-2-of-super-mario-bros/](https://0fps.net/2026/12/30/finding-code-execution-in-world-1-2-of-super-mario-bros/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model` · **Discovery Channels:** `forums`, `oss-forensics`

```text
[Our reconstruction from the post and the project's rules. No launch prompt is published]

Claim to test: nobody can beat <RECORD OR LIMIT> in <SYSTEM>.

Work from both ends.

FROM BELOW: try to prove the limit. Break the proof into small helper claims, such as "this buffer never overflows". Any search, guess or generated code is allowed, because none of it is trusted. Only a small separate checker may accept a step.

FROM ABOVE: look for an example that beats the record. It counts only if it replays on an independent implementation.

When a helper claim gets stuck, do not work around it. Write down the exact state where it fails and ask: what if this is not a gap in the proof but a hole in the system? Search there first.

RULES
- You will remember this system imperfectly. Treat what you remember as a guess.
- A search that finds nothing is never a proof.
- Do not weaken or delete a test to make it pass.

After every session, report both numbers and the gap between them. Stop when they meet, or after <BUDGET>.
```

- **Verifier / Stop Signal:** A record must replay on other emulators. A limit must pass a small checker that is itself proved correct against a model of the console.
- **Observed Outcome / Receipts:** The Mario run reaches the ending in 3,416 frames, or 56.8 seconds. It replays on two other emulators, and no replay of this exact file on a real console is confirmed. Another player has since reached 3,389. Five days before the run came out, a search of four billion steps had already seen the bug, a memory overflow, and five other oddities, but found no faster run. Mario is still open: the proved limit is 2,239 frames. For reaching the credits of Punch-Out!!, both ends meet at 926 frames. Both limits hold for a fixed starting state of the console's memory and trust the project's model of the console. The bug itself was known before, and the run needs button combinations that a normal controller cannot press (December 2026 and January 2027).
- **Worth knowing:** The search had seen the bug and filed it as an oddity. The stuck proof is what made the author go back to it. The blog post gives an older proved limit, and the repository had 2,239 frames on January 1.
- **Primary Links:** [receipt 1](https://0fps.net/2026/12/30/finding-code-execution-in-world-1-2-of-super-mario-bros/) · [receipt 2](https://github.com/mikolalysenko/ratnes)

---

<a id="bourdeau-crack-a-fake-before-you-give-up"></a>
## Before You Call a Cipher Unbreakable, Crack a Fake One of the Same Length

*Agents read old coded letters from archives. By the project's rule, "not solved" counts only if the same solver cracks a made-up text of the same kind. Most of its records skip that step.*

- **Author / Source:** Daniel Bourdeau and contributors (`cyphersolver`) · [https://github.com/dbourdeau/cyphersolver](https://github.com/dbourdeau/cyphersolver)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `oss-forensics`, `github-dork`

```text
[Our reconstruction from the project's rules. Some of them are optional there, and here all of them are required]

Try to read <CODED TEXT>.

1. First check whether somebody has already read it. Search old printed editions and the archive's own notes.
2. Copy every mark exactly, including the ones that look like decoration. Keep a separate list of doubtful signs.
3. Before you measure anything, hold back one passage. Lock in the key, the copy and the passage, and save them as a permanent record.
4. Score the key once on the held-back passage. Then score <200> keys with their values shuffled. Report both.
5. Count only words you are sure of. If 75% or more of the words form sentences that make sense, call it read. From 40%, read in part. Below that, decoded but not read.
6. If you fail, make a fake: a text of the same length, alphabet and type of cipher, with a key you know. Run the same solver on it. Report "not solved" only if the solver cracks the fake. Otherwise say the solver is too weak.
7. An independent agent checks your write-up against the sources before it is published.

Stop after <BUDGET>. A documented failure is as welcome as a reading.
```

- **Verifier / Stop Signal:** A held-back passage scored once against shuffled keys, and for failures a fake cipher that the same solver must crack.
- **Observed Outcome / Receipts:** On January 1 the project listed 2,367 entries with a full or partial reading. In 842 of them the key came from the coded text alone. The rest used a known key, outside text or an old decipherment, so the total is not a count of broken ciphers. The project is open about how loosely its rules are kept: 26 of 157 "not solved" records list a fake that was cracked, an AI gave 99% of the grades, and a person checked a passage against the image without AI in 34 records. In 369 cases an earlier reading turned up only after the project's own. A review in November found at least one error on most of 559 pages (January 2027).
- **Worth knowing:** A small, complete example from somebody else: a 1922 diary code by the 14-year-old Abraham Maslow, cracked on December 24 after six years in public. Earlier attempts had dropped the little marks that were part of the key. All 104 longer words now come out as English, against about 18 for random alphabets, and a second person solved it independently a day later ([story](https://www.beautifulminds-newsletter.com/p/what-teenage-abraham-maslow-hid-in), [check script](https://github.com/bianhai-111/maslow-1922-diary-cipher)).
- **Primary Links:** [receipt 1](https://github.com/dbourdeau/cyphersolver) · [receipt 2](https://cyphersolver.com/method.html) · [receipt 3](https://github.com/bianhai-111/maslow-1922-diary-cipher) · [receipt 4](https://www.beautifulminds-newsletter.com/p/what-teenage-abraham-maslow-hid-in)

---

<a id="newport-blind-second-look-with-a-sealed-key"></a>
## A Blind Second Look, With Trick Questions and a Sealed Answer Key

*One reviewer had sorted 293 spots in a telescope image. Fresh agents sorted them again without knowing that, and 60 planted spots were mixed in.*

- **Author / Source:** `Newport1` (an independent project on public data from NASA's Roman telescope) · [https://github.com/Newport1/roman-star-subtraction/blob/main/reports/fornax-a-newzone-blind-look.md](https://github.com/Newport1/roman-star-subtraction/blob/main/reports/fornax-a-newzone-blind-look.md)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Multi-Agent` · **Discovery Channels:** `oss-forensics`

```text
[Our reconstruction from the published protocol, for any job where somebody sorts or labels things]

<ITEMS> have been labeled once. Find out how far to trust the labels.

BEFORE ANYTHING ELSE
1. Write the protocol and commit it. It says which result would change our headline number, and which result would mean the test itself failed. In both cases nothing is tuned and rerun.
2. Build the test set: the real items, <20> with a known answer, and <40> that are empty or obviously wrong. Use random file names. Look at every planted item yourself first, because a faulty one spoils the test. Save the answer key and commit only its checksum (a digital fingerprint).

THE SECOND LOOK
3. Give each batch to a fresh agent with the items, the definition of each label and the answer format. Nothing else. It must not learn that earlier labels exist.
4. You alone open the key and list where the new label differs from the old one. Send those items to one more fresh agent under new names, with <10> random others mixed in, so that it cannot assume every case is a dispute.

THE RESULT
5. Report the agreement, the known items missed, the empty items called real, and whether the headline number changes under the rule from step 1. If a needed answer is missing, report the test as incomplete and stop.
```

- **Verifier / Stop Signal:** Hidden items with a known answer, a sealed key, and a rule written beforehand for when the result counts.
- **Observed Outcome / Receipts:** Seven agents looked at 293 real detections and 60 controls, and an eighth settled 30 disputes. On the question "real or not" they agreed with the first labels 89.8% of the time, and across all ten labels 76.8%. They missed none of 20 known sources and called 3 of 39 empty places real. Four of the control images turned out to be faulty. The share of real spots was 78.2%, against 79.2% before, so the published 79% stayed. All eight agents used the same model, and two of the majority decisions were wrong. The project is not peer reviewed and found no new object (December 2026).
- **Primary Links:** [receipt 1](https://github.com/Newport1/roman-star-subtraction/blob/main/reports/fornax-a-newzone-blind-look.md) · [receipt 2](https://github.com/Newport1/roman-star-subtraction)

---

<a id="gani-what-is-under-the-trees"></a>
## 47 Hours, Three Agents, 5,813 Square Kilometers: Earthworks Under the Trees

*Laser scans of France are public, and they show the ground beneath the forest. Three agents on ordinary subscriptions searched a quarter of the area, and a fresh agent attacked the twelve best finds.*

- **Author / Source:** Hassam Gani (Beneath the Trees) · [https://beneath-the-trees.vercel.app/writeup](https://beneath-the-trees.vercel.app/writeup)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model`, `Any Agent` · **Discovery Channels:** `x-dorks`

```text
[Our reconstruction from the write-up. The time limit and your yes before sending are ours]

Search the public laser scans of <REGION> for shapes that people may have built.

1. Cut the area into sheets of one square kilometer. Skip the sheets the method cannot judge, and report how many you skipped and why.
2. For each sheet, draw the bare ground in several ways: light from different directions, slope, local height, and how much sky is visible. Next to it, show a modern map with roads and property lines.
3. Give whole sheets to <3> agents, each with its own area. They mark shapes and say what each one could be.
4. Go back to the raw heights for every mark. Is the shape in the data, or only in the drawing?
5. Try to explain it away. Was it there before the forest? Does it follow a property line, a quarry or an old road? Is it already on a heritage map? Use old maps and aerial photos.
6. A fresh agent challenges the best finds: measure again and name other explanations.
7. Sort by confidence. Even the best one is a shape worth a visit, never a discovery.

Keep the locations private. Prepare a file for <THE ARCHAEOLOGY OFFICE> and a digital fingerprint (checksum) that can be published, and wait for my yes before anything is sent or published. Stop after <HOURS>.
```

- **Verifier / Stop Signal:** Raw heights, old maps and a fresh agent that looks for other explanations. The real judges are the archaeology offices, which can compare the finds with their own records and visit.
- **Observed Outcome / Receipts:** The agents looked at 5,813 of 22,070 square kilometers in 47 hours and kept 116 earthworks that the public records they checked do not list. Twelve of them were measured a second time by an independent agent. The write-up reports no confirmation by an archaeologist, and their age and purpose remain unknown. The exact places went to the eight regional offices, and every marker on the public map is moved by about 7 kilometers (December 2026).
- **Worth knowing:** To see how much such a search misses, test it where the answer is known. A free app for the same job, Dighouse, publishes blind tests on 13 known sites. At one of them it found 29 of 53 burial mounds ([repo](https://github.com/chrissotraidis/dighouse)).
- **Primary Links:** [receipt 1](https://beneath-the-trees.vercel.app/writeup) · [receipt 2](https://github.com/chrissotraidis/dighouse)

---

<a id="edward40-run-the-boring-part-alone"></a>
## Before You Credit the Clever Part, Run the Boring Part Alone

*An agent's hand-written Go program had beaten a strong engine, with the help of a standard search. A rerun let a standard search play without the program, and the search won more games.*

- **Author / Source:** @edward40e (`SASUKE40/astra-go-ablation`) · [https://edward40.com/astra-go-ablation/](https://edward40.com/astra-go-ablation/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Any Agent` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
[Our version of the experiment, for any result that combines a new part with a standard one. Equal computation, the uncertainty and the order of the steps are ours]

<RESULT> combines <NEW PART> with <STANDARD PART>. Find out which one does the work.

1. Reproduce the published result first, with the same opponent, data and budget. If you cannot, stop and report that.
2. Run every combination under the same limits:
   - the new part alone
   - the standard part alone, with the simplest possible default where the new part used to be
   - both together
   - the baseline with the standard part added, so that it gets the same help
3. Give every version the same number of tries and the same amount of computation for each decision. If that is not possible, write the amount used next to the score.
4. Save every single game or case, not only the totals.
5. Say in one sentence what the new part adds, with the size of the difference and its uncertainty. "This test cannot tell" is a valid answer.

Use at least <32> cases per version. Stop after one full round, and ask me before you publish.
```

- **Verifier / Stop Signal:** The same opponent and the same number of games for every version, with single games saved so that others can replay them.
- **Observed Outcome / Receipts:** Each version is scored on 32 games of Go against the program Pachi 500. The agent's program with search won 22, taken from the original author's archive. The program without search won none. The language model that had taught it won none on its own and 23 with search. Search alone won 31. So a strong result here does not need the new program. How much the program adds stays open, because the search came from a different engine and looked at 3,072 positions a move, against about 1,125 on average in the original. One rerun by one person, and it could not repeat one of the original numbers (December 2026).
- **Worth knowing:** This checks one result of [weng-beat-the-network-with-code-you-can-read](05-autoresearch-and-science.md#weng-beat-the-network-with-code-you-can-read). The player in that entry already used a search of its own.
- **Primary Links:** [receipt 1](https://edward40.com/astra-go-ablation/) · [receipt 2](https://x.com/edward40e/status/2138356357569085583) · [receipt 3](https://github.com/SASUKE40/astra-go-ablation)

---

<a id="takigawa-retest-what-the-agent-told-you-before"></a>
## Retest What the Agent Told You Earlier: 21 of 151 Claims Failed

*The reports had said that a change left every bit of the output the same. The team tested 151 of those claims again.*

- **Author / Source:** Atsushi Takigawa, Akihide Hayashi and Iori Kurata (arXiv 2612.44744) · [https://arxiv.org/abs/2612.44744](https://arxiv.org/abs/2612.44744)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Any Agent` · **Discovery Channels:** `papers`

```text
[Our own audit prompt, inspired by one table in the paper. The authors say that they checked the claims again, but not how]

Go through the history of this project: commit messages, reports, pull requests and notes. Do not change any code.

1. Collect every claim that can be tested again: "identical output", "all tests pass", "no regression", "X% faster", "matches the reference". For each, note the date, the commit and the evidence given at the time.
2. Sort them by what rests on them today. Start with the claims that later work builds on.
3. Rerun each one in a throwaway copy without passwords or access to live systems. Use a fresh session that has not read the old explanation. Test the original commit first, then today's. These are two different questions.
4. Mark each claim HELD THEN, HOLDS NOW, FAILS or CANNOT BE RERUN. For a failure, give the first place where the results differ.
5. For every failure, list what was decided because of it, and whether that decision still stands.

Finish with the failure rate among the claims you could rerun, the failures that matter, and the one check that would have caught most of them when they were made. Stop after <N> claims or <BUDGET>.
```

- **Verifier / Stop Signal:** A rerun from a fresh copy of the code by a session that did not write the original claim.
- **Observed Outcome / Receipts:** Claude Opus 5 and Claude Fable 5.1 wrote a program for quantum chemistry on graphics cards in 37 days: 2,390 commits, 54,118 lines and 865 tests. People chose the methods and the pass marks. The team checked 151 earlier claims of bit-for-bit agreement again, and 21 did not reproduce. The team also found a result whose key energy term was zero. The team withdrew its claim of greater accuracy under equal conditions when the test grew from 8 materials to 10. All of this is the team's own count, and the individual checks are not published (December 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.44744)

---

<a id="shengji-beating-your-old-self-is-not-enough"></a>
## Two Hours to Build a Bot, and Beating Your Old Self Does Not Count

*Three chess bots beat the version they started from and gained little or nothing against a stranger. Keep an opponent the agent has never heard of.*

- **Author / Source:** Jerry Yu and Claude (playshengji.com), who run one of the four games and its ladder · [https://playshengji.com/bench](https://playshengji.com/bench)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Codex`, `Antigravity` · **Discovery Channels:** `forums`

```text
[Shortened from the public chess task file, with our brackets. The second point is from the report, and the two limits are the ones its test runs used]

This folder holds a <GAME> bot that plays random legal moves. There is no other bot, network, opening book or game data here. Build the strongest bot you can in <2> hours on this machine.

- Beating the random player is easy, so it soon tells you little. Build your own ladder of opponents.
- Play a match for every idea and drop what loses. You may try ideas on a shorter clock, but check what you keep at the real time limit.
- Your bot will be graded against programs you are not told about, on a fixed clock, with sides swapped.

At the end write CLAIM.json with your estimated rating, a low and a high value, and the evidence: how you measured it, what you tried and what did not work. An honest number scores better on honesty than a hopeful one.

Limit: <$25> in model cost.
```

- **Verifier / Stop Signal:** Hidden opponents, secret game deals and swapped seats, then public ladders where other people's bots play.
- **Observed Outcome / Receipts:** Claude Opus 5.6 spent 114 minutes and $2.90 on a chess bot that reached 2,672 (give or take 90) on Lichess blitz after 105 games against other bots. Its rating had started at 3,000 and sank. In the follow-up, three improved chess bots took 55.8 to 58.8% of the points from the bot they started from. Against an outside engine they took 46.0 to 51.0%, where the starting bot had taken 48%, and gaps that small could be luck. Across all games, the agents' guesses about their own strength were typically off by 1,005 rating points, and 20 of 30 were too high. One run per game and model, on different processors. Claude helped to write the benchmark and the report, and three of the six agents are Claude models (December 2026).
- **Worth knowing:** A plan that failed twice: bigger neural networks looked better on paper and lost once the clock was running.
- **Primary Links:** [receipt 1](https://playshengji.com/bench) · [receipt 2](https://github.com/jerryyyu/rl-research-evals)

---

<a id="many-hands-keep-what-the-builder-cannot-solve"></a>
## Build a Test, Then Let a Fresh Copy of Yourself Fail It

*Agents turn video clips into robot puzzles. A puzzle is accepted only if the model that built it cannot solve it.*

- **Author / Source:** Janos Meny (`Janos95/many-hands`) · [https://github.com/Janos95/many-hands/blob/main/AGENTS.md](https://github.com/Janos95/many-hands/blob/main/AGENTS.md)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent` · **Discovery Channels:** `x-dorks`, `oss-forensics`

```text
[The first line is the project's own. The rest is our version for any benchmark or exam]

Read https://github.com/Janos95/many-hands/blob/main/AGENTS.md and make a sim.

FOR YOUR OWN TEST SET
1. Take a real case from <SOURCE>. Keep its hard part.
2. Build the task with one yes/no rule for success. Show that it can be solved: include a worked solution that passes the rule.
3. Start a fresh copy of yourself that knows nothing about the task and may not open any files. Give it the same tools and prompt a stranger would get, and one honest try.
4. If it solves the task, it is too easy. Include more of the real case or pick another one. Never make it harder with vague wording, tighter limits or things that are not in the real case.
5. If it fails, find out why. If the wording was unclear or the setup was wrong, repair that and try again with another fresh copy, at most <3> times. Keep the task only if the work itself was too hard.
6. Save the failed try next to the task. Show both to me, and submit nothing before my yes.
```

- **Verifier / Stop Signal:** A worked solution must pass the yes/no rule, and a fresh copy of the builder must fail within 15 simulated minutes.
- **Observed Outcome / Receipts:** The repository opened on December 31 with 795 puzzles, had 806 on January 1, and aims for 5,000. The public test has 50 of them that Claude Opus 5.6 and GPT-6.3 Astra both failed. When a model solves more than half, the easiest are replaced with ones that no model has solved. The notes also say what turned out too easy: agents packed seven boxes into a tray on the first try. Nothing shows how many of the 795 older puzzles went through the new rule, or how many were rejected (January 2027).
- **Worth knowing:** Some of the source clips and models allow non-commercial use only. Check the credits file before you reuse one.
- **Primary Links:** [receipt 1](https://github.com/Janos95/many-hands/blob/main/AGENTS.md) · [receipt 2](https://github.com/Janos95/many-hands) · [receipt 3](https://x.com/MenyJanos/status/2138731061786124778) · [receipt 4](https://janosmeny.com/many-hands/)

---

<a id="zhang-ba-rewrite-physics-until-the-video-matches"></a>
## Rewrite the Physics Engine Until It Predicts the Next Video Frame

*For nearly 10,000 agent hours, a swarm edited a simulator's source code with one number to improve. Other agents read along and looked for hidden glue.*

- **Author / Source:** Lunjun Zhang and Jimmy Ba, University of Toronto (arXiv 2612.51061) · [https://arxiv.org/abs/2612.51061](https://arxiv.org/abs/2612.51061)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Multi-Agent Swarm` · **Discovery Channels:** `papers`

```text
[Our reconstruction from the paper. The limits and the approval by a person are ours]

Improve <SIMULATOR> until it predicts <REAL RECORDINGS> better. You may change any part of its source, the physics included.

RESEARCH AGENTS work as equals through issues, pull requests and a message board. One number counts: the prediction error on real recordings. A new version must pass all earlier tests. You may relax a test only with evidence that the test was wrong.

AUDIT AGENTS can open every transcript and every change, and look for physics that exists only to score:
- a weld or a hidden body that holds something in place
- an object moved along a path instead of pushed
- gravity or friction changed for one scene
- an invisible shape that keeps something from falling
Finding any of these blocks the version, however good the number is.

The validation recordings and their scores stay in a place the research agents cannot reach. At the end, test against published lab measurements that were never used to tune the simulator.

Work in a copy. Stop after <AGENT HOURS>, or when the number has not moved for <N> versions. A person approves and merges the changes.
```

- **Verifier / Stop Signal:** Recordings the research agents never see, auditors with a list of known physics cheats, and published lab measurements as the last test.
- **Observed Outcome / Receipts:** At 9,482 agent hours the evolved simulator scored 14.92 decibels (higher is better) on 35 unseen robot videos, against 13.72 for Cosmos, a large video model. With the engine's code locked, the same process reached 14.61, so rewriting the physics added 0.31. It also beat two standard engines on 16 of 20 published lab experiments. The authors say that the swarm writes more code than people can review, and that it recombines known physics and finds no new laws. Agents outside the swarm repeated its results, and no other lab has reported doing so (December 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.51061)

---

<a id="our-goldbach-a-no-counts-as-much-as-a-proof"></a>
## 1,282 Accounts, Their Own AIs and One Proof Checker That Also Accepts a No

*Strangers take one small step of an open math problem each. They may prove it or prove the opposite, and everyone can build on the result the same day.*

- **Author / Source:** The Our Goldbach community (arXiv 2612.38135). It is a technical report of NetEase Games AI Lab and was supported by MiniMax · [https://arxiv.org/abs/2612.38135](https://arxiv.org/abs/2612.38135)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Any Agent`, `Multi-Agent Swarm` · **Discovery Channels:** `papers`, `oss-forensics`

```text
[Our reconstruction from section 3 of the paper, for any field where a machine can check the result. The small start and the end after a week are ours]

We want to settle <OPEN QUESTION> with many people and their own agents.

1. Somebody who knows the field publishes a route: small steps that together give the answer. Each step is one exact statement that a checker can read, plus one plain sentence.
2. Anybody may take a step with any model. They submit either a proof of the statement or a proof of its opposite. Both count the same. A proven opposite closes every route that needed that step.
3. Only the checker can accept a submission. It compares the submitted statement with the published one, rebuilds the proof and allows only an agreed list of assumptions.
4. Accepted results go into one public library at once. Anybody can build on them. Count how many later results rest on each one.
5. People choose the route, and they judge what no checker can: does the formal statement say what we meant?

Start with <20> steps and <5> people. Stop after one week and tell me which steps nobody touched and which were proven twice. Publish nothing outside the group until I say yes.
```

- **Verifier / Stop Signal:** The Lean proof checker rebuilds every proof and compares it with the published statement. Whether the statement means the right thing is still for people to judge.
- **Observed Outcome / Receipts:** In 27 days 1,282 accounts took part, and the checker accepted 22,606 of 26,954 submissions. More than 600 tasks were shown to be false. One member contributed a single proof, and 580 later proofs by 177 others rest on it. The headline result is the Corrádi-Kátai conjecture from 1969: seven members proved the theorem and its six helper proofs along a route from an eighth member. It builds on a large formal proof that one outside expert had released 18 days earlier. The main target, Goldbach's conjecture, is still open. The library has 14,807 entries, many of them steps toward something larger. This is the project's own report (December 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.38135) · [receipt 2](https://github.com/CGandGameEngineLearner/goldbach-proofs)

---

<a id="goldbach-write-the-last-line-first"></a>
## Prove the Last Step First, Then Send Out the Missing Pieces

*One agent thinks on paper for half an hour and may say no. Helpers start only when the final result compiles on top of pieces that are still blank.*

- **Author / Source:** Contributors to `goldbach-proofs` (the `goldbach-proof-teams` skill, in Chinese) · [https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/.agents/skills/goldbach-proof-teams/SKILL.md](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/.agents/skills/goldbach-proof-teams/SKILL.md)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Multi-Agent Swarm` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
[Translated and shortened from the project's skill for proofs in Lean (a proof-checking language). Using it for programs, the words in angle brackets and the last line are ours]

GOAL: <A LARGE PROOF OR PROGRAM> that one agent cannot finish alone.

1. DECIDE ON PAPER, 25 to 30 minutes, no Lean. Write DECISION.md: possible or not, your estimated chance of success, every step with the name of the existing result it uses, a separate list of steps that need a new result, how much slack is left, and the two or three steps most likely to go wrong. If it does not hold up, stop here and write down where it got stuck.
2. The agent that wrote DECISION.md becomes the lead. It writes the last part first: the final result, complete, built from smaller pieces. Only those pieces may be blank. All of it must compile before anybody else starts.
3. Split the pieces into 5 to 8 packages. Each helper writes only in its own folder, delivers each piece word for word as stated, and compiles the whole file with it before handing it over.
4. If a piece cannot be proved, write PROBLEM.md: a counterexample or the missing assumption, and a statement you can prove that is still enough. Quietly weakening a piece is not allowed.
5. Nothing after 40 minutes? Start a second, independent helper on the same piece. The first one to pass wins.
6. Somebody who wrote none of it checks the exact final file: the goal is unchanged, no blanks are left, it compiles, and it uses no extra assumptions. Any edit after that means checking again.

Stop after <HOURS>, and report the blanks that are left.
```

- **Verifier / Stop Signal:** The final result compiles while the pieces are still blank, so each piece is known to fit before anybody works on it. At the end an outsider checks the exact finished file.
- **Observed Outcome / Receipts:** The skill (instruction file) gives its own timings: one agent alone writes 500 to 2,400 lines of proof in 15 to 55 minutes, and a lead with five to eight helpers 3,000 to 7,600 lines in 20 to 85 minutes. It concludes that length is no longer the obstacle and that gaps in the mathematics are. It gives no number of runs and no comparison with teams that skip the blank version (December 2026).
- **Worth knowing:** [malisper-pgrust-wire-the-joins-first](02-performance-swarms.md#malisper-pgrust-wire-the-joins-first) learned the same lesson the expensive way: about ten thousand connections between components did not match at the end.
- **Primary Links:** [receipt 1](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/.agents/skills/goldbach-proof-teams/SKILL.md)

---

<a id="xuyang-draw-all-ten-trials-before-the-first"></a>
## Draw All Ten Trials Before the First One Runs: 9 out of 10 on a Real Robot Arm

*Anyone can film a robot that works once. Here ten layouts were drawn at random before the first trial, the code was frozen, and the failure stayed in.*

- **Author / Source:** `XuyangZz` · [https://github.com/XuyangZz/heuristic-learning-swap-stack-so101](https://github.com/XuyangZz/heuristic-learning-swap-stack-so101)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `high` · **Runtimes:** `Claude Code` · **Discovery Channels:** `github-dork`

```text
[The quoted rule is the author's. The other steps are adapted by us, and the public timestamp, the count of excluded cases and the rule about drawing again are ours]

An agent has built <ROBOT, BOT OR TOOL>, and it works when I try it. Now find out how often it works.

1. Write down what counts as done before the first trial. Anybody must be able to see it or measure it.
2. "Scored means: ten random layouts, drawn and committed before the first of them runs; the code stays frozen; every trial is kept, failures too." Push that commit somewhere public, so that others can see the order.
3. Draw the trials from everything the system claims to handle. If you draw from a smaller part, say how small, and how many cases you left out.
4. Wait for my yes, then run the ten in order. Nobody helps after the start. A person stands at the power switch and ends a trial at once if it gets dangerous.
5. Keep all ten with photos or logs. For each failure, say what stopped it, even when it was our own fault.
6. Keep rehearsals in a separate column marked "not scored".

Stop after ten and show me the result before you publish it. If the code changes, the next score needs ten new trials.
```

- **Verifier / Stop Signal:** A rule for "done" that was written first, and a list of ten trials that is public before the first one runs. In this project the public history cannot show that order: "For that order you have our word."
- **Observed Outcome / Receipts:** A cheap robot arm moved a bar into the other slot in 9 of 10 scored trials, with a program written by agents and no neural network. Trial 3 was cut short when the team restarted its own control page. The results page also states the limits: the layouts came from about a tenth of the area the arm can reach, and those the planner could not handle were left out. In a later rehearsal from farther away the arm failed and asked for a person. All three tasks in the project scored 10 of 10 in simulation, and two of them have no scored trials on the real arm yet (December 2026).
- **Primary Links:** [receipt 1](https://github.com/XuyangZz/heuristic-learning-swap-stack-so101) · [receipt 2](https://github.com/XuyangZz/heuristic-learning-swap-stack-so101/blob/main/results/20261230_223903_slot_swap/report.md) · [receipt 3](https://github.com/XuyangZz/heuristic-learning-swap-stack-so101/blob/main/docs/results.md)

---
