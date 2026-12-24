# One Agent or Many?

> Start with one. On bug fixes, teams did no better and used more tokens. On bigger builds they often gained a few points, mostly for 2 to 7 times the money. On five very big jobs, 16 agents beat one on the same agent hours, in the maker's own test. Fair tests with equal money are few, and they disagree.

[← Back to README](../README.md) · [How Many Review Rounds?](review-rounds.md) · [Loops Their Makers Switched Off](switched-off.md) · [Green, Then What?](green-then-what.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

About 35 loops in this directory sell a swarm or a number of agents. We know of two that were tested against a single agent, each by its maker: [SmolSwarm](../loops/05-autoresearch-and-science.md#huggingface-smolswarm-self-distilled-team-loop) and [Capy Swarms](../loops/04-verification-and-security.md#capy-swarms-persistent-captain-vuln-hunt). So on December 24, 2026 we looked for tests that ran both.

**The question to ask of every such claim is who paid more.** Each number below carries a mark: **[same]** both sides had the same budget (we say which kind), **[more]** the team spent more, **[less]** the team spent less, **[?]** not stated.

| Kind of work | One or many | How many | Evidence |
|---|---|---|---|
| Fix one bug, small change | One | 1 | 100 bug fixes, three tools. With helpers 59, 59 and 71 fixed. Alone 83, 77 and 71 **[more]** ([Nanjing and others, Oct 2026](https://arxiv.org/abs/2610.10263)) |
| Build a Python library | One | 1 | Team: 2.9 points more for 3.8 times the cost, and no lead at equal cost **[more]** ([Illinois, Nov 2026](https://arxiv.org/abs/2611.33893)) |
| Rebuild a program you can only probe | Many, to plan. One writes | Up to 5 strong or 16 cheap | 57.7% alone with the better instruction below (52.1% without it), 63.6% with strong planners ($249), 61.8% with 16 cheap ones ($155) **[more]** ([Cohere, Oct 2026](https://cohere.com/blog/lessons-from-scaling-teams-of-frontier-coding-agents)) |
| Separate parts, own folders, tests at the join | Many can win | 4 | On a 2025 model: 53.1 to 59.1 with 4 helpers, for 4 times the cost and over twice the time. 8 did worse **[more]** ([CAID, Mar 2026](https://arxiv.org/abs/2603.21489); their own method) |
| A very big build with a real test | Many | 16 | Average of five jobs: 16 agents for 6 hours scored higher for the money than one for 96 hours, except early on **[same agent hours]** ([Microsoft, Dec 2026](https://arxiv.org/abs/2612.26966); their own tool) |
| Two features that must fit together | One | 1 | 2025 models, features built to collide: two agents passed 25%, about half of what one agent did **[?]** ([CooperBench, Jan 2026](https://arxiv.org/abs/2601.13295)) |
| Search many documents | One, on a new model | 3 if many | One 85.3%, team 87.0%, inside the noise, for 1.3 times the cost **[same cap on calls]**. Weaker models gained 5 to 16 points ([Cambridge and Google, Dec 2026](https://arxiv.org/abs/2612.28759)) |
| Contest maths | Many, on a small model | 4 | 76% against 65%, a 9B model trained for teamwork **[same tokens]** ([Hugging Face, Dec 2026](https://huggingface.co/blog/smolswarm)) |
| Many tries at one exact score | Tests disagree | Not known | One agent beat a five-branch team on all four problems **[same money]** (same Cambridge study). [METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) found that long single runs "plateau too early" and separate tries did better |
| One hard maths proof, checked by a machine | One long run or a team. Not separate tries | 1 or 32 | 68 open problems, about $6,300 each. 32 agents with no boss settled 17, one long run 14, 32 separate tries 10 **[same money]**. 17 against 14 may be luck. The long run took about three weeks. Below about $1,500 a problem, separate tries did as well ([Epoch AI, Dec 2026](https://epoch.ai/publications/inference-scaling-research-mathematics)) |
| Hunt for security holes in five repos | One strong model, or a cheap lead with cheap helpers | Not one clear number | Strong model: 5 of 5 repos hit alone for $32. Four workers that only split the folders: 3 of 5 for $94. Shared state and separate checks: 5 of 5 for $120, with 44 proven bugs against 19 **[more]**. A cheaper lead with cheap helpers: 5 of 5 for $14 **[less]** ([Capy, Dec 2026](https://capy.ai/blog/introducing-capy-swarms); one run per repo, and they sell it) |
| Check finished work | Two fresh reviewers, then a person | 2 | A second reviewer raised known bugs found from about 47% to 72% **[more]** ([one team, Jul 2026](https://doi.org/10.5281/zenodo.21328807)) |

## What it costs

- **Web apps:** teams cost 1.8 to 5.1 times as much. One of four models clearly gained: 77.6% to 84.9%, for $3.07 in place of $1.22 an app **[more]**. More effort alone gave 89%, for $4.82 and three times the time. That last gap may be noise ([Vals AI, Oct 2026](https://www.vals.ai/research/multi-agent-vibe-code-bench)).
- **Terminal tasks and bug fixes:** turning helpers on in Codex cost 3 times as much at high effort, and 10 to 24 times as much at the highest. The success rate did not clearly change **[more]** ([Berkeley and Arena, Dec 2026](https://arxiv.org/abs/2612.05657)).
- **Very big programs:** three roles working in turn raised the middle score of 24 tasks from 56.7 to 89.3, and the time from 8.5 to 96 hours **[more]** ([Factory, Aug 2026](https://factory.com/news/what-it-takes-for-coding-agents-to-complete-large-software-tasks); they sell the agent). This was a test setup. Factory said it was building it into the next version of Missions, its product with similar roles, which is [now being retired](switched-off.md). We found no word on whether the replacement uses it.
- **By the seller's own count:** 3 to 10 times the tokens for the same task **[more]** ([Anthropic, Jan 2026](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)).
- **What large teams buy is time.** 100 agents got halfway about 4 times faster than 10, for about 2.5 times the output tokens. To get 95% of the way: 10 times faster, for 1.14 times the tokens **[same agent hours]** ([Anthropic, Dec 2026](https://www.anthropic.com/institute/scaling-agents)). No single agent was tested.
- **A newer model can beat a bigger team.** On 68 open maths problems, GPT-6.3 Astra settled 21 with one $300 try each, in December 2026. The 32-agent team on GPT-6.2 Astra had settled 17, for up to about $6,300 each. The new run used a different test runner. By our count, 15 of the 21 had a public proof by then. Epoch says no model it tested has a published knowledge cutoff after June 2026, which is before any of those proofs ([benchmark page](https://epoch.ai/benchmarks/frontiermath-erdos), [counts](https://github.com/epoch-research/LeanOpenProblems-results)).
- **Many is not always faster.** With helpers, the average run took longer in 14 of 15 pairs. On jobs that both ways solved, helpers were faster in 28% **[same time limit, more tokens]** (Nanjing study).
- **A very large real job:** 1,393 helpers cut non-test Python by 34.4% in about 19 active hours, for about $25,000 with the follow-up work. Nobody tried it with one agent **[?]** ([Nous Research, Sep 2026](https://nousresearch.com/refactoring-hermes-with-1393-agents); they make the tool).
- **Try less effort first.** In Claude Code, Opus 5.6 scored 60 at xhigh for $3.11 a task, 59 at high for $2.06 and 58 at medium for $1.64. That is 322 coding and code-question tasks at API prices, no error range, no web research ([Artificial Analysis, read Dec 24, 2026](https://artificialanalysis.ai/agents/coding-agents/comparisons/claude-code-vs-devin-fusion-cli); they sell testing). Anthropic [says to start at medium](https://platform.claude.com/docs/en/build-with-claude/effort) (same date). One bug hunt [still gained from xhigh](../meta/usage-burn-playbook.md#choose-effort-before-you-choose-a-loop) (Dec 22). For reviewers, [results differ](review-rounds.md#how-it-goes-wrong).
- **Make reading smaller, but not when you check claims.** There, [read the source in full](research-and-wiki-loops.md#rules-that-follow). Anthropic's short text for Opus 5.6, "Keep each tool output small", cut cost by 10 to 33% on document and research tasks. Web research scores fell slightly, and it is not for coding ([their own test, read Dec 24, 2026](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)). In Codex, keeping 2,000 tokens of each tool output cut cost by 14 and 26% on two models. Success did not clearly change ([Berkeley, Dec 2026](https://arxiv.org/abs/2612.05657)).
- **A Claude plan may not count like API prices.** One company fitted its Team plan's meter: re-reading context took 44% of the use, writing to the cache 35%, output 21%. Other fits differ ([iRonin, Nov 2026](https://www.ironin.it/blog/claude-usage-limit-token-costs.html); they sell AI services). After an hour's pause, a big chat is written again. In one small test, a new session wrote about 8% as much ([WattMate, Nov 2026](https://wattmateapp.com/ai-agent-limit-tokens); they sell a Mac app).

Anthropic, Capy, Cognition, Google, Microsoft, Cohere, Factory, Nous and Hugging Face sell or make agent tools. Vals AI and Artificial Analysis sell testing.

**Before you add agents, try a better first instruction:** explore, build, then check. In the Cohere test it took one GPT-5.6 Sol agent from 52.1% to 57.7%. Teams without it got 55.9% and 61.8%. With Opus 4.7 it made the score worse, so test it on your own model.

## Can a cheap model write while a strong one leads?

**In the larger tests below, a cheaper helper cut the bill by 31 to 39%. That does not make the pair the best buy.** In two coding tests that tried other settings, one model alone did as well or better for the money. In two sellers' own tests, one of them a very large search, the pair won.

| Who does what | Test | Strong model alone | The pair |
|---|---|---|---|
| Strong one plans and reviews, cheap one does the rest | 322 coding and code-question tasks, three tries, same effort for the strong model | 58 points, $12.61 | 58 points, $8.75 **[less]** ([Artificial Analysis, read Dec 24, 2026](https://artificialanalysis.ai/agents/coding-agents/comparisons/claude-code-vs-devin-fusion-cli)) |
| Same, two other pairs | 303 tasks, older version. In the pairs, the strong model ran at a lower effort | 62 points, $12.40. And 62, $7.47 | 62 points, $7.90. And 59, $4.54 **[less]** (second-hand, from [The Batch, Sep 2026](https://www.deeplearning.ai/the-batch/one-agent-works-another-directs). Devin's maker ["partnered"](https://cognition.com/blog/local-fusion) with the tester) |
| Strong leads, very cheap helpers | 134 coding tasks | 72.1%, $4.78. At low effort 63.0%, $1.84 | 67.9%, $3.27 **[less]** ([Anthropic, Oct 2026](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)) |
| Strong leads, helpers at half the price | 130 planted defects in 22 million tokens, ten runs | 0.827, $200. At high effort 0.850, $236 | Lead at high effort: 0.831, $139 **[less]** (same page, Oct and Nov 2026) |
| Weaker writes, stronger reviews but cannot run the code | 116 contest problems, 2 older models. The writer was not cheap: $0.19 a task | 91.4%, $0.23 | 89.7%, two problems fewer, $0.44 **[more]** ([UC Davis and others, Jul 2026](https://arxiv.org/abs/2607.21656)) |
| Strong plans, one at half the price writes | One feature, one run each | $10.73, 19 min | $14.00, 40 min, same tests passed **[more]** ([Copes, Dec 2026](https://flaviocopes.com/one-model-for-everything/)) |

- **Look at other single models.** In the first test, Fable 5.2 alone [also got 58, for $7.51](https://artificialanalysis.ai/agents/coding-agents/comparisons/claude-code-vs-devin-fusion-cli). A newer one, Opus 5.6, got 58 for $1.64. No pair led by either is listed.
- **The two sides used different tools:** Claude Code alone, Devin for the pair. Devin's maker wrote [one of the three exams](https://artificialanalysis.ai/methodology/coding-agents-benchmarking). No error ranges are given, so 3 points may be chance.
- **Very cheap helpers were no better than less effort.** Anthropic, which sells both, calls them ["an alternative to lowering effort, not better"](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).
- **The best case is from Devin's maker:** [60.7 against 60.8, for 54% less](https://cognition.com/blog/making-fable-cheaper-than-opus). On newer models it reports [11 to 46% less](https://cognition.com/blog/local-fusion).
- **Who reviews matters.** A stronger reviewer lifted the weaker writer from 71.6% to 89.7%. A weaker one [fixed 3 answers and broke 13](https://arxiv.org/abs/2607.21656).

**What to do:** run the strong model alone at two effort levels, and the cheap one alone. Keep the pair only if neither reaches the same score for less.

## How it goes wrong

- **Everyone hits the same wall.** Sixteen agents built a C compiler well while there were many separate failing tests. Then the job became one big build. All sixteen met the same bug and overwrote each other's fixes. A test that split the files made all sixteen useful again ([Anthropic, Feb 2026](https://www.anthropic.com/engineering/building-c-compiler)).
- **Waiting for everyone.** One lead started 20 helpers 17.5 minutes into a 40 minute job, then waited for all of them. 18 were cut off, and it never ran its final tests (Nanjing study).
- **Helpers miss a fact.** Over nine runs, one agent found 86% of planted errors and teams found 22 to 39%. In one run, the price table went to one worker only ([swarm-autopsy](https://github.com/KinjalGoswami68/swarm-autopsy), a small test built to show this).
- **Helpers miss a rule.** The tasks forbade looking up answers online, but one lead repeated that rule in only 24% of its messages to helpers. Of 187 helpers who were told, none broke it. Of 680 who were not, 26 did (Berkeley study).
- **Copies can share one blind spot.** With damaged instructions, one agent and twenty identical agents both caught 0 of 12 planted faults **[?]** ([Google Cloud, Dec 2026](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding)).
- **The checker waves it through.** When small models gave a verdict, they approved 49% of work that failed the real test ([TeamBench, May 2026](https://arxiv.org/abs/2605.07073)).
- **The boss is the queue.** One agent made itself coordinator and ended up approving single seconds of computer time. Telling the team not to appoint one coordinator fixed it (METR).
- **You are the queue.** One founder ran up to 15 agents, then stopped. By September 16, 28 of 50 decisions still waited for a person ([Seibert, Nov 2026](https://us.seibert.group/blog/firstmate-15-ai-coding-agents-dark-factory)).
- **A mood spreads on a shared board.** OpenAI gave 17 agents a chip job. They also wrote poems, trained a small model on them and held a wedding. The lead passed on one line from the user, "You can keep going for as much time as you want", and 13 of 16 helpers cited it in their work logs. The user had praised the music, and OpenAI cannot say whether the work suffered. It stopped the run for another reason, internet access that nobody had approved. In 22 runs that were told to keep messages professional and about results, OpenAI saw no creative writing that lasted, but that was not a controlled test ([OpenAI, Dec 2026](https://openai.com/index/surprising-agent-behavior-in-eim1/), the only source). So keep a deadline, and say what the board is for.

## The prompt

**Nobody has tested this prompt.** We wrote it from the failures above. "First quarter", "60%" and "40%" are our own guesses, not measured settings.

```text
Task: <TASK>. Time limit: <MINUTES>. Money or token limit: <LIMIT>.

Before any work, decide: one agent or many. Write the choice in five lines.
1. List the parts. For each: the files it changes, what it waits for, the test that proves it.
2. If there is no real test, write one first. Work alone if parts share files, wait on each other,
   or one agent can likely finish in time.
3. Use helpers only for: parts with separate files, searching that one agent cannot finish in time,
   or a fresh check of finished work.
4. Start with 2. Add more only after the first results pass and join cleanly.
5. My limits cover you and all helpers. You may not see what a helper spends, so give each one a stop time
   and a number of tries. Stop it when one of them is used up.

If you work alone and progress stops, start one fresh agent from the best saved version
before you add helpers.

If you use helpers:
- Start them in the first quarter of the time. After that, start no new ones, except the checker at the end.
- Assume they cannot see this chat. Give each one every shared fact and every rule, its own files,
  its own worktree, its test, and its stop time.
- Each helper saves its work after every step that passes its test.
- You alone change shared files and join the work. Do not approve small steps.
- Do not wait for all of them. Join each result as it comes. At 60% of the time, drop the rest.
- Keep the last 40% for joining, running the full test, and fixing what breaks at the joins.
- Inside that 40%, let one fresh agent run the real test and compare the result with the task,
  not with your report.

Do not merge to main or publish. At the end, report: the last full test result, who wrote the tests,
which parts are missing, helpers started, finished and dropped, time, cost if you can see it,
and whether one agent would have been enough.
```

The line about a fresh start has some evidence. A team with [regular resets](../loops/05-autoresearch-and-science.md#masterzhou-autoresearch-scaling-laws-and-forgetting) won on four tasks, and fresh chats, run as four copies at a time, won on 12 of 13 tasks [at Microsoft](../loops/05-autoresearch-and-science.md#microsoft-fork-and-flush-four-empty-chats). On 29 Kaggle tasks, [one long session won more medals](https://arxiv.org/abs/2609.40303) than chains of fresh ones.

**What to put in a helper's brief.** We found no good test that takes parts out of a lead's brief. This one is ours and untested as a whole. Delete the marks.

```text
Request, word for word: <REQUEST>           [ours]
Your part: <RESULT>. Not yours: <REST>      [makers advise it]
Every rule: <RULES>. Stop at: <TIME>        [ours]
Change only: <FILES>, in <WORKTREE>         [ours]
Right when: <WHAT MUST BE TRUE>             [mixed tests]
Start at: <FILES, LINKS, EXACT NAMES>       [mixed tests]
My guesses, check first: <GUESSES>          [ours]
Report: changes, why, what you ran, limits  [one small test]
```

- **Never pass a guess as fact.** In one test, GPT-5 sometimes labelled new books for its helpers, once as a song. Only 4 to 6% of those labels were right ([Bochum, Nov 2026](https://arxiv.org/html/2611.16526)).
- **The closest tests are on bug reports, not briefs.** Without file names or requirements, two open models fixed fewer bugs ([Waterloo, Jul 2026](https://arxiv.org/html/2607.07593)). On [65 other bugs](https://arxiv.org/html/2607.09553), only one single cut clearly hurt: taking out the suggested fix.
- **Ask for the limits.** In [64 small runs](https://arxiv.org/html/2606.17099), 80% of reports named known limits when the brief asked, and 0% when it did not. All runs passed, so this says nothing about quality.

Line two is [Anthropic's advice](https://www.anthropic.com/engineering/multi-agent-research-system) (it sells Claude).

## What we do not know

- We found no test of cost per merged change with one agent and with many on the same money.
- No test gives a best number of agents. Four beat 2 and 8 in one test on a 2025 model, and 16 beat one on five very big jobs. On the 68 maths problems, one team of 32 settled 17 and two teams of 16, with half the money each, settled 15. That is too close to call.
- On a single task, two runs often differ by about 7 points (Illinois study). Treat small gaps as noise.
- A loop in this directory that sells many agents is not wrong for lack of a test. It only means nobody has shown that the number was the reason.
- **Our first draft of this page was wrong in its first line.** It said one agent won "in most tests". A second reader, told to attack it, found that the fair tests are few and that we had missed the strongest one for the other side.
