# Industry Engineering Blogs & Large Open-Source Loop Forensics

> Production autonomous loop architectures published by major engineering organizations, plus concrete receipts reverse-engineered from notable public open-source repositories.

[← Back to README](../README.md) · [Anthropic Deep-Dive](anthropic.md) · [Theo & T3 Loops](../theo/README.md)

---

## Part 1: Major Company Engineering Architectures

### OpenAI: *Harness Engineering: Leveraging Codex in an Agent-First World*
- **Source:** Ryan Lopopolo, OpenAI (`openai.com/index/harness-engineering/`)
- **Headline Receipt:** Built an **internal beta of about 1,000,000 lines in five months, with no code written by hand**. This is OpenAI's own count, and it sells Codex.
- **Core Loop Architecture:**
  - `AGENTS.md` stays a crisp ~100-line map pointing into structured `docs/`, never a bloated monolith.
  - **Encode every recurring failure into the harness, not chat:** when an agent violates an architectural rule, add a custom linter or structural test whose error message tells the next agent exactly how to fix it.
  - **Background "garbage collection" loops:** recurring agents continuously scan for drift against golden principles and open small, easy-to-verify cleanup PRs.

### Stripe: *Minions, Blueprints & Gru*
- **Sources:** Stripe's posts, [part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) and [part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) (February 2026), and two talks from November 2026 ([9,000 pull requests a week](https://www.youtube.com/watch?v=Yuo2V3f0ltY), [why the agents argue first](https://www.youtube.com/watch?v=Ev47nMM5Jf4))
- **Headline Receipt:** **over 1,300 pull requests a week with no human-written code, all reviewed by people** (February 2026). By November the agents opened about 9,000 a week. No defect rate is published.
- **Core Loop Architecture:**
  - Triggered from Slack (even via emoji reaction) or bug queues inside isolated, pre-warmed AWS EC2 **devboxes** connected to Stripe's internal MCP server (**Toolshed**).
  - **Blueprints:** hybrid state machines alternating rigid **deterministic code nodes** (git setup, context hydration, lint, typecheck, CI) with bounded **agentic reasoning loops** (writing code, fixing failures). At most two CI runs, then a person takes over.
  - **Adversarial review (`Gru`):** a second agent argues with the Minion about bugs, affected services and a smaller diff before anything reaches CI. Stripe says pull requests then merge 15 to 20 minutes faster on average. It is described in the talks, not in the posts ([notes on them](https://github.com/Chipagosfinest/software-factory/blob/main/docs/practitioners/stripe-minions.md)).

### Cursor: *Scaling Long-Running Autonomous Coding (FastRender) & Cloud Agents*
- **Source:** Cursor Research (`cursor.com/blog/scaling-agents`, `cursor.com/blog/cloud-agent-lessons`)
- **Headline Receipt:** Hundreds of concurrent agents wrote **over 1 million lines of code in about a week** (Cursor's figure; outsiders disputed how well it built and how much was from scratch) building **FastRender**, a demo web browser. A [code analysis firm](https://www.softwareimprovementgroup.com/blog/quality-of-fastrender/) scored its maintainability 1.3 out of 5. Separately, Cursor says its **Cloud Agents** wrote [more than 40%](https://cursor.com/blog/cloud-agent-lessons) of its own pull requests in June 2026 and [more than half](https://cursor.com/blog/cloud-agent-environment) by the end of July.
- **Core Loop Architecture:**
  - Flat self-coordination (shared lockfiles) failed due to lock contention, deadlocks, and risk-aversion.
  - What they kept: **a root planner → sub-planners → isolated workers**. In February 2026 Cursor [removed the judge and the integrator](https://cursor.com/blog/self-driving-codebases), because the simpler system worked better. Its [new swarm](https://cursor.com/blog/agent-swarm-model-economics) of July 2026 has several reviewers that each look at something different.

### Ramp: *Inspect*
- **Source:** Ramp Builders Blog (`builders.ramp.com`)
- **Headline Receipt:** In October 2026 Ramp said its background coding agent **Inspect** made [**74% of its merged pull requests**](https://ramp.com/blog/introducing-inspect), and began to sell it.
- **Core Loop Architecture:**
  - Runs asynchronously in cloud sandboxed VMs (Modal + Cloudflare Durable Objects), triggered from Slack, GitHub, and Linear.
  - **Closed-loop verification:** queries real Datadog/Sentry telemetry and LaunchDarkly flags for backend fixes, and boots live previews to visually inspect screenshots for frontend changes before opening a PR.

### Spotify: *Honk & Fleet Management*
- **Source:** Spotify Engineering (`engineering.atspotify.com`)
- **Headline Receipt:** Spotify counts **more than 1,500 merged agent pull requests** by November 2025, and says migrations took 60 to 90% less time than by hand. It now merges 1,000 in about 10 days. In one later migration it gave up on one of three frameworks, because the code varied too much.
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
  - **Google Migrations:** across 39 real migrations / 595 changelists / 93,574 edits, **74.45%–80% of landed code was AI-authored** with **~50% faster completion**. In May 2026 Google said three kinds of agent moved YouTube models from TensorFlow to JAX [6.4 to 8 times faster than by hand](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax). That is another kind of migration, so not a trend.
  - **Gemini 4 Neon Swarms (Antigravity):** native coordinator + isolated worktrees + parallel workers driving 3h–24h autonomous optimization runs (NBR wire bytes, mobile latency, Lean math).

### Cloudflare, Augment & Factory
- **Cloudflare (`vinext` & CI Reviewer):** Engineering manager Steve Faulkner rebuilt the Next.js API surface on Vite in **1 week (~800 coding sessions, ~$1,100 in tokens)** ([`cloudflare/vinext`](https://github.com/cloudflare/vinext), 9.4k★, [blog](https://blog.cloudflare.com/vinext/)); Cloudflare also runs an AI Code Reviewer in GitLab CI keeping `AGENTS.md` synced alongside code changes.
- **StrongDM ([*Software Factory*](https://factory.strongdm.ai/) & `attractor`):** The idea that others call a "dark factory": *"Code must not be written by humans. Code must not be reviewed by humans."* Uses a **Digital Twin Universe** (local clones of Okta, Jira, Slack, Google Workspace) plus **Scenarios**, often stored *outside* the codebase, as the test of whether users would be satisfied. No defect rates are published ([`strongdm/attractor`](https://github.com/strongdm/attractor), pure NLSpecs). In November 2026 its builder [said factories suit products that already have users](https://ai.engineer/code/2026/talks/justin-mccarthy), not new ideas.
- **LangChain (*Improving Deep Agents with Harness Engineering*):** Boosted the exact same base model (`gpt-5.2-codex`) on **Terminal-Bench 2.0** from **52.8% (outside Top 30) → 66.5% (Top 5)** by changing only the harness: prompt guidance, context about the environment, time warnings, reasoning budget, `PreCompletionChecklistMiddleware` (a last check before exit) and `LoopDetectionMiddleware` (breaking doom loops). The [post](https://langchain.com/blog/improving-deep-agents-with-harness-engineering) does not say how much each one added.
- **Airbnb (*Accelerating Large-Scale Test Migration with LLMs*):** Migrated **~3,500 React test files** from Enzyme to React Testing Library in **6 weeks** (vs 1.5 years estimated) using a per-file state-machine pipeline (`Refactor → Jest → Lint/TS → Done`) with error-feedback retry loops and 40k–100k token rich context.
- **Mitchell Hashimoto (*Ghostty*):** *"My AI Adoption Journey"* Step 5 ("Engineer the Harness"), every agent mistake gets a fix in the tools or in `AGENTS.md`, paired with research and triage agents started in the last 30 minutes of the day.
- **Augment Code (Cosmos):** cut large-PR review from **6–7 hours → 45 minutes**, time-to-first-RCA **30m → 6m**, handling **81.3%** of incidents (`augmentcode.com/blog`).
- **Factory:** in November 2026 it said standing [Workstreams](https://ai.engineer/code/2026/talks/luke-alvoeiro) replace its one-shot Missions. A mission planned everything up front, and review at each milestone could grow it from about 60 features to over 200.
- **goose (begun at Block, now at the [Agentic AI Foundation](https://github.com/aaif-goose/goose)):** Open-source, model-agnostic MCP CLI agent packaging repeatable autonomous loops as portable recipes.

---

## Part 2: Notable Open-Source Repository Forensics

Working backwards from public repositories shows how real teams operationalize loops in Git:

| Repository | Stars | Loop Artifact Found in Repo | Key Takeaway |
|---|---|---|---|
| [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code) | 94k+ | `[NBR]` 16-PR swarm, `#22557` & `#49319` Thanos test snaps, `AGENTS.md` + `evals/` | Tag swarm PRs by campaign; enforce evals on agent-facing docs; verify every surface (`web`, `desktop`, `mobile`). |
| [`pingdotgg/ts-rust`](https://github.com/pingdotgg/ts-rust) | 1.7k+ | [Theo reported](../loops/02-performance-swarms.md#theo-ts-rust-binary-speed-swarm) that a 10-hour run shrank the binary from 47.44 to 7.97 MB. We could not find that build in the repo. | The separate core merged in [PR #215](https://github.com/pingdotgg/ts-rust/pull/215) was 12.19 MB. |
| [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) | 4.6k+ | 7 composable loop skills (`sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`) | Turn repeated human steering habits into tiny, explicit autonomy contracts. |
| [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch) | 101k+ | 3-file loop (`prepare.py` immutable, `train.py` editable, `program.md` human-owned) + `results.tsv` | One file, one fixed time budget, one ungameable metric = 100 experiments overnight. |
| [`Shopify/liquid`](https://github.com/Shopify/liquid/pull/2056) | 11k+ | PR #2056 reports “53% faster combined parse+render” and 61% fewer allocations after about 120 experiments. Combined time fell from 7,469 to 3,534 µs. | Render time alone fell by 20%. The PR remains open. |
| [`NVlabs/nanolize`](https://github.com/NVlabs/nanolize) | | Whole-repo rewrite-and-verify harness tested on React, llama.cpp, detectron2 | Cutting codebase token footprint in half compounds speed & accuracy for every future agent loop. |
| [`vercel-labs/deepsec`](https://github.com/vercel-labs/deepsec) | | Resumable `.deepsec/` state folder + `--max-cost-usd` / `--max-duration` + `revalidate` pass | Durable on-disk state + explicit cost/time caps make 24/7 security loops safe and resumable. |
| [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) | | `ralph-loop` Stop-hook plugin, `code-simplifier`, `code-modernization`, `claude-security`, `math-proof` | Stop hooks turn single-session agents into self-referential loops without external bash wrappers. |
| [`openclaw/openclaw`](https://github.com/openclaw/openclaw) | | `AGENTS.md`, `custodian-skills/`, `.ci-policy.md` | Peter Steinberger's repo demonstrating custodian automation skills & explicit CI policy contracts. |
| [`cloudflare/vinext`](https://github.com/cloudflare/vinext) | 9.4k+ | Next.js API rebuilt on Vite (~800 sessions, ~$1,100) | A public API and its tests can serve as the specification. They do not cover security: three days after launch [an outside company published 24 findings](https://www.hacktron.ai/blog/hacking-cloudflare-vinext). |
| [`strongdm/attractor`](https://github.com/strongdm/attractor) | 1.3k+ | Three natural-language specs, no source code | A coding agent can be shared as a specification that another agent builds from. |
| [`gastownhall/gastown`](https://github.com/gastownhall/gastown) & [`beads`](https://github.com/gastownhall/beads) | 19k / 29.5k | Mayor/Polecats/Witness/Refinery + Git-backed Beads ledger | The README claims 20 to 30 agents at once. In August 2026 the author said they had only ever used Gas Town to build itself, and that it [fell apart with Opus 4.7](https://simonwillison.net/2026/Aug/4/steve-yegge/). It is now retired, and Gas City replaces it. |
| [`obra/superpowers`](https://github.com/obra/superpowers) | | `subagent-driven-development`, `verification-before-completion` | "Rulings, not stalls", one review per task with two verdicts, and no claim of done without fresh evidence. |
| [`vercel-labs/ralph-loop-agent`](https://github.com/vercel-labs/ralph-loop-agent) | | Programmable AI SDK outer/inner Ralph loop + Sandbox | [No longer in development](https://vercel.com/labs): Vercel says modern harnesses now handle long loops. |

## What to check before you reuse a result

Match the number to the build, the workload and the step that was timed. For `ts-rust`, the fastest way to check which binary shipped is to open the merged PR. For Liquid, the benchmark table separates parsing from rendering. Keep both distinctions in your own run log so the next person can repeat the comparison.
