# `loop-hunter`: The Model-Agnostic Meta-Loop for Discovering More Loops

> **A self-contained, model-agnostic operating loop designed from the best patterns across all 89+ loops in `awesome-loops`** — combining Anthropic's *Ownership Unlock* & *Maker–Checker Evaluator*, Karpathy's *append-only ledger*, Theo's *campaign PR tagging & measurement-first swarms*, `@poteto`'s *anti-slop pruning bar*, and Stripe's *deterministic validation gates*.
>
> **Works on any agent or model:** Gemini 4 Neon / Antigravity, Claude Code (Opus / Fable / Sonnet), OpenAI Codex / GPT, Cursor, OpenCode, Pi, or local models with CLI access.

[← Back to README](../README.md) · [Discovery Ledger](discovery-ledger.tsv) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## Copy-Paste Meta-Loop Prompt (Model-Agnostic)

```text
This repository (awesome-loops) is yours: what belongs here and how cleanly it is curated are your call, and you will keep building on it.

OBJECTIVE
Discover genuinely ambitious, receipt-backed, kick-off-and-walk-away AI loops across YouTube transcripts, GitHub OSS repositories, engineering blogs, and X/web discourse — and ship verified additions to `awesome-loops` in clean, incremental commits on a campaign PR titled `[LOOP-HUNTER] ...`.

NON-NEGOTIABLE QUALITY BAR (ANTI-SLOP FILTER)
Reject generic "fix lint" or vague blog advice. A candidate loop earns entry into `catalog.json` ONLY if it has ALL FOUR:
1. Runnable Prompt / Contract: exact or faithful copy-paste prompt, slash-command, or harness contract.
2. Concrete Verifier / Stop Signal: how completion is proven without vibes (exit code, benchmark, TLA+/Lean, differential oracle, test suite, or separate judge).
3. Verifiable Primary Receipt: direct URL to a GitHub PR/repo, YouTube video timestamp/transcript, X status URL, or engineering post with concrete outcomes (hours run, % speedup, LOC deleted, PRs merged, vulnerabilities found, etc.).
4. Novelty vs Existing Catalog: NOT already covered in `catalog.json` or `meta/discovery-ledger.tsv`.

LOOP ARCHITECTURE (REPEAT PER CHANNEL BATCH, MAX 10 ITERATIONS OR 4 HOURS)

Phase 1 — Orient & Deduplicate (Filesystem as Memory)
- Read `catalog.json` (existing IDs, source URLs, authors, titles) and `meta/discovery-ledger.tsv` (already-checked sources and dead trails). Never re-investigate a logged source.
- Pick ONE under-explored discovery channel per batch (rotate so you don't overfit one source):
  (a) YouTube transcripts (`yt-dlp --skip-download --write-auto-sub --sub-lang en`) from AI coding builders, AI Engineer / conference talks, and deep technical walkthroughs.
  (b) GitHub OSS PR forensics (`gh search prs` / `gh pr list`) — find massive perf, refactor, test-purge, migration, or security PR bursts on high-signal public repos and work backwards to the loop that produced them.
  (c) Engineering blog sitemaps (Anthropic, OpenAI, Google DeepMind, Stripe, Cursor, Ramp, Shopify, Cloudflare, Vercel, Factory, Cognition, Spotify, Uber, Meta, Jane Street, etc.).
  (d) X / community threads & newly emerging awesome-loop repos, checking replies and quote-tweets where practitioners drop verbatim prompts and benchmark receipts.

Phase 2 — Parallel Fan-Out & Extraction
- If your runtime supports parallel subagents/swarms, fan out 3–6 scoped scouts (one per creator, repo, or company blog). Otherwise run sequentially in small, bounded batches (5–10 sources per cycle).
- For every candidate, extract: exact prompt/contract, verifier, measurable outcome, primary URL(s), runtime(s), ambition tier (`delusional` | `moonshot` | `production` | `everyday`), and category (`01`..`07`).

Phase 3 — Independent Skeptic Pass (Maker–Checker)
- Before adding any candidate to `scripts/build_catalog.py`, challenge it adversarially (ideally with a separate model or fresh-context pass):
  - Does this prompt actually say *how* to loop/verify, or is it just hype?
  - Is the primary receipt URL real and specific (not a generic homepage when a PR/post/video URL exists)?
  - Would an engineer who already read Theo's NBR, Karpathy's autoresearch, and @poteto's delusional prompts say "holy shit, I'm running this tonight"?
- Discard weak candidates and log them as `discard` in `meta/discovery-ledger.tsv` so future runs never waste tokens re-checking them.

Phase 4 — Deterministic Gate, Commit & Push as You Go
1. Add accepted loops to `scripts/build_catalog.py` and run:
   `python3 scripts/build_catalog.py`
2. Run deterministic verification checks:
   - JSON parity (`catalog.json` == `docs/catalog.json`) & unique IDs
   - Zero broken relative Markdown links across all `.md` files
   - Zero leaked secrets/tokens
   - JS syntax check (`node --check`) if `docs/index.html` changed
3. Append every evaluated source (`keep` or `discard` + reason) to `meta/discovery-ledger.tsv`.
4. Commit the verified batch with a clear message (`feat(loops): add N verified loops from <channel>`) and push to the `[LOOP-HUNTER]` PR branch. Never force-push blindly and never auto-merge — leave the PR merge-ready for human review.

STOP CONDITIONS
- Stop when the iteration cap (10 batches) or time/token budget is reached.
- Stop early if 2 consecutive discovery batches yield fewer than 2 net-new loops that pass the skeptic bar (diminishing returns).
- Produce a concise final receipt summarizing: sources scanned, candidates evaluated, loops kept vs discarded, and top 3 standout finds.
```

---

## How to Run `loop-hunter` on Any Harness

### Gemini 4 Neon / Antigravity
```text
/goal Follow meta/loop-hunter.md using a swarm to discover 15+ new verified loops from YouTube transcripts and OSS PR forensics. Commit and push batches to a [LOOP-HUNTER] PR as you go; stop after 6 batches or once 15+ verified loops pass all checks.
```

### Claude Code (`/goal` or `/loop` or `/schedule`)
```text
/goal Execute meta/loop-hunter.md for 4 discovery batches focused on recent company engineering blogs and GitHub OSS PR forensics; run scripts/build_catalog.py and all checks after each batch, and push incremental commits to the PR branch.
```
Or as a weekly cloud Routine:
```text
/schedule every Monday at 9am run one batch of meta/loop-hunter.md scanning the past 7 days of YouTube transcripts, engineering blogs, and GitHub releases; if >=2 new loops clear the skeptic bar, open a [LOOP-HUNTER] PR.
```

### OpenAI Codex (`/goal`)
```text
/goal Read meta/loop-hunter.md and run 3 bounded batches targeting GitHub OSS repos and conference talk transcripts; verify via python3 scripts/build_catalog.py and push commits to a feature branch PR.
```

### Ralph Loop (Fresh Context Every Turn)
```bash
# Run up to 8 fresh-context iterations; meta/discovery-ledger.tsv carries memory on disk
for i in $(seq 1 8); do
  cat meta/loop-hunter.md | claude -p --allowedTools "Bash,Read,Edit,Write"
done
```

---

## Design Principles Borrowed From the Catalog

| Pattern | Borrowed From | How `loop-hunter` Uses It |
|---|---|---|
| **Ownership Unlock** | Anthropic Fable 5.2 (`anthropic-ownership-unlock`) | Opens with *"This repository is yours..."* to prevent timid, low-agency curation |
| **Append-Only Ledger** | Karpathy `autoresearch` (`results.tsv`) | `meta/discovery-ledger.tsv` logs both `keep` and `discard` trails so fresh runs never repeat dead ends |
| **Maker–Checker Skeptic** | Anthropic Evaluator / Theo `sol-loop` | Forces every candidate through an adversarial hype/receipt filter before entry |
| **Deterministic Build Gate** | Stripe Blueprints / OpenAI Harness Engineering | `build_catalog.py` + link/JSON/secret checks gate every single commit |
| **Campaign Tagging** | Theo's `[NBR]` swarm | `[LOOP-HUNTER]` PR prefix + incremental commits make bulk review or revert trivial |
| **Diminishing-Returns Stop** | Agentic Loop Atlas (`mrsarac`) | Stops automatically after 2 low-yield batches or the iteration cap so it never burns tokens idly |
