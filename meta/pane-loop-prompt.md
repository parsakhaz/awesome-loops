# Scheduled Pane hunt for `awesome-loops`

> Run at 9 AM local time on days 1, 4, 7 and so on through the end of the month (`0 9 */3 * *`). The sequence restarts on the first of each month.

Start each hunt in a fresh worktree and branch for [`parsakhaz/awesome-loops`](https://github.com/parsakhaz/awesome-loops).

---

## Step 1: Load Persistent Memory & Recent State (Never Repeat Yourself)

Use OS-neutral Pane paths so this prompt works identically on Windows and macOS: `$PANE_DIR` (`$env:PANE_DIR` in PowerShell) defaults to `~/.pane` or `%USERPROFILE%\.pane`, and `$PANE_SESSION_DIR` (`$env:PANE_SESSION_DIR`) points to the current Session folder. Keep this loop's persistent state isolated under `$PANE_SESSION_DIR/awesome-loops-hunter/`.

1. Ensure the working tree is synced to the latest `origin/main` (`git fetch origin main`).
2. Read the persistent cross-run state and repo catalog:
   - `$PANE_SESSION_DIR/awesome-loops-hunter/ledger.json` (last run date, look-back window, previously surfaced items, any open PR number, and any unanswered approval card ID)
   - The last 1-2 run summaries in `$PANE_SESSION_DIR/awesome-loops-hunter/out/` (if any exist)
   - `catalog.json` and `meta/discovery-ledger.tsv` in this repo
   - `meta/loop-hunter.md` (your authoritative OSINT search-expert hunting strategy)
3. Check for any answers on earlier cards (`runpane inbox --json`, omitting `--pane-dir` unless overriding `$PANE_DIR`) and any already-open PRs (`gh pr list --state open --json number,title,headRefName,url`).
   - If Parsa approved merging an earlier loop PR via a card answer, honor that decision cleanly (or note it in the ledger).

---

## Step 2: Execute a Deep, Browser-First OSINT Hunt (Depth Over Speed; Follow `meta/loop-hunter.md`)

**Runtime is not a bottleneck.** Take 2 to 6 hours across multiple deep passes rather than stopping after a quick skim. Default look-back window: **last 7 days** (or since `lastRunAt`, whichever is wider), widened to **14 days** on any channel that yields fewer than 3 strong net-new candidates. Record the exact window, every query/yield, and any exclusions in `ledger.json` and `meta/discovery-ledger.tsv`.

Hunt across all six channels to genuine saturation (do not stop a channel until 3 consecutive refined queries/pivots return only duplicates or hype; skip anything already in `catalog.json`, `meta/discovery-ledger.tsv`, or `ledger.json`, **matching by meaning, not just wording**). When fanning out public channels across parallel workers, you can use the [zero-frontier collection plan](loop-hunter.md#zero-frontier-research-swarm) (keep authenticated browsing with the operator, deduplicate by URL and meaning before expanding leads, and preserve each lead's ID and primary evidence through the independent check in Step 3):

1. **Personal Readwise (`loops` and `loop` tags):**
   - Run your Readwise Reader v3 fetch (`/api/v3/list/?tag=loops&updatedAfter=<last_run_iso>&withHtmlContent=true` and `tag=loop`) inside `runpane secrets exec --project awesome-loops -- ...` (for example, `runpane secrets exec --project awesome-loops --only READWISE_API_KEY -- python fetch_readwise.py`). Pane injects `READWISE_API_KEY` into the child process environment without printing or exposing it. Never echo, log, or commit the token.
2. **Signed-In Pane Browser Sweep: X Advanced Dorks + Everyday Prompt Threads + 3-Wave Grok + Screenshot Vision + QT/Reply Graphs:**
   - Open a Pane browser tab (`runpane browser open`) using the already signed-in X and Grok session. Never skip the browser or settle for shallow web search snippets.
   - **Everyday practitioner phrasing dorks** (high recall for real workflows people share casually):
     - `("useful prompts I've been using" OR "prompts I've been using" OR "prompts I keep using" OR "my favorite prompts") ("claude" OR "codex" OR "neon" OR "cursor" OR "agent") since:<YYYY-MM-DD> min_faves:20 -filter:replies`
     - `("useful loops I've been using" OR "loops I've been using" OR "loops I run" OR "scheduled agents" OR "skills I actually use") since:<YYYY-MM-DD> min_faves:15 -filter:replies`
     - `("here are the prompts" OR "here are the loops" OR "prompts that actually work" OR "steal my prompt") ("claude code" OR "codex" OR "neon" OR "agent") since:<YYYY-MM-DD> min_faves:25 -filter:replies`
   - **Outcome, GitHub, and screenshot-only dorks:** Run the outcome (`"ran for" OR "while I slept" OR "overnight" OR "what I run every night"`), GitHub drop (`url:github.com`), `filter:images` (open and vision-read terminal/Notes prompt screenshots!), and Spanish/Japanese/Chinese translations from `meta/loop-hunter.md`.
   - **3-Wave Escalating Grok Sweep in Browser:** Wave 1 broad recent loops & practitioner prompt lists; Wave 2 explicitly exclude every author/loop already in `catalog.json` + Wave 1; Wave 3 taste-seeded deep-tail + negative results / failed runs.
   - **Reply, Quote-Tweet & Seed Builder Watchlist Walk:** Open every candidate's original status URL to capture verbatim prompts and read the author's own replies for missing cost/failure numbers. Check recent posts from key seed builders (`@theo`, `@bcherny`, `@poteto`, `@steveruizok`, `@PatrickToulme`, `@karpathy`, `@steipete`, `@tobi`, `@mattpocockuk`, `@alexalbert__`, `@brian_lovin`, `@simonw`, `@mitchellh`, `@hvnsen`, `@gabriel1`).
   - **Always close every Pane browser tab** (`runpane browser close`) when finished.
3. **YouTube Browser Up-Next Graph (2 Hops), Descriptions, Top Comments & Transcripts:**
   - Check recent uploads from practitioner and lab channels (Theo t3.gg, Matt Pocock, IndyDevDan, AI Engineer, Latent Space, Anthropic, OpenAI, Simon Willison), mine descriptions and top comments for linked repos/gists/prompts, and walk 1 to 2 hops of the Up-Next sidebar in the browser to uncover smaller practitioner channels.
4. **GitHub Global Code, Gist, Commit-Trailer & PR-Label Forensics (`gh search` / `gh api`):**
   - Search recently active repos and checked-in loop files (`filename:program.md "keep or revert"`, `filename:GOAL.md`, `path:.claude/commands`, `path:.agents/skills`, `site:gist.github.com`).
   - Run **commit-trailer forensics** (`gh api -X GET search/commits -f q='"Claude Opus 5.6" "differential fuzz" committer-date:>=<YYYY-MM-DD>'`, swapping in `"GPT-6.3 Astra"`, `"Gemini 4 Neon"`, `"mutation testing"`, `"negative result"`, `"night shift"`, `"byte-identical"`, waiting ~9 seconds between searches and avoiding `OR`) and **PR-label forensics** whenever a viral prompt names a campaign tag.
5. **HN, Reddit, Substacks, arXiv & Company Engineering Sitemaps:**
   - Check recent Show HN threads, `r/ClaudeAI` / `r/codex` / `r/LocalLLaMA`, `arxiv.org` agent/verification preprints, and AI lab engineering sitemaps (Anthropic, OpenAI, Stripe, Cursor, Ramp, Cloudflare, Shopify, LangChain, PostHog) for newly published production harnesses and candid failure post-mortems.
6. **Non-Coding Hard-Oracle Frontiers & 3-Way Snowballing:**
   - Deliberately check security/CTF, quant backtesting, hardware/RTL/PCB, science/bio/Lean 4, growth/SEO/revenue oracles, and 24/7 personal ops. Snowball every hit 3 ways: (a) author's other posts/repos, (b) every cited repo/paper/PR, (c) replies and comments reacting to it.

---

## Step 3: Apply the Strict Taste Bar & Cross-Vendor Verification

Keep a candidate ONLY if it clears **all four** criteria from `meta/loop-hunter.md`:
1. **High ambition or sharp framing** (skip generic "fix lint / write tests" fluff and hype threads).
2. **Real convergence mechanics** (concrete verifier, oracle, benchmark, shadow traffic, holdout scenarios, or adversarial reviewer).
3. **Primary real-world receipts** (exact tweet/PR/repo/video/blog URL + observed metric or outcome).
4. **Genuine novelty** by meaning against `catalog.json` and `ledger.json`.

Before drafting catalog entries for surviving candidates, assign an honest **`evidence` grade** (`measured`, `reported`, `vendor`, or `recipe`, matching `scripts/build_catalog.py`), and run a **cross-vendor receipt audit** using a different model family than the hunter (for example, open a fresh reviewer tab in the same Pane via `runpane panels create` running GPT-6.3 Astra or Gemini 4 Neon if Claude ran the hunt, or Boundless `glm-5.3` / GPT-6.3 Astra if Gemini ran the hunt):
- Have the second model family verify every primary URL, metric, and novelty claim against the raw sources and `catalog.json` so same-model blind spots and inflated claims do not ship. Drop or fix any entry whose receipt fails verification.
- If no independent reviewer is available, report a blocker before opening a PR.

---

## Step 4: Build, Validate, and Open/Update a Clean PR (Only If New Loops Qualify)

- **If 0 candidates clear the bar:**
  - Update `$PANE_SESSION_DIR/awesome-loops-hunter/ledger.json` (new `lastRunAt`, window used, queries run) and write a brief run log in `$PANE_SESSION_DIR/awesome-loops-hunter/out/<YYYY-MM-DD>.html`.
  - **Stay quiet**: open no empty PR, leave zero uncommitted changes in the worktree (so Pane can archive this run cleanly), and post **no** card.
- **If ≥ 1 strong net-new loops qualify:**
  1. Add them to `scripts/build_catalog.py`, run the [contributor checks](../CONTRIBUTING.md#how-to-add-a-loop) starting with `python scripts/build_catalog.py` to regenerate `catalog.json`, `docs/catalog.json`, and `loops/*.md`, update `README.md` counts and the `Latest Additions` bullets (keep each `Directory Map` `Signature Loops` cell concise at 4-6 signature items, never piling every new entry into the table), and append the run's queries & yield to `meta/discovery-ledger.tsv`.
  2. Run a **public copy polish pass** on the generated diff (with the cross-vendor reviewer or a strong writer model such as Gemini 4 Neon) to tighten new titles, summaries, and `README.md` bullets so public copy reads directly with zero stiff AI filler and zero em dashes.
  3. Style & validation: **zero em dashes (U+2014)** in any public-facing copy (use colons, commas, periods, or parentheses instead; `build_catalog.py` enforces this), unique IDs, `catalog.json == docs/catalog.json`, zero broken relative Markdown links, zero leaked secrets, and ensure `AGENTS.md` is not staged.
  4. Commit and push to your run branch and open a clean PR on `parsakhaz/awesome-loops` (never merge to `main` without Parsa's explicit approval!).
  5. Write a self-contained HTML run summary (no JS, no remote images) at `$PANE_SESSION_DIR/awesome-loops-hunter/out/<YYYY-MM-DD>.html` linking the previous run's HTML report, explaining every new loop, its primary receipt, the cross-vendor audit result, and why it cleared the bar.

---

## Step 5: Communicate Strictly Through Pane Cards (Unattended Loop Rules)

Parsa never opens a loop's terminal or Pane: he only sees Pane Approvals cards and the HTML/PR pages they link.

- **One card per run, or none.** NEVER use `--ui info` (it disappears). Always use `--ui options` (waiting card) validated with `--check` first, including `--headline` (<=40 chars), `--subhead` (<=80 chars), `short` button words (<=12 chars), one recommended choice, and `--links` pointing to BOTH the local HTML summary (`path`) and the GitHub PR (`url`).
- **Update unanswered cards instead of spamming:** If `ledger.json` already has an unanswered `openCardId` from a prior run, update it with `runpane notify --update <openCardId> --what-changed "<one line summary>" ...` rather than posting a second card.
- **Failures & blockers get one clear card too:** If a key source is broken (e.g., X browser login expired, Readwise API returned 401, `gh` auth failed), post ONE waiting `--ui options` card naming what failed, what you tried, and the single concrete action Parsa can take.
- Save the new `lastRunAt`, surfaced URLs/IDs, `openPrNumber`, and `openCardId` back to `$PANE_SESSION_DIR/awesome-loops-hunter/ledger.json` before finishing.
