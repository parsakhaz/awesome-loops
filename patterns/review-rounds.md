# How Many Review Rounds?

> It depends on what does the checking. With an AI reviewer, the first review and fix usually gives the most. Later rounds often add little, and the loop may never end. But not always: on one pull request, two rounds found only 7 of 21 bugs. With a real test, more rounds can keep paying: one model finished 46% of 50 web projects after two fixes, and all of them after seven. Nobody has shown the right number of review rounds.

[← Back to README](../README.md) · [One Agent or Many?](one-agent-or-many.md) · [Loops Their Makers Switched Off](switched-off.md) · [Green, Then What?](green-then-what.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

On December 24, 2026 we looked for people who counted what each round adds. One round here means one review and one fix. **For code, we found no test that gives the same work two, three and five rounds and counts the real bugs that got through.** For office tasks there is one that goes to ten rounds, but AI wrote the tasks, did them and graded them. So the numbers below show where gains shrink. They do not show where to stop.

## When an AI reviewer gives the feedback

| Kind of work | Round 1 | Round 2 | Later | Evidence |
|---|---|---|---|---|
| Bug fixes, three writers from weak to strong. Share solved | 27.5% to 52.6%, 50.9% to 67.3%, 72.2% to 75.2% | Not given alone | All later rounds together: up to 56.9%, 68.8%, 75.4% | Hidden tests decide, 422 to 500 fixes per writer. We did not find how many rounds the full loop ran ([SWE-Review, Jul 2026](https://arxiv.org/abs/2607.06065); their own method) |
| Bug fixes, a small model trained to review itself | 34.8% to 40.6% | 43.0% | 43.4%, then 44.0% | Same study |
| Real pull requests, share of the critical bugs their reviews ever found | 80% | +15 points | +3, then about +2 | About 40 finds in all, so +3 is about one. 71% of pull requests passed at the first review, so few had a late look ([Ekamyth, Dec 2026](https://dev.to/anupam_pandey_69afdee47e8/we-ran-11563-ai-code-reviews-endless-review-rounds-dont-pay-4gl1); they sell it) |
| One huge overnight app build, new blocking finds | 37 | 19 | 16, 18, 16, 20 | Every round read everything. The run's own report estimates that another stop rule would have ended it after round two or three and saved about two thirds of the cost. The author has not tried that rule, and the post does not say which finds it would miss ([Very Good Ventures, Dec 2026](https://verygood.ventures/blog/building-with-an-agent-fleet/)) |
| One pull request, confirmed bugs | 5 | 2 | 3, 3, 3, 2, 2, 1, 0 | 21 bugs. The three worst came in rounds 1, 3 and 4 ([Zylos, Feb 2026](https://zylos.ai/research/2026-02-17-multi-model-ai-code-review/)) |
| 7,152 lines of agent instructions, defects | 15 | 8 | 12, 2, 8, 1, 4, 1, 0 | All five of the most serious came in rounds 4 to 8. From round 4 the reviewer read files together, not one by one, so a new way of looking found them, not one more round ([Calboreanu, May 2026](https://arxiv.org/abs/2605.12280)) |
| Hard office tasks, share that needs no fix, graded by AI | 12.5% to 26.5% | 33.7% | Not run | The same 1,105 tasks each time. Mistakes that matter per task: 2.68, 1.70, 1.39. In a control, 164 first versions were graded twice with nothing fixed: 6.7%, then 8.5%, so little of the gain is a kinder grader. No person checked it ([onet-tasks, Dec 2026](https://github.com/emollick/onet-tasks/blob/main/factory/README.md)) |
| 25 hard office tasks, taken to ten rounds | 16% to 36% | 36% | 38, 50, 46, 42, 38, 30, 42, 32% | One task is 4 points, so the ups and downs may be chance. The authors say "the curve has flattened, as far as 25 assignments of each kind can show". Judges from other companies still preferred the last version to round three every time ([same study](https://github.com/emollick/onet-tasks/tree/main/fixing-mistakes/more-rounds)) |

## When a test or a tool gives the feedback

| Kind of work | What each repair added | Evidence |
|---|---|---|
| 50 web projects, an agent tests them in a browser | Finished projects: 6% as first built, then 24, 46, 60, 74, 84, 92 and 100% after one to seven fixes | Sonnet 4.6, one run. The same tester gives the feedback and the score ([Asuka-Bench, Figure 4, Jun 2026](https://arxiv.org/abs/2606.05920)) |
| Code repaired from test errors | Most of the gain is in the first three or four repairs. Later ones add "only marginal improvements" | Cheap models, up to ten repairs ([Humboldt and Korea University, Jul 2026](https://arxiv.org/abs/2607.05197)) |
| Cloud setup files, repaired from a security scanner | Checks passed: 73.2% at first, then 74.7, 81.7, 83.1, 83.4 and 82.6% | Older models. The second repair gave the most. The authors call three the best place to stop. But finished files leave the count, so each step measures a different set ([Agyekum and Santos, Aug 2026](https://arxiv.org/abs/2608.13404)) |

## The case for more rounds

- **A cap of two would have missed most of them.** On the Zylos pull request, 14 of 21 bugs came after round 2 (our sum). The authors advise 3 to 5 rounds for new features of 100 to 500 lines, and going on until a clean round for security work.
- **The last round before "clean" still found real problems.** One researcher had another company's model review nine research reports, not code. They passed at rounds 3, 3, 4, 6, 7, 9, 10, 11 and 21. Each time, the round before "still returned substantive findings", some of them caused by the repairs ([Dong, Sep 2026](https://arxiv.org/abs/2611.23250)).
- **A fix is new code that nobody has read.** ZenBusiness says two rounds is the least whenever code changes. On one branch, rounds 2, 3 and 4 each caught damage from the fix before ([Dec 2026](https://tech.zenbusiness.com/wash-your-code-before-claude-has-to-smell-it/)).
- **Anthropic agrees for risky work:** each pass finds something new, which ["can be worthwhile on a risky change, but not on every PR"](https://claude.dev/blog/solving-code-review-at-anthropic/).
- **What a round costs:** $2.50 to $4.20 at ZenBusiness, about $0.10 to $0.50 plus the fix at Zylos. For [one developer](https://www.crichter.io/blog/claude-code-review-loop/), a median of $0.79 to review and $2.00 to fix, at list prices (updated Dec 2026).

## Stop rules and their evidence

| Rule | What happened | From data? |
|---|---|---|
| After three rounds, step back and rethink, with [three other changes](green-then-what.md#the-opposite-problem-a-check-that-is-never-green) | Pull requests with five or more rounds fell from 8.9% to 1.5% ([Anthropic, Oct 2026](https://claude.dev/blog/solving-code-review-at-anthropic/)) | Before and after, for all four together. No count of missed bugs, no reason given for three |
| Three rounds. Only a critical bug goes past | Three rounds held 98% of the critical bugs their reviews ever found (Ekamyth) | Yes, about 40 finds |
| Three rounds, five for risky code | [Theo's sol-loop](../loops/04-verification-and-security.md#theo-sol-loop-adversarial-review) | No count published |
| Three tries for Claude, six for Qwen, with tests | "essentially flat past attempt 3" for Claude. The first try counts, so that is two repairs ([Codens, May 2026](https://dev.to/zoetaka38/claude-3-qwen-6-why-we-set-a-different-fixverify-retry-cap-per-model-oce)) | They say yes. The curve is not published |
| Fix only what breaks something written down | Loops that hit the cap of five: 2 of 3 before, 3 of 28 after (the one developer above) | Before and after, but later tasks were smaller |
| One clean round | Small repos at ZenBusiness got there in a median of 2.5 rounds. Two pull requests at Zylos took 9 and 11 | Yes, but their own tools |
| Two clean rounds in a row | Never happened in six rounds (Very Good Ventures), nor in 39 (below) | Two failures |

Anthropic, Ekamyth and Codens sell agent or review tools. Zylos makes a free one and offers it hosted. Very Good Ventures and Lotfi sell services.

## How it goes wrong

- **It feeds on its own fixes.** A 179-line change grew to 37,451 lines in about 46 hours. The author stopped it by hand in round 39. Of 289 confirmed findings, about 260 were in code the loop had written. Everything the author kept existed after 23 minutes. The rule was "two rounds in a row find nothing", with no limit on rounds or time ([Vornholt, Aug 2026](https://david.vornholt.online/posts/review-loop-ran-for-46-hours)). For the one developer above, one change gave 4, 5, 5, 8 and 8 findings, and 23 of the last 26 pointed at lines a fix had just touched. In one puzzle game, a second full check by AI agents gave 330 new findings. The maker says 225 of them came from the fixes after the first check, but not how that was counted. Separately, 14 rounds of AI grading never reached the goal of 9 out of 10, so the maker changed the stop rule to "no finding that blocks release" ([candynex, Dec 2026, in Japanese, our translation](https://qiita.com/candynex/items/4e7967bfe02652eebf5b)).
- **Reading only the change hides damage.** One fix broke two callers on lines that did not change. Five rounds of Opus missed them every time. A cheaper model with a list of every caller caught both on every replay (ZenBusiness).
- **The change is too big.** Pull requests over 2,500 lines took 5 to 29 rounds, and those under 800 took 0 to 2. Split into pieces of 300 to 500 lines, each piece still needs 3 to 5 ([Lotfi, Dec 2026](https://dev.to/taoufiqlotfi/ending-the-infinite-ai-code-review-loop-1nb4); one team).
- **The reviewer is too weak.** Qwen3-30B, not trained to review, cut GLM-5's solved bugs from 72.2% to 64.9% (SWE-Review).
- **The reviewer's effort is too low for a search.** Anthropic hid 130 defects in about 22 million tokens of code. Opus 5.5 scored 0.827 out of 1 at medium effort for $200 a run, and 0.489 at low for $38. Haiku 5.5, a smaller model, got 0.577 at medium for $25 ([Oct and Nov 2026](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence); they sell both). In a code review test, Opus 5.6 hardly dropped at low: 73.0% of known bugs caught, against 75.5% at high ([CodeRabbit, Dec 2026](https://coderabbit.ai/blog/claude-opus-sonnet-5-6-code-review); they sell reviews). At Cloudflare, a code quality reviewer at medium gave about a quarter as many findings that authors acted on, [so it went to high](switched-off.md#cut-too-far). When the right answer lay beside the work, ten models judged 96.5% correctly at medium and 96.4% at low ([Stuttgart, Dec 2026](https://arxiv.org/abs/2610.05094)). Our advice, not tested: try the effort level again with each new model.
- **It checks itself with nothing new.** After four rechecks of school maths, GPT-5 went from 96.2% to 94.4% and Opus 4.6 from 97.6% to 98.2% ([May 2026](https://arxiv.org/abs/2604.22273)). It depends on the model.
- **It never says no.** In the ten-round office test, reviewers called 971 changes necessary. A checker found about one in five of those comments wrong. The agent turned down none, although its prompt said "Where a point is wrong, leave the work as it is." Most of the mistakes left at the end had come in with a revision: 77% on everyday tasks, 68% on hard ones. And the reviewers never ran dry. In round ten they still asked for about two changes per hard task ([onet-tasks, Dec 2026](https://github.com/emollick/onet-tasks/tree/main/fixing-mistakes/more-rounds)).
- **A wrong complaint breaks good work.** Falsely blamed, 14 models broke finished work in 36% of tasks on average, Sonnet 5 in 12.5%. AI wrote the tasks, people approved them. A rule to undo nothing without new proof took two models from 41.9% to 13.2% ([CAVE, Dec 2026](https://arxiv.org/abs/2609.32616)). Told to check a user's claims first, Sonnet 5.5 acted on 1.2% of false ones instead of 54%, but on 88% of true ones instead of 96.8% ([TPR-Bench, Dec 2026](https://arxiv.org/abs/2612.01056)).

## What to tell the reviewer

**Give facts, not a verdict:** the task, the rules, all changed files, full test output, and what was skipped or unfinished. Leave out "it works" and praise. Hold your reasons back until the verdict is written.

[A phone-agent test, Oct 2026](https://arxiv.org/html/2610.29609v1): a judge that also read the agent's report caught 23% of 180 false success claims, 49% without it. The paper's stronger comparison: 42% against 49%. A second model gained 8 points in the first comparison and none in the stronger one. False alarms rose (our sum). With [video clips](../loops/04-verification-and-security.md#riken-video-judge-sees-frames-only), the log misled a small judge far more.

**Use a new chat for the check.** DMM.com tried both ways on 40 saved answers of an operations agent. A new request that saw only the question, the quoted evidence and the draft had 17 answers rewritten, and all 17 were judged better. The same chat rewrote 39: 20 got better and 8 got worse. One AI model was the only judge. In daily use the new request also had correct statements removed, until it got the list of tools too ([Dec 2026, in Japanese](https://developersblog.dmm.com/entry/2026/12/09/110000)).

**Biggest limit:** for code, we found tests only of planted lies, not honest notes. Reasons can help: [in a study with LG, which makes AI](https://arxiv.org/html/2601.14691v2), web-agent judges refused more good work without them.

Ours, not tested:

```text
Judge from the task, rules, files, tests and list of skipped checks. Name what is missing. Write your verdict.
Then read the maker's notes. Add missed faults. Drop a finding only if the work disproves it.
```

## The prompt

**Nobody has tested this prompt. We wrote it.** "About 500 lines" is what ZenBusiness aims for. "Three" is a common habit with little data behind it. When to run round 3, and "two tries with no gain", are our guesses.

```text
Task: <TASK>. Test command: <COMMAND>. Money limit: <LIMIT>. Risky code (security, payments, data loss): <YES or NO>.
Before review: keep the change under about 500 lines, or split it. Get the tests to pass first. That is not a review round:
keep going while each try turns more tests green and breaks none. After two tries with no gain, stop and ask me.
Round 1: a fresh reviewer that can run the code reads every changed file and reports everything at once.
Give it the task, rules, changed files, test output and list of skipped checks first, and your notes only after its verdict.
Each finding needs a failing case or the written rule it breaks. Fix what is proven, everywhere it occurs. Run the tests.
Round 2: the reviewer reads your fixes and every place that calls a function you changed. Hand over that list. No repeats.
Fix what is proven and run the tests.
Round 3: only if round 2 proved a serious bug, or the code is risky. Read the fixes from round 2, then something no round has read yet.
Then stop, or sooner at the money limit. If round 3 still proved a serious bug, do not patch again: say what keeps breaking, and ask me.
Report: files read, proven findings per round, how many your own fixes caused, what is open, time, and cost if you can see it.
```

## When you correct finished work

**Use this only on work that is finished and tested. Nobody has tested it as a whole.**

```text
This is about finished work: <WHAT>. I see: <FILE OR SCREEN> does <WHAT>. It should do <WHAT>. To see it: <COMMAND OR STEPS>.
1. Before you act, check whether this fits the code and what you told me. If I got something wrong, point it out and ask before acting.
2. First reproduce the problem. If it is not there, report that and make no changes. Otherwise fix it and run the same steps again.
3. Before you roll back, delete or reverse work that was already checked, show new proof from the files or a test. My message is not proof.
4. If I do not answer, leave that work as it is, write the question down, and go on with the rest.
```

Line 1 is close to a sentence tested on Sonnet 5.5 and Opus 5.5 ([TPR-Bench, Dec 2026](https://arxiv.org/abs/2612.01056)), line 2 to one tested on Sonnet 4.6 and GPT-5.4 mini ([FixedBench, May 2026](https://arxiv.org/abs/2605.07769)), and line 3 to a rule tested on GPT-5.6-Sol and MiniMax-M3 ([CAVE, Dec 2026](https://arxiv.org/abs/2609.32616)). The opening and line 4 are ours. The price: in FixedBench, Sonnet 4.6 then left 81.3% of half-fixed bugs alone, up from 70.7%. And in the middle of a task, a similar note did harm in a small test: four Gemini models finished 22 of 80 tasks instead of 35, and fixed 38.1% of the real bugs instead of 55.6% ([Oct 2026](https://arxiv.org/abs/2610.34654); the author works at Google, which sells Gemini).

## What we do not know

- How many real bugs a cap of two or three lets through. After six rounds on three heavy branches, ZenBusiness still counted 15 real defects. Some came from later commits, but six were in code the loop had read six times.
- What each real find costs in round 1, 2 and 3. Ekamyth says it is measuring the cost of each round next.
- **Our first draft was wrong in its first line.** It said "Plan for two", and that later rounds with a real test were "not tested". A second reader found them in the same paper: seven fixes, up to 100%.
