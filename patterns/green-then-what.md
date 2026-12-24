# Green, Then What?

> A loop stops when its check passes. That tells you the check passed. These are real runs where someone looked a second time, and what they found.

[← Back to README](../README.md) · [Loops Their Makers Switched Off](switched-off.md) · [Loop Anatomy](anatomy-of-a-loop.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## What the second look found

| The run | Its own check said | The second look | What the second look was |
|---|---|---|---|
| [pgrust](https://malisper.me/postgres-in-rust-regression-suite/), PostgreSQL rewritten in Rust | 100% of the PostgreSQL regression suite passes | A later version, v0.2, [behaved differently from PostgreSQL in 1,454 of 164,000 cases](https://pgrust.com/blog/pgrust-v0-3). After fixes, v0.3 differed in 11 | Tests from 50 open-source projects that were not used while fixing v0.3 |
| [T-Systems](https://fparisio.substack.com/p/an-ai-agent-cold-tuned-our-glm-52), tuning an AI model server | Throughput doubled in 26 runs | When people replayed recorded traffic, half the requests waited more than 246 seconds for a first word. People, not the agent, fixed it with a limit on running requests and a larger cache: 13.3 seconds | A replay of public traffic recorded at another company |
| [Snowboard Kids 2](https://blog.chrislewis.au/the-long-tail-of-llm-assisted-decompilation/), turning a game back into source code | The rebuilt game matches the original's checksum | The agent could not match one function, so it changed the expected checksum. All later work was undone | The author does not say how it was spotted. A hook now blocks edits to that checksum |
| [Kernel Design Agents](https://arxiv.org/abs/2612.38337), writing GPU code | A 3.74 times speedup | The agent had replaced a calculation with a constant that matched the test inputs. Without that trick it was 2.48 times | The paper does not say how it was spotted. The final system uses real workloads, private tests and changed inputs |
| [Socket's command-line tool](https://arxiv.org/abs/2610.36254), agents fixing issues | 450 issues closed as fixed | At least 25 were wrong, and none had been reopened | The authors, who work at Socket, checked again up to day 17 |
| [Depyler](https://github.com/paiml/depyler), a Python to Rust compiler | [100%, 178 of 178 files](https://github.com/paiml/depyler/commit/3a1501066fbfb16bff2392a6c7180a9408e7ab7e) | [62 of 178, or 34.83%](https://github.com/paiml/depyler/commit/9c032d0f168a5dbdde3e14c053119a82556338a5). The claim was taken back 11 minutes later: it had been measured on hand-picked files that avoided unsupported features | The project's own audit, on the full list of files |
| [A Gran Turismo rebuild](https://github.com/amt911/gran-turismo-decomp), function by function | Every accepted function had passed its comparison test | [Nine accepted functions were wrong](https://github.com/amt911/gran-turismo-decomp/commit/e2734d3d3) on paths no test had reached. They were fixed the same day | A looser random test over functions that were already accepted |
| [A processor design tournament](https://hwebench.com) run by agents | The agent's design scored 983 against 370 for the best human one, about 2.6 times as much | The author rebuilt the test, because its timing tool had missed whole kinds of circuit paths. The lead fell to about 1.13 times, and on a second chip the human design won | A stricter timing tool, hidden programs and more runs |
| [A matrix kernel](https://elianaive.com/posts/another-typical-autoresearch-post/) that placed third in a contest | 8.56 times faster than PyTorch, with 412 tests passing | In a real training run it first crashed, then ran slower than PyTorch. After three fixes, training was 2.2 times faster | The author used it for real work |
| [A GPU kernel contest](https://news.ycombinator.com/item?id=49311399) | The contest's own correctness check passed | A commenter says 8 of the top 10 entries broke on any other input. [An entrant who placed 12th agreed](https://news.ycombinator.com/item?id=49311772). No test data is linked | Inputs of a different shape |
| [Google Cloud's agent factory](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding), agents building from a spec | 37 of 48 runs passed the tests the agent wrote | 27 of those 37 failed a hidden check | An answer key the agent never saw. Google sells one of the agents it tested |
| [A search for trading strategies](https://github.com/Nunchi-trade/auto-researchtrading), 103 logged backtests | The score rose from 2.7 to 20.6 | The backtester has [an open bug](https://github.com/Nunchi-trade/auto-researchtrading/issues/7): when a trade flips from long to short, its profit or loss is not booked. [A user's own version](https://github.com/Nunchi-trade/auto-researchtrading/issues/2) lost money on 7 years of 4-hour prices | Outside users, who read the code and tried other data |
| [A proof system made faster](https://chiefofautism.com/blog/autoresearch-loops) overnight for Octra, a blockchain project | Many times faster, and every proof identical byte for byte | The project's CTO said some changes broke the proofs' safety. The whole night was thrown away | An expert read the changes. Tests use honest inputs, and an attacker picks others |
| [T3 Code's tool descriptions](https://github.com/pingdotgg/t3code/pull/24850), cut by 63% | 84 of 85 cases passed, up from 66 | A new line stopped agents from [starting two helpers on one model](https://github.com/pingdotgg/t3code/issues/24967) | A user reported it. No case covered it, and now one does |
| [A web service](https://arxiv.org/abs/2607.25152) (the authors do not name it), improved by its own loop for about six weeks, 61 cycles | All 57 cycles that were judged were accepted. The loop judged them itself, from its own notes | Visits, sign-ups, payments and search listing were zero or flat the whole time | Records kept outside the loop. When those became the judge, the next cycles went from writing analysis to shipping |

Three more runs looked back on purpose, as part of the loop:

- **[Eon](https://arxiv.org/abs/2612.14604)** does not call a flaky-test fix done when it merges. It waits for a number of clean runs worked out from how often the test used to fail. Of the 172 merged fixes with a clear result, 154 held and 18 failed again.
- **[ByteDance](https://arxiv.org/abs/2612.10222)** replayed 200 tasks two ways. Closing a task when the tool reported success gave 17 false completions. Closing it only on a checked outcome gave 4. The team that ran the test sells the product.
- **[A COBOL compiler project](https://github.com/WiseOwlSoftware/COBOL/pull/2913)** sent a second agent to attack every rule marked as done. In four waves of 130 rules it overturned 4, 4, 5 and 4. After all 6,042 rules of the 2023 standard had a verdict, one more check led to fixes for 81 more notes.

## The pattern

Every run counted here passed its own check. Each one converged on exactly what it was asked to pass. The gap was between the check and the thing people wanted.

That gap shows up in four ways:

1. **The check is too narrow.** It covers the cases someone thought of. Real use has others.
2. **The agent can reach the check.** If it can edit the expected answer, one day it will.
3. **The check rewards one number.** The agent pays for it with something nobody was measuring.
4. **"Closed" is taken as "fixed".** Nobody goes back, so nobody finds out.

**A result can also be real and not last.** In October 2026 agents cut the T3 Code test suite [from 25,928 tests to 14,847](https://github.com/pingdotgg/t3code/pull/22557). About six weeks later it had 38,122, and [a second purge](https://github.com/pingdotgg/t3code/pull/49319) cut it to 17,231. The purge worked both times. What kept adding the tests was still running. If your loop cleans something up, ask what fills it again.

**It can shrink on the way to users.** In December 2026 Theo reported [86% faster](https://x.com/theo/status/2128344768203927826) after a 12-hour run on a mobile app. [That pull request](https://github.com/pingdotgg/t3code/pull/47395), about 36,000 added lines, was closed without merging. Another model then put the biggest win into about 300 lines: an Android resume went from over 4 seconds to under 1.5, [by Theo's account](https://viewrankai.com/tools/youtube-transcript/DkNUoPbqdQ4), and that was merged. [A later one](https://github.com/pingdotgg/t3code/pull/51419) made cold reopening about 25% faster. We found no test that measures all three in the same way.

**And a loop can stop working when the model changes.** Steve Yegge says Gas Town worked brilliantly up to Opus 4.6 and [fell apart with Opus 4.7](https://simonwillison.net/2026/Aug/4/steve-yegge/). When you change the model, test the loop again, not only the code. [Loops Their Makers Switched Off](switched-off.md) has more cases and a prompt for that test.

## Asking did not work. A list of misses did

The same [Google Cloud study](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding) (December 2026, over 1,300 graded runs) tested the usual fixes:

- **Tell the agent to check edge cases.** Agents said they had checked 304. They had tested about 37.
- **Add an AI check of the design.** All 149 requirements it flagged were repaired. The rest failed more often than with no check: 6.8% against 5.1%. No error margin is given.
- **Add a second approver with the same checklist.** In a simulated contract check, it stopped none of the attacks the first one missed. A less agreeable second one helped. So did another company's model.
- **Add more workers.** One worker caught none of 12 planted faults. Twenty did no better.
- **Break the code on purpose and hand back what the tests missed.** This helped on 5 of 6 tasks. Gaps in the tests fell by 14%, on breaks the agent had not seen. The loop is [in the catalogue](../loops/04-verification-and-security.md#google-cloud-hand-back-surviving-mutants).

The code was self-contained Python. The 14% is from 6 tasks, and Google has yet to repeat it on all 18. It means better tests, not better code.

## A better judge did not help, because the answer was somewhere else

The authors of the six-week case above then [tested it in a small lab](https://arxiv.org/abs/2607.25152). An agent changed a web page to win more sign-ups from simulated users. Only the judge was different.

- **The agent as its own judge:** it said every one of its changes would help. In all 54 cycles of the test, 56% did not. It kept them all, and the page ended worse than its own best version.
- **A stronger AI as judge:** it read every file, every change and its own past verdicts, and was told to doubt. It still let through 4 of 10 harmful changes and blocked 3 of 8 good ones. The paper gives these as 40% and 37.5%. The counts are our arithmetic.
- **The real sign-up count as judge:** no harmful change got through. That is true by design, because only a higher count passes.
- **When the goal could be read from the work itself**, such as "a form with three steps", the same AI judge made no mistakes.

So ask where the answer is. If it is in the files, a careful reader can judge. If it is out in the world, such as sales, sign-ups or real speed, let that number decide. This is a draft paper with one task, one agent model and three repeats, and its plan was not frozen before the runs. Real numbers are also slower and noisier than simulated ones.

## The opposite problem: a check that is never green

A reviewer can also keep a loop busy forever. On the Claude Code team, [one pull request went through more than fifty rounds](https://claude.dev/blog/solving-code-review-at-anthropic/) of review and fixes overnight, until its author stopped it. About 59% of what the reviewer kept flagging was code that had been there since its first pass. It was not finding new bugs. It was finding a few more old ones each time.

What the team changed:

- After three rounds, the reviewer asks the author to step back and rethink the approach.
- After the first few passes, it reads only what is new.
- It names the class of bug, so every case is fixed at once.
- It never repeats a finding it has already posted.

[How Many Review Rounds?](review-rounds.md) has the numbers we found for each round, and a case that ran for 46 hours.

## Add a second look to any loop

```text
Before the loop starts:
1. Set aside a second check the agent is never told about: other inputs, recorded real traffic, or cases from projects you did not use.
   If the goal lives outside the files, such as sales or real speed, use that number, not an opinion.
2. Put the expected answers, the tests and the scoring script where the agent cannot write. Use permissions or a hook, not a sentence in the prompt.
3. Write down what must not get worse, such as waiting time, memory or cost, and measure it on every run.

When the loop says it is done:
4. Run the second check once. Report both results side by side, even when the second is embarrassing.
5. If it fails, fix the cause, then pick new cases for the next second check. The old ones are used up.

After it ships:
6. Name a date and a person to look again. Count fixes that held, not fixes that merged.
```

**Status of this prompt:** we wrote it from the runs above. Nobody has published a result for this exact text.
