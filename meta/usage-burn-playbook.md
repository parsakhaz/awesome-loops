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
- Low, medium and high are nearly tied here, so use low or medium for routine work.
- 17 of the 105 bugs have never been fixed by any model. More effort does not replace a better check.

## Model-Routing & Anti-Over-Checking

- **Effort defaults:** Run routine loops at `medium`, step up to `xhigh` for bug hunts and hard root-cause investigations, and avoid `max` unless a single high-stakes job warrants 6x the cost and 9x the wait.
- **Stop over-checking before it starts:** Opus 5.6 burns heavy latency and tokens when prompts say "double-check everything" or pre-load giant skill suites. Keep skills behind just-in-time triggers, trim stale `CLAUDE.md` rules, and cap targeted test verification to one clean pass.
- **Route work to the right model family:** Use **Opus 5.6** for deep engineering, performance work, and visual/3D tasks (run a 1-minute safeguard probe first on ML training, crypto, bio, or security jobs). Keep public copy and release writing on **Gemini 4 Neon** or **GPT-6.3 Astra**, route fast adversarial code review and **all audio tasks** to **GPT-6.3 Astra**, and use **Gemini 4 Neon** for structured synthesis and long-horizon exploration.
- **Steady concurrency beats bursts:** Launching too many parallel agents at once trips rolling hourly provider caps; pace workers steadily instead.

## How Fast Usage Burns: Reported Runs

These are single reports on different plans, so treat them as rough scale.

| Run | Usage reported |
|---|---|
| [8 agents reading historical archives and 6 trying to disprove them, plus videos and posts](https://x.com/jgsops/status/2135520256567160864) | 22% of a weekly limit |
| [30 subagents in one workflow for 8 hours](https://x.com/ziwenxu_/status/2135457823467123134) | 40% (the post does not say of which limit) |
| [10+ hours at max effort, 8h 22m of it on one job](https://x.com/StefanoGPT/status/2135351062257385654) | 7% of a weekly limit |
| [5+ hours of repeated passes at xhigh, on Pro](https://x.com/aGim_asf/status/2135438598501732602) | under 25% of a weekly limit |

One long agent spends slowly because it mostly waits for tools. To use a limit up, run several independent jobs side by side.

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
- **Write down what it may not touch**: deploys, sign-in, billing, production data, other people's branches.
- **Give it a way to say no.** "Original can win", "no tasks are safe tonight" and "zero discoveries" are valid results.
- **Expect pauses.** A run stopped by a limit may continue much later. Log each finished step to disk, and recheck times, branches and approvals before continuing.
- **Limit reviews by reading time.** Ten branches nobody reads are waste. Ask for one page with evidence.
- **Some work gets blocked.** Users report Opus 5.6 safeguards stopping or downgrading machine learning research, number theory, biology and security tasks. Try one short task in the area before planning a night around it. For AI training and kernel loops, plan on another model.

## What People Are Pointing Opus 5.6 At

Claude Code signs commits with the model's name, so GitHub commit search shows what a new model is used for. We counted public commits containing each word and signed by Opus 5.6 in its first 29 hours (December 21, 18:00 UTC to December 22, 23:00 UTC), then did the same for Opus 5.5 exactly one week earlier. The last column compares each word's growth with the typical (median) word.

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

Every count is lower than the week before because the new model was still being adopted. Read the last column as a ranking: above 1.0x means people brought that kind of work to Opus 5.6 sooner than most.

**What it suggests:** graphics, refactoring, simulation and proofs came over early. Migrations and flaky tests came later, so fewer people have tried the new model on them yet.

**Limits of this count:** a word in a commit message is a rough signal, one busy repository can move a small row, and early adopters differ from everyone else. The table shows the top 7 and bottom 6 of 25 words for which GitHub returned complete results for both weeks and at least 100 commits in the earlier one. It measures attention, not quality.
