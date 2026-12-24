# Industry Engineering Blogs & Large Open-Source Loop Forensics

> Production autonomous loop architectures published by major engineering organizations, plus concrete receipts reverse-engineered from notable public open-source repositories.

[← Back to README](../README.md) · [Anthropic Deep-Dive](anthropic.md) · [Theo & T3 Loops](../theo/README.md)

---

## Part 1: Major Company Engineering Architectures

### OpenAI: *Harness Engineering: Leveraging Codex in an Agent-First World*
- **Source:** Ryan Lopopolo, OpenAI (`openai.com/index/harness-engineering/`)
- **Headline Receipt:** Shipped a **~1,000,000-line production internal product with zero manually written lines of code**.
- **Core Loop Architecture:**
  - `AGENTS.md` stays a crisp ~100-line map pointing into structured `docs/`, never a bloated monolith.
  - **Encode every recurring failure into the harness, not chat:** when an agent violates an architectural rule, add a custom linter or structural test whose error message tells the next agent exactly how to fix it.
  - **Background "garbage collection" loops:** recurring agents continuously scan for drift against golden principles and open small, easy-to-verify cleanup PRs.

### Stripe: *Minions, Blueprints & Gru*
- **Source:** Stripe Engineering Blog (`stripe.dev`, Parts 1 & 2)
- **Headline Receipt:** **1,300+ completely AI-authored, human-reviewed pull requests merged every week**.
- **Core Loop Architecture:**
  - Triggered from Slack (even via emoji reaction) or bug queues inside isolated, pre-warmed AWS EC2 **devboxes** connected to Stripe's internal MCP server (**Toolshed**).
  - **Blueprints:** hybrid state machines alternating rigid **deterministic code nodes** (git setup, context hydration, lint, typecheck, CI) with bounded **agentic reasoning loops** (writing code, fixing failures).
  - **Adversarial review (`Gru`):** an independent adversarial agent cross-examines each Minion's diff before it reaches CI or human reviewers.

### Cursor: *Scaling Long-Running Autonomous Coding (FastRender) & Cloud Agents*
- **Source:** Cursor Research (`cursor.com/blog/scaling-agents`, `cursor.com/blog/cloud-agent-lessons`)
- **Headline Receipt:** Hundreds of concurrent agents wrote **over 1 million lines of code in about a week** (Cursor's figure; outsiders disputed how well it built and how much was from scratch) building the **FastRender** web browser from scratch; Cursor's **Cloud Agents** now author **40%+ of Cursor's own merged PRs** across 50M+ actions/day.
- **Core Loop Architecture:**
  - Flat self-coordination (shared lockfiles) failed due to lock contention, deadlocks, and risk-aversion.
  - Winning topology: **Planners → Sub-planners → Isolated Workers → Judge Agents** evaluating cycle progress and deciding whether to continue or stop.

### Ramp: *Inspect*
- **Source:** Ramp Builders Blog (`builders.ramp.com`)
- **Headline Receipt:** By late 2026, Ramp's background coding agent **Inspect** accounts for **~75% of all merged pull requests at Ramp**.
- **Core Loop Architecture:**
  - Runs asynchronously in cloud sandboxed VMs (Modal + Cloudflare Durable Objects), triggered from Slack, GitHub, and Linear.
  - **Closed-loop verification:** queries real Datadog/Sentry telemetry and LaunchDarkly flags for backend fixes, and boots live previews to visually inspect screenshots for frontend changes before opening a PR.

### Spotify: *Honk & Fleet Management*
- **Source:** Spotify Engineering (`engineering.atspotify.com`)
- **Headline Receipt:** Merged **thousands of production migration PRs** across Spotify's microservice fleet while cutting token spend and doubling code correctness.
- **Core Loop Architecture:**
  - Rather than asking agents to guess repo structure from scratch, Spotify dropped **Honk** directly onto its existing **Backstage + Fleet Management** rails and pre-injected dependency-graph & ownership context before the loop starts.

### Shopify: *Liquid Autoresearch & Agentic Security Oracle*
- **Sources:** [`Shopify/liquid#2056`](https://github.com/Shopify/liquid/pull/2056) · Shopify Engineering (`shopify.engineering`)
- **Headline Receipts:**
  - **Liquid PR #2056 (Tobi Lütke, open since March 2026, not merged):** ~120 automated keep-or-revert experiments → **-53% combined parse+render time** (7,469µs → 3,534µs) and **-61% object allocations** (62,620 → 24,530) with all 974 tests passing.
  - **Agentic Security Harness:** scans Shopify's Rails monolith, requires every candidate vulnerability to be **proven by a failing automated test case**, filters false positives through multi-agent validation, and opens tuned fix PRs.

### Google & DeepMind: *LLM Code Migrations & Gemini 4 Neon Swarms*
- **Sources:** Google Research (FSE 2025, `arxiv.org/abs/2504.09691`) · `@PatrickToulme` / Antigravity
- **Headline Receipts:**
  - **Google Migrations:** across 39 real migrations / 595 changelists / 93,574 edits, **74.45%–80% of landed code was AI-authored** with **~50% faster completion**.
  - **Gemini 4 Neon Swarms (Antigravity):** native coordinator + isolated worktrees + parallel workers driving 3h–24h autonomous optimization runs (NBR wire bytes, mobile latency, Lean math).

### Cloudflare, Augment & Factory
- **Cloudflare (`vinext` & CI Reviewer):** Engineering manager Steve Faulkner rebuilt the Next.js API surface on Vite in **1 week (~800 coding sessions, ~$1,100 in tokens)** ([`cloudflare/vinext`](https://github.com/cloudflare/vinext), 9.4k★, [blog](https://blog.cloudflare.com/vinext/)); Cloudflare also runs an AI Code Reviewer in GitLab CI keeping `AGENTS.md` synced alongside code changes.
- **StrongDM ([*Software Factory*](https://factory.strongdm.ai/) & `attractor`):** The idea that others call a "dark factory": *"Code must not be written by humans. Code must not be reviewed by humans."* Uses a **Digital Twin Universe** (local clones of Okta, Jira, Slack, Google Workspace) plus **Scenarios**, often stored *outside* the codebase, as the test of whether users would be satisfied. No defect rates are published ([`strongdm/attractor`](https://github.com/strongdm/attractor), pure NLSpecs).
- **LangChain (*Improving Deep Agents with Harness Engineering*):** Boosted the exact same base model (`gpt-5.2-codex`) on **Terminal-Bench 2.0** from **52.8% (outside Top 30) → 66.5% (Top 5)** by changing only the harness: prompt guidance, context about the environment, time warnings, reasoning budget, `PreCompletionChecklistMiddleware` (a last check before exit) and `LoopDetectionMiddleware` (breaking doom loops). The [post](https://langchain.com/blog/improving-deep-agents-with-harness-engineering) does not say how much each one added.
- **Airbnb (*Accelerating Large-Scale Test Migration with LLMs*):** Migrated **~3,500 React test files** from Enzyme to React Testing Library in **6 weeks** (vs 1.5 years estimated) using a per-file state-machine pipeline (`Refactor → Jest → Lint/TS → Done`) with error-feedback retry loops and 40k–100k token rich context.
- **Mitchell Hashimoto (*Ghostty*):** *"My AI Adoption Journey"* Step 5 ("Engineer the Harness"), every agent mistake gets a permanent environmental fix so it can never recur, paired with end-of-day background agent loops.
- **Augment Code (Cosmos):** cut large-PR review from **6–7 hours → 45 minutes**, time-to-first-RCA **30m → 6m**, handling **81.3%** of incidents (`augmentcode.com/blog`).
- **Factory (Factory 2.0):** "AI Software Factories" pulling issues from backlogs into sandboxed implementation → independent review → human approval pipelines.
- **Block (`block/goose`):** Open-source, model-agnostic MCP CLI agent packaging repeatable autonomous loops as portable recipes.

---

## Part 2: Notable Open-Source Repository Forensics

Working backwards from public repositories shows how real teams operationalize loops in Git:

| Repository | Stars | Loop Artifact Found in Repo | Key Takeaway |
|---|---|---|---|
| [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code) | 94k+ | `[NBR]` 16-PR swarm, `#22557` & `#49319` Thanos test snaps, `AGENTS.md` + `evals/` | Tag swarm PRs by campaign; enforce evals on agent-facing docs; verify every surface (`web`, `desktop`, `mobile`). |
| [`pingdotgg/ts-rust`](https://github.com/pingdotgg/ts-rust) | 1.7k+ | Multi-month `/goal` compiler port, then a new core that cut the binary from 47.44 MB to 12.19 MB ([`#215`](https://github.com/pingdotgg/ts-rust/pull/215)) | A fresh start with the full compatibility suite as judge beat patching a branch that was stuck near 84%. |
| [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) | 4.6k+ | 7 composable loop skills (`sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`) | Turn repeated human steering habits into tiny, explicit autonomy contracts. |
| [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch) | 101k+ | 3-file loop (`prepare.py` immutable, `train.py` editable, `program.md` human-owned) + `results.tsv` | One file, one fixed time budget, one ungameable metric = 100 experiments overnight. |
| [`Shopify/liquid`](https://github.com/Shopify/liquid/pull/2056) | 11k+ | PR #2056, not merged (~120 keep-or-revert commits; the PR reports -53% render time, -61% allocs) | Autoresearch translates 1:1 from ML training to mature production libraries. |
| [`NVlabs/nanolize`](https://github.com/NVlabs/nanolize) |, | Whole-repo rewrite-and-verify harness tested on React, llama.cpp, detectron2 | Cutting codebase token footprint in half compounds speed & accuracy for every future agent loop. |
| [`vercel-labs/deepsec`](https://github.com/vercel-labs/deepsec) |, | Resumable `.deepsec/` state folder + `--max-cost-usd` / `--max-duration` + `revalidate` pass | Durable on-disk state + explicit cost/time caps make 24/7 security loops safe and resumable. |
| [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) |, | `ralph-loop` Stop-hook plugin, `code-simplifier`, `code-modernization`, `claude-security`, `math-proof` | Stop hooks turn single-session agents into self-referential loops without external bash wrappers. |
| [`openclaw/openclaw`](https://github.com/openclaw/openclaw) |, | `AGENTS.md`, `custodian-skills/`, `.ci-policy.md` | Peter Steinberger's repo demonstrating custodian automation skills & explicit CI policy contracts. |
| [`cloudflare/vinext`](https://github.com/cloudflare/vinext) | 9.4k+ | Next.js API rebuilt on Vite (~800 sessions, ~$1,100) | A public API and its tests can serve as the specification. They do not cover security: three days after launch [an outside company published 24 findings](https://www.hacktron.ai/blog/hacking-cloudflare-vinext). |
| [`strongdm/attractor`](https://github.com/strongdm/attractor) | 1.3k+ | Three natural-language specs, no source code | A coding agent can be shared as a specification that another agent builds from. |
| [`gastownhall/gastown`](https://github.com/gastownhall/gastown) & [`beads`](https://github.com/gastownhall/beads) | 19k / 29.5k | Mayor/Polecats/Witness/Refinery + Git-backed Beads ledger | Persistent Git-backed work memory & watchdog roles scale fleets from 4–10 to 20–30 concurrent agents. |
| [`obra/superpowers`](https://github.com/obra/superpowers) |, | `subagent-driven-development`, `verification-before-completion` | "Rulings, not stalls" + two-stage per-task review + Iron Law of fresh verification evidence. |
| [`vercel-labs/ralph-loop-agent`](https://github.com/vercel-labs/ralph-loop-agent) |, | Programmable AI SDK outer/inner Ralph loop + Sandbox | Brings `verifyCompletion` feedback injection directly into TypeScript applications. |
