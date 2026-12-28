# How we find and check loops

We trace each prompt to its source, check what the author ran and record what a reader can verify. These six channels describe the initial search. The [discovery ledger](meta/discovery-ledger.tsv) records later queries and gaps.

[← Back to README](README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## The 6 Discovery Channels

### 1. Personal Readwise Seed Baseline (`loops` & `loop` tags)
- Queried both Readwise v2 highlights and Readwise Reader v3 documents tagged `loops` / `loop` using an encrypted local secret lease (zero credentials ever written to disk or committed).
- Started with **29 saved X posts and threads** about coding prompts, autonomous tools and scientific research.

### 2. Three Creative Grok + Live X Browser Sweeps (258+ X Sources)
- Used an authenticated browser session on X + Grok to run **three progressively deeper sweeps**:
  1. **Broad ambitious loop sweep (95 sources):** `/goal`, `/loop`, `/schedule`, Gemini 4 Neon swarms, Codex `/goal`, Ralph loops, Karpathy autoresearch.
  2. **Deep non-obvious & Nov–Dec 2026 swarm sweep (82 sources):** Replies/quote-tweets on `@PatrickToulme`'s NBR thread, `@theo`'s Neon posts, Karpathy autoresearch outside ML (Liquid, game decomp, cryptography/ZK, aircraft design, 3D shaders, Metal 4 inference, Lean 4 math swarms, autonomous red-teaming).
  3. **Readwise-seeded "god-tier delusional prompt" sweep (81 sources):** Explicitly excluded the Readwise baseline to surface 20+ additional high-bookmark X prompts (`@KingBootoshi`'s golden-path TLA+ lock, `@hooeem`'s delusional maxxing list, `@thekitze`'s adversarial Staff+ security audit & homelab Python→Go rewrite, `@pontusab`'s dead-weight purge, `@hvnsen`'s $100M finish-line orchestrator, `@Prayag12B` / Boris Cherny's elegance pass, `@emanueledpt`'s legacy purge).
- Verified key viral tweets directly in the live X DOM to capture **verbatim, unparaphrased prompts**.

### 3. Theo (`t3.gg`) Video Transcript Mining (18 Videos)
- Enumerated Theo's YouTube channel (`UCbRP3c757lWg9M-U7TyEkXA`) and downloaded full English transcripts for **18 recent videos** covering Gemini 4 Neon, delusional prompts, AI harnesses, agent skills, UI hill-climbing, Claude Code PR review, and `ts-rust`.
- Extracted exact workflows, timelines, token/limit handoffs, and concrete PR numbers mentioned in passing (e.g., PR `#22557`, `#24899`, `#49160`, `#49319`, the 3h 17m `[NBR]` swarm, the 12h -86% mobile overhaul, and the 18h UI `council` hill-climb).

### 4. GitHub PR & Repo Forensics (Working Backwards From Production OSS)
- Inspected **500+ PRs by `t3dotgg`** and team bursts in [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code), plus [`pingdotgg/ts-rust`](https://github.com/pingdotgg/ts-rust) and all 7 loop skills inside [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack).
- Inspected primary PR receipts and loop harnesses in other notable public repositories:
  - [`Shopify/liquid#2056`](https://github.com/Shopify/liquid/pull/2056) (Tobi Lütke's ~120-experiment autoresearch PR)
  - [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch) (`README.md` + `program.md`)
  - [`NVlabs/nanolize`](https://github.com/NVlabs/nanolize) & [`vercel-labs/deepsec`](https://github.com/vercel-labs/deepsec)
  - [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) (`ralph-loop`, `code-simplifier`, `claude-security`)
  - [`openclaw/openclaw`](https://github.com/openclaw/openclaw) (`AGENTS.md`, `custodian-skills/`)

### 5. Company Engineering Blog & Sitemap Crawl (Anthropic + Industry Leaders)
- Checked 518 URLs in Anthropic’s sitemap for [research and engineering posts](companies/anthropic.md), including reports on scientific discovery, long-running agents and code review.
- Cross-referenced production loop blogs from **OpenAI** (Harness Engineering), **Stripe** (Minions & Gru), **Cursor** (FastRender & Cloud Agents), **Ramp** (Inspect), **Spotify** (Honk), **Shopify**, **Google/DeepMind**, **Cloudflare**, **Augment**, and **Factory**.

### 6. Audit & Synthesis of Existing Awesome-Loops Directories
- Compared entries against these directories to find duplicates and trace prompts to their authors.
  - [`serenakeyitan/awesome-agent-loops`](https://github.com/serenakeyitan/awesome-agent-loops)
  - [`loops.elorm.xyz/loops`](https://loops.elorm.xyz/loops) (42 loops parsed)
  - [`webfuse-com/awesome-autoresearch`](https://github.com/webfuse-com/awesome-autoresearch)
  - [`invincible04/awesome-loop-engineering`](https://github.com/invincible04/awesome-loop-engineering)
  - [`ChaoYue0307/awesome-loop-engineering`](https://github.com/ChaoYue0307/awesome-loop-engineering)
  - [`snwfdhmp/awesome-ralph`](https://github.com/snwfdhmp/awesome-ralph)
  - [`rudy2steiner/awesome-agent-loops`](https://github.com/rudy2steiner/awesome-agent-loops) / [`agentloophub.com`](https://www.agentloophub.com/) (27 loops) & [`mrsarac/awesome-agentic-loops`](https://github.com/mrsarac/awesome-agentic-loops)

---

## Documentation & Quality Standard

We record five things for each entry.

1. A runnable prompt, with any edits marked.
2. The check that ends the run, or a warning if the source gave no limit.
3. A link to the original source and the outcome, if one was published.
4. **Evidence Grade**: `measured`, `reported`, `vendor` or `recipe`, defined in [CONTRIBUTING.md](CONTRIBUTING.md). Added on December 24, 2026, when we reopened the sources of older entries and found that some outcomes described popularity, or a hope, instead of a result.
   Many sources are posts on X. On December 24, 2026 we read them through a public copy service, not on X itself. Open the link to confirm the wording.
5. **Structured Metadata**: `category`, `ambition` tier (`delusional`, `moonshot`, `frontier`, `high`, `production`, `everyday`), `runtimes`, `channels`, and `tags` powering both the Markdown directory and the interactive GitHub Pages site (`docs/index.html`).

[The generator](scripts/build_catalog.py) validates the entries and builds both JSON files and the seven Markdown lists. [Contributor checks](CONTRIBUTING.md#how-to-add-a-loop) cover rebuilding and comparing them. The [scheduled hunt](meta/pane-loop-prompt.md) runs at 9 AM local time on days 1, 4, 7 and so on, starting over each month (`0 9 */3 * *`).
