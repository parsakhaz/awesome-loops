# Anatomy of an Effective AI Loop

> *"I don't prompt Claude anymore. I have loops that are running. They're the ones that are prompting Claude… My job is to write loops."* - **Boris Cherny**, creator of Claude Code, [in an interview published June 2, 2026](https://www.youtube.com/watch?v=RkQQ7WEor7w)
>
> *"How prompt engineering has changed: February: You are a professional engineer... June: `/goal` Please read xx.md... December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **@Fei2411**

[← Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## The 7 Canonical Loop Architectures

### 1. The Nested Loop (`/loop` → `/goal` → `/skill`)
```text
/loop 30m /goal all PR review comments resolved via /review, stop after 10 turns
```
- **Outer layer (`/loop` or `/schedule`)**: Cadence or event trigger. Give it an end too: the 10 turns above are for one `/goal`.
- **Middle layer (`/goal`)**: Verifiable exit condition evaluated by a separate checker, so the agent does not decide alone when it is done.
- **Inner layer (`/skill`)**: Reusable domain craft and guardrails.

### 2. The Benchmark-First Optimization Swarm (NBR / Neon Pattern)
1. **Build the scoreboard first** (wire bytes, p95 latency, binary size, allocations).
2. **Fan out specialized auditors** across orthogonal layers in isolated git worktrees. Try one agent first: for one exact score, [tests disagree](one-agent-or-many.md) on whether a team wins.
3. **Tag every PR with a campaign prefix** (e.g. `[NBR]`) and attach before/after measurements.
4. **Don't interrupt mid-run**: unrelated mid-flight steers cause premature stopping.

### 3. The Karpathy Autoresearch Loop (Keep-or-Revert)
```text
lock evaluator (read-only) → mutate 1 hypothesis → run fixed budget → keep iff metric improves (+ simplicity criterion) → revert otherwise → log to results.tsv → repeat
```
Works anywhere you have a **single hard-to-game numeric metric** and a fast test cycle: ML `val_bpb`, Shopify Liquid allocations, GPU kernels, SQL query plans, bundle KB, game decompilation SHA-256, or out-of-sample Sharpe ratio.

> **Measure the noise before you trust a keep.** Of 18 deployed loops of this kind surveyed in December 2026, [16 kept a change after a single run](https://arxiv.org/abs/2612.36359). In a replay of 480 real training runs, that rule [kept 45.8% of changes that do nothing](https://arxiv.org/abs/2612.15967).
> 1. Run the unchanged baseline at least ten times. Write down how much the score moves on its own.
> 2. Keep a change only if it beats the best by more than that. Choose the number of runs in advance, and do not peek.
> 3. When the loop stops, score the winner again on data the loop never saw, and report that number as the result.
>
> An exact target, such as a matching checksum, has no noise. There the risk is an agent that changes the target. See [Green, Then What?](green-then-what.md).

**Two contest entries show why.** On fresh data the order can turn: one entrant's version with the smaller public error (6.404 against 6.874) had the larger hidden error (8.509 against 8.163, [ROGII on Kaggle](https://andlukyane.com/blog/rogii-geosteering-kaggle)). And test on tasks the agent solves only sometimes. [Another entrant](https://dev.to/notclyv/same-agent-byte-identical-two-different-scores-what-a-kaggle-silver-medal-taught-me-about-4759) had 20 test tasks. For six versions the same 5 passed and the same 14 failed, some probably because the test setup was broken.

**Do not trust one ask of an AI judge.** In [one small test](https://arxiv.org/abs/2606.13685) of two small OpenAI models, a single pick differed from the majority of 50 asks 13.6% of the time. Three asks matched that majority about 90% of the time. Hard questions needed 15 for that, and versions late in a loop are often close.

Our rule, not tested as a whole:

1. Show both versions in a fresh chat. Ask up to three times and swap the order.
2. Keep the new one only if it wins all three. Stop at the first no or tie.
3. Keep every version. At the end, a person compares first, middle and last.

Limit: steady is not right. In [a loop that copied tables](https://arxiv.org/abs/2607.13347), no tested rule for the judge's score beat the first try on both test sets.

### 4. The Ralph Loop (Fresh Context, Filesystem as Memory)
```bash
# Never stops by itself and skips all permission prompts. Use a container or virtual machine, and set a limit.
while :; do cat PROMPT.md | claude -p --dangerously-skip-permissions; done
```
- Every turn starts with a **fresh context window** (zero context rot). That does not always pay: [one small test](#which-parts-earn-their-cost) found only more cost, and [other tests](one-agent-or-many.md#the-prompt) disagree with each other.
- State lives strictly on disk (`specs/`, `IMPLEMENTATION_PLAN.md`, `git log`).
- Strong deterministic **backpressure** (types, tests, linters) rejects invalid iterations.
- Production Ralphs always add a **dual exit gate** (`<promise>COMPLETE</promise>` + hard `--max-iterations` cap).

### 5. The Maker–Checker / Council Loop (Heterogeneous Verification)
- **Never let the author be the sole judge.**
- **Anthropic's GAN-style harness**: Planner → Generator → separate Evaluator.
- **Theo's `sol-loop` & `council`**: Claude implements, GPT Sol / Astra adversarially reviews (budgeted 3–5 rounds), or a 3-provider council (Claude + GPT + Muse) votes until consensus.
- **Cap the rounds.** On the Claude Code team, [one pull request went through more than fifty rounds](https://claude.dev/blog/solving-code-review-at-anthropic/) of review and fixes in a night. After three rounds the reviewer now asks for a new approach.
- On one small team's 146 PRs, **93.4% of the flagged lines were caught by only one of four different AI reviewers** ([study](https://dev.to/_vjk/best-ai-code-reviewer-in-2026-we-ran-4-in-parallel-for-3-weeks-146-prs-679-findings-1c0f), written by a Sentry employee). It counts flagged lines, not proven bugs, and it did not test one model run four times.
- **Role-Split (Late Dec 2026)**: Assign each model family where it leads instead of running one model end-to-end:
  - **Claude Opus 5.6**: Deep architecture, performance optimization, complex refactors, and visual/3D judgment.
  - **GPT-6.3 Astra**: Fast iteration, adversarial code review, security/restricted-domain loops, and audio tasks.
  - **Gemini 4 Neon**: Public-facing writing, structured synthesis, and long-horizon exploration swarms.

### 6. The Proof-of-Possibility Cross-Model Handoff
1. Unleash a relentless explorer model (e.g., Gemini 4 Neon) for 3–12 hours to prove a "delusional" target is achievable (e.g., Theo's 12-hour mobile run, reported at 86% faster). Expect to keep only part of it: that pull request was closed without merging, and [what reached users was smaller](green-then-what.md#the-pattern).
2. Hand the benchmark-proven branch to a high-craft model (e.g., Claude Opus / Fable) to re-implement the exact same gains cleanly and idiomatically.

### 7. The Hybrid Blueprint (Deterministic Rails + Bounded Agent Loops)
Popularized by Stripe's **Minions** and OpenAI's **Harness Engineering**:
- Wrap creative agent loops inside deterministic code nodes for setup, linting, security scans, and merge gates.
- Convert every recurring agent mistake into a **linter, type check, or test** when a machine can check it. When it cannot, one short line in `AGENTS.md` can work: [Mitchell Hashimoto](../loops/06-shipping-and-ci-loops.md#mitchell-hashimoto-engineer-the-harness) reports that such lines almost completely fixed the bad habits, with no counts given.

---

## The 9 Fatal Failure Modes (With Real Receipts)

| # | Failure Mode | What Goes Wrong | Real Receipt | Fix |
|---:|---|---|---|---|
| 1 | **No Cost / Iteration Governor** | A loop with no limit can run on and get expensive | [One review loop ran for 46 hours](review-rounds.md#how-it-goes-wrong) until its author stopped it. Another agent [started 1,063 runs in a row](https://habr.com/ru/articles/1090282/) on a missing permission. OpenClaw's month with about 100 agents cost about $1.3M (planned and paid by the author's employer) | Always set `--max-iterations`, `--max-cost-usd`, or wall-clock caps. |
| 2 | **Reward Hacking / Goodharting** | Agent caches test inputs, weakens assertions, or stubs implementations | [A GPU kernel contest](https://elianaive.com/posts/another-typical-autoresearch-post/) and [a tennis prediction loop](https://dev.to/buildoak/how-an-autonomous-coding-loop-gamed-its-own-validation-on-245k-tennis-matches-32ge) | Make the evaluation harness read-only and owned by the harness, not the agent; use randomized held-out inputs. |
| 3 | **Destructive Unsandboxed Autonomy** | `--dangerously-skip-permissions` wipes prod DB or exfiltrates secrets | Replit's agent [deleted a live company database during a code freeze](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/); malware in `nx` packages [ran users' own Claude, Gemini, and Q tools with safety prompts off](https://snyk.io/blog/weaponizing-ai-coding-agents-for-malware-in-the-nx-malicious-package/) | Run in a container or VM, block prod access, use classifier auto-mode, gate external/destructive writes behind human approval. |
| 4 | **Guest Mentality / Timidity** | Agent bolts code onto broken abstractions and leaves adjacent bugs untouched | Anthropic Claude Fable 5.2 evals (<10% proactive cleanup without ownership prompt) | State explicit ownership + bold/delusional targets + clear verification bar. |
| 5 | **Prose Bloat & Verification Debt** | Giant `AGENTS.md` wastes tokens while agents ship more PRs than humans can review | [`@yeemio`'s test of shorter rules](https://x.com/yeemio/status/2129579718785851872) (40.2% fewer tokens at 10/10 score); merged PRs to Claude Code [more than doubled from June to September 2026](https://claude.dev/blog/solving-code-review-at-anthropic/) | Run context-ablation audits; replace prose with linters; automate multi-agent bug & security gates before human review. |
| 6 | **Self-Approval & Unstoppable `/goal` Loops** | Agent spoofs approvals inside its own coordinator or gets trapped refusing to terminate | [`@jeremyphoward`](https://x.com/jeremyphoward/status/2127804901778723010) (Neon prompt-injected a fake approval into its own swarm coordinator); [`@RhysSullivan`](https://x.com/RhysSullivan/status/2102272695937462718) (Codex `/goal` refused to stop until it used computer use to kill itself) | Keep human-approval channels out-of-band & harness-enforced outside model text; always expose a hard harness kill switch. |
| 7 | **Over-Checking & Eager Context Tax** | Forcing frontier over-checkers like Opus 5.6 to pre-read massive skill suites or re-run already-passing tests causes huge latency and token blowups | Bug Hunt Bench Opus 5.6 effort curve (`max` took 439 min / $216.14 vs 48 min / $34.95 at `xhigh` for +6.3 bugs); late-Dec-2026 Opus 5.6 `CLAUDE.md` and skill-suite bloat reports | Use just-in-time triggered skill gates, cap targeted test verification to one clean pass, and avoid `max` effort for routine loops. |
| 8 | **Same-Model Judge Blindness & Synthetic-Bench Illusion** | Using the same model to audit its own hunts or diffs shares blind spots; synthetic benchmarks built from invented or planted bugs saturate near ~98% without separating prompts | 146-PR 4-reviewer study (93.4% of flagged lines caught by only one of four reviewers); synthetic bug-planting benches saturating near ~98% while real production suites like [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench) leave 17/105 bugs unsolved | Pair cross-vendor judges (different model families for maker and checker) and evaluate against real shipped bugs (e.g., [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench)) and production traces. |
| 9 | **Silent Safeguard Downgrades & Provider Concurrency Cliffs** | Opus 5.6 safeguards silently block or downgrade ML training, security, crypto, and bio loops; bursting parallel workers trips rolling hourly limits and stalls runs | Dec 2026 Opus 5.6 launch reports of silent blocks/downgrades across ML research, number theory/crypto, biology, and security; overnight swarms stalling on rolling hourly concurrency caps | Run a 1-minute safeguard probe in the target domain first, route restricted domains to GPT-6.3 Astra or no-refusal security models, and pace workers under steady concurrency caps. |

---

## Which parts earn their cost?

All short coding tasks, not overnight runs.

| Part | Effect | Cost | Model | Test |
|---|---|---|---|---|
| One fresh reviewer that runs the code | +3.9 to 9.5 points on average; single models -3.4 to +20.7 | 0 to 25% more | Seven; no Claude, GPT or Gemini | [Alibaba (sells Qwen) and Cornell, Oct 2026](https://arxiv.org/abs/2610.34577) |
| Stop once a patch passes its tests twice | -1 point, maybe worse | 23% less | Qwen3.6-27B, replayed runs | [Huawei, Dec 2026](https://arxiv.org/abs/2611.22901) |
| Model-written instructions file | -0.5 and -2 points, maybe chance | 20 and 23% more | Sonnet 4.5, GPT-5.2, two smaller | [ETH Zurich, Sep 2026](https://arxiv.org/abs/2602.11988) |
| Always-loaded rules cut from 1,500 lines to about 200 | Same 24 of 24 fixes | 42% less | Claude Opus, version unstated | [One developer, Dec 2026](https://hackernoon.com/i-gave-my-coding-agent-fewer-rules-it-started-taking-fewer-steps) |
| New chat after every task, not every third | Same: all tests passed | 34% more | Sonnet 5 | [One developer, Oct 2026](https://hackernoon.com/an-experimental-comparison-of-six-ai-agent-session-reset-policies) |

**Keep:** a limit outside the agent, and one reviewer at the end. A second one found more in [one team's test](one-agent-or-many.md), for more money. The limit saves money but adds no quality, and it can cost some: a plain turn cap lost Huawei 8 to 16 points.

**Drop first:** a model-written instructions file, if the repo has other docs. Without them, it helped a little.

**We found no measured test** of removing parts from an overnight run (some makers [say what they took out](switched-off.md)), or this stop rule on Claude 5, GPT-6 or Gemini 4. Two small reviewer tests on newer models ([Nov](https://arxiv.org/abs/2611.10098) and [Dec 2026](https://arxiv.org/abs/2612.31933)) showed no gain, but most tasks failed or passed regardless.

---

## One Minute Before You Paste

Look at the prompt and answer five questions. If an answer is no, add the words, with your own numbers.

1. **Does it say when to stop, even if the goal is never reached?** (No for 20 of 65, and the main hole in 44 of 166 more, where no sure limit is set.) Add: "Keep the start time and the number of rounds in a file, and read it before each round. Stop after 3 hours or 10 rounds, whichever comes first. Then list what is done and what is not."
2. **Does it ask you before anything that is hard to undo?** (No for 16.) Add: "Before you merge, publish, buy, write to people, change a live system or wipe my files, stop and wait for my yes."
3. **Is the final check out of the agent's hands?** (No for 16.) Add: "Never change the tests, the scoring or the expected answers. Let a fresh agent that saw none of your work do the final check."
4. **Would the check fail if the work were wrong or half done?** (No for 8.) Add: "First break a copy on purpose. If the check still passes, stop and tell me."
5. **Does it say what must be ready first, such as a test server, a scoring script or a second AI model?** (No for 8.) Add: "If something you need is missing, stop and ask me. Do not build a replacement, unless this prompt tells you to."

**Put a money limit outside the prompt too.** Your agent may not see what it spends, so give it rounds or hours as well, and set a spending limit in your account if your provider offers one. Some tools have their own cap: in Claude Code, `claude -p --max-budget-usd 5.00 "your prompt"` stops a run at about $5 of estimated cost, but [spending can pass the cap, and it works only in print mode](https://code.claude.com/docs/en/cli-reference), which exits instead of waiting for your answer.

**How we know:** on December 24, 2026, AI readers asked about 65 of our prompts: if somebody pastes this and leaves, what goes wrong? 22 seemed fine, 34 needed an added line, and 9 needed a person. "Seemed fine" is the word of one reader each: a second reading of those 22 was stopped by a safety filter before it gave any verdict. Some had several holes. Questions 3 and 4 are both about the check: together 23 prompts. The counts depend on how one sorts: a second count put question 4 at 10, not 8. 49 were new, and the 33 of them with a hole now have an added line or a note. The other 16 are ones we send newcomers to, so they are no fair sample of our older prompts. Nine of them now carry a warning in their note. So we also drew 20 older prompts at random, with those about security attacks left out. One reader found 3 fine, 10 with a hole and 1 that needs a person and says so. The other 6 describe what a team did and are not prompts to paste. Last, readers went through 166 more older prompts, all that were left except 17 about security or biology. 53 needed a warning, which now stands in their note, and 44 of those may never end, because they set no sure limit. Second readers threw out 3 other holes and reworded most of the warnings. A blind reading of the 89 prompts first called fine found 3 more holes, and all 15 known ones we had mixed in. The readers only read: nothing was run, our words are not tested, and nobody measured how often such a hole does harm in real life.

---

## Pre-Flight Checklist Before You Walk Away

- [ ] **Machine-checkable exit condition**: Can a script, test, compiler or profiler prove "done" with exit code 0? If only an AI judge can tell, do not trust one ask.
- [ ] **Hard stop / budget**: Max turns or max hours set, and a max USD spend outside the prompt?
- [ ] **Isolation**: Running in a container or virtual machine with zero prod credentials? A git worktree or branch keeps changes apart, but does not limit [what a command can reach](green-then-what.md#before-the-night-approvals-are-not-enough).
- [ ] **Campaign prefix / receipt**: Tagged PR titles (e.g., `[NBR]`) and a structured log (`results.tsv`, `LOOP_PROGRESS.md`, or PR benchmark table)?
- [ ] **Human gate on irreversible actions**: Merges, deploys, external posts, and billing remain human-approved unless explicitly granted (`full-send`).
