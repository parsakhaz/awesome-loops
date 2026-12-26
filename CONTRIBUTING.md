# Contributing to `awesome-loops`

We welcome pull requests adding genuinely high-leverage, battle-tested AI loops, especially **ambitious, kick-off-and-walk-away `/goal` swarms, delusional mega-prompts, autoresearch loops, and real production/OSS receipts**.

## What Belongs Here

Every loop entry in [`catalog.json`](catalog.json) should have:

1. **A runnable, copy-paste prompt or contract** (exact wording where public, not vague summaries).
2. **A concrete verifier or stop signal**: how the agent (or an external harness/judge) proves completion without vibes.
3. **A link to the first source**: a GitHub PR, X thread, engineering blog post or paper. Give the outcome. If there is none, say so and use the grade `recipe`.

4. **An evidence grade** (`evidence`), so readers know how far to trust the outcome:

   | Grade | Use it when |
   |---|---|
   | `measured` | The method and the numbers are public and you opened them: a repo, pull request, paper or table. If you know that outsiders cannot get the data, use `reported`. |
   | `reported` | The people who ran it say so in public, but outsiders cannot check the data. |
   | `vendor` | Outsiders cannot check the main result, and it is told by people who sell the agent, model or tool that did the work or gets the credit, or who are paid by its seller. Selling only the product that the agent worked on does not count: that is `reported`. |
   | `recipe` | The prompt or method is real and public, but nobody has published a result. |

   Likes, views and stars are not outcomes. If there is no result, say so in the outcome text. If you change someone's prompt, label it, for example `[Adapted: we added the last sentence]`.

Skip generic one-liners like `"fix lint"` unless they demonstrate a distinctive verification, multi-agent, or swarm mechanism.

## How to Add a Loop

1. Add your entry to `LOOPS` inside [`scripts/build_catalog.py`](scripts/build_catalog.py).
2. Run the generator to update `catalog.json`, `docs/catalog.json`, and `loops/*.md`:
   ```bash
   python3 scripts/build_catalog.py
   ```
3. Verify the JSON validates cleanly and open a Pull Request with your receipt link in the description.
