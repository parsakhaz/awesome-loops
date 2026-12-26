# Methodology: How We Discovered, Reverse-Engineered & Verified These Loops

This repository was built deliberately from **primary sources and verifiable receipts**, not a recycled link dump. Below is the exact multi-channel discovery and verification pipeline used to assemble `parsakhaz/awesome-loops`.

[← Back to README](README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## The 6 Discovery Channels

### 1. Personal Readwise Seed Baseline (`loops` & `loop` tags)
- Queried both Readwise v2 highlights and Readwise Reader v3 documents tagged `loops` / `loop` using an encrypted local secret lease (zero credentials ever written to disk or committed).
- Extracted **29 saved primary X threads/posts** verbatim: establishing the core taste bar: high-leverage "delusional" mega-prompts (`@poteto`, `@steveruizok`, `@gabriel1`, `@daniellockyer`, `@mattpocockuk`, `@brian_lovin`, `@alexalbert__`, `@anthonyriera`, `@infinterenders`, `@trevin`, `@_dylanga`), autonomous tools (`NVlabs/nanolize`, `vercel-labs/deepsec`, `EL4CTEO/fast-anything`, `Illyism/seo-skills`), and landmark scientific prompts (Anthropic's Dwarf Planet discovery).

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
- Pulled Anthropic's full sitemap (`anthropic.com/sitemap.xml`, 518 URLs) and fetched primary research & engineering posts directly: ensuring we captured not just the well-known harness posts, but also late-2026 breakthroughs (*Dwarf Planet*, *Nine Loops*, *Black Hole Physics*, *BootLoops / Claude-Shaped Science*, *Diode Electronics PCB*, *16-Claude C Compiler*, *Dreaming Agent Memory*, *Messages API → Rust*, *Multi-Agent PR Review*, *Mozilla Firefox Security*, *Project Glasswing*, *Auto Mode*, *Managed Agents*).
- Cross-referenced production loop blogs from **OpenAI** (Harness Engineering), **Stripe** (Minions & Gru), **Cursor** (FastRender & Cloud Agents), **Ramp** (Inspect), **Spotify** (Honk), **Shopify**, **Google/DeepMind**, **Cloudflare**, **Augment**, and **Factory**.

### 6. Audit & Synthesis of Existing Awesome-Loops Directories
- Audited and extracted structured data from 8 existing directories so we build *beyond* them instead of duplicating them:
  - [`serenakeyitan/awesome-agent-loops`](https://github.com/serenakeyitan/awesome-agent-loops)
  - [`loops.elorm.xyz/loops`](https://loops.elorm.xyz/loops) (42 loops parsed)
  - [`webfuse-com/awesome-autoresearch`](https://github.com/webfuse-com/awesome-autoresearch)
  - [`invincible04/awesome-loop-engineering`](https://github.com/invincible04/awesome-loop-engineering)
  - [`ChaoYue0307/awesome-loop-engineering`](https://github.com/ChaoYue0307/awesome-loop-engineering)
  - [`snwfdhmp/awesome-ralph`](https://github.com/snwfdhmp/awesome-ralph)
  - [`rudy2steiner/awesome-agent-loops`](https://github.com/rudy2steiner/awesome-agent-loops) / [`agentloophub.com`](https://www.agentloophub.com/) (27 loops) & [`mrsarac/awesome-agentic-loops`](https://github.com/mrsarac/awesome-agentic-loops)

---

## Documentation & Quality Standard

Every entry in `catalog.json` and `loops/*.md` is normalized to the same high-signal schema:

1. **Verbatim or faithful runnable prompt/contract**: ready to copy-paste straight into Gemini 4 Neon / Antigravity, Claude Code, Codex, or any coding agent.
2. **Explicit Verifier / Stop Signal**: how the loop proves "done" without self-grading vibes.
3. **Observed Outcome & Primary Receipts**: real PR numbers, measured speedups/reductions, or published engineering numbers, linked directly to primary sources.
4. **Evidence Grade**: `measured`, `reported`, `vendor` or `recipe`, defined in [CONTRIBUTING.md](CONTRIBUTING.md). Added on December 24, 2026, when we reopened the sources of older entries and found that some outcomes described popularity, or a hope, instead of a result.
   Many sources are posts on X. On December 24, 2026 we read them through a public copy service, not on X itself. Open the link to confirm the wording.
5. **Structured Metadata**: `category`, `ambition` tier (`delusional`, `moonshot`, `frontier`, `high`, `production`, `everyday`), `runtimes`, `channels`, and `tags` powering both the Markdown directory and the interactive GitHub Pages site (`docs/index.html`).

All generated files (`catalog.json`, `docs/catalog.json`, and `loops/01-*.md` through `loops/07-*.md`) are validated and built deterministically via [`scripts/build_catalog.py`](scripts/build_catalog.py).
