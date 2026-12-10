# Contributing to `awesome-loops`

We welcome pull requests adding genuinely high-leverage, battle-tested AI loops — especially **ambitious, kick-off-and-walk-away `/goal` swarms, delusional mega-prompts, autoresearch loops, and real production/OSS receipts**.

## What Belongs Here

Every loop entry in [`catalog.json`](catalog.json) should have:

1. **A runnable, copy-paste prompt or contract** (exact wording where public, not vague summaries).
2. **A concrete verifier or stop signal** — how the agent (or an external harness/judge) proves completion without vibes.
3. **A primary source URL & real outcome/receipt** — a GitHub PR, X thread, engineering blog post, or measured benchmark result.

Skip generic one-liners like `"fix lint"` unless they demonstrate a distinctive verification, multi-agent, or swarm mechanism.

## How to Add a Loop

1. Add your entry to `LOOPS` inside [`scripts/build_catalog.py`](scripts/build_catalog.py).
2. Run the generator to update `catalog.json`, `docs/catalog.json`, and `loops/*.md`:
   ```bash
   python3 scripts/build_catalog.py
   ```
3. Verify the JSON validates cleanly and open a Pull Request with your receipt link in the description.
