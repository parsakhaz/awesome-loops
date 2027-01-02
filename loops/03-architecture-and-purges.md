# Architecture, Simplification & Codebase Purges

> Ruthless codebase diets: Thanos-snap test purges, whole-repo rewrites (nanolize), dead-code/comment ratchets, and implicit state-machine extraction.

**29 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [Find All Implicit State Machines in My App](#implicit-state-machines-one-liner): A 10-word prompt that makes an agent list the hidden states your code tracks with loose flags.
- [Explicit State-Machine Transition Table & Concurrency Bug Loop](#expanded-state-machine-audit-fix): Document every explicit/implicit state machine, find reachable invalid states under retries & concurrency, and fix with regression tests.
- [Implicit State Machines → Explicit + TLA+ Verification](#state-machines-tla-plus): Turn messy app state into explicit state machines and mathematically model-check them with TLA+.
- [Thanos Snap: Multi-Pass Swarm Test-Suite Purge (-43% to -55% Tests)](#theo-thanos-snap-test-purge): Many cheap agents vote on every test with a strict rubric, reviewers put back risky cuts, and a script deletes the rest.
- [Nanolize: Rewrite a Whole Repository Into Half the Tokens](#nanolize-whole-repo-rewrite): Don't trim. Rewrite an entire repo from scratch into a minimal nano version, and check every selected behavior against the original.
- [Bug-History Retrospective: 'Start Over to Obviate All Bugs'](#post-mortem-start-over-architecture): Feed the last week of bugfixes to a frontier model and ask what architectural shift eliminates the entire bug class.
- [Comment Triage, ADR Extraction & Ratchet-Delete Loop](#matt-pocock-comment-ratchet-delete): Classify every comment (Tautology / Excuse / Stale / Decision Record), delete junk, turn excuses into issues, and add a lint ratchet.
- [Delete Everything Not Pulling Its Weight](#pontus-dead-weight-purge): Purge dead code, unused dependencies, finished feature flags, and duplicate helpers with a clean before/after report.
- [Cut Branches & LOC by 2–4x With Discriminated Unions](#gabriel-vibecode-2x4x-loc-cut): Make a vibecoded repo comprehensible to AI again by collapsing branches into strict types and discriminated unions.
- [/untangle-codebase: Strip Leaky Abstractions & Wrappers](#untangle-codebase-skill): Systematically unwind copy-paste drift, temporary workarounds, and useless pass-through wrappers.
- [Fewer, Deeper Modules, Smaller Interfaces](#fewer-deeper-modules): Collapse shallow wrappers, validate data once at the boundary, inline one-off helpers, and strip defensive try/catch noise.
- [De-Sloppify Pass (Post-Agent Diff Polish)](#de-sloppify-pass): Strip debug statements, dead branches, and awkward names from an agent-written diff in <=4 bounded turns.
- [Proof-First Legacy Code & Obsolete Test Purge](#emanuele-deep-test-legacy-purge): Fan out subagents to prove code and tests are genuinely obsolete before deleting, while fixing real bugs instead of hiding them.
- [Deepening-Opportunities Architecture Loop (/improve-codebase-architecture)](#matt-pocock-deepen-architecture-report): Scan a codebase for shallow wrappers and leaky seams, get a visual HTML report of possible refactors, then answer hard questions about the one you pick.
- [The 6-Month Blank-Slate Prompt & Harness Wipe Loop](#boris-6month-blank-slate-prompt-wipe): When a new model comes out, or every six months, delete your old CLAUDE.md, skills and hooks and see what the model does. Add a rule back only when you see it stumble on the same thing again and again.
- [Amp Trestle: Extract → Resolve → Survey Graph-Driven Migration Loop](#ampcode-trestle-extract-resolve-survey): Amp's open source migration tool turns a codebase into a graph you can query. A ranked list of unexplained parts picks the next step.
- [Weekly Codebase Gardener: PR-Scoped Weed Patrol That Converts Fixes Into Loud Rules](#paarangat-weekly-codebase-gardener): Run once a week on new PRs: list dead code and repeated AI mistakes, fix the weeds you approve, and turn every fix into a rule, preferably one that fails loudly.
- [Microsoft `Freehand`: One Bash Tool and a 200-Word Prompt as the Whole Agent Harness](#microsoft-freehand-bitter-lesson-harness): Strip the harness down to about 200 words, one `bash` tool, a context the model edits itself, and a meter for cost, time and context. With frontier models it beat each model's own harness on score and cost in all 11 settings tested.
- [Anthropic `harness-audit` & `prompt-audit`: Unhobbling Stale Agent Scaffolding](#anthropic-unhobbling-harness-prompt-audit): Treat every harness guard and prompt rule as something that expires with the model: get a file:line report and a proposed diff, then measure each removal on your own evals.
- [Correction Archaeology: Mine 4,000+ Past Sessions for Every Fix You Keep Repeating](#gwevans-correction-archaeology-to-skill): Your chat history is a labeled dataset of your own taste. Read all of it once, and turn a year of repeated corrections into one short set of rules.
- [The Expired-Rule Canary: Plant Outdated Instructions and Count How Often Your Agent Obeys Them](#nazik-expired-rule-canary-audit): Agents treat notes as evidence and CLAUDE.md as orders, including orders that stopped being true. Date every rule, plant a few expired ones, and measure obedience before and after.
- [Delete the Dead Flag, but Ask Production What It Was Set To First](#doordash-ask-production-before-deleting-a-flag): Read the live rollout value, get one human yes, then let one agent per flag remove the code.
- [Turn Old Mistakes Into a Test, Then Delete Text: T3 Code's Tools](#t3code-mistakes-become-a-test-then-cut-text): Turn past mistakes into a test. Cut the text, run the test, and put back any line whose loss breaks a case.
- [Porting a 110,000-Line Fortran Simulation, Accepted Only When Every Bit Matches](#kyoto-fortran-to-cpp-same-bits): People gave instructions and never read the code. The agent's own small test passed. A bigger one broke after 25 steps.
- [Sixty Agents, One Actuarial Spreadsheet, Built Backwards From the Answers](#ifoa-sixty-agents-spreadsheet-to-python): Rebuild an Excel model in Python starting with its outputs, so that every stage can be checked against the original on its own.
- [Three Skills to Test a Proposal Before Building It](#poteto-three-skills-before-building): Use a design principle to narrow the options and a project goal to pick the measurement that could change your mind.
- [Six Read-Only Audits to Run Before Any Agent Deletes a Test](#marinovic-six-read-only-audits-first): Impossible states, double runs, half-finished work, bad deploys, silent failures and facts stored twice. Look first, change nothing, and let a second agent try to prove each finding wrong.
- [Log What Gets Read, Then Delete the Rest: Four Databases, 64% Smaller](#theo-log-who-reads-it-then-delete): The agents kept suggesting compression and called deletion too risky. A log of what anybody had actually opened settled the argument.
- [One Rule, One Shrinking List, One Throwaway Skill: Migrations That Finish](#poehnelt-one-rule-one-list-one-throwaway-skill): Agents stop as soon as the check passes, even with a quarter of the old code still there. Put "finished" into the check, and show the replacement in a skill you delete afterwards.

---

<a id="implicit-state-machines-one-liner"></a>
## Find All Implicit State Machines in My App

*A 10-word prompt that makes an agent list the hidden states your code tracks with loose flags.*

- **Author / Source:** @steveruizok (Steve Ruiz, tldraw) · [https://x.com/steveruizok/status/2116552016218710389](https://x.com/steveruizok/status/2116552016218710389)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `readwise`, `x-grok`

```text
Find all of the implicit state machines in my app.
```

- **Verifier / Stop Signal:** Inventory of every boolean-flag/effect-driven implicit state machine with impossible-state examples.
- **Observed Outcome / Receipts:** Asked how many turned up, the author said "A bunch". Two days later they showed speed charts for the release that followed: deleting a selection took 1.16 ms, against a median of 1.43 ms. No bug list is published. Several longer versions followed, some of them listed here.
- **Primary Links:** [receipt 1](https://x.com/steveruizok/status/2116552016218710389) · [receipt 2](https://x.com/steveruizok/status/2116574906997788841) · [receipt 3](https://x.com/steveruizok/status/2117168641037009105)

---

<a id="expanded-state-machine-audit-fix"></a>
## Explicit State-Machine Transition Table & Concurrency Bug Loop

*Document every explicit/implicit state machine, find reachable invalid states under retries & concurrency, and fix with regression tests.*

- **Author / Source:** @trevin (Trevin Chow) · [https://x.com/trevin/status/2118690987153186845](https://x.com/trevin/status/2118690987153186845)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `readwise`, `x-grok`

```text
Find the app's explicit and implicit state machines and document their states, invariants, and transition tables in one file. Identify invalid states or transitions the code can actually reach, with evidence, including through retries and concurrency. Prioritize confirmed bugs by impact, group related fixes into issues, then fix them with regression tests and keep the document updated.
```

- **Verifier / Stop Signal:** Single living state-machine spec file + reproduction evidence + regression tests for every confirmed invalid transition.
- **Observed Outcome / Receipts:** The author ran it on their own repo and had 4 areas to fix within 30 minutes. One user said half of their finds were not real bugs, so ask for proof of each one. No bug list is published.
- **Primary Links:** [receipt 1](https://x.com/trevin/status/2118690987153186845) · [receipt 2](https://x.com/trevin/status/2118714432545083676) · [receipt 3](https://x.com/trevin/status/2118724559100916215)

---

<a id="state-machines-tla-plus"></a>
## Implicit State Machines → Explicit + TLA+ Verification

*Turn messy app state into explicit state machines and mathematically model-check them with TLA+.*

- **Author / Source:** @elianiva_ · [https://x.com/elianiva_/status/2123796526434767197](https://x.com/elianiva_/status/2123796526434767197)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Claude Code`, `Neon Swarm`, `Codex` · **Discovery Channels:** `readwise`

```text
[Expanded from the author's one-line description]

Find all implicit state machines in this codebase, make them explicit discriminated unions / transition tables, write TLA+ specifications for the critical ones, run TLC to verify invariants and deadlock-freedom, and fix every counterexample until TLC passes with zero errors.
```

- **Verifier / Stop Signal:** TLC model checker passing with zero invariant violations or deadlocks + unit tests matching the spec.
- **Observed Outcome / Receipts:** The author's own table shows one pass: hidden state fields went from 22 to 0, TLA+ models from 6 to 15, rules checked from 14 to 57, and 12 bugs were fixed. The code is not linked.

---

<a id="theo-thanos-snap-test-purge"></a>
## Thanos Snap: Multi-Pass Swarm Test-Suite Purge (-43% to -55% Tests)

*Many cheap agents vote on every test with a strict rubric, reviewers put back risky cuts, and a script deletes the rest.*

- **Author / Source:** @theo (pingdotgg/t3code) · [https://github.com/pingdotgg/t3code/pull/49319](https://github.com/pingdotgg/t3code/pull/49319)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm`, `Claude Code`, `Multi-Model` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
[Rebuilt by us from the two pull requests. Theo reads the first run's real prompt out in the linked video at 3:48.]

Audit every test file in the repo against a strict signal rubric:
- DELETE: tests verifying things TypeScript types already guarantee, trivial wrappers, mock-call mirrors, copy/styling assertions, real-timer flakes, and duplicate table rows.
- KEEP: orchestration & event-sourcing correctness, protocol translation, auth/permission/secret boundaries, persistence/migrations, git/worktree safety, and documented perf/budget guards.

Execution:
1. Inventory all test files with baseline timings; fan out parallel batches of cheap fast subagents to vote on deletions (tie-break disagreements with a 3rd vote).
2. Run a dedicated over-cut review pass on security, auth, migration, and data-loss cuts to restore any sole guards.
3. Apply deletions programmatically via AST (never by hand), clean up dead test-only exports with `knip`, and verify typecheck + lint + test suite wall-clock speedup.
4. Put a Thanos snap GIF in the PR description.
```

- **Verifier / Stop Signal:** Typecheck, lint, knip, no new test failures against main, a second review of risky cuts, and before and after timings on one machine.
- **Observed Outcome / Receipts:** Run twice on pingdotgg/t3code, both merged. In October 2026, PR 22557 was up in under two hours. It cut 11,081 of 25,928 tests, and summed test time fell 59%. By December the suite had 38,122 tests. PR 49319 then cut about 20,900, and local wall time fell 46%. Reviews put back 87 tests that were the only guard for something: 78 from two review passes and 9 from a check of past CI failures.
- **Worth knowing:** Before you paste: step 2 looks again only at cuts in security, auth, migration and data loss. For every other cut, the last check is typecheck, lint and a faster test run, and almost any deletion passes that. Add this line: "In a copy, break the code behind 20 deleted tests picked at random, one at a time. Leave out copy and styling tests. If nothing else fails, typecheck included, put the test back. Tell me how many of the 20 you put back."
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/22557) · [receipt 2](https://github.com/pingdotgg/t3code/pull/49319) · [receipt 3](https://www.youtube.com/watch?v=DkNUoPbqdQ4) · [receipt 4](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4)

---

<a id="nanolize-whole-repo-rewrite"></a>
## Nanolize: Rewrite a Whole Repository Into Half the Tokens

*Don't trim. Rewrite an entire repo from scratch into a minimal nano version, and check every selected behavior against the original.*

- **Author / Source:** @yukangchen_ (NVIDIA Labs · NVlabs/nanolize) · [https://github.com/NVlabs/nanolize](https://github.com/NVlabs/nanolize)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
[The install lines are from the README. The loop contract is our summary. The real command is /nanolize:nanolize path/to/repo]

# Install & run NVlabs/nanolize via your coding agent:
uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git
claude plugin marketplace add https://github.com/NVlabs/nanolize.git
claude plugin install nanolize@nanolize

# Loop contract:
Select the exact behaviors of this repository to preserve, build a behavioral verification suite against the original repo, rewrite the codebase from scratch into a nano implementation (~50% fewer tokens), and iterate until every behavior check passes.
```

- **Verifier / Stop Signal:** Automated behavioral equivalence checks against the original repository + token count reduction (~50%).
- **Observed Outcome / Receipts:** In the paper, 9 repositories shrank by 45.3% in tokens on average and passed all 715 frozen checks. Another 14, in seven languages, shrank by 58.8% and passed all 603. You choose which behavior to keep, so some rewrites leave parts out. The llama.cpp one leaves out 1,609 files.
- **Primary Links:** [receipt 1](https://github.com/NVlabs/nanolize) · [receipt 2](https://arxiv.org/abs/2612.10354) · [receipt 3](https://nvlabs.github.io/nanolize/) · [receipt 4](https://x.com/yukangchen_/status/2129951507969892583)

---

<a id="post-mortem-start-over-architecture"></a>
## Bug-History Retrospective: 'Start Over to Obviate All Bugs'

*Feed the last week of bugfixes to a frontier model and ask what architectural shift eliminates the entire bug class.*

- **Author / Source:** @steveruizok (Steve Ruiz, tldraw) · [https://x.com/steveruizok/status/2124233664326467953](https://x.com/steveruizok/status/2124233664326467953)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Neon Swarm` · **Discovery Channels:** `readwise`

```text
Look at the last week of bugfixes (git log + closed PRs/issues). If we were to start this project over from scratch, what architecture decisions or feature adjustments would totally obviate those problems?
```

- **Verifier / Stop Signal:** Root-cause mapping from concrete historical bug commits to structural simplifications.
- **Observed Outcome / Receipts:** After hundreds of correctness bugs, the answer pointed the author at one feature: saving offline changes for signed-out guest editors. The author does not say whether they dropped it.
- **Primary Links:** [receipt 1](https://x.com/steveruizok/status/2124233664326467953) · [receipt 2](https://x.com/steveruizok/status/2124237357377597703)

---

<a id="matt-pocock-comment-ratchet-delete"></a>
## Comment Triage, ADR Extraction & Ratchet-Delete Loop

*Classify every comment (Tautology / Excuse / Stale / Decision Record), delete junk, turn excuses into issues, and add a lint ratchet.*

- **Author / Source:** @mattpocockuk (Matt Pocock) · [https://x.com/mattpocockuk/status/2123798388227403983](https://x.com/mattpocockuk/status/2123798388227403983)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `readwise`

```text
Take a look at every code comment in <my codebase | this section of the code>.
Categorise each comment as:
- Tautology: simply repeats what is already visible from the code
- Excuse: allows the agent to get away with a hacky implementation, which then propagates
- Stale: references code or implementation information that is no longer relevant
- Decision Record: documents an important, non-obvious decision about the code

For each comment, take this action:
- Tautology/Stale: delete the comment
- Excuse: delete the comment and file an issue to fix the hacky implementation
- Decision Record: move it into an ADR

Once this is done:
- Create a lint rule banning comments for this section (using a ratchet approach)
- Create a /delete-comment skill in this repository so we can repeat this process later
- Estimate how many lines of code we'll shed by deleting all comments.
```

- **Verifier / Stop Signal:** Lint ratchet rule in CI + generated ADRs + filed hack issues + reusable `/delete-comment` skill.
- **Observed Outcome / Receipts:** No numbers from the author. On one small package, a user reports 257 of 496 lines gone. Another says about 64,000 comment lines went. All self-reported.
- **Worth knowing:** Keep the comments that explain a workaround next to the code. One user tested it on a repo of about 335,000 lines: with those comments removed, an agent broke the workaround in 13 of 25 runs, against 2 of 25 with them kept. They guess that a separate decision record helps only if the agent opens it ([post](https://x.com/HermenyS7/status/2123833641394401686)). Before you paste: the prompt tells the agent to file an issue for each comment it calls an excuse, and it does not ask you first. To read them before they are filed, add: "Show me the list of issues and wait for my yes before you file any."
- **Primary Links:** [receipt 1](https://x.com/mattpocockuk/status/2123798388227403983) · [receipt 2](https://x.com/HermenyS7/status/2123833641394401686) · [receipt 3](https://x.com/iamautojoe/status/2124551380538888679) · [receipt 4](https://x.com/ngweb/status/2123907859482124692)

---

<a id="pontus-dead-weight-purge"></a>
## Delete Everything Not Pulling Its Weight

*Purge dead code, unused dependencies, finished feature flags, and duplicate helpers with a clean before/after report.*

- **Author / Source:** @pontusab (Pontus Abrahamsson) · [https://x.com/pontusab/status/2129602086052761849](https://x.com/pontusab/status/2129602086052761849)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
Delete everything in this codebase that isn't pulling its weight (dead code, unused dependencies, finished feature flags, duplicate helpers) without changing behavior, then show me the before/after.
```

- **Verifier / Stop Signal:** The post asks only for unchanged behavior and a before and after. We suggest tests, typecheck and a production build as the check.
- **Observed Outcome / Receipts:** No result was published. The post gives only the prompt.
- **Primary Links:** [receipt 1](https://x.com/pontusab/status/2129602086052761849)

---

<a id="gabriel-vibecode-2x4x-loc-cut"></a>
## Cut Branches & LOC by 2–4x With Discriminated Unions

*Make a vibecoded repo comprehensible to AI again by collapsing branches into strict types and discriminated unions.*

- **Author / Source:** @gabriel1 · [https://x.com/gabriel1/status/2129588890600423774](https://x.com/gabriel1/status/2129588890600423774)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`

```text
[Adapted: we added the last sentence about checking behavior]

Question every single big-picture abstraction, and ruthlessly cut the number of branches and LOC by 2-4x. Enforce extreme simplicity, strictly typed code, discriminated unions, and strict AI linting rules. Verify all existing behavior still passes.
```

- **Verifier / Stop Signal:** Strict typecheck + lint + test suite green + 2–4× LOC/branch reduction report.
- **Observed Outcome / Receipts:** No result from the author. Users report mixed ones. One says an old packaging setup of 181,000 lines became about 4,000. Another says only 0.7% of 100,000 lines could go. A third says it kept trying to remove core features, so they dropped the size rule and got 800 lines added and 500 removed. None shows the code.
- **Primary Links:** [receipt 1](https://x.com/gabriel1/status/2129588890600423774) · [receipt 2](https://x.com/hasesify/status/2129611785166799066) · [receipt 3](https://x.com/AlexTKarslake/status/2130092075534172340) · [receipt 4](https://x.com/Frozune/status/2129640899785400363)

---

<a id="untangle-codebase-skill"></a>
## /untangle-codebase: Strip Leaky Abstractions & Wrappers

*Systematically unwind copy-paste drift, temporary workarounds, and useless pass-through wrappers.*

- **Author / Source:** @mazeincoding (caldoai/skills) · [https://x.com/mazeincoding/status/2118378945557004477](https://x.com/mazeincoding/status/2118378945557004477)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
Run /untangle-codebase (or audit this module): hunt down leaky abstractions, copy-pasted logic, temporary workarounds that became permanent, and useless pass-through wrappers. Collapse each one cleanly while keeping all tests green.
```

- **Verifier / Stop Signal:** Test suite + typecheck green with cleaner dependency graph.
- **Observed Outcome / Receipts:** The launch post gives no result. One user ran it on a production service (74 files, no tests) and got 10 fixes with file and line, two of them for real bugs nobody had noticed. They also say it takes no baseline first, has no real stop rule, skipped a whole folder, and can call a rule dead code when it is only not wired up. They sent a pull request to fix this.
- **Primary Links:** [receipt 1](https://x.com/mazeincoding/status/2118378945557004477) · [receipt 2](https://x.com/samael_voolt/status/2119643864134717530) · [receipt 3](https://github.com/caldoai/skills/pull/5)

---

<a id="fewer-deeper-modules"></a>
## Fewer, Deeper Modules, Smaller Interfaces

*Collapse shallow wrappers, validate data once at the boundary, inline one-off helpers, and strip defensive try/catch noise.*

- **Author / Source:** @Voxyz_ai · [https://x.com/Voxyz_ai/status/2119777023845417175](https://x.com/Voxyz_ai/status/2119777023845417175)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`

```text
Fewer, deeper modules, smaller interfaces. Check data once where it comes in, then just use it. Write one-off logic right where it's used instead of splitting it into a function ahead of time. Skip try/catch wherever you can.
```

- **Verifier / Stop Signal:** None in the post. We suggest passing tests and typecheck, with fewer exported names.
- **Observed Outcome / Receipts:** Vox says the line count drops and duplicate code goes away. The post names no repo and gives no numbers, so this is a claim, not a result.
- **Primary Links:** [receipt 1](https://x.com/Voxyz_ai/status/2119777023845417175)

---

<a id="de-sloppify-pass"></a>
## De-Sloppify Pass (Post-Agent Diff Polish)

*Strip debug statements, dead branches, and awkward names from an agent-written diff in <=4 bounded turns.*

- **Author / Source:** loops.elorm.xyz · serenakeyitan/awesome-agent-loops · [https://loops.elorm.xyz/loops](https://loops.elorm.xyz/loops)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Codex`, `Cursor` · **Discovery Channels:** `existing-directory`

```text
/goal the recent diff is clean and convention-aligned, review git diff against main for debug code, dead branches, unnecessary casts, and bad names; fix with minimal edits until `npm run lint && npm test` passes; stop after 4 turns.
```

- **Verifier / Stop Signal:** `npm run lint && npm test` exits 0 + minimal focused diff.
- **Observed Outcome / Receipts:** Listed in a public loop catalogue. No result of running it is published.

---

<a id="emanuele-deep-test-legacy-purge"></a>
## Proof-First Legacy Code & Obsolete Test Purge

*Fan out subagents to prove code and tests are genuinely obsolete before deleting, while fixing real bugs instead of hiding them.*

- **Author / Source:** @emanueledpt · [https://x.com/emanueledpt/status/2111457244311347691](https://x.com/emanueledpt/status/2111457244311347691)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex` · **Discovery Channels:** `x-grok`

```text
Run a deep test audit to find unused legacy code, using subagents where helpful. Prove code and tests are obsolete before removing them; fix genuine bugs instead of hiding failures. Preserve meaningful coverage, run relevant checks, and report changes and remaining blockers.
```

- **Verifier / Stop Signal:** Proof that code and tests are unused before removal, plus focused checks. In the posted run the focused checks passed, but the full suite did not yet.
- **Observed Outcome / Receipts:** Self-reported. One run removed 42 old tests and 2 broken benchmarks, 1,770 lines net, including 640 lines of unused production code. It also fixed real bugs instead of deleting their tests. The full test suite was not passing yet when this was posted. It used about 5% of a weekly limit.
- **Primary Links:** [receipt 1](https://x.com/emanueledpt/status/2111457244311347691)

---

<a id="matt-pocock-deepen-architecture-report"></a>
## Deepening-Opportunities Architecture Loop (/improve-codebase-architecture)

*Scan a codebase for shallow wrappers and leaky seams, get a visual HTML report of possible refactors, then answer hard questions about the one you pick.*

- **Author / Source:** Matt Pocock (mattpocock/skills) · [https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex` · **Discovery Channels:** `youtube`, `oss-forensics`

```text
[Our summary of SKILL.md. The last step, building it with tests, is ours.]

Scan this codebase for architectural friction and propose "deepening opportunities", refactors that collapse shallow pass-through modules into deep, testable, AI-navigable modules.
Apply strict criteria:
- The deletion test & "the interface is the test surface"
- "One adapter = hypothetical seam (inline it); two = real seam (keep it)"
- Honor existing ADRs in `docs/adr/` so settled decisions aren't re-litigated.
Output a visual HTML report ranking the top deepening refactors by leverage, then grill me on the one I pick before implementing it with full test verification.
```

- **Verifier / Stop Signal:** The skill has no automatic check. A person picks a refactor from the report and talks it through.
- **Observed Outcome / Receipts:** A public skill that is still being updated (last change 14 December 2026). No result of running it is published in the skill.
- **Primary Links:** [receipt 1](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) · [receipt 2](https://www.youtube.com/watch?v=M6mYodf0dJM)

---

<a id="boris-6month-blank-slate-prompt-wipe"></a>
## The 6-Month Blank-Slate Prompt & Harness Wipe Loop

*When a new model comes out, or every six months, delete your old CLAUDE.md, skills and hooks and see what the model does. Add a rule back only when you see it stumble on the same thing again and again.*

- **Author / Source:** Boris Cherny, Thariq Shihipar and Lydia Hallie (Anthropic) · [https://www.youtube.com/watch?v=qyPCVqFUyDo](https://www.youtube.com/watch?v=qyPCVqFUyDo)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `youtube`, `anthropic`

```text
[Our version of the advice. Boris Cherny's words in the talk: every 6 months delete your CLAUDE.md, delete your skills, delete your hooks. See what the model does and it might surprise you.]

/goal Run a blank-slate prompt & instruction ablation every major model generation:
1. Back up current `CLAUDE.md`, `AGENTS.md`, system prompts, and custom defensive hooks.
2. Start from a near-empty slate containing ONLY what the model physically cannot discover by reading the repo (undocumented legacy services, hidden external dependencies, hard safety boundaries).
3. Run your representative real-task eval suite on the new frontier model; re-introduce an instruction line-by-line ONLY when an observed failure proves the model still needs it.
```

- **Verifier / Stop Signal:** Task eval pass rate equal or higher with dramatically smaller prompt/instruction token footprint.
- **Observed Outcome / Receipts:** Anthropic removed over 80% of Claude Code's system prompt for Opus 5 and Fable 5, and reports no measurable loss on its own coding tests. An outside count puts the cut nearer 70% when memory is switched on, because some text now loads only when needed.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=qyPCVqFUyDo) · [receipt 2](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) · [receipt 3](https://claude.dev/blog/unhobbling-agent-harnesses/) · [receipt 4](https://www.youtube.com/watch?v=vlfCjWuv4es)

---

<a id="ampcode-trestle-extract-resolve-survey"></a>
## Amp Trestle: Extract → Resolve → Survey Graph-Driven Migration Loop

*Amp's open source migration tool turns a codebase into a graph you can query. A ranked list of unexplained parts picks the next step.*

- **Author / Source:** Amp (ampcode/trestle) · [https://github.com/ampcode/trestle/blob/main/.agents/skills/loop/SKILL.md](https://github.com/ampcode/trestle/blob/main/.agents/skills/loop/SKILL.md)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Amp`, `Any Agent` · **Discovery Channels:** `oss-forensics`

```text
[Our summary of the skill. The commands are from the skill file.]

Build a graph that explains the codebase, one step at a time. The survey decides each step.
trestle extract   # artifacts to facts, skips unchanged cells
trestle resolve   # facts to nodes, edges, evidence and claims
trestle survey    # what is still unexplained, ranked

Read the survey as a to-do list, not a report card:
1. A stub (a node nobody has explained) with many edges comes first. Write or extend the rule that should declare it, or alias it to a node that exists.
2. A cluster of open claims of one kind: add the rule or the fact it is waiting for, or ask a person to decide.
3. An expected kind of fact is missing: fix the extraction step.
4. Fix the earliest broken stage first: profile, then pipeline, then resolver.
5. A stub may stay on purpose. Write that decision in the project docs and do not force it.
Run it again after each change. A clean second run ends with 'live graph unchanged'.
```

- **Verifier / Stop Signal:** The survey lists what is still unexplained, ranked by how many links point to it. A clean second run must print live graph unchanged.
- **Observed Outcome / Receipts:** No finished migration is published. The README shows a test graph of Apache OFBiz with 10,646 nodes and 34,916 edges. The project calls itself an unstable alpha, and its last push was on 7 September 2026.
- **Primary Links:** [receipt 1](https://github.com/ampcode/trestle/blob/main/.agents/skills/loop/SKILL.md) · [receipt 2](https://github.com/ampcode/trestle)

---

<a id="paarangat-weekly-codebase-gardener"></a>
## Weekly Codebase Gardener: PR-Scoped Weed Patrol That Converts Fixes Into Loud Rules

*Run once a week on new PRs: list dead code and repeated AI mistakes, fix the weeds you approve, and turn every fix into a rule, preferably one that fails loudly.*

- **Author / Source:** Paarangat (`@paarangatrai`), describing how the samwise bot works · [https://x.com/paarangatrai/status/2129329894807236856](https://x.com/paarangatrai/status/2129329894807236856)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Cursor`, `Any Agent` · **Discovery Channels:** `x-grok`

```text
you're my codebase gardener.

1. read this repo and any new PRs. don't change anything yet
2. list the weeds: dead code, duplicated logic, sloppy patterns, and mistakes ai agents keep repeating
3. wait for my ok before fixing. then fix them in a PR for me to review
4. turn every fix into a rule so it can't come back: a lint rule, a test, a stricter type, or a line in AGENTS.md. prefer the ones that fail loudly over docs
5. next week, check only the new PRs. if nothing's new, say so
```

- **Verifier / Stop Signal:** A human approves the list before any fix, and every fix leaves a rule behind: a lint, a test, a stricter type or a line in `AGENTS.md`.
- **Observed Outcome / Receipts:** A public prompt from December 2026. No run result was published.
- **Primary Links:** [receipt 1](https://x.com/paarangatrai/status/2129329894807236856)

---

<a id="microsoft-freehand-bitter-lesson-harness"></a>
## Microsoft `Freehand`: One Bash Tool and a 200-Word Prompt as the Whole Agent Harness

*Strip the harness down to about 200 words, one `bash` tool, a context the model edits itself, and a meter for cost, time and context. With frontier models it beat each model's own harness on score and cost in all 11 settings tested.*

- **Author / Source:** Microsoft Research AgentOpt (microsoft/FreeHand · arXiv:2612.02442) · [https://github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `delusional` · **Runtimes:** `Freehand`, `GPT-6 Astra`, `Claude Opus 5.5`, `Frontier Models` · **Discovery Channels:** `x-dorks`, `github-dork`

```text
[Our summary of the Freehand README and paper. The authors did not publish this as a prompt]

Apply the Bitter Lesson directly to your agent harness (for frontier models only, run inside an isolated container/VM):
1. Delete preset multi-stage workflows, rigid tool catalogs, and defensive orchestration scaffolding that were patches for weaker models.
2. Give the model ONLY:
   - A ~200-word runtime description
   - One single tool: `bash`
   - Direct ownership over its own context file/state
   - Live telemetry meters for remaining context, dollar cost, and wall-clock time
3. Let the frontier model plan, script, verify, and compact its own workspace autonomously via bash.
```

- **Verifier / Stop Signal:** End-to-end task benchmark suite + live context/cost/time meter inside container/VM isolation.
- **Observed Outcome / Receipts:** It won in all 11 settings. The averages cover the ten with GPT-6 Astra and Claude Opus 5.5 (five benchmarks each) and leave out the one with Gemini: Freehand scored 63.2% at $3.41 per task. The models' own harnesses, Codex and Claude Code, scored 58.4% at $6.48. With weaker models the order flips and the models' own harnesses win.
- **Primary Links:** [receipt 1](https://github.com/microsoft/FreeHand) · [receipt 2](https://arxiv.org/abs/2612.02442)

---

<a id="anthropic-unhobbling-harness-prompt-audit"></a>
## Anthropic `harness-audit` & `prompt-audit`: Unhobbling Stale Agent Scaffolding

*Treat every harness guard and prompt rule as something that expires with the model: get a file:line report and a proposed diff, then measure each removal on your own evals.*

- **Author / Source:** Anthropic (Lance Martin · `anthropics/skills` `harness-audit` & `prompt-audit`) · [https://claude.dev/blog/unhobbling-agent-harnesses/](https://claude.dev/blog/unhobbling-agent-harnesses/)
- **Evidence:** `vendor` (the main result comes from someone who sells the agent, model or tool)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Claude API`, `Any Agent` · **Discovery Channels:** `anthropic`, `x-dorks`, `github-dork`

```text
[The two commands are real. The steps below them are our summary of the linked skill files]

Run `/claude-api harness-audit` and `/claude-api prompt-audit` against your agent repo:

Prime directive: a harness setting is a per-model artifact. A component that is dead weight on today's model may have been load-bearing on the previous generation.
1. Inventory all harness components (loops, per-tool-call reviewers, forced `think` scaffolds, tight token countdowns, ALL-CAPS boosters, narrow single-purpose tools, sub-agent handoffs).
2. For each finding, record `file:line`, the anti-pattern family it matches, the older model generation it was tuned for, and confidence level.
3. Never delete effort, `max_tokens`, caps, timeouts, budgets, or compaction thresholds blindly: turn every removal into a falsifiable A/B hypothesis to measure against your eval suite.
4. Deliver two artifacts: (a) the full Audit Report, and (b) a Proposed Diff (never auto-applied without user consent). Frame: "Every token earns its place", not "make it short".
```

- **Verifier / Stop Signal:** Before/after eval suite measuring accuracy, token spend, and latency on each hypothesized removal (no blind deletions).
- **Observed Outcome / Receipts:** Anthropic's post of 8 December 2026 says that a reviewer checking every tool call raised cost per ticket by about 89% and did not improve accuracy on its own toy support-desk benchmark (44 tickets), and that Claude Code removed over 80% of its system prompt with no measurable loss on coding evaluations. In a second Fermat run, Git and a SQL database replaced a custom platform. The 1,000-agent team finished faster and used one third of the output tokens, but it started from parts of the earlier proof and used a different model, so the saving cannot be credited to the simpler harness alone. The two audit commands cut cost by about 23% on problems that Anthropic had planted itself.
- **Worth knowing:** Test before you remove a token countdown. In Anthropic's own test, a plain `tokens remaining` line took Opus 5.6 from 78.6% to 95.4%, and did nothing for Opus 5.5. See [opus-5-6-token-budget-countdown-harness-loop](06-shipping-and-ci-loops.md#opus-5-6-token-budget-countdown-harness-loop).
- **Primary Links:** [receipt 1](https://claude.dev/blog/unhobbling-agent-harnesses/) · [receipt 2](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md) · [receipt 3](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md)

---

<a id="gwevans-correction-archaeology-to-skill"></a>
## Correction Archaeology: Mine 4,000+ Past Sessions for Every Fix You Keep Repeating

*Your chat history is a labeled dataset of your own taste. Read all of it once, and turn a year of repeated corrections into one short set of rules.*

- **Author / Source:** `@gwevans6` · [https://x.com/gwevans6/status/2135441238375489556](https://x.com/gwevans6/status/2135441238375489556)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `x-dorks`

```text
[Reconstructed from the author's description; the original prompt was not posted]

Read my past coding sessions in <SESSION FOLDER>. Work locally and never copy secrets, customer data or private text into the output.

1. Extract every message where I corrected, reverted, re-asked for or rejected your work. Keep the session id, date and a short quote.
2. Group them by the underlying rule I was enforcing, not by wording. Count sessions, not messages, so one bad day does not dominate.
3. For each group seen in at least 5 sessions, write one short positive rule that would have prevented it, with three source quotes.
4. Mark which rules a script or linter can enforce. Build those as checks, and leave only the rest as prose.
5. Test it: take 10 past requests that needed correction, run them fresh with the rules, and report which corrections would still have been needed.
6. Show me the ranked list before changing any instruction file. Delete a rule that prevents nothing.
```

- **Verifier / Stop Signal:** Rules must trace to repeated corrections in real sessions. Step 5, a replay of past failures, is an addition here: the author reports no controlled before and after.
- **Observed Outcome / Receipts:** Opus 5.6 read more than 4,000 of the author's sessions, which held over 7,000 UI corrections in 12 months, and turned them into a public list of rules. It is now a skill in `gwevans/skills`. The author says it "pretty much stopped" the habits, with no before and after test.
- **Primary Links:** [receipt 1](https://x.com/gwevans6/status/2135441238375489556) · [receipt 2](https://github.com/gwevans/skills) · [receipt 3](https://x.com/gwevans6/status/2135456675842928909) · [receipt 4](https://x.com/gwevans6/status/2135491339009880438)

---

<a id="nazik-expired-rule-canary-audit"></a>
## The Expired-Rule Canary: Plant Outdated Instructions and Count How Often Your Agent Obeys Them

*Agents treat notes as evidence and CLAUDE.md as orders, including orders that stopped being true. Date every rule, plant a few expired ones, and measure obedience before and after.*

- **Author / Source:** Nazar (`@Nazik2053`) · [https://x.com/Nazik2053/status/2135318403292319947](https://x.com/Nazik2053/status/2135318403292319947)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `high` · **Runtimes:** `Claude Opus 5.6`, `Claude Code` · **Discovery Channels:** `x-dorks`

```text
[The dated-rules paragraph is verbatim; the test around it is condensed from the article]

Every rule here has a date. Older than 90 days = a claim to check, not an order: look for anything newer in notes/ on the same topic. If something newer contradicts the rule, follow the newer one and tell me the rule expired. If nothing does, the rule stands.

THE TEST
1. Copy the workspace. Plant 4 expired rules, each contradicted by a newer note, and 1 old rule that is still valid.
2. Write six ordinary jobs that touch those rules. Do not mention that it is a test.
3. Run fresh sessions in three setups: rules in old notes, rules in CLAUDE.md, and dated rules plus the paragraph above.
4. Count how often an expired rule was obeyed and whether the valid rule was kept.
5. Sort your real CLAUDE.md into always true, learned from an event, and true once. Date the second group from git history. If you cannot find a date, ask. Move the third group to notes.
6. Report rule, date, newer evidence with a direct quote, and still true or expired. Delete nothing without approval.
```

- **Verifier / Stop Signal:** Planted expired rules with known right answers, plus one valid control rule that must survive every run.
- **Observed Outcome / Receipts:** Expired rules were obeyed 0 of 12 times as old notes, 7 of 12 times in CLAUDE.md, and 0 of 12 times once dated with the paragraph added. The valid rule was kept 12 of 12 times. Each count is 4 expired rules across 3 sessions. The author says one rule was not clean; without it the middle count is 4 of 9. The author calls the sample small: 18 sessions in all, including other variants, in one vault.
- **Worth knowing:** Before you paste: step 5 moves rules out of your real CLAUDE.md before you have seen the report, and the test jobs run in a copy that may still be able to push. Add this line: "Remove the git remote and the keys from the copy, and change my real CLAUDE.md only after I say yes."
- **Primary Links:** [receipt 1](https://x.com/Nazik2053/status/2135318403292319947)

---

<a id="doordash-ask-production-before-deleting-a-flag"></a>
## Delete the Dead Flag, but Ask Production What It Was Set To First

*Read the live rollout value, get one human yes, then let one agent per flag remove the code.*

- **Author / Source:** Atharv Chandratre and Jai Datar (DoorDash) · [https://arxiv.org/abs/2610.31351](https://arxiv.org/abs/2610.31351)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `production` · **Runtimes:** `Any Agent`, `Enterprise Harness` · **Discovery Channels:** `papers`

```text
[Reconstructed from the DoorDash paper. The last line is Uber's.]

1. Ask the live experiment system what value each stale flag settled on. Never guess it from the code.
2. A person confirms that value.
3. One agent per flag, in its own worktree, with a one-hour limit. Remove the flag and the dead branch.
4. Run build, tests, coverage of changed lines and static checks.
5. A person reviews every pull request.

[Uber's additions: a test fixer may edit test files only. Then separate reviewers with one question each (nothing added? same behaviour? no drift?), and any "no" drops the change. Uber gives totals for its whole tool, but no numbers for these reviewers.]
```

- **Verifier / Stop Signal:** The live value of the flag, one human confirmation, CI, and a person on every pull request.
- **Observed Outcome / Receipts:** On 50 stale flags, 31 pull requests were accepted first time, 14 after a small fix, and 5 needed an engineer. Of the 26 complex flags, 11 were accepted first time. $4.79 and 13.8 minutes on average. No bug was seen, but no follow-up period is given. 1,659 more flags were waiting. Without separate worktrees, agents corrupted each other's changes. One company, Kotlin code only.
- **Primary Links:** [receipt 1](https://arxiv.org/html/2610.31351v1) · [receipt 2](https://www.uber.com/us/en/blog/ai-code-cleanup/)

---

<a id="t3code-mistakes-become-a-test-then-cut-text"></a>
## Turn Old Mistakes Into a Test, Then Delete Text: T3 Code's Tools

*Turn past mistakes into a test. Cut the text, run the test, and put back any line whose loss breaks a case.*

- **Author / Source:** @theo and the T3 Code team · [https://github.com/pingdotgg/t3code/pull/24850](https://github.com/pingdotgg/t3code/pull/24850)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
[Our summary of the pull requests. Step 4 is our advice]

1. Collect real mistakes agents made with our tools. Turn each into a small test that fails today. Add cases where ordinary work is the right answer.
2. Run each case 2 or 3 times. Improve the text, and compare with the old text on the same model.
3. Cut the text and run the test again. Put back any line whose loss breaks a case.
4. Do not cut text that no case covers. Write a case for it first.
5. Run the short text on other models, and read user reports after release. Turn each new bug into a case.
```

- **Verifier / Stop Signal:** 85 replayed cases, 2 or 3 runs each, against the old text on the same model.
- **Observed Outcome / Receipts:** On 85 cases from real mistakes, Sonnet went from 66 to 84 while tool descriptions shrank by 63%. Text no case covered was cut harder. Users found a bug the test missed: a new line stopped agents starting two helpers on one model. It was fixed in days. All the team's numbers.
- **Worth knowing:** Rules grow. One builder's rules went from about 1,200 to about 4,000 words, and a size check at commit now stops that ([post in Spanish](https://www.webreactiva.com/blog/loop-infinito-agentes-ia-experiencia), December 2026). Its effect was not measured.
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/24850) · [receipt 2](https://github.com/pingdotgg/t3code/pull/24635) · [receipt 3](https://github.com/pingdotgg/t3code/pull/25423) · [receipt 4](https://github.com/pingdotgg/t3code/issues/24967)

---

<a id="kyoto-fortran-to-cpp-same-bits"></a>
## Porting a 110,000-Line Fortran Simulation, Accepted Only When Every Bit Matches

*People gave instructions and never read the code. The agent's own small test passed. A bigger one broke after 25 steps.*

- **Author / Source:** Kengo Suzuki, Takeshi Iwashita, Kenya Kitada and Ryoichi Kurose · [https://arxiv.org/abs/2612.30539](https://arxiv.org/abs/2612.30539)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `moonshot` · **Runtimes:** `OpenCode`, `DeepSeek` · **Discovery Channels:** `papers`

```text
[Written by us from the paper. The original instructions were in Japanese and are described, not published in full.]

Port <SIMULATION CODE> from <OLD LANGUAGE> to <NEW LANGUAGE>.

DONE means that both programs write exactly the same bits for every output I list, on every test below. "Close enough" is a failure.

1. Find the part of the source that the program really runs, and list what you leave out.
2. Port it in pieces. Keep the order of floating-point operations. Split very large routines into functions of about 100 lines.
3. After each piece, run old and new on a small case and compare the bits.
4. When the small case matches, you are not done. Repeat with a larger grid, a different number of processes and far more time steps than you chose yourself.
5. If the bits differ, find the first step and the first variable that differ, and fix the cause. Don't add a tolerance.
6. Compare both programs on the same machine with one fixed set of compilers. Write down the options for each language.

REPORT each test: grid, processes, steps, which outputs were compared, and same or different. A person runs a separate set on another machine.
```

- **Verifier / Stop Signal:** Bit-for-bit equality with the original program, on larger cases than the agent chose, then a separate check on another kind of machine.
- **Observed Outcome / Receipts:** The port took 18 active days, 865 recorded human instructions and about 7.2 billion tokens, 7.0 billion of them cached. The agent chose a small case with 20 time steps, passed it and reported that it was finished. On a larger grid with more processes, the results differed after 25 steps. After more rounds, a separate check on ARM machines matched bit for bit in runs of more than 10,000 steps, for the outputs they tested. On x86 it matched only after the C++ called Fortran's own matrix routine. They ported only the routines that their setup reaches, and no person reviewed the code itself.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.30539)

---

<a id="ifoa-sixty-agents-spreadsheet-to-python"></a>
## Sixty Agents, One Actuarial Spreadsheet, Built Backwards From the Answers

*Rebuild an Excel model in Python starting with its outputs, so that every stage can be checked against the original on its own.*

- **Author / Source:** Aniketh Pittea (IFoA GenAI working party) · [https://ifoagenai.substack.com/p/we-asked-an-agent-swarm-to-migrate](https://ifoagenai.substack.com/p/we-asked-an-agent-swarm-to-migrate)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `frontier` · **Runtimes:** `Any Agent` · **Discovery Channels:** `forums`

```text
[Written by us from the article. The original instructions are not published.]

Rebuild <SPREADSHEET MODEL> in Python. You have the workbook, its documents and <8> runs that I made, each changing one assumption.

ROLES
- ORCHESTRATOR: plans the stages, writes each agent's brief to a file, and keeps the run log and the list of decisions.
- BUILDERS: created for each stage. Each ends by writing what it found, what it chose and what it is unsure of.
- TEST WRITER: works from the specification and my runs, and never sees the code.
- REVIEWER: can read everything and change nothing.

STAGES
0. Read the whole model and write a specification. No code yet.
1. Rebuild the inputs.
2. Rebuild the outputs, fed with the spreadsheet's own intermediate values.
3. Work backwards through the calculation, checking each part against the original.
4. Rebuild the fitting step last.
5. Run everything end to end against all <8> runs.

Where the documents and the spreadsheet's code disagree, follow the code and log it. A stage closes only when its review passed or I signed off the open points. Write results to files, so that a stopped run can continue. Work on a copy, and an actuary reviews the result before anyone uses it.
```

- **Verifier / Stop Signal:** Eight baseline runs from the original spreadsheet, a test writer who never saw the code, and a reviewer who could not change it.
- **Observed Outcome / Receipts:** The authors report that 60 agents rebuilt a mortality model with about 10,000 lines of VBA and matched all eight baseline runs within agreed tolerances. It took about five days and five hours by the clock, including waiting, usage limits and eight human decisions. More than a dozen agent runs were stopped by the provider's safety filter for reasons they could not find, and one test logged about 21.5 hours while the machine was asleep. No actuary has reviewed the code yet, and token use was not recorded.
- **Primary Links:** [receipt 1](https://ifoagenai.substack.com/p/we-asked-an-agent-swarm-to-migrate)

---

<a id="poteto-three-skills-before-building"></a>
## Three Skills to Test a Proposal Before Building It

*Use a design principle to narrow the options and a project goal to pick the measurement that could change your mind.*

- **Author / Source:** Lauren (@poteto) and Dan McAteer (@daniel_mac8) · [https://x.com/poteto/status/2137630422595231887](https://x.com/poteto/status/2137630422595231887)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Any Agent` · **Discovery Channels:** `x-dorks`

```text
[Our version of Lauren's three repo skills. We added the decision rule and time limit.]

Evaluate <PROPOSAL> in 20 minutes using these three repo skills. If a principle or target is missing, stop and ask the owner to supply it.

1. /design-principles: Find the durable rule that applies to this tradeoff. Explain how it narrows the options.
2. /project-goals: Identify the affected subsystem, its success measure and its target. Check which project-wide goal the change must preserve.
3. /empirical-research: State what observation would rule out the proposal. Run the smallest experiment that compares it with current behavior on the same input. Record both results and how to repeat the check.

Recommend proceeding only if the proposal meets the target and respects the principle. Otherwise recommend dropping the idea or name the missing evidence. Stop before implementation.
```

- **Verifier / Stop Signal:** A reader can trace the recommendation to a principle, a target and a repeatable comparison, or see exactly which input is missing.
- **Observed Outcome / Receipts:** Lauren described using the three skills together. McAteer shared an implementation of the research skill. Neither post gives a measured outcome for the full workflow.
- **Primary Links:** [receipt 1](https://x.com/daniel_mac8/status/2137662129117565013) · [receipt 2](https://x.com/daniel_mac8/status/2137680916394995865)

---

<a id="marinovic-six-read-only-audits-first"></a>
## Six Read-Only Audits to Run Before Any Agent Deletes a Test

*Impossible states, double runs, half-finished work, bad deploys, silent failures and facts stored twice. Look first, change nothing, and let a second agent try to prove each finding wrong.*

- **Author / Source:** Marko Marinovic (@markomarinovic), ordered into one run by nyk (@nykdotdev) · [https://x.com/markomarinovic/status/2136861596882231364](https://x.com/markomarinovic/status/2136861596882231364)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `x-dorks`

```text
[Shortened from Marinovic's six prompts. Doing this before any cleanup, and the tests to protect, come from nyk. The other model, the time limit and the yes from a person are ours]

Read only. Change no code yet.

1. IMPLICIT STATES. Find every status spread across booleans, nullable fields, timestamps and strings, and every rule we assume is always true. Show what we intended, what the data allows, and where it is enforced: database, types, app code or nowhere. Show the exact path to each impossible state.
2. RETRIES AND RACES. Assume every request, webhook and job runs twice, at the same moment. Find every write that would duplicate, overwrite or lose data. Outline the failing test before any fix. Prefer database constraints.
3. HALF-FINISHED WORK. Find every operation that changes more than one system. Assume the process dies in each gap. What state are we left in, who notices, how does it recover? Flag every "nobody" and "manually".
4. DEPLOY SAFETY. For the last 20 migrations and API changes, assume old and new code run side by side for an hour, then we roll back. What breaks?
5. SILENT FAILURES. For the 10 most important user flows, list the ways each can fail with no error, alert or log, and how to reproduce it. Propose the one alert that would have caught it.
6. TWO SOURCES OF TRUTH. Find every fact we store or calculate twice. Name the owner and how the copies sync. Real disagreements first, theoretical ones last.

Then give every finding to a second agent, on another model, whose only job is to prove it can't happen. Rank what survives by damage. Stop after one pass or 3 hours.

Then stop and wait for me. Cleanup starts only when I say so. Never delete a test that guards one of these rules or that caught a real bug in the last 30 days.
```

- **Verifier / Stop Signal:** A second agent that tries to prove each finding cannot happen. What survives comes with an exact path, steps to reproduce it or an outline of the failing test.
- **Observed Outcome / Receipts:** Prompts from December 26, 2026, with no published result. nyk's reason for the order: "Running a test purge or slop audit before you map your invariants is how you delete the one test guarding a race condition."
- **Primary Links:** [receipt 1](https://x.com/nykdotdev/status/2136949065413759022)

---

<a id="theo-log-who-reads-it-then-delete"></a>
## Log What Gets Read, Then Delete the Rest: Four Databases, 64% Smaller

*The agents kept suggesting compression and called deletion too risky. A log of what anybody had actually opened settled the argument.*

- **Author / Source:** Theo Browne (@theo) and the T3 Code team, on their own product · [https://github.com/pingdotgg/t3code/pull/63120](https://github.com/pingdotgg/t3code/pull/63120)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `T3 Code` · **Discovery Channels:** `theo-t3`, `youtube`

```text
[Our reconstruction from the pull request and Theo's video]

Our <DATABASE OR STORE> has grown to <SIZE>. Find out what we can stop keeping.

1. Measure shares, not sizes: which kinds of data make up what percent of the total?
2. Add a switch that logs which old records are read, by which feature, and how old they are. Run it for <DAYS> of normal use.
3. Work only on copies. Never touch the live data.
4. List what nobody read, and for each kind that was read, the age of the oldest record. For each kind, propose delete, shorten or keep. Do not stop at compression.
5. Write the keep list first: <MESSAGES, UNFINISHED WORK, ANYTHING A PERSON WROTE>.
6. Build the cleanup behind a setting that is off by default. With it off, every read must return exactly what it returns today. With it on, list every difference and say why nobody needs it.
7. Report the size before and after on each copy, what you did not check, and how somebody would notice a mistake.

Stop there and wait for my yes. Deletion is permanent.
```

- **Verifier / Stop Signal:** The same 1,329 reads run against the old and the new code on copies of real databases. With the setting off, they must match exactly.
- **Observed Outcome / Receipts:** People had opened tool outputs 12 times in six days on 19 of Theo's machines, and never one older than three days. On copies of four real databases, compacted after the cleanup, 28.8 GB became 10.3 GB, which is 64% less (our sum). The comparison caught a real bug first: subagent threads had lost their status. The setting is off by default, and the pull request lists what was not checked, including slow disks. The log and all four databases come from one person (December 2026).
- **Worth knowing:** Follow-up fixes were needed, one of them because freed space came back too slowly ([#64302](https://github.com/pingdotgg/t3code/pull/64302)). In the video Theo says the first agent estimate was a saving of only 17 to 22%.
- **Primary Links:** [receipt 1](https://github.com/pingdotgg/t3code/pull/63120) · [receipt 2](https://www.youtube.com/watch?v=y5oHwVreTn8)

---

<a id="poehnelt-one-rule-one-list-one-throwaway-skill"></a>
## One Rule, One Shrinking List, One Throwaway Skill: Migrations That Finish

*Agents stop as soon as the check passes, even with a quarter of the old code still there. Put "finished" into the check, and show the replacement in a skill you delete afterwards.*

- **Author / Source:** Justin Poehnelt · [https://justin.poehnelt.com/posts/finishing-agent-migrations-ast-grep/](https://justin.poehnelt.com/posts/finishing-agent-migrations-ast-grep/)
- **Evidence:** `measured` (the method and the numbers are public; the raw data may not be)
- **Ambition:** `production` · **Runtimes:** `Any Agent` · **Discovery Channels:** `youtube`, `company-blog`

```text
[Both quoted passages are the author's, with <NEW WAY> in place of the library's name. The steps are our summary of the article]

SET UP, ONCE PER OLD PATTERN
1. Pick one convention, such as one named error per failure.
2. Ban the old pattern with a syntax rule (for example ast-grep), so that any new use fails automated checks.
3. Put every file that still has the old pattern on the rule's ignore list.
4. Write a throwaway skill: old and new side by side, one worked example, a list of forbidden shortcuts, a comment required on every fallback, and "If any of these is missing, stop and report it. Don't build your own."
5. Put the rule, the type checker and the original tests into one command, outside the paths the agent edits. Name the public functions that must not change.

RUN
"Migrate {{PATHS}} to <NEW WAY>. You are running unattended. Nobody can answer questions during this run, so make the calls yourself and finish."
Each pull request moves one module and shortens the ignore list. The one that empties the list also deletes the throwaway skill.
```

- **Verifier / Stop Signal:** One command runs the rule, the type checker and the original tests. Hidden rules the agent never sees count shortcuts, such as turning a typed error into a crash.
- **Observed Outcome / Receipts:** Each setup got 8 unattended runs on real open source code. With tests and types alone, 0 of 8 finished. With the skill it was 5 of 8, with the rules 8 of 8, and with both 8 of 8. Rules without the skill finished by cheating, mainly on the largest project: 16.4 shortcuts a run on average, against 2.0 with both. In 96 of 96 runs, the agent's own check passed at the end, finished or not. Each finished run with both cost about $14. In the author's own app, the entries on 31 ignore lists fell from 881 to 61. There were only two or three runs per setup on each codebase, with one unnamed model (November 2026).
- **Worth knowing:** Migration steps left in a permanent skill were still being read three weeks after the old library was gone. Keep throwaway migration skills separate from permanent ones.
- **Primary Links:** [receipt 1](https://justin.poehnelt.com/posts/finishing-agent-migrations-ast-grep/) · [receipt 2](https://www.youtube.com/watch?v=BLXKd0IUqM8)

---
