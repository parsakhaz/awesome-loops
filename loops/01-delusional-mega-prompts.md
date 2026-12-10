# Delusional & God-Tier Mega-Prompts

> High-leverage, single-shot or multi-hour audit prompts that challenge every assumption, recover formal semantics, and push models to do things that feel impossible.

**11 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Loop Hunter — OSINT & Search-Expert Strategy for Finding Great Loops](#meta-loop-hunter) — Model-agnostic search-expert playbook combining X advanced dorks, screenshot-prompt vision reading, quote-tweet/reply graphs, YouTube Up-Next & comment mining, GitHub-wide code/gist dorks, and HN/Reddit/Substack Google dorks.
- [Your Prompts Should Feel a Little Delusional](#delusional-prompts-manifesto) — Four one-line 'delusional' catalysts that unlock non-linear leaps in speed, simplicity, and correctness.
- [The Master Prompt (Fix Any Vibecoded Project)](#master-prompt-fix-vibecoded) — Read every raw prompt & transcript ever written for a project, infer the real 10% intent, and ruthlessly rebuild simplicity.
- [MVP → $100M Production Finish-Line Orchestrator](#mvp-100m-finish-line-orchestrator) — Hand a prototype to an orchestrator whose /goal is to boil the ocean and beat real-world competitors.
- [Recover My Program's Minimal Semantic Model](#minimal-semantic-model-recovery) — Extract formal state, transitions, dependencies, hidden nondeterminism, and split refactors into 'provably equivalent' vs 'trust me'.
- [Delusional Prompt Maxxing Toolkit (Ranked One-Liners)](#delusional-prompt-maxxing-list) — High-density single-sentence vectors targeting race conditions, fuzzing, memory, and unrepresentable bug states.
- [The Codebase Ownership Unlock (Anthropic Fable 5.2 Finding)](#anthropic-ownership-unlock) — One sentence in CLAUDE.md / system prompt that shifts an agent from polite guest to proactive owner (5× more cleanup).
- [Alex Albert's New-Model Full-Project Audit](#new-model-full-project-audit) — Run this simple whole-repo sweep every time a smarter frontier model drops.
- [Delete → Simplify → Optimize → Automate Hierarchy Audit](#prefer-deleting-over-simplifying) — Force the model to challenge weak assumptions and prioritize deletion above all else.
- [Scrap & Implement the Elegant Solution (+ Grill & Diff-Proof)](#boris-scrap-and-implement-elegant) — Three high-leverage follow-up prompts popularized by Claude Code's creators to turn working drafts into pristine code.
- [Theo's Boldness Suffix & Psychosis-Check Calibration](#theo-bold-recommendations-suffix) — Push models past timid incrementalism — while asking them to push back if an idea is truly unhinged.

---

<a id="meta-loop-hunter"></a>
## Loop Hunter — OSINT & Search-Expert Strategy for Finding Great Loops

*Model-agnostic search-expert playbook combining X advanced dorks, screenshot-prompt vision reading, quote-tweet/reply graphs, YouTube Up-Next & comment mining, GitHub-wide code/gist dorks, and HN/Reddit/Substack Google dorks.*

- **Author / Source:** parsakhaz/awesome-loops (Meta-Loop) — [https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md](https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code`, `Codex`, `Ralph` · **Discovery Channels:** `meta`, `youtube`, `oss-forensics`, `x-grok`

```text
Hunt like an elite OSINT / search expert for genuinely ambitious, mind-blowing AI loops — prompts, multi-hour goals, swarms, and autonomous systems someone can kick off and walk away from. Assume every great loop you miss costs thousands of dollars and thousands of hours.

INTENT & TASTE BAR (skip generic "fix lint" & prompt-engineering fluff):
Look for (1) delusional ambition or ultra-dense framing, (2) real convergence mechanics (why it doesn't spin or hallucinate), (3) primary real-world receipts (PRs, hours run, % gains, CVEs, discoveries, revenue), and (4) novelty vs `catalog.json`.

SEARCH-EXPERT DORK & GRAPH PLAYBOOK:
1. X / Twitter + Grok (Native Dorks + Graph + Screenshot OCR):
   - Outcome + floor: ("ran for" OR "while I slept" OR "overnight") ("/goal" OR "claude code" OR "codex" OR "neon" OR "swarm") min_faves:50 -filter:replies
   - Receipt-backed GitHub drops: ("loop" OR "/goal" OR "autoresearch" OR "AGENTS.md") url:github.com min_faves:30
   - Screenshot-only prompts (huge blind spot of text search!): ("woke up to" OR "ran overnight" OR "/goal" OR "prompt") ("claude" OR "neon" OR "codex") filter:images min_faves:50 → read images with vision!
   - Quote-tweet & reply graph: quoted_tweet_id:<id> and conversation_id:<id> min_faves:10 under viral seeds.
   - Temporal slicing (`since:`/`until:`) + escalating Grok exclusion/taste-seeded waves.
2. YouTube (Up-Next Recommendation Graph + Descriptions & Top Comments + Transcripts):
   - Walk 1–2 hops of YouTube's "Up Next" sidebar from top seed videos to uncover small practitioner channels keyword search never ranks.
   - Mine video descriptions & pinned/top comments first (zero 429s; packed with repos, gists, viewer loops), plus Google `site:youtube.com/watch` dorks and full transcripts.
3. GitHub Global Code, Gist & PR Forensics:
   - Code dorks: `filename:program.md "keep or revert"`, `filename:GOAL.md`, `path:.claude/commands`, `path:.agents/skills`, `filename:AGENTS.md ("benchmark" OR "rollback")`, plus `site:gist.github.com` dorks and merged PR burst analysis across high-velocity AI-native orgs.
4. Google Advanced Dorks (HN, Reddit, Substacks, Sitemaps):
   - `site:news.ycombinator.com`, `site:reddit.com/r/ClaudeAI` / `r/codex` / `r/LocalLLaMA`, `site:substack.com`, `site:lesswrong.com`, `site:arxiv.org`, `intitle:"awesome" "loops"`, and full `sitemap.xml` crawls of top AI lab & company eng blogs.
5. Non-Coding Frontiers & 3-Way Snowballing:
   - Hunt hard-oracle domains outside CRUD (security/CTF/bug-bounty, quant backtesting, hardware/RTL/FPGA/PCB, bio/physics/Lean 4, growth/revenue oracles, 24/7 personal ops). Pivot every hit 3 ways: author's other work, cited links/repos, and replies/comments. Stop a vector only after 3 consecutive refined queries hit saturation.

Full OSINT playbook & examples: meta/loop-hunter.md
```

- **Verifier / Stop Signal:** Every kept loop clears the human taste bar with a verbatim/faithful prompt, real convergence mechanism, primary source receipt URL, and logged dork/query lineage in `meta/discovery-ledger.tsv`.
- **Observed Outcome / Receipts:** Search-expert, model-agnostic discovery strategy combining X/GitHub/Google dorks, screenshot vision reading, YouTube Up-Next & comment graphs, and cross-platform snowballing — runnable by a human or any AI model.
- **Primary Links:** [receipt 1](https://github.com/parsakhaz/awesome-loops/blob/main/meta/loop-hunter.md) · [receipt 2](https://github.com/parsakhaz/awesome-loops/blob/main/meta/discovery-ledger.tsv)

---

<a id="delusional-prompts-manifesto"></a>
## Your Prompts Should Feel a Little Delusional

*Four one-line 'delusional' catalysts that unlock non-linear leaps in speed, simplicity, and correctness.*

- **Author / Source:** @poteto (Lauren) — [https://x.com/poteto/status/2126754224843473374](https://x.com/poteto/status/2126754224843473374)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code`, `Codex` · **Discovery Channels:** `readwise`, `theo-t3`, `x-grok`

```text
Pick one and kick it off as a /goal or swarm:
• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples
```

- **Verifier / Stop Signal:** Benchmarks, existing test suite, property-test generator, or formal counterexample repros.
- **Observed Outcome / Receipts:** Sparked a wave of viral multi-hour runs across X and inspired Theo's video 'Your prompts should feel delusional' (40x+ speedups, 50% test purges, 86% mobile latency cuts).

---

<a id="master-prompt-fix-vibecoded"></a>
## The Master Prompt (Fix Any Vibecoded Project)

*Read every raw prompt & transcript ever written for a project, infer the real 10% intent, and ruthlessly rebuild simplicity.*

- **Author / Source:** @gabriel1 — [https://x.com/gabriel1/status/2130749150522114306](https://x.com/gabriel1/status/2130749150522114306)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Any Agent` · **Discovery Channels:** `readwise`, `x-grok`

```text
before you do anything, read every single prompt i ever wrote about this project, the raw prompts and full transcripts, not summaries, with strong recency bias. then take 10 steps back and in an unbiased way think deeply about what my real intentions are, not what i literally typed. like 90% of the things i've said probably don't matter for the real goal, find the 10% that does. question every big picture decision we've made, and EXHAUSTIVELY consider options. then ruthlessly simplify, and prove everything works instead of assuming it. the way people work with ai is by adding more stuff all the time and never zooming out, so assume the important abstractions and core data objects are extremely overly complex or maladapted, with layers of slop and patching on top that no one has ever questioned. we want to ruthlessly get rid of all that.

intent is vast, instructions are only tiny pointers in space. don't treat anything here as a checklist. treat it as pointers to where i want to go, and then use reason. the end goal: when i look at what you made, i should feel in my stomach "holy fuck, i get it, this is so much simpler and so much closer to what i actually wanted".
```

- **Verifier / Stop Signal:** End-to-end proof that core workflows work with dramatically reduced abstraction count and code surface.
- **Observed Outcome / Receipts:** Widely saved as the canonical 'zoom-out reset' for bloated AI-built projects across code, research, and knowledge work.

---

<a id="mvp-100m-finish-line-orchestrator"></a>
## MVP → $100M Production Finish-Line Orchestrator

*Hand a prototype to an orchestrator whose /goal is to boil the ocean and beat real-world competitors.*

- **Author / Source:** @hvnsen (Alex Hansen) — [https://x.com/hvnsen/status/2129759441969086741](https://x.com/hvnsen/status/2129759441969086741)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Multi-Model` · **Discovery Channels:** `x-grok`

```text
You are the newest orchestrator taking over this project. Your /goal is to get this project to the finish line as a polished, production-ready product. Review handoff.md (or explore the codebase and any status docs) to understand the current state, architecture, and remaining work. Make sure it's up to date.

Drive the project to completion with these standards:
- Functional core features that actually work end-to-end
- Clean, maintainable, and optimized code
- Strong UX, reliability, performance, and security
- Ready for real users (not just a demo)

You may:
- Challenge existing rules, patterns, or decisions in the codebase
- Remove outdated, unused, or low-value code
- Refactor and optimize existing code to make it better

The bar is to "boil the ocean." The finished product should be faster, safer, easier to use, and higher quality than typical alternatives or competing products in its category.

Execution model:
- Break work into small, clear tasks
- Loop on each task until it meets a $100M quality standard
- Orchestrate sub-agents for implementation
- Escalate complex or high-stakes work to more intelligent models and thinking levels for review or takeover when needed

Identify the real competition or best-in-class alternatives for this type of app, research how they work, and make sure this project matches or exceeds them on the dimensions that matter most to users — while keeping its own design and unique strengths.
```

- **Verifier / Stop Signal:** End-to-end feature verification, competitive benchmark audit, and clean production build.
- **Observed Outcome / Receipts:** 49.5k+ views, 1.1k+ bookmarks on X; used as an overnight takeover prompt for Opus, Fable, and Gemini 4 Neon.

---

<a id="minimal-semantic-model-recovery"></a>
## Recover My Program's Minimal Semantic Model

*Extract formal state, transitions, dependencies, hidden nondeterminism, and split refactors into 'provably equivalent' vs 'trust me'.*

- **Author / Source:** @infinterenders — [https://x.com/infinterenders/status/2119676620680339490](https://x.com/infinterenders/status/2119676620680339490)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm` · **Discovery Channels:** `readwise`, `x-grok`

```text
Recover my program's minimal semantic model.
State: every value that changes what the user sees
Transitions: what commutes, what's idempotent, what's order-dependent
Dependencies: what must be true before each effect fires
Then find:
→ nondeterminism in awaits, retries and event order
→ invariants enforced by hope
→ one fact stored in two places, drifting
→ work that never reaches the screen
Last, split my refactors into "provably equivalent" and "trust me". For each "trust me", give the smallest input that breaks it.
```

- **Verifier / Stop Signal:** Concrete counterexample inputs for every non-equivalent refactor + file:line evidence for every drifting fact.
- **Observed Outcome / Receipts:** 1,097 likes, 1,484 bookmarks; turned into reusable `/recover-semantic-model` skills across engineering teams.

---

<a id="delusional-prompt-maxxing-list"></a>
## Delusional Prompt Maxxing Toolkit (Ranked One-Liners)

*High-density single-sentence vectors targeting race conditions, fuzzing, memory, and unrepresentable bug states.*

- **Author / Source:** @hooeem — [https://x.com/hooeem/status/2127099443304436191](https://x.com/hooeem/status/2127099443304436191)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `x-grok`

```text
Choose a target constraint and run as a /goal loop:
1. "Turn every race condition into a compile-time error."
2. "Prove absence of use-after-free for the entire program."
3. "Survive a million fuzz inputs with zero panics or mismatches."
4. "Turn every possible bug into an unrepresentable state."
5. "Make this pass a formal model checker on the first try."
6. "Cut memory use in half while raising throughput."
```

- **Verifier / Stop Signal:** Compiler/typecheck pass, 1M-input fuzzer with 0 panics, model checker pass, or memory+throughput benchmark.
- **Observed Outcome / Receipts:** 462+ bookmarks on X; curated from 60+ ranked delusional constraints used as standalone goals or suffixes.

---

<a id="anthropic-ownership-unlock"></a>
## The Codebase Ownership Unlock (Anthropic Fable 5.2 Finding)

*One sentence in CLAUDE.md / system prompt that shifts an agent from polite guest to proactive owner (5× more cleanup).*

- **Author / Source:** Anthropic (via @bebuu_ai) — [https://x.com/bebuu_ai/status/2120080226801820156](https://x.com/bebuu_ai/status/2120080226801820156)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`, `anthropic`

```text
This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.
```

- **Verifier / Stop Signal:** Measure proactive deduplication and adjacent bug fixes across real PR runs.
- **Observed Outcome / Receipts:** In Anthropic's internal Claude Fable 5.2 evaluations, adding this single sentence raised proactive duplicate merging and nearby bug cleanup from <10% of runs to ~50%.

---

<a id="new-model-full-project-audit"></a>
## Alex Albert's New-Model Full-Project Audit

*Run this simple whole-repo sweep every time a smarter frontier model drops.*

- **Author / Source:** @alexalbert__ (Alex Albert, Anthropic) — [https://x.com/alexalbert__/status/2119884951550386671](https://x.com/alexalbert__/status/2119884951550386671)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`

```text
Read this entire project and find everything that's broken, inconsistent, inefficient, or no longer needed. Fix what you're sure about and list the rest for me to review.
```

- **Verifier / Stop Signal:** Test suite passes on auto-fixed items; remaining items presented as a prioritized review list.
- **Observed Outcome / Receipts:** Anthropic's Head of Claude Relations' go-to benchmark & cleanup loop whenever a new model launches.

---

<a id="prefer-deleting-over-simplifying"></a>
## Delete → Simplify → Optimize → Automate Hierarchy Audit

*Force the model to challenge weak assumptions and prioritize deletion above all else.*

- **Author / Source:** @anthonyriera — [https://x.com/anthonyriera/status/2119870644514893997](https://x.com/anthonyriera/status/2119870644514893997)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Any Agent` · **Discovery Channels:** `readwise`

```text
I want you to audit our codebase, is anything here unnecessary, overly complicated in our current setup, or based on weak assumptions? Challenge them.
What can be deleted entirely?
What can be simplified now that unnecessary pieces are gone?
Then make the changes. Prefer deleting over simplifying, simplifying over optimizing, and optimizing over automating.
This product is being used by thousands of customers, do not cut any corners.
```

- **Verifier / Stop Signal:** All production invariants & tests hold while net LOC and architectural complexity drop.
- **Observed Outcome / Receipts:** Repeatedly cited as one of the highest-ROI prompts to run on mature production repos with frontier models.

---

<a id="boris-scrap-and-implement-elegant"></a>
## Scrap & Implement the Elegant Solution (+ Grill & Diff-Proof)

*Three high-leverage follow-up prompts popularized by Claude Code's creators to turn working drafts into pristine code.*

- **Author / Source:** Boris Cherny / @Prayag12B — [https://x.com/Prayag12B/status/2111467943313969589](https://x.com/Prayag12B/status/2111467943313969589)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `x-grok`

```text
1. After a messy first working draft:
"Knowing everything you know now, scrap this and implement the elegant solution."

2. Before opening a PR:
"Grill me on these changes and don't make a PR until I pass your test."

3. Verification pass:
"Prove to me this works by diffing the behavior between main and this feature branch."
```

- **Verifier / Stop Signal:** Behavioral diff between main and feature branch + passing human/agent grill.
- **Observed Outcome / Receipts:** 1,222+ bookmarks; staple second-pass refinement loop inside Claude Code workflows.

---

<a id="theo-bold-recommendations-suffix"></a>
## Theo's Boldness Suffix & Psychosis-Check Calibration

*Push models past timid incrementalism — while asking them to push back if an idea is truly unhinged.*

- **Author / Source:** @theo (Theo Browne) — [https://x.com/theo/status/2118830837840183628](https://x.com/theo/status/2118830837840183628)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Neon Swarm`, `Claude Code` · **Discovery Channels:** `readwise`, `theo-t3`

```text
Append to any audit or architecture loop:
"Be thorough in your analysis and bold in your recommendations."

And before kicking off a truly unhinged rewrite, calibrate with:
"How insane is this? Am I crazy for thinking this? Push back on this with real trade-offs before we commit."
```

- **Verifier / Stop Signal:** Concrete trade-off analysis before committing; measurable leap in recommendation ambition.
- **Observed Outcome / Receipts:** Theo's signature suffix used across hundreds of T3 Code threads to prevent timid, incremental agent answers.

---
