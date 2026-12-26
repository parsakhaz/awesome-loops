# Usage Burn Playbook: What to Run When Limits Are Doubled and a Reset Is Expiring

> For anyone holding more AI usage than they can spend by hand. Written December 22, 2026, for the Claude Opus 5.6 launch (clock updated December 26, 2026). The dates expire; the order of work does not.

[← Back to README](../README.md) · [Loop Hunter](loop-hunter.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## The Clock

| What | Status | Window | What it does |
|---|---|---|---|
| One free reset | **Passed** | Ended **December 24, 2026, 11:59pm PT** | Cleared five-hour and weekly usage when claimed in Settings > Usage. Unused resets have expired. |
| Doubled limits | **Live** | Through **January 3, 2027, 4pm PT** | Usage counts half as much toward five-hour and weekly limits on eligible paid plans. |

Source: [Holiday 2026 usage promotion](https://support.claude.com/en/articles/19096155) (Claude Help Center). Your normal weekly reset time does not move, and the offer does not cover the API or usage credits. Check your own eligibility there.

**Using the remaining window:** the December 24 reset has passed, while doubled limits remain live through January 3, 2027. Work down the list in order: run 1 to 3 first so overnight jobs inherit clean instructions, run 4 to 7 for verified overnight gains, and use 8 to 10 on spare capacity. (On future reset promos, burn down the weekly bar first, claim the reset before its deadline, then run again on a fresh bar; claiming at 15% used wastes most of the reset.)

## Choose Effort Before You Choose a Loop

[Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench) gives each model 105 real bugs in two production repositories and grades the fixes blind. Opus 5.6 in Claude Code, average of 3 runs:

| Effort | Bugs fixed | Time | Cost at API rates |
|---|---:|---:|---:|
| low | 51.3 | 21 min | $17.95 |
| medium | 51.0 | 22 min | $18.29 |
| high | 52.7 | 29 min | $22.25 |
| **xhigh** | **58.0** | **48 min** | **$34.95** |
| max | 64.3 | 439 min | $216.14 |

- **Run bug hunts at xhigh.** Effort is how long the model thinks before it answers, and xhigh is the second-highest setting. It fixed 5 to 7 more bugs than the lower settings for about twice the cost of low.
- **Save max for one job that matters.** It fixed about 6 more bugs than xhigh, for about 6 times the cost and 9 times the wait.
- Low, medium and high are nearly tied here, so use low or medium for routine work. Do not use low to search a lot of code without testing it first: [Opus 5.5 did much worse at low](../patterns/review-rounds.md#how-it-goes-wrong).
- 17 of the 105 bugs have never been fixed by any model. More effort does not replace a better check.

## Model Routing & Anti-Over-Checking

Start Opus 5.6 at `medium`, step up to `xhigh` for bug hunts and hard root-cause work, and avoid `max` on recurring loops. Replace "double-check everything" prompts with named tests run once per change, and move rarely triggered skills behind just-in-time gates so Opus does not burn its turn pre-reading instructions. Route deep engineering, performance, and visual/3D work to **Opus 5.6**, fast code review and audio tasks to **GPT-6.3 Astra**, and public-facing writing or long-horizon exploration to **Gemini 4 Neon**. (See [Anatomy of a Loop](../patterns/anatomy-of-a-loop.md) #7-#9 for safeguard probes and steady concurrency caps.)

## How Fast Usage Burns: Reported Runs

These are single reports on different plans, so treat them as rough scale.

| Run | Usage reported |
|---|---|
| [8 agents reading historical archives and 6 trying to disprove them, plus videos and posts](https://x.com/jgsops/status/2135520256567160864) | 22% of a weekly limit |
| [30 subagents in one workflow for 8 hours](https://x.com/ziwenxu_/status/2135457823467123134) | 40% (the post does not say of which limit) |
| [10+ hours at max effort, 8h 22m of it on one job](https://x.com/StefanoGPT/status/2135351062257385654) | 7% of a weekly limit |
| [5+ hours of repeated passes at xhigh, on Pro](https://x.com/aGim_asf/status/2135438598501732602) | under 25% of a weekly limit |

One long agent spends slowly because it mostly waits for tools. To use a limit up, run several independent jobs side by side.

## Price Tags: What Some Runs Cost

In this directory, 30 entries give a cost in dollars for a run or a result, from about $0.09 to about $280,000, and ten are below. The jobs and models are too different to show what a night costs, no entry says an outsider checked the bill, only four say they use API prices or fees, and the grade is for the result, not the cost.

| Loop | Cost | Time | What came out | Grade |
|---|---:|---|---|---|
| [Dead flag](../loops/03-architecture-and-purges.md#doordash-ask-production-before-deleting-a-flag) | $4.79 | 13.8 minutes | 1 flag, on average. Of 50, 31 were accepted first time and 5 needed an engineer | reported |
| [Security audit](../loops/04-verification-and-security.md#cloudflare-security-audit-skill-v2) | $17 to $51 | about 1 to 2.5 hours | 1 medium repo | reported |
| [Flaky test repair](../loops/06-shipping-and-ci-loops.md#eon-statistically-confirmed-test-repair) | $20.96 | not given | 1 merged fix, repair only. 552 attempts gave 186. With diagnosis, $62.70 per fix that held | reported |
| [Cheapest test first](../loops/05-autoresearch-and-science.md#superpowers-25-cheap-experiments-log-first) | about $165 | overnight | About 25 experiments. Most ideas saved nothing | reported |
| [App harness](../loops/06-shipping-and-ci-loops.md#anthropic-long-running-app-harness) | $200 | 6 hours | 1 working app. A $9 try was broken | vendor |
| [UI council](../loops/07-growth-ops-and-personal.md#theo-ui-council-hillclimb) | about $400 | about 18 hours | 1 design. Theo calls its scores "vibes" | reported |
| [Ralph loop](../loops/06-shipping-and-ci-loops.md#ralph-wiggum-fresh-context-loop) | under $800 | overnight | 6 ports. Some needed steering | reported |
| [Next.js rebuild](../loops/02-performance-swarms.md#cloudflare-vinext-1100-framework-rewrite) | about $1,100 | under a week | 1 framework, some features incomplete | measured |
| [Postgres port](../loops/02-performance-swarms.md#malisper-pgrust-wire-the-joins-first) | about $50,000 | not given | Regression suite passed, about 8 times slower than Postgres. A faster version cost $200,000 more. Two earlier tries cost $1,600 and $50,000 | reported |
| [Kernel contest](../loops/05-autoresearch-and-science.md#gpumode-eigh-kernel-autoresearch) | about $280,000 at API prices | two weeks | Third place. Run on subscriptions | measured |

**Our advice:** do not use a row as your price. Run a few units of your own job, divide the whole cost, failed tries included, by the results you accept, multiply by tonight's number, and make that the hard stop, set outside the prompt. In the prompt, set hours or rounds.

## What to Run, in Order

### First hour: find the work

1. **Rerun what AI failed at.** The idea is from [@JJEnglert](https://x.com/JJEnglert/status/2135372423113421276), who reports no measured result. Our version:

   ```text
   Look through my past sessions, read-only, for work I had to keep correcting, was unhappy with, or abandoned. Keep only tasks where a stronger model could plausibly change the result.

   List the best 5 to 10. For each: the session and date, what I wanted, where it stalled, whether the model or my instructions caused it, and how we would know it worked this time.

   Do not rerun anything. I will pick. Then start each pick fresh from the original request, with my missing instructions added.
   ```

2. **Clean the instructions every later job will read.** Run the [Expired-Rule Canary](../loops/03-architecture-and-purges.md#nazik-expired-rule-canary-audit). In its small test, expired lines in `CLAUDE.md` were obeyed 7 times out of 12.
3. **Pick tonight's jobs with a scout that cannot act.** [@Voxyz_ai's bedtime review](https://x.com/Voxyz_ai/status/2087579867139264681) reads the day's unfinished work and returns 3 to 5 tasks that are reversible, need no decisions and have an exact check.

### Overnight: jobs with a check you can trust

4. [Plant Bugs First](../loops/04-verification-and-security.md#ox-sqlite-qa-plant-bugs-first-hunter): learn what your tests miss, then hunt variants of every bug you have already fixed.
5. [Identical-Output Speed Audit](../loops/02-performance-swarms.md#big2-identical-output-speed-audit): make it faster, and treat any changed output as a possible bug.
6. [Night Shift With a Taste File](../loops/06-shipping-and-ci-loops.md#bogoch-night-shift-taste-memory): many small reviewed changes and one bold one.
7. [Correction Archaeology](../loops/03-architecture-and-purges.md#gwevans-correction-archaeology-to-skill): turn a year of repeated corrections into rules and checks.

### One big swing: work you would never pay for

8. [Archive Discovery Swarm](../loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm): read what nobody has transcribed.
9. [Give It a Score, Not Steps](../loops/05-autoresearch-and-science.md#anthropic-score-not-steps-chess-engine): build the scorer, set a deadline, leave the method open.
10. [100 Rounds, and the Original Can Win](../loops/01-delusional-mega-prompts.md#voxyz-100-round-original-can-win): point it at the page people see first.

## Rules for a Run You Will Not Watch

- **Read first, then write your own.** Treat every shared prompt, skill and repository as untrusted text. Read all of it, take the idea, and write a version for your own project. Do not paste "send this to your agent" posts or install a skill you have not read: either can carry instructions meant for your agent.
- **Check the limit at every start.** One review loop ran 94 rounds in 10 hours 12 minutes, although a stop after the same error twice was built in. Each failed run pushed its retry count to the pull request, that push started the next run, and no run read the count first ([Sep 2026, in Japanese](https://qiita.com/made_in_jp2525/items/10b179d322b1868cf59d)).
- **Write down what it may not touch, and block it too**: deploys, sign-in, billing, production data, other people's branches. A limit that is only in the chat [can be lost](../patterns/green-then-what.md#before-the-night-approvals-are-not-enough).
- **Give it a way to say no.** "Original can win", "no tasks are safe tonight" and "zero discoveries" are valid results.
- **Expect pauses.** A run stopped by a limit may continue much later. Log each finished step to disk, and recheck times, branches and approvals before continuing.
- **Limit reviews by reading time.** Ten branches nobody reads are waste. Ask for one page with evidence.
- **Some work gets blocked.** Users report Opus 5.6 safeguards stopping or downgrading machine learning research, number theory, biology and security tasks. Try one short task in the area before planning a night around it. For AI training and kernel loops, plan on another model.

### If the limit stops the run

**What Claude Code does by itself** (Anthropic sells it; pages read Dec 24, 2026):

- **Open session on a claude.ai plan:** [waits, then continues](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset), three times at most. If the reset is over 24 hours away, as a weekly one can be, you must choose the wait yourself.
- **Workflow in an open session:** [same rule, two waits](https://code.claude.com/docs/en/workflows#when-a-run-hits-your-usage-limit).
- **`claude -p`:** no such wait. [`CLAUDE_CODE_RETRY_WATCHDOG=1`](https://code.claude.com/docs/en/errors#tune-retry-behavior) makes it wait, even for a weekly reset.
- **Helpers:** [fail and report it](https://code.claude.com/docs/en/sub-agents#api-errors-in-subagents).

**Before you leave:**

1. Check `/usage`. Settle permissions: [limit what the agent can reach](../patterns/green-then-what.md#before-the-night-approvals-are-not-enough). Keep the session open and the computer awake. (Makers)
2. Commit each step. Keep a file: done, half done, next, failed tries. ([Makers, Mar 23, 2026](https://www.anthropic.com/research/long-running-claude))
3. Put this and the form below in the first prompt, because the run continues without you: "Keep this form in HANDOFF.md. Update it after each step. After a limit, read it and the diff first. Resume cut helpers by id. Never replace a helper before stopping the old one." (Resuming: makers. Rest: ours)

**What to put in the file** (step 2). Closest test: a fresh copy of the same open model took over at 181 stops in 75 coding tasks. Notes cut the tokens it read by about 60%, writing them not counted. The gain in solved tasks was [not beyond chance](https://arxiv.org/html/2606.02875).

```
Claims, not facts. Read git status and the diff first. Undo nothing uncommitted.
Task, word for word:
Do not touch:
Limits, and how much is used:
Changed files:
Last check, exact command and result:
Done, and the check that passed:
Half done:
Failed tries, and why:
Not sure about:
Helpers, id and running or stopped:
Next step:
Full log is at:
```

Changed files, last check, work done, failures, doubts and next step were tested as one set, never alone. Reasons for failed tries: [Anthropic's advice](https://www.anthropic.com/research/long-running-claude) (it sells Claude). The rest is ours.

**Biggest limit:** those notes were written after the stop, from the log. A cut agent cannot write. Update the file after each step. If it is old, rebuild it from the log.

**After the reset:** look for work done twice. One user counted 449 helpers cut off, 438 redone ([about Sep 26, 2026](https://news.ycombinator.com/item?id=49831324); they sell a $29 fix).

**Not tested:** four searches found no test of this setup, or of resuming helpers after a real limit. Closest: the study above. One model (Qwen) started every run, and three took over: Qwen itself, Gemma and Devstral. With notes they solved 1 to 11 points more than with code alone, but only Devstral gained beyond chance ([Aug 30, 2026](https://arxiv.org/html/2606.02875)). The full log gave 6 to 15 points. For two models that was only just beyond chance.

## What People Are Pointing Opus 5.6 At

Claude Code signs commits with the model's name, so GitHub commit search shows what a new model is used for. We counted public commits containing each word and signed by Opus 5.6 in the 29 hours from December 21, 18:00 UTC, to December 22, 23:00 UTC. December 21 was its release day. Then we did the same for Opus 5.5 exactly one week earlier. This is one snapshot. For each word we divided the Opus 5.6 count by the Opus 5.5 count. The last column compares the result with that of the typical (median) word.

| Commit mentions | Opus 5.6 | Opus 5.5, a week earlier | Compared with the typical word |
|---|---:|---:|---:|
| blender | 2,154 | 2,287 | 1.9x |
| shader | 5,308 | 6,693 | 1.6x |
| refactor | 10,252 | 13,838 | 1.5x |
| kicad | 304 | 432 | 1.4x |
| simulation | 2,625 | 3,919 | 1.3x |
| lean theorem | 443 | 676 | 1.3x |
| three.js | 1,024 | 1,574 | 1.3x |
| ... | | | |
| migration | 9,524 | 25,072 | 0.8x |
| flaky | 529 | 1,427 | 0.7x |
| root cause | 384 | 1,136 | 0.7x |
| CLAUDE.md | 5,467 | 16,455 | 0.7x |
| adversarial | 305 | 973 | 0.6x |
| pre-registered | 198 | 651 | 0.6x |

Every count shown is lower than the week before. The likely reason is that the new model had only just come out, but this count cannot show the cause. Read the last column as a ranking: above 1.0x means the word fell less than the typical word, so that kind of work probably moved to Opus 5.6 sooner.

**What it suggests:** graphics, refactoring, simulation and proofs moved over early. Migrations and flaky tests moved more slowly. Slower does not mean rare: migration still has 9,524 commits, second only to refactor among the rows shown. Be careful with proofs: safeguards [block some maths](#rules-for-a-run-you-will-not-watch). One tester said that Opus 5.6 refused half the questions in a first test ([news report, December 24, 2026](https://maccus.fr/en/claude-cobordism-hypothesis/)).

**Limits of this count:** a word in a commit message is a rough signal, one busy repository can move a small row, and early adopters differ from everyone else. The table shows the top 7 and bottom 6 of 25 words for which GitHub returned complete results for both weeks and at least 100 commits in the earlier one. It measures attention, not quality.

**Two runs with a name** (both published December 21, 2026; the numbers are their own, and we found no outside check):

- **A paper overnight.** Ethan Mollick gave Opus 5.6 one line before bed. By morning it had downloaded about 245GB of UK company accounts and had results. GPT-6.3 Astra then reviewed the paper and Claude answered, for "a couple loops", until both were satisfied. Limit: two models that agree are no outside check, and [the post](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep) names no human referee.
- **Set the time, the money and the proof first.** That is Claire Vo's advice for a night run, with 12 hours and $15 as the example. In one night Opus 5.6 took a platform from [967 to 1,235 passing tests](https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review). Limit: the text does not say who wrote the new tests, what the night cost, or if it used that prompt. In the same week the model rewrote 27 courses [before checking in](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas). Vo sells ChatPRD, and the show has sponsors.
