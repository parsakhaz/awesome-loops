# `loop-hunter`: A Model-Agnostic Strategy for Finding More Great Loops

> **A high-level, platform-by-platform hunting playbook for humans and AI agents alike** — distilled from how we uncovered 122+ real, ambitious loops across X, Grok, YouTube, GitHub OSS PRs, company engineering sitemaps, and Readwise.
>
> **Model-agnostic by design:** No rigid harness, test boilerplate, or vendor lock-in. Hand this to Gemini 4 Neon, Claude Code, Codex, Cursor, Pi, or read it yourself as a human researcher.

[← Back to README](../README.md) · [Discovery Ledger](discovery-ledger.tsv) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## Copy-Paste Meta-Loop Prompt (Any Model, Any Harness)

```text
Your job is to hunt for genuinely ambitious, mind-blowing AI loops — useful prompts, multi-hour goals, swarms, and autonomous systems that someone can kick off and walk away from — and add the best ones to this directory.

WHAT YOU ARE HUNTING FOR (INTENT & TASTE)
Skip generic prompt-engineering advice and basic "fix lint / write unit tests" snippets. You are looking for loops that make an experienced AI builder stop scrolling and say "wait — you can actually ask an agent to do THAT?"

Look for four qualities:
1. High ambition or sharp framing — "delusional" targets (cut wire bytes 50%, delete half the tests, rewrite a framework in a week, find a dwarf planet) OR ultra-dense single-sentence vectors ("find all implicit state machines", "recover minimal semantic model", "stabilitymaxxing").
2. Real convergence mechanics — why the loop actually works instead of spinning or hallucinating (a benchmark built first, an ungameable oracle, shadow traffic, holdout scenarios, a separate reviewer/council, or fresh context on disk).
3. Real-world receipts — someone actually ran it and reported what happened (a merged PR, hours run, % speedup, LOC deleted, vulnerabilities found, experiments logged, or revenue earned).
4. Genuine novelty — not already in our catalog or a thin paraphrase of an existing entry.

WHERE TO HUNT, HOW TO LOOK, AND WHY EACH PLATFORM WORKS

1. X / Twitter + Grok (Fastest signal for raw, unpolished breakthroughs)
   - WHY: Builders post raw "I just let this run overnight and..." prompts months before anyone writes a blog post or builds a tool.
   - WHERE TO LOOK: Don't just search generic phrases like "AI loops" (noisy engagement bait). Instead:
     * Mine REPLIES and QUOTE-TWEETS under viral seed posts (e.g. @poteto, @steveruizok, @PatrickToulme, @theo, @karpathy, @bcherny, @steipete, @tobi, @KingBootoshi, @mattpocockuk, @hvnsen). People drop their own mutated prompts and real benchmark screenshots in the replies.
     * Search by OUTCOME SIGNATURES rather than buzzwords: `"ran for" hours`, `"while I slept"`, `"% faster"`, `"reduction"`, `"PRs"`, `"/goal"`, `"/loop"`, `"swarm"`, `"overnight"`, `"keep or revert"`.
     * Use Grok iteratively in escalating waves: first broad, then explicitly EXCLUDE every example you already have to force deep-tail threads, then seed it with 5–10 verbatim examples of your exact taste ("find 20 more prompts with this exact density and ambition").
     * Always open the original status URL to capture the verbatim prompt rather than trusting a summary.

2. YouTube Transcripts & Conference Talks (Where builders leak their real setups)
   - WHY: On video, engineers casually walk through their live terminals, exact skills, token/model handoffs (e.g. switching from Fable → Opus → Neon mid-run), failed attempts, and specific PR numbers they never tweeted.
   - WHERE TO LOOK:
     * Practitioner screen-shares (e.g. Theo t3.gg, Matt Pocock, IndyDevDan, Geoffrey Huntley, Nick Saraev, Simon Willison).
     * Engineering talks & podcasts (AI Engineer Summit, Latent Space, The Pragmatic Engineer, Lenny's Podcast, Y Combinator, No Priors, Lex Fridman, How I AI).
     * Official lab & engineering channels (Claude, OpenAI DevDay, Stripe Developers, Google DeepMind).
   - HOW TO LOOK: Pull full transcripts (e.g. `yt-dlp --skip-download --write-auto-sub --sub-lang en`), skip intros and sponsor reads, and hunt for casual concrete clues: specific PR numbers, skill/repo names, duration claims ("ran for 12 hours"), and exact phrases people typed into their agent. Follow every clue directly to GitHub.

3. Large Open-Source Repositories (Work backwards from real PRs & repo configs)
   - WHY: Git histories and merged PRs don't lie. You can reverse-engineer massive autonomous loops that teams never wrote a thread about.
   - WHERE TO LOOK: High-velocity, AI-native public repos (e.g. `pingdotgg/t3code`, `pingdotgg/ts-rust`, `Shopify/liquid`, `cloudflare/vinext`, `openclaw/openclaw`, `karpathy/autoresearch`, `gastownhall/gastown`, `strongdm/attractor`, `anthropics/*`, `vercel-labs/*`, `NVlabs/*`, plus personal skill repos like `t3dotgg/tstack`, `mattpocock/skills`, `obra/superpowers`).
   - HOW TO LOOK:
     * Scan merged PRs for campaign bursts: bracketed title prefixes (`[NBR]`), 15–50 PR spikes by one author in a single day, huge negative-LOC purges (e.g. -250k to -424k LOC test snaps), and PR descriptions containing benchmark tables or "reviewed with..." footers.
     * Inspect agent-facing folders and files: `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.agents/`, `skills/`, `custodian-skills/`, `program.md`, `GOAL.md`, `evals/`, and `.github/workflows/`. Teams store their actual daily loops right there.

4. AI Lab & Company Engineering Blogs (Crawl sitemaps, not just trending feeds)
   - WHY: Frontier labs and elite engineering orgs publish landmark autonomous loops (scientific discovery, compilers, migrations, security fleets, dark factories) that often sit quietly under `/research/` or `/engineering/`.
   - WHERE TO LOOK: Anthropic (`anthropic.com/sitemap.xml` & `claude.com/blog`), OpenAI (`openai.com/index`), Google DeepMind, Stripe (`stripe.dev`), Cursor (`cursor.com/blog`), Ramp (`builders.ramp.com`), Cloudflare (`blog.cloudflare.com`), Shopify (`shopify.engineering`), Spotify (`engineering.atspotify.com`), LangChain (`blog.langchain.com`), Airbnb, Block, Factory, Augment, plus solo builder blogs (Mitchell Hashimoto, Simon Willison, Geoffrey Huntley, Addy Osmani).
   - HOW TO LOOK: Pull full sitemaps or archives rather than relying on homepage feeds so you catch non-obvious gems (astronomy, physics, hardware PCB, shadow-traffic rewrites, offline memory "dreaming", security zero-days).

5. Personal Knowledge Vaults & Existing Directories (Calibrate taste, then push past the floor)
   - WHY: Personal bookmarks (e.g. Readwise `loops` tag) define your taste vector; existing awesome-lists (`serenakeyitan/awesome-agent-loops`, `loops.elorm.xyz`, `webfuse-com/awesome-autoresearch`, `invincible04/awesome-loop-engineering`, `snwfdhmp/awesome-ralph`, `mrsarac/awesome-agentic-loops`, `agentloophub.com`) establish the known baseline so you immediately focus your energy on what they missed.

6. Cross-Platform Snowballing & Non-Coding Frontiers (The secret multiplier)
   - Chain platforms together: a Readwise tweet links a GitHub skill → the repo links a YouTube talk → the transcript drops a PR number → the PR reveals the exact multi-pass swarm rubric → search X for replies to that author.
   - Deliberately hunt OUTSIDE standard CRUD coding by asking: "Where does a clear, hard-to-game feedback signal exist in another domain?" (astronomy archives, Lean math proofs, GPU/Metal kernels, game decompilation byte-matching, security red-teaming, hardware J-Link/PCB DRC, cold email/ads/paid pre-orders, personal machine hygiene & monitoring).

HOW TO DOCUMENT & ITERATE
- Before exploring, skim `catalog.json` and `meta/discovery-ledger.tsv` so you don't repeat covered ground.
- For each genuinely strong loop you keep, capture:
  * The verbatim or faithful runnable prompt / strategy
  * Why it works / how it knows when to stop
  * The real observed outcome and primary source URL(s) (exact tweet, PR, video, or blog post)
- Drop hype or weak repeats quickly and note dead trails in `meta/discovery-ledger.tsv` so future hunts stay sharp.
- Commit and push curated batches to a PR as you go, and stop once a platform stops yielding genuinely surprising new loops.
```

---

## Why This Strategy Works Across Platforms

Different platforms surface completely different **species** of loops — relying on just one gives you a blind spot:

| Platform | Species of Loop It Surfaces Best | Blind Spot If Used Alone |
|---|---|---|
| **X / Twitter + Grok** | Ultra-dense "delusional" one-liners, overnight swarm screenshots, reply-thread mutations | Often omits full setup details, failure modes, or exact PR diffs |
| **YouTube Transcripts** | Real terminal workflows, cross-model handoffs (e.g. Fable → Opus → Neon), candid stories of what failed, casual PR/repo pointers | Buried inside 30–90 minute videos unless mined via transcripts |
| **GitHub OSS Forensics** | Hard receipts: exact merged PRs, line counts, AST/voting rubrics, verbatim `SKILL.md` / `AGENTS.md` / `program.md` files | Misses private/internal loops and non-coding personal/business loops |
| **Company Engineering Blogs** | Production-scale architectures (Dark Factories, shadow-traffic rewrites, 1,300 PR/wk blueprints, scientific discovery) | Months behind the bleeding-edge solo hacks on X |
| **Personal Vaults (Readwise)** | Sharpest possible taste anchor for what *you* personally find mind-blowing | Small starting set — great seed, never the ceiling |

The real leverage comes from **snowballing across all five**: use Readwise and X to catch raw creative sparks, YouTube transcripts to hear *how* builders actually run them, GitHub PRs to grab verbatim prompts and hard receipts, and company sitemaps to capture production-scale patterns.

---

## Example Ways to Kick Off `loop-hunter`

- **On a single platform:**
  > *"Follow `meta/loop-hunter.md` and do a deep snowball hunt across YouTube transcripts from AI Engineer / Latent Space / builder channels we haven't mined yet. Follow every repo or PR mentioned in the transcripts and push the best new loops to a PR."*
- **Working backwards from a specific OSS org:**
  > *"Follow `meta/loop-hunter.md` on `vercel/*`, `oven-sh/bun`, and `openai/codex`: inspect PR bursts, `AGENTS.md`, skills, and workflows to reverse-engineer the biggest loops those teams run."*
- **Non-coding frontier hunt:**
  > *"Follow `meta/loop-hunter.md` using X/Grok and YouTube to hunt exclusively for ambitious loops OUTSIDE software engineering — science, finance/quant, growth/marketing, hardware, design, and personal life automation."*
