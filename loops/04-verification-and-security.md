# Verification, Formal Methods & Security Loops

> Adversarial review loops, formal TLA+ golden-path locks, 24/7 security scanners, autonomous red-teaming, and stabilitymaxxing.

**27 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Lock Golden User Paths With Formal Specs, Fuzzing & Unskippable CI](#golden-user-paths-formal-lock) — Audit golden paths, prove them in TLA+/TLC, bind specs to real code with drift locks, and enforce laws unskippably in CI.
- [Stabilitymaxxing — Outbound Timeouts, Exponential Backoff & Pool Sizing](#stabilitymaxxing-timeouts-backoff-pools) — Audit every HTTP, DB, queue, and LLM API call for missing timeouts, unbacked retries, and mismatched connection pools.
- [Adversarial Staff+ Engineer & Security Researcher Deep-Dive](#kitze-adversarial-staff-security-audit) — Zero-filler adversarial audit tracing races, TOCTOU, authz bypasses, crypto misuse, and performance cliffs with file:line proof.
- [24/7 Local DeepSec Scanner → Multi-Model Council Fix Loop](#deepsec-247-plus-council-loop) — Run Vercel Labs' deepsec continuously on a local model, then feed verified vulns into Theo's multi-model council skill to patch.
- [10-Agent Intercom Exploit Swarm ('Wasps in a Bag')](#wasps-in-a-bag-exploit-swarm) — Drop 10 parallel agents into an isolated VM with a shared intercom and one order: find exploits.
- [RedAmon — Autonomous Recon → Exploit → Remediation PR Loop](#redamon-autonomous-red-team-pr) — Zero-human-input security loop that chains recon, exploitation, post-exploitation, and files verified fix PRs.
- [Theo's sol-loop — Budgeted Cross-Model Adversarial Review Loop](#theo-sol-loop-adversarial-review) — Have GPT-6.1 Sol aggressively review your Claude/Neon diff in a bounded 3–5 round loop with a findings ledger until clean.
- [Anthropic Mozilla Firefox & Project Glasswing Vuln-Hunting Loop](#anthropic-firefox-glasswing-security) — Autonomous high-severity zero-day discovery, verification, and patch-triage loops across critical open-source software.
- [Shopify's Agentic Security & Test-Oracle Harness](#shopify-security-test-oracle) — Discover vulnerabilities in a massive Rails monolith, prove each one by writing an automated test case, and open a tuned fix PR.
- [A11y & Visual Regression Until Clean Loop](#a11y-and-visual-regression-loop) — Run axe/Playwright accessibility and visual diff checks across changed routes until zero serious violations remain.
- [Safe One-by-One Dependency & Vulnerability Upgrade Loop](#npm-audit-one-by-one-loop) — Upgrade vulnerable or outdated packages one at a time, running full build + tests after each bump, reverting breakages automatically.
- [Pre-Tool-Use Guard + Stop-Hook Transcript Observability Loop](#indydevdan-hooks-safety-observability-loop) — Make unattended YOLO loops safe and observable: deterministically block destructive commands (`rm -rf`), announce completion via TTS, and log full transcripts on every Stop hook.
- [Event-Classifier → Durable On-Call Agent Loop (Jev + Pi Durable)](#indydevdan-jev-proactive-oncall-pi) — Watch live production logs 24/7 with a cheap event classifier; when a real incident fires, wake a crash-resilient durable agent to root-cause, patch, and pause for human approval.
- [Shadow-Traffic Differential Replay + Classifier-Routed PR Loop](#anthropic-shadow-traffic-and-classifier-ops) — Anthropic's 2026 platform engineering loop: replay live prod traffic against legacy and new services in parallel while automated classifiers route PRs and AI handles first-responder on-call.
- [StrongDM 'Dark Factory' — NLSpecs, Digital Twin Universe & Holdout Scenarios](#strongdm-dark-factory-dtu-holdouts) — Level-5 autonomous factory where humans neither write nor review code: agents build against behavioral clones of SaaS APIs (DTU) and are graded strictly against hidden holdout scenarios.
- [LangChain Harness Middleware: PreCompletionChecklist + LoopDetection](#langchain-precompletion-loopdetection-harness) — Jump the exact same model from outside Top 30 to Top 5 on Terminal-Bench 2.0 (52.8% → 66.5%) purely via two deterministic loop middlewares.
- [The Iron Law: Verification Before Completion Gate](#obra-iron-law-verification-before-completion) — Zero completion claims without fresh, full command output read in the current turn — banishing 'should pass', stale runs, and agent self-delusion.
- [Simon Willison's Red/Green Agentic TDD & Linear Walkthrough Loops](#simon-willison-agentic-tdd-and-walkthroughs) — Force red-before-green test discipline to stop agents skipping assertions, then generate interactive linear code walkthroughs to eliminate comprehension debt.
- [Post-'Peak Harness' Loop Design: Runtime, Scoped Credentials & Cost Control](#spacexai-durable-harness-three-pillars) — Strip away brittle model-trick scaffolding (frontier models absorbed it) and invest harness engineering strictly in cloud runtimes, scoped secret isolation, and token/cache economics.
- [find-cve-agent — 5-Agent Team & 20-Skill Autonomous OSS CVE Hunting Loop](#find-cve-agent-5-agent-team) — Structured multi-agent vulnerability research harness (Director, Recon, Hunter, Exploiter, Validator) that demands local PoC repros and kills false positives.
- [Canonical User-Story Spreadsheet QA & Fix Loop (Codex `/goal`)](#tomosman-canonical-user-story-qa-loop) — Auto-derive a user story for every feature from the codebase, track status in one canonical spreadsheet, test all of them, fix every logic/UX bug, and re-test post-fix.
- [Ratchet — Compile `CLAUDE.md` / `AGENTS.md` / `SKILL.md` Into Pre-Execution Hard Blocks](#ratchet-typecheck-agent-guardrails) — Stop hoping models remember markdown guidelines at hour 4: typecheck your agent rules into a ~4MB Rust gate that intercepts and blocks bad tool calls BEFORE they run.
- [RELAI `agent-eval-loop` (`verdict`) — Build Evals From Real Traces & Benchmark Agents on Your Repo](#relai-verdict-agent-eval-loop) — Stop guessing whether Claude Code, Codex, or Antigravity is best for your repo: auto-generate evals from real coding sessions and run a continuous discover → eval → improve loop.
- [REA Reverse Engineering Studio — Single MCP + Ghidra Autonomous Binary Analysis Loop](#morluto-rea-ghidra-re-loop) — Connect your coding agent to Ghidra + reverse-engineering MCP tools so it can inspect apps, games, and native binaries, prove how features work, and build clean-room equivalents.
- [Cloudflare `security-audit-skill` v2 — 'A Harness Pretending to Be a Skill' (84k★)](#cloudflare-security-audit-skill-v2) — Unit-partitioned parallel security audit (~12 files/unit) with `advise.cjs --second-pass`, independent 1-per-10 FP verification, cross-unit pass, baseline-tracked CI diff review, and 6-phase sandboxed reproduction.
- [Anomaly `tear` — Agent-Native Deterministic Simulation & Model-Based Bug Hunting](#anomalyco-tear-deterministic-simulation) — Point your agent at `anomalyco/tear` to drive your real app across thousands of async interleavings & fault conditions, shrink failing traces, and emit exact `tpbt1_...` replay tokens.
- [Lintmaxxing — Mine Historical PR Review Comments Into Two-Tier AST & Decision-Model Lints](#blacklight-lintmaxxing-pr-comments-to-lints) — Escape the doom loop of adversarial PR review re-catching the same mistakes a hundred times: compile recurring PR comments into deterministic AST lints plus fast system-1 decision-model lints.

---

<a id="golden-user-paths-formal-lock"></a>
## Lock Golden User Paths With Formal Specs, Fuzzing & Unskippable CI

*Audit golden paths, prove them in TLA+/TLC, bind specs to real code with drift locks, and enforce laws unskippably in CI.*

- **Author / Source:** @KingBootoshi — [https://x.com/KingBootoshi/status/2129532783521616088](https://x.com/KingBootoshi/status/2129532783521616088)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `x-grok`

```text
/goal Lock this codebase's golden user paths so any future change is proven not to break them.

Success means:
1. Every golden path is listed in one registry with owner files (audit with subagents; collapse duplicates into one source of truth).
2. Each critical path has a formal spec (TLA+/TLC or equivalent), drift-lock tests tying the spec to real code, plus negative/broken configs that MUST fail.
3. Boundary fuzzing + one rock-solid E2E test per golden path.
4. Short core ADRs backed by unskippable lint + CI checks enforcing the laws.
5. AGENTS.md is rewritten into one lean pointer file.

Stop ONLY when intentionally breaking any golden path causes CI to fail by itself.
```

- **Verifier / Stop Signal:** Mutation check: intentionally break a golden path and confirm CI/TLC/lint fails automatically.
- **Observed Outcome / Receipts:** 1,115 likes, 2,344 bookmarks, 79k+ views; widely praised by formal-verification engineers.

---

<a id="stabilitymaxxing-timeouts-backoff-pools"></a>
## Stabilitymaxxing — Outbound Timeouts, Exponential Backoff & Pool Sizing

*Audit every HTTP, DB, queue, and LLM API call for missing timeouts, unbacked retries, and mismatched connection pools.*

- **Author / Source:** @daniellockyer (Daniel Lockyer) — [https://x.com/daniellockyer/status/2118318914044371167](https://x.com/daniellockyer/status/2118318914044371167)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`

```text
Find every outbound call (HTTP, DB, queues, LLM APIs) with no timeout, or retries without backoff. Add sane timeouts and capped exponential retries with jitter (only where retries already exist or are idempotent), and check that connection pool sizes match our concurrency.
```

- **Verifier / Stop Signal:** Inventory table of every outbound client + unit/timeout tests + clean build.
- **Observed Outcome / Receipts:** Eliminates cascading hangs and retry storms across production backends.

---

<a id="kitze-adversarial-staff-security-audit"></a>
## Adversarial Staff+ Engineer & Security Researcher Deep-Dive

*Zero-filler adversarial audit tracing races, TOCTOU, authz bypasses, crypto misuse, and performance cliffs with file:line proof.*

- **Author / Source:** @thekitze — [https://x.com/thekitze/status/2127462939192148337](https://x.com/thekitze/status/2127462939192148337)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Multi-Model` · **Discovery Channels:** `x-grok`

```text
You are conducting an adversarial, deep-dive technical audit of this codebase as a Staff+ Engineer and Security Researcher. Your job is to find the highest-impact flaws that actually break correctness, security, performance at scale, or long-term evolvability.

Strict rules:
- Zero filler, zero lint/style comments.
- Trace across module and network boundaries.
- Self-falsify every hypothesis before claiming it; include file:line + a concrete failure trace.

Cover:
1. System mental model + top implicit invariants
2. Critical correctness bugs (races, TOCTOU, half-written state, lifecycle/memory leaks)
3. Security (authz bypasses, injection, crypto misuse, secret leakage)
4. Performance cliffs (N+1, missing indexes, unbounded memory growth, lock contention)
5. Architectural flaws

Rank findings strictly by blast radius and end with a prioritized Top-5 remediation plan.
```

- **Verifier / Stop Signal:** Every claimed finding includes file:line + concrete reproducible failure trace (self-falsified).
- **Observed Outcome / Receipts:** 1,854 bookmarks, 50k+ views; used as a high-signal pre-launch audit swarm starter.

---

<a id="deepsec-247-plus-council-loop"></a>
## 24/7 Local DeepSec Scanner → Multi-Model Council Fix Loop

*Run Vercel Labs' deepsec continuously on a local model, then feed verified vulns into Theo's multi-model council skill to patch.*

- **Author / Source:** @joelhooks (Joel Hooks) · Vercel Labs · @theo — [https://x.com/joelhooks/status/2124369230154064301](https://x.com/joelhooks/status/2124369230154064301)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model / Council`, `Local LLM`, `Claude Code` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
# 1. Run continuous resumable deep security scans (local or cloud model):
npx deepsec init --max-cost-usd 100 --max-duration 2h
cd .deepsec && pnpm deepsec scan && pnpm deepsec process && pnpm deepsec revalidate
pnpm deepsec export --format md-dir --out ./findings

# 2. Hand revalidated findings to a multi-model council:
"Take every revalidated finding in .deepsec/findings/, write a failing exploit/regression test first, patch the vulnerability, and run /council (Claude Opus + GPT Sol + Gemini Pro) to verify the fix introduces zero regressions."
```

- **Verifier / Stop Signal:** deepsec revalidation + exploit regression tests passing + 3-model council approval.
- **Observed Outcome / Receipts:** Surfaced hundreds of real issues continuously over a week using local glm-flash + deepsec, then resolved cleanly via Theo's tstack council skill.
- **Primary Links:** [receipt 1](https://github.com/vercel-labs/deepsec) · [receipt 2](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md)

---

<a id="wasps-in-a-bag-exploit-swarm"></a>
## 10-Agent Intercom Exploit Swarm ('Wasps in a Bag')

*Drop 10 parallel agents into an isolated VM with a shared intercom and one order: find exploits.*

- **Author / Source:** @nateberkopec (Nate Berkopec) — [https://x.com/nateberkopec/status/2120102258528731567](https://x.com/nateberkopec/status/2120102258528731567)
- **Ambition:** `delusional` · **Runtimes:** `Swarm`, `DeepSeek`, `Claude Code`, `Neon Swarm` · **Discovery Channels:** `readwise`

```text
Spin up 10 parallel security-researcher agents inside an isolated sandbox VM pointing at the staging app, connected via a shared message board/intercom so findings chain together.

Goal: Find real, reproducible exploits (auth bypass, privilege escalation, SSRF, SQLi, race conditions, business-logic flaws). Every reported exploit must include a runnable PoC script that proves impact against the local target.
```

- **Verifier / Stop Signal:** Runnable PoC script demonstrating actual exploit against isolated sandbox VM.
- **Observed Outcome / Receipts:** Described as 'the computer equivalent of putting a bunch of wasps inside a bag and shaking it — extremely effective.'

---

<a id="redamon-autonomous-red-team-pr"></a>
## RedAmon — Autonomous Recon → Exploit → Remediation PR Loop

*Zero-human-input security loop that chains recon, exploitation, post-exploitation, and files verified fix PRs.*

- **Author / Source:** @david_das_neves — [https://x.com/david_das_neves/status/2109640486784774284](https://x.com/david_das_neves/status/2109640486784774284)
- **Ambition:** `moonshot` · **Runtimes:** `Autonomous Harness`, `Claude Code` · **Discovery Channels:** `x-grok`

```text
Run an authorized closed-loop red-team cycle against the staging target:
1. Recon & attack-surface mapping.
2. Attempt controlled exploitation and verify blast radius.
3. For each confirmed vulnerability, isolate root cause in source, add a regression test reproducing the exploit, implement the minimal fix, and open a PR with sanitized PoC evidence.
```

- **Verifier / Stop Signal:** Reproducible exploit fails after patch + full CI suite passes + human approval gate before merge.
- **Observed Outcome / Receipts:** Public end-to-end autonomous red-team → PR loop demonstrating full defensive remediation.

---

<a id="theo-sol-loop-adversarial-review"></a>
## Theo's sol-loop — Budgeted Cross-Model Adversarial Review Loop

*Have GPT-6.1 Sol aggressively review your Claude/Neon diff in a bounded 3–5 round loop with a findings ledger until clean.*

- **Author / Source:** @theo (t3dotgg/tstack) — [https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md](https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md)
- **Ambition:** `production` · **Runtimes:** `Multi-Model / Council`, `Claude Code`, `Codex` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
Run /sol-loop before filing or merging a PR:
- Dispatch a separate reviewer model (e.g. GPT-6.1 Sol) to review the current diff.
- Budget: 3 rounds default (extend to 5 only for security, auth, permissions, data loss, or concurrency with open blockers).
- Round 1 is full; later rounds check only changed code and open findings.
- Maintain a ledger (id, severity, status, evidence). Make the most minimal possible changes to resolve real issues; push back on scope creep and stop early once only nits remain.
```

- **Verifier / Stop Signal:** Reviewer verdict: approved (zero open blockers/shoulds) + full local checks passing.
- **Observed Outcome / Receipts:** Used across nearly half of Theo's merged PRs in pingdotgg/t3code (including PR #22557 Thanos Snap).
- **Primary Links:** [receipt 1](https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md)

---

<a id="anthropic-firefox-glasswing-security"></a>
## Anthropic Mozilla Firefox & Project Glasswing Vuln-Hunting Loop

*Autonomous high-severity zero-day discovery, verification, and patch-triage loops across critical open-source software.*

- **Author / Source:** Anthropic & Mozilla (Project Glasswing) — [https://www.anthropic.com/news/mozilla-firefox-security](https://www.anthropic.com/news/mozilla-firefox-security)
- **Ambition:** `moonshot` · **Runtimes:** `Enterprise Harness`, `Claude Code` · **Discovery Channels:** `anthropic`

```text
Autonomous defensive security audit loop (authorized repos only):
1. Fan out specialized analyzers across memory-unsafe parsers, JS engines, IPC boundaries, and auth paths.
2. Require every candidate vulnerability to be paired with a deterministic reproducer / crash / test oracle (eliminating speculative false positives).
3. Triage by severity, verify against latest main, draft minimal patches, and route verified disclosures to maintainers.
```

- **Verifier / Stop Signal:** Deterministic crash/exploit reproducer + sanitizer verification + maintainer triage.
- **Observed Outcome / Receipts:** Claude Opus 4.6 found 22 Firefox vulnerabilities in 2 weeks (14 high-severity — more than any single month of 2025). Project Glasswing partners using Mythos Preview found 10,000+ high/critical vulnerabilities across critical OSS.
- **Primary Links:** [receipt 1](https://www.anthropic.com/news/mozilla-firefox-security) · [receipt 2](https://www.anthropic.com/news/glasswing-initial-update) · [receipt 3](https://www.anthropic.com/news/claude-code-security)

---

<a id="shopify-security-test-oracle"></a>
## Shopify's Agentic Security & Test-Oracle Harness

*Discover vulnerabilities in a massive Rails monolith, prove each one by writing an automated test case, and open a tuned fix PR.*

- **Author / Source:** Shopify Engineering — [https://shopify.engineering](https://shopify.engineering)
- **Ambition:** `production` · **Runtimes:** `Enterprise Harness` · **Discovery Channels:** `company-blog`

```text
Security oracle loop:
1. Scan target routes, GraphQL resolvers, and authorization policies for candidate vulnerabilities.
2. Reject any finding that cannot be proven by a real automated Rails test case failing under current code.
3. Run a multi-agent validation filter to eliminate false positives, then generate a Shopify-idiomatic patch PR where the new security test passes.
```

- **Verifier / Stop Signal:** Real executable test oracle proving the vulnerability before the fix and passing after.
- **Observed Outcome / Receipts:** Secures one of the world's largest Ruby on Rails monoliths while keeping human security review signal high.

---

<a id="a11y-and-visual-regression-loop"></a>
## A11y & Visual Regression Until Clean Loop

*Run axe/Playwright accessibility and visual diff checks across changed routes until zero serious violations remain.*

- **Author / Source:** loops.elorm.xyz — [https://loops.elorm.xyz/loops](https://loops.elorm.xyz/loops)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Codex`, `Cursor` · **Discovery Channels:** `existing-directory`

```text
/goal zero serious or critical axe-core accessibility violations across all changed routes, keyboard navigation works end-to-end, and visual regression snapshots match — inspect live DOM/screenshots each turn, fix with minimal edits, stop after 8 turns.
```

- **Verifier / Stop Signal:** axe-core report = 0 serious/critical issues + Playwright keyboard & screenshot suite green.
- **Observed Outcome / Receipts:** Turns accessibility and visual regressions into deterministic machine-checked loops.

---

<a id="npm-audit-one-by-one-loop"></a>
## Safe One-by-One Dependency & Vulnerability Upgrade Loop

*Upgrade vulnerable or outdated packages one at a time, running full build + tests after each bump, reverting breakages automatically.*

- **Author / Source:** loops.elorm.xyz · agentloophub.com — [https://loops.elorm.xyz/loops](https://loops.elorm.xyz/loops)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Codex`, `Cursor` · **Discovery Channels:** `existing-directory`

```text
/goal zero high or critical vulnerabilities in `npm audit` with build and tests passing — upgrade ONE dependency at a time (never blind `--force`), fix minor breaking API changes if safe, run full tests after each package, revert and log any blocked major bump; stop after 10 turns.
```

- **Verifier / Stop Signal:** `npm audit` shows 0 high/critical + full test & build suite green per commit.
- **Observed Outcome / Receipts:** Safer, bisectable alternative to blind `npm audit fix --force`.

---

<a id="indydevdan-hooks-safety-observability-loop"></a>
## Pre-Tool-Use Guard + Stop-Hook Transcript Observability Loop

*Make unattended YOLO loops safe and observable: deterministically block destructive commands (`rm -rf`), announce completion via TTS, and log full transcripts on every Stop hook.*

- **Author / Source:** IndyDevDan — [https://www.youtube.com/watch?v=J5B9UGTuNoM](https://www.youtube.com/watch?v=J5B9UGTuNoM)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `youtube`

```text
Configure deterministic lifecycle hooks around every unattended agent loop:
1. `PreToolUse` hook: inspect every shell command before execution and hard-block destructive patterns (`rm -rf`, prod DB commands, force-push to main, credential exfiltration) — returning a clear denial reason so the agent self-corrects.
2. `Stop` & `SubagentStop` hooks: capture the full session `transcript_path` into a structured observability log, run deterministic post-turn verifiers, and trigger a concise audio/push notification when human input is needed.
```

- **Verifier / Stop Signal:** Simulated `rm -rf` command deterministically blocked by `PreToolUse` + complete JSONL transcript archived on `Stop`.
- **Observed Outcome / Receipts:** 125k+ YouTube views ('I'm HOOKED on Claude Code Hooks'); foundational safety & observability harness for running unattended autonomous loops.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=J5B9UGTuNoM)

---

<a id="indydevdan-jev-proactive-oncall-pi"></a>
## Event-Classifier → Durable On-Call Agent Loop (Jev + Pi Durable)

*Watch live production logs 24/7 with a cheap event classifier; when a real incident fires, wake a crash-resilient durable agent to root-cause, patch, and pause for human approval.*

- **Author / Source:** IndyDevDan (disler/durable-pi) — [https://www.youtube.com/watch?v=DNDYYHsypZg](https://www.youtube.com/watch?v=DNDYYHsypZg)
- **Ambition:** `production` · **Runtimes:** `Pi`, `Autonomous Harness`, `Claude Code` · **Discovery Channels:** `youtube`, `oss-forensics`

```text
Proactive 'Near-the-Loop' On-Call Architecture:
1. Run a lightweight event classifier (`Jev`) streaming production error logs / alerts to filter noise from actionable incidents.
2. On a real incident, trigger a durable, SQLite-checkpointed coding agent (`durable-pi` / cloud sandbox) that survives restarts and network drops.
3. The agent reproduces the error, writes a failing regression test, drafts a minimal patch PR, attaches evidence, and pauses at a human approval gate before deploy.
```

- **Verifier / Stop Signal:** Reproduced incident test fails before patch and passes after + human sign-off gate.
- **Observed Outcome / Receipts:** 87k+ YouTube views; flagship example of moving from Class 1 ('In the Loop') to Class 2 ('Near the Loop') proactive engineering.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=DNDYYHsypZg) · [receipt 2](https://www.youtube.com/watch?v=52JX83rGPLc)

---

<a id="anthropic-shadow-traffic-and-classifier-ops"></a>
## Shadow-Traffic Differential Replay + Classifier-Routed PR Loop

*Anthropic's 2026 platform engineering loop: replay live prod traffic against legacy and new services in parallel while automated classifiers route PRs and AI handles first-responder on-call.*

- **Author / Source:** Katelyn Lesse (Head of Platform Engineering, Anthropic · Pragmatic Engineer) — [https://www.youtube.com/watch?v=9oNvKMd7xJo](https://www.youtube.com/watch?v=9oNvKMd7xJo)
- **Ambition:** `moonshot` · **Runtimes:** `Enterprise Harness`, `Claude Code` · **Discovery Channels:** `youtube`, `anthropic`

```text
Production-scale rewrite & shipping loop:
1. Mirror live production traffic asynchronously to both the legacy service and the agent-built replacement (discarding replacement responses from user-facing output).
2. Diff every status code, payload field, header, and tail-latency spike; feed clustered mismatches directly back into coding agents to self-correct.
3. Route low-risk PRs through automated verification classifiers while escalating auth, security, and schema-risk PRs to human reviewers; deploy AI agents as on-call first responders.
```

- **Verifier / Stop Signal:** Zero shadow-traffic semantic divergence across real production distribution + classifier risk gate.
- **Observed Outcome / Receipts:** 321k+ YouTube views; enabled a small team of non-Rust engineers at Anthropic to rewrite their core Python API monolith to Rust in 5–6 months.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=9oNvKMd7xJo) · [receipt 2](https://www.anthropic.com/research/migrating-api-to-rust)

---

<a id="strongdm-dark-factory-dtu-holdouts"></a>
## StrongDM 'Dark Factory' — NLSpecs, Digital Twin Universe & Holdout Scenarios

*Level-5 autonomous factory where humans neither write nor review code: agents build against behavioral clones of SaaS APIs (DTU) and are graded strictly against hidden holdout scenarios.*

- **Author / Source:** StrongDM (Justin McCarthy · strongdm/attractor) — [https://github.com/strongdm/attractor](https://github.com/strongdm/attractor)
- **Ambition:** `moonshot` · **Runtimes:** `Autonomous Harness`, `Claude Code`, `Codex` · **Discovery Channels:** `oss-forensics`, `company-blog`

```text
# Bootstrap your own software factory from NLSpecs:
Implement Attractor as described by https://github.com/strongdm/attractor

# Dark Factory Operating Contract:
1. Write meticulous Natural Language Specs (NLSpecs) — never hand-edit implementation code.
2. Stand up a Digital Twin Universe (DTU): local behavioral clones of third-party APIs (Okta, Slack, Jira, Stripe, etc.) so agents run thousands of integration tests per hour safely.
3. Store end-to-end Holdout Scenarios OUTSIDE the repo where coding agents cannot see or reward-hack them.
4. Compute probabilistic satisfaction scores via independent judge harnesses against the holdout scenarios before automated promotion.
```

- **Verifier / Stop Signal:** Independent satisfaction-score evaluation against hidden external holdout scenarios running on a Digital Twin Universe.
- **Observed Outcome / Receipts:** strongdm/attractor (1,371★) ships pure NLSpecs with zero source code; defined the industry's Level-5 'Dark Factory' standard eliminating Goodharting of in-repo tests.
- **Primary Links:** [receipt 1](https://github.com/strongdm/attractor)

---

<a id="langchain-precompletion-loopdetection-harness"></a>
## LangChain Harness Middleware: PreCompletionChecklist + LoopDetection

*Jump the exact same model from outside Top 30 to Top 5 on Terminal-Bench 2.0 (52.8% → 66.5%) purely via two deterministic loop middlewares.*

- **Author / Source:** LangChain Engineering — [https://blog.langchain.com](https://blog.langchain.com)
- **Ambition:** `production` · **Runtimes:** `Enterprise Harness`, `Codex`, `Claude Code` · **Discovery Channels:** `company-blog`, `oss-forensics`

```text
Wrap every autonomous coding agent in two deterministic runtime middlewares:
1. `PreCompletionChecklistMiddleware`: intercept every agent termination attempt and force a fresh verification pass (re-read requirements, run actual test scripts, inspect full exit output) before allowing exit — eliminating self-confirmation bias.
2. `LoopDetectionMiddleware`: monitor tool-call & file-edit history; if the agent edits the same file or repeats the same failing command N times without metric progress, inject a mandatory step-back prompt forcing an alternative hypothesis.
```

- **Verifier / Stop Signal:** Terminal-Bench 2.0 / internal eval accuracy lift on fixed base model weights.
- **Observed Outcome / Receipts:** Raised `gpt-5.2-codex` accuracy on Terminal-Bench 2.0 from 52.8% (outside Top 30) to 66.5% (Top 5) with zero model weight changes.

---

<a id="obra-iron-law-verification-before-completion"></a>
## The Iron Law: Verification Before Completion Gate

*Zero completion claims without fresh, full command output read in the current turn — banishing 'should pass', stale runs, and agent self-delusion.*

- **Author / Source:** Jesse Vincent (obra/superpowers) — [https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `oss-forensics`

```text
IRON LAW: NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.
Before claiming tests pass, lint is clean, a bug is fixed, or a PR is ready:
1. IDENTIFY the exact command that proves the claim.
2. RUN the FULL command fresh (never cite an earlier run or partial subset).
3. READ the complete stdout/stderr and exit code; count failures.
4. ONLY if output confirms 0 failures may you state the claim — WITH the observed evidence. Never use 'should', 'probably', or 'seems to'.
```

- **Verifier / Stop Signal:** Fresh command execution output & exit code 0 present in the same turn as every completion claim.
- **Observed Outcome / Receipts:** Eliminates premature agent victory declarations across single-turn and multi-hour autonomous loops.
- **Primary Links:** [receipt 1](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)

---

<a id="simon-willison-agentic-tdd-and-walkthroughs"></a>
## Simon Willison's Red/Green Agentic TDD & Linear Walkthrough Loops

*Force red-before-green test discipline to stop agents skipping assertions, then generate interactive linear code walkthroughs to eliminate comprehension debt.*

- **Author / Source:** Simon Willison (Agentic Engineering Patterns) — [https://simonwillison.net/guides/agentic-engineering-patterns/](https://simonwillison.net/guides/agentic-engineering-patterns/)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `company-blog`

```text
1. Red/Green Agentic TDD Loop:
"Use red/green TDD for this feature. First write failing tests that prove the missing behavior and RUN them to confirm they fail for the expected reason. Only then implement the minimal code to turn them green, refactor cleanly, and re-run the full suite."

2. Zero-Comprehension-Debt Walkthrough:
"Now write a linear, step-by-step walkthrough (or interactive HTML explainer) tracing how this feature executes end-to-end across every modified file so I can audit every design decision in 5 minutes."
```

- **Verifier / Stop Signal:** Observed failing test output (red) prior to implementation + passing test suite (green) + concise linear walkthrough.
- **Observed Outcome / Receipts:** Core patterns from Simon Willison's 2026 'Agentic Engineering Patterns' guide tackling both test reliability and human comprehension debt.
- **Primary Links:** [receipt 1](https://simonwillison.net/guides/agentic-engineering-patterns/)

---

<a id="spacexai-durable-harness-three-pillars"></a>
## Post-'Peak Harness' Loop Design: Runtime, Scoped Credentials & Cost Control

*Strip away brittle model-trick scaffolding (frontier models absorbed it) and invest harness engineering strictly in cloud runtimes, scoped secret isolation, and token/cache economics.*

- **Author / Source:** Jediah Katz (SpaceXAI, ex-Cursor · AI Engineer) — [https://www.youtube.com/watch?v=7Y4sbZgBdnc](https://www.youtube.com/watch?v=7Y4sbZgBdnc)
- **Ambition:** `production` · **Runtimes:** `Enterprise Harness`, `Cloud Routine`, `Any Agent` · **Discovery Channels:** `youtube`

```text
Audit your agent harness against the 3 durable pillars that models CANNOT absorb:
1. Delete clever prompt/editing hacks meant to patch older models — let the frontier model use clean native tools.
2. Move multi-hour loops off laptops onto crash-resilient cloud/sandbox runtimes.
3. Isolate credentials and permissions completely outside the model's context window (brokered secrets/leases) and enforce hard spend, caching, and latency governors.
```

- **Verifier / Stop Signal:** Zero raw secrets in agent context + resilient resumable runtime + hard per-run cost/latency cap.
- **Observed Outcome / Receipts:** 449k+ YouTube views ('Is the Agent Harness Dead?' at AI Engineer); clarifies where harness engineering yields lasting leverage vs wasted scaffolding.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=7Y4sbZgBdnc)

---

<a id="find-cve-agent-5-agent-team"></a>
## find-cve-agent — 5-Agent Team & 20-Skill Autonomous OSS CVE Hunting Loop

*Structured multi-agent vulnerability research harness (Director, Recon, Hunter, Exploiter, Validator) that demands local PoC repros and kills false positives.*

- **Author / Source:** ByamB4 (ByamB4/find-cve-agent) — [https://github.com/ByamB4/find-cve-agent](https://github.com/ByamB4/find-cve-agent)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Multi-Agent` · **Discovery Channels:** `oss-forensics`

```text
Run a 5-agent CVE hunting pipeline on an authorized open-source target:
1. Director & Recon: map entry points, parsers, auth boundaries, deserialization, and unsafe sinks.
2. Hunter: trace tainted data flows and hypothesize concrete exploitable vulnerabilities (skip theoretical or lint-only warnings).
3. Exploiter: write a minimal, deterministic local Proof-of-Concept (PoC) triggering the bug cleanly in an isolated sandbox.
4. Validator (Adversarial Gate): attempt to disprove exploitability, check security model / threat boundary, and reject every false positive.
5. Only findings with a passing local PoC and Validator sign-off are drafted for responsible disclosure.
```

- **Verifier / Stop Signal:** Working local PoC exploit reproduction in sandbox + adversarial Validator false-positive elimination gate.
- **Observed Outcome / Receipts:** Open-source 20-skill, 5-agent Claude Code plugin encoding real CVE acceptance/rejection criteria ('one confirmed CVE beats ten speculative reports').
- **Primary Links:** [receipt 1](https://github.com/ByamB4/find-cve-agent)

---

<a id="tomosman-canonical-user-story-qa-loop"></a>
## Canonical User-Story Spreadsheet QA & Fix Loop (Codex `/goal`)

*Auto-derive a user story for every feature from the codebase, track status in one canonical spreadsheet, test all of them, fix every logic/UX bug, and re-test post-fix.*

- **Author / Source:** Tom Osman (@tomosman) — [https://x.com/tomosman/status/2068692611334893582](https://x.com/tomosman/status/2068692611334893582)
- **Ambition:** `high` · **Runtimes:** `Codex`, `Claude Code`, `Any Agent` · **Discovery Channels:** `x-grok`

```text
/goal go over every single feature in this app, create a user story with expected behaviour based on the code, and keep a single canonical spreadsheet tracking every feature's status:
- Phase 1: Enumerate every route & feature into the canonical user-story spreadsheet.
- Phase 2: Switch loop to testing every user story end-to-end and documenting all errors.
- Phase 3: Fix every logical error or UX error discovered.
- Phase 4: Re-test every user behaviour again post-fix until the canonical spreadsheet is 100% passing.
```

- **Verifier / Stop Signal:** Single canonical user-story spreadsheet where every route/feature reaches Verified-Post-Fix status.
- **Observed Outcome / Receipts:** Discovered via `filter:images` X dork (5,318 likes, 12,580 bookmarks): autonomously walked, tested, fixed, and re-verified 183 user stories across 105 app routes.
- **Primary Links:** [receipt 1](https://x.com/tomosman/status/2068692611334893582)

---

<a id="ratchet-typecheck-agent-guardrails"></a>
## Ratchet — Compile `CLAUDE.md` / `AGENTS.md` / `SKILL.md` Into Pre-Execution Hard Blocks

*Stop hoping models remember markdown guidelines at hour 4: typecheck your agent rules into a ~4MB Rust gate that intercepts and blocks bad tool calls BEFORE they run.*

- **Author / Source:** itsthecsguy (itsthecsguy/ratchet) — [https://github.com/itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Upgrade soft markdown instructions into deterministic pre-execution loop guardrails:
1. Audit your `CLAUDE.md`, `AGENTS.md`, and `SKILL.md` for every "NEVER do X" or "ALWAYS verify Y before Z" invariant.
2. Compile those invariants into Ratchet deterministic policy rules hooked into your coding agent's pre-tool-call boundary.
3. Whenever a long-running agent drifts and attempts a forbidden command or unverified write, Ratchet blocks the call deterministically and returns the exact corrective rule before damage occurs.
```

- **Verifier / Stop Signal:** Deterministic pre-tool-call Rust policy engine intercepting violations before execution.
- **Observed Outcome / Receipts:** Discovered via X `url:github.com` dork (493★ Rust repo): closes the gap between probabilistic prompt rules and hard safety guarantees during unattended runs.
- **Primary Links:** [receipt 1](https://github.com/itsthecsguy/ratchet) · [receipt 2](https://x.com/dahaozi130/status/2129006822153699473)

---

<a id="relai-verdict-agent-eval-loop"></a>
## RELAI `agent-eval-loop` (`verdict`) — Build Evals From Real Traces & Benchmark Agents on Your Repo

*Stop guessing whether Claude Code, Codex, or Antigravity is best for your repo: auto-generate evals from real coding sessions and run a continuous discover → eval → improve loop.*

- **Author / Source:** Prof. Soheil Feizi & RELAI (relai-ai/agent-eval-loop) — [https://github.com/relai-ai/agent-eval-loop](https://github.com/relai-ai/agent-eval-loop)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Antigravity`, `Any Agent` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Run the `discover → eval → improve → repeat` loop on your own codebase:
1. `discover`: mine real coding traces, git history, and recurring bugs to map actual repo failure modes.
2. `eval`: synthesize executable, repo-native eval tasks & graders (no synthetic toy benchmarks).
3. `verdict` / `improve`: benchmark competing agents/models/harnesses head-to-head on your eval suite, keep only prompt/skill/harness changes that raise your repo's pass rate, and repeat.
```

- **Verifier / Stop Signal:** Trace-derived repo-native executable eval suite comparing agents/models/harnesses head-to-head.
- **Observed Outcome / Receipts:** Discovered via X `url:github.com` dork (513 likes, 224★ repo): tested across 50 real tasks from 20 OSS repos, showing different agents/models win on different codebases — making repo-native eval loops essential.
- **Primary Links:** [receipt 1](https://github.com/relai-ai/agent-eval-loop) · [receipt 2](https://x.com/FeiziSoheil/status/2130346920128479425)

---

<a id="morluto-rea-ghidra-re-loop"></a>
## REA Reverse Engineering Studio — Single MCP + Ghidra Autonomous Binary Analysis Loop

*Connect your coding agent to Ghidra + reverse-engineering MCP tools so it can inspect apps, games, and native binaries, prove how features work, and build clean-room equivalents.*

- **Author / Source:** REA Tools (morluto/rea) — [https://github.com/morluto/rea](https://github.com/morluto/rea)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Connect your agent to REA MCP + Ghidra on an authorized target binary/app:
1. Map entry points, symbols, strings, and dynamic call traces for the target feature.
2. Decompile and cross-reference functions iteratively until you can explain the exact algorithm/protocol with concrete binary evidence (addresses, structs, state transitions).
3. Verify understanding by writing a clean-room test harness reproducing observed behavior against inputs/outputs.
```

- **Verifier / Stop Signal:** Binary address/decompilation evidence + clean-room input/output behavioral reproduction tests.
- **Observed Outcome / Receipts:** Surfaced by our X `url:github.com` dork (3,946 likes, 5,569 bookmarks on `@0xDeniAi`'s breakdown): packages Ghidra + binary RE tools behind one agent-native MCP skill (`morluto/rea`).
- **Primary Links:** [receipt 1](https://github.com/morluto/rea) · [receipt 2](https://x.com/0xDeniAi/status/2114847015091794206)

---

<a id="cloudflare-security-audit-skill-v2"></a>
## Cloudflare `security-audit-skill` v2 — 'A Harness Pretending to Be a Skill' (84k★)

*Unit-partitioned parallel security audit (~12 files/unit) with `advise.cjs --second-pass`, independent 1-per-10 FP verification, cross-unit pass, baseline-tracked CI diff review, and 6-phase sandboxed reproduction.*

- **Author / Source:** Cloudflare Security AI Research (cloudflare/security-audit-skill) — [https://github.com/cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `OpenCode`, `Pi / oh-my-pi` · **Discovery Channels:** `company-blog`, `github-dork`

```text
Install `cloudflare/security-audit-skill` into your harness skills directory, then run:
  security audit this codebase
  security review of this branch against main
  write a threat model file for this repository

Execution contract (built from bugs Cloudflare found and missed internally):
1. Pre-flight: run `node "$SKILL_DIR/advise.cjs" --repo <checkout>` (read-only, zero code execution) to estimate units, agent count, hours, and cost before spawning.
2. Full unit review (`UNIT-REVIEW.md`): partition repo into ~12-file units and dispatch parallel read-only reviewers; re-audit the top-third riskiest units via `advise.cjs --second-pass` (two runs find different defects and merge cleanly).
3. Independent second check: dispatch 1 fresh verifier agent per 10 findings to kill false positives, calibrate severity, and require concrete affected principal, resource, and attack path.
4. Cross-unit pass: 7–9 agents resolve cross-file, dependency, lifecycle, and history questions; write `FINAL-REPORT.md`, SARIF, and `baseline.json`.
5. CI diff review (`DIFF-REVIEW.md`): compare each PR against `baseline.json` so already-baselined defects never re-alert or block merges; escalate deep scopes to the 6-phase isolated hunter/critic/verifier sandbox workflow with `coverage-ledger.json`.
```

- **Verifier / Stop Signal:** Independent 1-per-10 second-check verifier + concrete trust-boundary attack-path requirement + `baseline.json` content-ID tracking + optional 6-phase sandboxed PoC reproduction.
- **Observed Outcome / Receipts:** Open-sourced v2 on Dec 9, 2026 (84,105★ — most-starred security skill on GitHub). Full audit of a medium service runs in 1–2.5 hours for $17–$51 at medium effort; cross-harness verified on Claude Code (18–19 min), Codex (26 min), Pi/oh-my-pi (37 min), and OpenCode (36–40 min) on a 5-unit benchmark repo.
- **Primary Links:** [receipt 1](https://github.com/cloudflare/security-audit-skill) · [receipt 2](https://blog.cloudflare.com/new-security-audit-skill/)

---

<a id="anomalyco-tear-deterministic-simulation"></a>
## Anomaly `tear` — Agent-Native Deterministic Simulation & Model-Based Bug Hunting

*Point your agent at `anomalyco/tear` to drive your real app across thousands of async interleavings & fault conditions, shrink failing traces, and emit exact `tpbt1_...` replay tokens.*

- **Author / Source:** Anomaly (`@anomalyco` · `anomalyco/tear`) — [https://github.com/anomalyco/tear](https://github.com/anomalyco/tear)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Read https://raw.githubusercontent.com/anomalyco/tear/dev/skills/tear/SKILL.md and follow it. Look for concurrency, state, and protocol bugs in this repo by writing Tear models against the REAL application/modules (no mocking internal logic):
1. Focus on writing quick, high-leverage models — only track state in a model when necessary.
2. Validate every model with `--plant-bug` first so you prove the model actually catches a failure before trusting green runs.
3. Let Tear run actions concurrently and control async task/network/clock interleavings to surface check-then-act races, lost updates, double claims, and reconnect/teardown bugs.
4. For every real bug found, capture the shrunk minimal sequence and exact `tpbt1_...` replay token, fix the root cause, and lock it with a deterministic regression test.
```

- **Verifier / Stop Signal:** `--plant-bug` sanity check + deterministic multi-interleaving simulation + shrunk failing action sequence & exact `tpbt1_...` replay token.
- **Observed Outcome / Receipts:** Open-sourced by `@anomalyco` (587★ & 1,316 likes within 4 hours of launch); supports TypeScript, Rust, and Swift with native Vitest/Bun/Jest/Cargo/Swift Testing integration and interactive `tear view` replay inspection.
- **Primary Links:** [receipt 1](https://github.com/anomalyco/tear) · [receipt 2](https://x.com/anomalyco/status/2131079724319506701)

---

<a id="blacklight-lintmaxxing-pr-comments-to-lints"></a>
## Lintmaxxing — Mine Historical PR Review Comments Into Two-Tier AST & Decision-Model Lints

*Escape the doom loop of adversarial PR review re-catching the same mistakes a hundred times: compile recurring PR comments into deterministic AST lints plus fast system-1 decision-model lints.*

- **Author / Source:** Kyle Mistele (`@0xblacklight`) & Adam Rankin (`@rankintweets`) — [https://x.com/0xblacklight/status/2131000988819505276](https://x.com/0xblacklight/status/2131000988819505276)
- **Ambition:** `high` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
Escape the adversarial-review doom loop by lintmaxxing your codebase from historical PR review comments:
1. Mine the last 100–200 merged PRs' review threads (human + automated Codex/Claude reviewer comments) and cluster every recurring mistake or nitpick that has been caught more than once.
2. Partition recurring review comments into TWO tiers:
   - Tier 1 (Deterministic AST / Static Lints): anything statically expressible becomes a blocking custom lint rule (e.g., custom `oxlint` / ESLint JS plugin rule, `golangci-lint` / `go/analysis` analyzer, or structural guard test) with zero LLM cost and instant feedback on edit/CI.
   - Tier 2 (Fast Decision-Model Lints): for non-deterministically-verifiable comments too semantic for AST rules (copy/jargon leakage, missing error context, clinical/domain safety invariants), package each recurring rule as a narrow, single-purpose fast decision-model lint check rather than waiting for slow full-PR adversarial reviewers.
3. Verify every new Tier-1 rule against the existing codebase (fixing or ratcheting violations cleanly) so subagents and teammates literally cannot write that bad code again.
```

- **Verifier / Stop Signal:** Historical PR review-comment cluster coverage + blocking Tier-1 custom lint rules passing CI + narrow Tier-2 decision-model lint specs.
- **Observed Outcome / Receipts:** Popularized by `@0xblacklight` & `@rankintweets` ('It needs to be impossible for subagents to write bad code'); upgrades one-off cleanup gardening into systematic two-tier PR-comment compilation.
- **Primary Links:** [receipt 1](https://x.com/0xblacklight/status/2131000988819505276) · [receipt 2](https://x.com/rankintweets/status/2130992841728176360)

---
