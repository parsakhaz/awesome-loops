# Loops Their Makers Switched Off

> Anthropic calls every part of a harness a guess about what the model cannot do alone. Guesses go stale. These are loops and steps that their builders took out again, with the reason they gave.

[← Back to README](../README.md) · [One Agent or Many?](one-agent-or-many.md) · [How Many Review Rounds?](review-rounds.md) · [Green, Then What?](green-then-what.md) · [Loop Anatomy](anatomy-of-a-loop.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

Directories like this one collect loops and rarely say when to drop them. So on December 24, 2026 we looked for later news, mostly from makers we list. About half of the makers below sell the tool they talk about, so read their reasons with that in mind.

## Loops stopped or rebuilt

| What | When | The reason they gave | What came next |
|---|---|---|---|
| HumanLayer's factory where [nobody reads the code](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) | Ran July to November 2025 | "The lights off factory does not work." They rewrote the product, and a founder set the patterns by hand for two weeks | For big changes, people review product, architecture and design first, then read the code |
| [Factory's Missions](https://ai.engineer/code/2026/talks/luke-alvoeiro), one big plan that ran for days | Being retired, 2026 | Planning "everything up front" failed, and reviews grew one mission from about 60 features to over 200 | [Workstreams](https://docs.factory.com/workstreams/overview): a standing goal and shared memory |
| Steve Yegge's [Gas Town](https://yegge.ai/essays/the-shape-of-things-to-come/) | 2026 | It "fell apart at the seams with Opus 4.7", a newer model | Wheelhouse, for one real game: "I reinvented Gas Town, bit by bit" |
| [Cursor's old swarm](https://cursor.com/blog/agent-swarm-model-economics) | Rebuilt by July 2026 | Over 70,000 merge conflicts in one of four tests, paused before hour two | A new swarm with several kinds of reviewer and a neutral agent for conflicts: under 1,000 in four hours, same test |
| [Vercel's Ralph loop package](https://vercel.com/labs) | Listed as a past experiment, no date | "Long-running agent loops now handled by modern harnesses" | The loops built into the tools |
| [Mozilla's early AI audit trials](https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/) | Before 2026 | Too many false alarms to scale | Better models in a loop that must run a test case for each bug. It found 271 bugs fixed in Firefox 150 |
| [LaunchDarkly's autonomous rewrite](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/) of its oldest frontend | Told August 2026 | After the planned six weeks, "We weren't anywhere close to done". The author blames "the autonomy trap", a view and not a test | The planned phases one at a time, with a person in the loop. Staff use the new version, customers did not yet. The author calls it a success. LaunchDarkly sells the controls it credits |

## One step taken out, and the loop kept running

| Step | Who | The reason they gave |
|---|---|---|
| An AI judge before the pull request | [Spotify](https://www.infoq.com/presentations/spotify-ai-codebase-migration-agent/), by March 2026 | It blocked correct changes. Newer models, tests and checks in the prompt do the job |
| A judge, and one agent that joins all the work | [Cursor](https://cursor.com/blog/self-driving-codebases), February 2026 | The judge went to keep things simple. The joining agent was one gate for hundreds of workers |
| Sprints and context resets | [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps), March 2026 | Newer models did the job without them. The planner stayed, and checks moved to the end |
| A separate agent per subject | [Anthropic's customers](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop), October 2026 | Anthropic says one agent with skills was often better and cheaper. Helpers stayed for parallel work and for checking |
| A second reviewer for every task | [Superpowers](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md), June 2026 | "Expensive and easy to game." One reviewer now does both jobs, and one checks the end |
| The built-in to-do list | [Amp](https://ampcode.com/news/todos-are-done), January 2026, and [LangChain](https://www.langchain.com/blog/deep-agents-v0-7), July 2026 | "No longer needed" with a newer model, says Amp. LangChain measured lower cost without it, and advises it only for long tasks, weaker models and progress screens |
| A separate agent to check the builder | [Boris Cherny](https://x.com/bcherny/status/2135829829660647748), who made Claude Code, December 2026 | "I don't use separate agents anymore. Let Claude figure it out." The [same thread](https://x.com/bcherny/status/2135821799330050445) says every pull request still gets an automatic review in CI |
| Self-review, reminders and checking gates | [Bonsai](https://github.com/strozynskiw/bonsai/pull/266), December 2026 | On 43 tasks, keeping the gates "cost 31% more for no extra passes". One run per task, one model |

**A whole set of rules, tested by an outsider.** [Randal Olson](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/) ran 42 coding issues with and without the Superpowers plugin (December 2026). Two larger models solved fewer with it, and the smallest solved more. Olson works at OpenAI, which makes the models.

## Cut too far

| Step | Who | What happened |
|---|---|---|
| The separate planner | [Cursor](https://cursor.com/blog/self-driving-codebases), February 2026 | One agent with every job slept at random, did the work itself and said it was done too early. The planner came back |
| Thinking time for the code quality reviewer | [Cloudflare](https://blog.cloudflare.com/obsessive-inference-optimization/), October 2026 | At medium effort it gave about a quarter as many findings that authors acted on, so it went to high |

## What they have in common

1. **Sometimes the model or the tool caught up.** Five of the 17 rows say so. Gas Town went the other way: a newer model broke it.
2. **AI review was cut most often.** Anthropic and Superpowers kept one review at the end. Factory and Cursor still run several kinds.
3. **It does not all go one way.** HumanLayer and LaunchDarkly put people back. Cursor cut its planner and put it back. Google [went from one agent to three kinds](https://cloud.google.com/blog/topics/developers-practitioners/6x-faster-migration-from-tensorflow-to-jax) for a hard migration, because "generic, single-agent setups struggled".
4. **New ideas and old products need different loops.** Justin McCarthy, whose company builds factories, told a conference in November 2026 to ["please stop building software factories"](https://ai.engineer/code/2026/talks/justin-mccarthy) for new ideas, "tongue in cheek" but "also serious". For a product that already has users, the same speaker still wants one.

## The removal test

There are two ways to find out what a part is worth. An Anthropic author [cut a harness back hard](https://www.anthropic.com/engineering/harness-design-long-running-apps), got worse results, could not tell why, and then took out one part at a time. The Claude Code team [does the reverse](https://www.ycrootaccess.com/p/boris-cherny-building-claude-code): delete the whole prompt, then add it back line by line. This prompt takes out one part at a time.

```text
You are testing whether this loop still needs all its parts: <FILE OR FOLDER OF THE LOOP>.
Time limit: <HOURS> hours. Money or token limit: <LIMIT>. You may not see all of your spending,
so go by the clock. At the first limit you reach, stop and report.
Work in a copy that cannot merge, publish or send anything.

1. List every part: each role, review round, rule, reset, retry and limit. For each one write what it guards
   against, when it was added, and for which model.
2. Pick at least 10 past tasks with a known good result, hidden from the agent. Include some where the
   loop once failed, and one for every rule that must never be broken.
3. Run the full loop on them, each task at least twice. Record the result, the time and, if you can see them, the tokens.
   This is the line to beat.
4. Take out ONE part. Run each task as often as in step 3. Look at which tasks changed, not only at the total.
5. No worse AND cheaper? Leave it out: the shorter loop is the new line to beat. If not, put it back.
   Ten clean tasks can still hide a 1 in 4 break rate, so repeat any close call.
6. Never test by removal: limits on spending, permissions, backups, the build and the tests.
7. When each part you may test has had its turn, stop. Tell me what to remove, why, and the model you tested with.
   I change the real loop, and run this again when the model changes.
```

**Ten tasks are a start, not a proof.** One of Anthropic's own prompt changes passed weeks of internal testing. A broader set of tests then [showed a 3% drop](https://www.anthropic.com/engineering/april-23-postmortem), and the change was taken back (April 2026).

**Status of this prompt:** we wrote it from the cases above and from [Anthropic's advice on folding in helpers](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop): ten good examples are enough to start, and one break it caught showed up in only one run out of two. We know of no result for this exact text. Two entries go further: [Anthropic's own audit skills](../loops/03-architecture-and-purges.md#anthropic-unhobbling-harness-prompt-audit) and [the six-month wipe](../loops/03-architecture-and-purges.md#boris-6month-blank-slate-prompt-wipe).

**What this page does not show:** few of these makers show a test before and after, and people talk more about what they changed than about what they kept. Several quotes come from machine-made transcripts of talks.
