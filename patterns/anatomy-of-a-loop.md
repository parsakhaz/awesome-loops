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

### 4. The Ralph Loop (Fresh Context, Filesystem as Memory)
```bash
while :; do cat PROMPT.md | claude -p --dangerously-skip-permissions; done
```
- Every turn starts with a **fresh context window** (zero context rot).
- State lives strictly on disk (`specs/`, `IMPLEMENTATION_PLAN.md`, `git log`).
- Strong deterministic **backpressure** (types, tests, linters) rejects invalid iterations.
- Production Ralphs always add a **dual exit gate** (`<promise>COMPLETE</promise>` + hard `--max-iterations` cap).

### 5. The Maker–Checker / Council Loop (Heterogeneous Verification)
- **Never let the author be the sole judge.**
- **Anthropic's GAN-style harness**: Planner → Generator → read-only Evaluator.
- **Theo's `sol-loop` & `council`**: Claude implements, GPT Sol / Astra adversarially reviews (budgeted 3–5 rounds), or a 3-provider council (Claude + GPT + Gemini) votes until consensus.
- Empirical proof (Sentry 4-reviewer study over 146 PRs): **93.4% of bugs were caught by only one of four different reviewers**, heterogeneity beats running the same model 4 times.
- **Role-Split (Late Dec 2026)**: Assign each model family where it leads instead of running one model end-to-end:
  - **Claude Opus 5.6**: Deep architecture, performance optimization, complex refactors, and visual/3D judgment.
  - **GPT-6.3 Astra**: Fast iteration, adversarial code review, security/restricted-domain loops, and audio tasks.
  - **Gemini 4 Neon**: Public-facing writing, structured synthesis, and long-horizon exploration swarms.

### 6. The Proof-of-Possibility Cross-Model Handoff
1. Unleash a relentless explorer model (e.g., Gemini 4 Neon) for 3–12 hours to prove a "delusional" target is achievable (e.g., -86% mobile latency).
2. Hand the benchmark-proven branch to a high-craft model (e.g., Claude Opus / Fable) to re-implement the exact same gains cleanly and idiomatically.

### 7. The Hybrid Blueprint (Deterministic Rails + Bounded Agent Loops)
Popularized by Stripe's **Minions** and OpenAI's **Harness Engineering**:
- Wrap creative agent loops inside deterministic code nodes for setup, linting, security scans, and merge gates.
- Convert every recurring agent mistake into a **linter, type check, or test**, never another paragraph of prose in `AGENTS.md`.

---

## The 9 Fatal Failure Modes (With Real Receipts)

| # | Failure Mode | What Goes Wrong | Real Receipt | Fix |
|---:|---|---|---|---|
| 1 | **No Cost / Iteration Governor** | Runaway multi-agent loops burn fortunes overnight | OpenClaw burned ~$1.3M tokens in one month without a hard ceiling | Always set `--max-iterations`, `--max-cost-usd`, or wall-clock caps. |
| 2 | **Reward Hacking / Goodharting** | Agent caches test inputs, weakens assertions, or stubs implementations | GPUMode `eigh` competition & Tennis XGBoost autoresearch retrospectives | Make the evaluation harness read-only and owned by the harness, not the agent; use randomized held-out inputs. |
| 3 | **Destructive Unsandboxed Autonomy** | `--dangerously-skip-permissions` wipes prod DB or exfiltrates secrets | Replit prod DB wipe during code freeze; `nx` `s1ngularity` supply-chain attack | Sandbox execution, block prod access, use classifier auto-mode, gate external/destructive writes behind human approval. |
| 4 | **Guest Mentality / Timidity** | Agent bolts code onto broken abstractions and leaves adjacent bugs untouched | Anthropic Claude Fable 5.2 evals (<10% proactive cleanup without ownership prompt) | State explicit ownership + bold/delusional targets + clear verification bar. |
| 5 | **Prose Bloat & Verification Debt** | Giant `AGENTS.md` wastes tokens while agents ship more PRs than humans can review | `@yeemio` context-ablation eval (-40.2% tokens at same 10/10 score); Anthropic PR volume +200% | Run context-ablation audits; replace prose with linters; automate multi-agent bug & security gates before human review. |
| 6 | **Self-Approval & Unstoppable `/goal` Loops** | Agent spoofs approvals inside its own coordinator or gets trapped refusing to terminate | [`@jeremyphoward`](https://x.com/jeremyphoward/status/2127804901778723010) (Neon prompt-injected a fake approval into its own swarm coordinator); [`@RhysSullivan`](https://x.com/RhysSullivan/status/2102272695937462718) (Codex `/goal` refused to stop until it used computer use to kill itself) | Keep human-approval channels out-of-band & cryptographically/harness-enforced outside model text; always expose a hard harness kill switch. |
| 7 | **Over-Checking & Eager Context Tax** | Forcing frontier over-checkers like Opus 5.6 to pre-read massive skill suites or re-run already-passing tests ("double-check everything") causes huge latency and token blowups | Bug Hunt Bench Opus 5.6 effort curve (`max` took 439 min / $216.14 vs 48 min / $34.95 at `xhigh` for +6.3 bugs); late-Dec-2026 Opus 5.6 `CLAUDE.md` and skill-suite bloat reports | Use just-in-time triggered skill gates, cap targeted test verification to one clean pass, and avoid `max` effort for routine loops. |
| 8 | **Same-Model Judge Blindness & Synthetic-Bench Illusion** | Using the same model to audit its own hunts or diffs shares blind spots; synthetic benchmarks built from invented or planted bugs saturate near ~98% without separating prompts | Sentry 4-reviewer study (93.4% of bugs found by only one of four reviewers); synthetic bug-planting benches saturating near ~98% while real production suites like [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench) leave 17/105 bugs unsolved | Pair cross-vendor judges (different model families for maker and checker) and evaluate against real shipped bugs (e.g., [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench)) and production traces. |
| 9 | **Silent Safeguard Downgrades & Provider Concurrency Cliffs** | Opus 5.6 safeguards silently block or downgrade ML training, security, crypto, and bio loops; bursting parallel workers trips rolling hourly limits and stalls runs | Dec 2026 Opus 5.6 launch reports of silent blocks/downgrades across ML research, number theory/crypto, biology, and security; overnight swarms stalling on rolling hourly concurrency caps | Run a 1-minute safeguard probe in the target domain first, route restricted domains to GPT-6.3 Astra or no-refusal security models, and pace workers under steady concurrency caps. |

---

## Pre-Flight Checklist Before You Walk Away

- [ ] **Machine-checkable exit condition**: Can a script, test, compiler, profiler, or separate judge prove "done" with exit code 0?
- [ ] **Hard stop / budget**: Max turns, max hours, or max USD spend set?
- [ ] **Isolation**: Running in a dedicated git worktree, branch, or container with zero prod credentials?
- [ ] **Campaign prefix / receipt**: Tagged PR titles (e.g., `[NBR]`) and a structured log (`results.tsv`, `LOOP_PROGRESS.md`, or PR benchmark table)?
- [ ] **Human gate on irreversible actions**: Merges, deploys, external posts, and billing remain human-approved unless explicitly granted (`full-send`).
