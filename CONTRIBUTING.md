# Contributing to `awesome-loops`

Submit a prompt someone else can run, the check that ends it and the original source.

## What Belongs Here

Every loop entry in [`catalog.json`](catalog.json) should have:

1. **A runnable prompt or contract.** Mark any edits or reconstruction in brackets.
2. **A verifier or stop signal.** Say who checks the result and when the agent stops. Include a time or cost limit for unattended work.
3. **A link to the first source**: a GitHub PR, X thread, engineering blog post or paper. Give the outcome. If there is none, say so and use the grade `recipe`.

4. **An evidence grade** (`evidence`), so readers know how far to trust the outcome:

   | Grade | Use it when |
   |---|---|
   | `measured` | The method and numbers are public. Raw data is optional. Link the repo, pull request, paper or table you checked. |
   | `reported` | The people who ran it describe a result without publishing the method or the numbers needed to check it. |
   | `vendor` | Only the seller of the agent, model or tool, or someone the seller paid, supports the main claim. |
   | `recipe` | The prompt or method is real and public, but nobody has published a result. |

   Use `recipe` when there is no result. For seller claims, use `vendor` until an independent source supports the result. Otherwise use `measured` when the method and numbers are public and `reported` when either is missing. A team selling the product it worked on counts as a user of the tool.

For a familiar task like fixing lint, explain what the loop does differently.

## How to Add a Loop

1. Add your entry to `LOOPS` inside [`scripts/build_catalog.py`](scripts/build_catalog.py).
2. Run the generator to update `catalog.json`, `docs/catalog.json`, and `loops/*.md`:
   ```bash
   python scripts/build_catalog.py
   python -c "import json, pathlib; print(json.loads(pathlib.Path('catalog.json').read_bytes())['total_loops'])"
   git diff --no-index --exit-code catalog.json docs/catalog.json
   ```
3. Update the README badge, total and category count. Check the generated prompt and links, then open a pull request with the original source.
