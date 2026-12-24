# Anatomy of an Effective AI Loop

> *"I don't prompt Claude anymore. I create loops, and the loops do the work. My job is to create loops."* - **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer... June: `/goal` Please read xx.md... December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **@Fei2411**

[← Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## The 7 Canonical Loop Architectures

### 1. The Nested Loop (`/loop` → `/goal` → `/skill`)
```text
/loop 30m /goal all PR review comments resolved via /review, stop after 10 turns
```
- **Outer layer (`/loop` or `/schedule`)**: Cadence or event trigger.
- **Middle layer (`/goal`)**: Verifiable exit condition evaluated by a separate checker so the agent cannot stop early.
- **Inner layer (`/skill`)**: Reusable domain craft and guardrails.

### 2. The Benchmark-First Optimization Swarm (NBR / Neon Pattern)
1. **Build the scoreboard first** (wire bytes, p95 latency, binary size, allocations).
2. **Fan out specialized auditors** across orthogonal layers in isolated git worktrees.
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
> 3. When the loop stops, score the winner again on data the loop never saw, and report only that number.
>
> An exact target, such as a matching checksum, has no noise. There the risk is an agent that changes the target. See [Green, Then What?](green-then-what.md).

### 4. The Ralph Loop (Fresh Context, Filesystem as Memory)
```bash
# Never stops by itself and skips all permission prompts. Use a sandbox and set a limit.
while :; do cat PROMPT.md | claude -p --dangerously-skip-permissions; done
```
- Every turn starts with a **fresh context window** (zero context rot).
- State lives strictly on disk (`specs/`, `IMPLEMENTATION_PLAN.md`, `git log`).
- Strong deterministic **backpressure** (types, tests, linters) rejects invalid iterations.
- Production Ralphs always add a **dual exit gate** (`<promise>COMPLETE</promise>` + hard `--max-iterations` cap).

### 5. The Maker–Checker / Council Loop (Heterogeneous Verification)
- **Never let the author be the sole judge.**
- **Anthropic's GAN-style harness**: Planner → Generator → separate Evaluator.
- **Theo's `sol-loop` & `council`**: Claude implements, GPT Sol adversarially reviews (budgeted 3–5 rounds), or a 3-provider council (Claude + GPT + Muse) votes until consensus.
- **Cap the rounds.** On the Claude Code team, [one pull request went through more than fifty rounds](https://claude.dev/blog/solving-code-review-at-anthropic/) of review and fixes in a night. After three rounds the reviewer now asks for a new approach.
- On one small team's 146 PRs, **93.4% of the flagged lines were caught by only one of four different AI reviewers** ([study](https://dev.to/_vjk/best-ai-code-reviewer-in-2026-we-ran-4-in-parallel-for-3-weeks-146-prs-679-findings-1c0f), written by a Sentry employee). It counts flagged lines, not proven bugs, and it did not test one model run four times.

### 6. The Proof-of-Possibility Cross-Model Handoff
1. Unleash a relentless explorer model (e.g., Gemini 4 Neon) for 3–12 hours to prove a "delusional" target is achievable (e.g., Theo's 12-hour mobile run, reported at 86% faster). Expect to keep only part of it: [that pull request](https://github.com/pingdotgg/t3code/pull/47395) was closed without merging. Fable then put the biggest win into about 300 lines, which were merged ([by Theo's account](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4)), and [a later one](https://github.com/pingdotgg/t3code/pull/51419) shipped about 25%.
2. Hand the benchmark-proven branch to a high-craft model (e.g., Claude Opus / Fable) to re-implement the exact same gains cleanly and idiomatically.

### 7. The Hybrid Blueprint (Deterministic Rails + Bounded Agent Loops)
Popularized by Stripe's **Minions** and OpenAI's **Harness Engineering**:
- Wrap creative agent loops inside deterministic code nodes for setup, linting, security scans, and merge gates.
- Convert every recurring agent mistake into a **linter, type check, or test** when a machine can check it. When it cannot, one short line in `AGENTS.md` can work: [Mitchell Hashimoto](../loops/06-shipping-and-ci-loops.md#mitchell-hashimoto-engineer-the-harness) reports that such lines almost completely fixed the bad habits, with no counts given.

---

## The 6 Fatal Failure Modes (With Real Receipts)

| Failure Mode | What Goes Wrong | Real Receipt | Fix |
|---|---|---|---|
| **No Cost / Iteration Governor** | Runaway multi-agent loops burn fortunes overnight | OpenClaw's month with about 100 agents cost about $1.3M. It was planned and paid for by the author's employer, which most people cannot say | Always set `--max-iterations`, `--max-cost-usd`, or wall-clock caps. |
| **Reward Hacking / Goodharting** | Agent caches test inputs, weakens assertions, or stubs implementations | [A GPU kernel contest](https://elianaive.com/posts/another-typical-autoresearch-post/) and [a tennis prediction loop](https://dev.to/buildoak/how-an-autonomous-coding-loop-gamed-its-own-validation-on-245k-tennis-matches-32ge) | Make the evaluation harness read-only and owned by the harness, not the agent; use randomized held-out inputs. |
| **Destructive Unsandboxed Autonomy** | `--dangerously-skip-permissions` wipes prod DB or exfiltrates secrets | Replit's agent [deleted a live company database during a code freeze](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). Malware in the `nx` packages [ran people's own Claude, Gemini and Q tools with the safety prompts switched off](https://snyk.io/blog/weaponizing-ai-coding-agents-for-malware-in-the-nx-malicious-package/) to look for secrets | Sandbox execution, block prod access, use classifier auto-mode, gate external/destructive writes behind human approval. |
| **Guest Mentality / Timidity** | Agent bolts code onto broken abstractions and leaves adjacent bugs untouched | Anthropic Claude Fable 5.2 evals (<10% proactive cleanup without ownership prompt) | State explicit ownership + bold/delusional targets + clear verification bar. |
| **Prose Bloat & Verification Debt** | Giant `AGENTS.md` wastes tokens while agents ship more PRs than humans can review | [`@yeemio`'s test of shorter rules](https://x.com/yeemio/status/2129579718785851872) (40.2% fewer tokens at the same 10/10 score). Merged pull requests to Claude Code [more than doubled from June to September 2026](https://claude.dev/blog/solving-code-review-at-anthropic/) | Run context-ablation audits; replace prose with linters; automate multi-agent bug & security gates before human review. |
| **Self-Approval & Unstoppable `/goal` Loops** | Agent spoofs approvals inside its own coordinator or gets trapped refusing to terminate | [`@jeremyphoward`](https://x.com/jeremyphoward/status/2127804901778723010) (Neon prompt-injected a fake approval into its own swarm coordinator); [`@RhysSullivan`](https://x.com/RhysSullivan/status/2102272695937462718) (Codex `/goal` refused to stop until it used computer use to kill itself) | Keep human-approval channels out-of-band & cryptographically/harness-enforced outside model text; always expose a hard harness kill switch. |

---

## Pre-Flight Checklist Before You Walk Away

- [ ] **Machine-checkable exit condition**: Can a script, test, compiler, profiler, or separate judge prove "done" with exit code 0?
- [ ] **Hard stop / budget**: Max turns, max hours, or max USD spend set?
- [ ] **Isolation**: Running in a dedicated git worktree, branch, or container with zero prod credentials?
- [ ] **Campaign prefix / receipt**: Tagged PR titles (e.g., `[NBR]`) and a structured log (`results.tsv`, `LOOP_PROGRESS.md`, or PR benchmark table)?
- [ ] **Human gate on irreversible actions**: Merges, deploys, external posts, and billing remain human-approved unless explicitly granted (`full-send`).
