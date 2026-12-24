# Loops for Research and Wikis

> The common failure is not an invented source. It is a real source that does not say what the text claims.

[← Back to README](../README.md) · [Green, Then What?](green-then-what.md) · [Loop Anatomy](anatomy-of-a-loop.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## What goes wrong, with numbers

Every row was read in its source by one agent and checked again by a second reader.

| What was measured | Result | Source |
|---|---|---|
| 178 Wikipedia articles flagged as AI text, sources opened by hand | 7% had fake sources. More than two-thirds failed verification: the source was real, but the claim was not in it | [Wiki Education, January 2026](https://wikiedu.org/blog/2026/01/29/generative-ai-and-wikipedia-editing-what-we-learned-in-2025/) |
| 14 models writing cited answers | Most links worked. Only 39 to 77% of the claims from the strongest models were supported by the page they cited | [arXiv 2605.06635](https://arxiv.org/abs/2605.06635) |
| The same test with more searching allowed | One model fell from 78.6% supported at 2 tool calls to 16.7% at 150. Another fell from 80.0% to 57.9%. Two models, one paper | [arXiv 2605.06635](https://arxiv.org/abs/2605.06635) |
| Three long research reports, graded sentence by sentence | Data analysis was right 85.5% of the time. Sentences that joined findings together were right 57.9% of the time | [arXiv 2511.02824](https://arxiv.org/abs/2511.02824) |
| The same texts given to five different checkers | The share called unsupported ran from about 3% to about 18%, depending only on the checker | [arXiv 2607.20527](https://arxiv.org/abs/2607.20527) |
| A model editing one document again and again, with no checks between | Three leading models damaged about 25% of the content on average by the end | [arXiv 2604.15597](https://arxiv.org/abs/2604.15597) |
| Wikis built by a model with no test | 55.1% of test questions got the lowest score. After repair rounds, 24.8% | [arXiv 2605.07068](https://arxiv.org/abs/2605.07068) |
| One person's first search for contradictions in their wiki | 20,647 flagged, 99.7% false. Most were the same thing at different dates | [Fex Beck, April 2026](https://dev.to/fex_beck_27bfd4dccd05f062/i-accidentally-built-karpathys-llm-wiki-with-5420-memories-6-ai-agents-and-a-self-healing-263o) |
| A 490-page wiki after three months | One price table sat on 4 pages, and about 30 pages were out of date in spite of a 90-day warning. The author sells consulting | [webvise, July 2026](https://www.webvise.io/en/blog/llm-wiki-3-month-report) |

**A wiki does not replace search.** Anthropic [built a wiki](https://www.anthropic.com/research/components-of-agent-memory) from about 350,000 company files over 128 sessions and asked 25 questions. Search alone scored 53%. The wiki alone never passed 48%. Both together reached 61% and saved about 20,000 tokens per question. It is one test, on one archive, by the company that sells the model.

**A second test found no gain in quality, but cheaper questions.** Two researchers at Amazon [built wikis from 150 to 600 documents](https://arxiv.org/abs/2612.35420) and asked the same questions of the wiki and of the raw files (December 21, 2026, made-up company documents).

- **Answers:** no steady winner. Two of eight comparisons differed, in opposite directions. On 62 questions that need several documents, there was no clear difference.
- **Cost per question:** on those 62, about 66,000 tokens with the wiki against 139,000 with the raw files. On simple questions, the saving was clear only at 600 documents.
- **Cost to build:** it grows faster than the archive. Four times the documents took ten times the tokens.
- **A small model lost facts:** 53% at 600 documents. Most were never written down, because the wiki had outgrown its reading limit. The larger model lost 3 to 4%.

**Other tests disagree on cost.** The Amazon test let the agent read raw files again and again, which is costly. Against a search that fetches text only once, [a wiki used about 21 times more tokens per question](https://arxiv.org/abs/2605.18490) (13 questions, 24 papers), but it joined findings from several papers much better. [On 100 questions about one course](https://arxiv.org/abs/2612.02851) the wiki was better where a question joined several topics (9.96 against 9.49 of 10) and slightly worse on single topics (9.73 against 9.93).

Our reading: build a wiki when many questions will join facts from several places, or when people will read it themselves. For a few simple questions, search the files.

**A gap:** we found no public test that adds a separate checker and shows how far unsupported claims fall. If you see a number for that, ask for the source.

## Rules that follow

1. **Check support, not links.** Open the source and find the claim. A working link proves little.
2. **One exact quote per claim, found by a program.** The model may choose the quote. It may not vouch for it.
3. **Compare numbers, dates and names exactly.** "Close" is wrong.
4. **Read fewer sources, in full.** Cap the searches, and never cut a source short before the checker sees it.
5. **Check the joining sentences hardest.** "So", "because" and "this shows" are where most errors sit.
6. **Allow three answers:** supported, not supported, could not check. Never fill the third with a guess. "I did not find it" belongs in the third.
7. **Ask the checker narrow questions.** "Is this number in the source?" works. "Is this good?" does not.
8. **Patch, do not rewrite.** Compare the page before and after.
9. **One owner page for each fact that changes, with a date.** Other pages link to it.
10. **Only raw sources count.** A wiki page never cites a wiki page, and an AI summary is not a source.

Rules 1, 4, 5, 7 and 8 rest on measured work. The others rest on people who run wikis, or on our own judgement.

---

## Loop 1: The claim audit

Use it on anything already written: a wiki, a README, a report, a directory like this one.

```text
You are an auditor. You did not write this text and you gain nothing if it passes.

For each entry in <BATCH>:
1. Open its source and enough of its links to judge it. Do not work from memory.
2. For each claim, find the words in the source that support it. Compare numbers, dates and names exactly.
3. Look for a later correction by the same author, and for what the text leaves out.
4. Decide: HOLDS, FIX or REMOVE. HOLDS is a good answer when it is true.
5. For FIX, write the replacement, no longer than the original. For REMOVE, say what is lost.
6. Grade the evidence: measured, reported, vendor or recipe.
7. If a page will not open, write CANNOT OPEN. Never guess what it says.
8. Before you cut a claim because no source has it, search twice in different words and look for later posts
   by the same author. Then write "not found after <N> searches", never "there is no source".

Write one row per field to change: entry, grade, verdict, field, replacement, reason, links opened.
Change nothing yourself.

For the first two batches, give the same batch to a second auditor who does not know about the first.
Count how often they agree before you trust one auditor alone. Then use the facts from both.

Then give every claim you cut to a defender: a fresh agent whose only job is to find the source the auditors missed.
Restore what it can prove, with the link.
```

**Our run, December 24, 2026.** We gave 37 entries of this directory, in two batches, to two auditors per batch. None of the four could see another's work.

- The first auditors said 34 needed a fix, 2 held and 1 had no support at all. We removed that one.
- The pairs agreed on what to do for 36 of 37 entries, and on the evidence grade for 33 of 37.
- They were weakest on "did the result last?": 30 of 37.
- Each found facts the other missed. One found an outside build of a compiler that failed at the link step. Another found the public page of a model that its partner could not find.
- Three of the four audits have a cost on record: about 8,000 to 12,000 tokens and 1 to 1.5 minutes per entry.

**What this does not show.** All four auditors were the same model with the same instructions, so they can share a blind spot. High agreement means the instructions are clear. It does not prove the answers are right.

**The blind spot was real, and we published it before we found it.** Auditors often wrote "no source" when they had only failed to find one. Two fresh defenders tested 154 of the claims we had cut:

- **77 had a source after all:** 38 in full and 39 in part. Those that change an entry are back, with links.
- **73 cuts were right.** Four could not be checked.
- **Where the proof was:** the author's own replies under the linked post, a picture in that post, a later post or talk, a README, a settings file, a pull request, or the captions of a video. The auditors had mostly read only the linked page.
- **The worst kind:** "no result is published". In eight entries the author had shown one, once in a picture inside the very post we linked.

This is not the error rate of all our cuts. The first defender began with the doubtful ones and found 40 of 66 wrong. The second found 37 of 88. But an audit without a defender swaps one kind of error for another: false claims go out, and true ones go with them.

**Then we tested our own new sentences.** The audit had also written things. A third defender read 42 more lines in 24 entries, some of them cuts, some our own new wording and some missing links. 28 needed a change. One credited a person with numbers that are Anthropic's own, from page 231 of a system card.

**"Nobody published a result" is a claim too.** In 72 entries we had said so in one way or another. Two readers looked again, at the authors' replies and at people who had tried the loop:

- In 8, the author had published a result after all.
- In 16, somebody else had tried it and said what happened. Some of those results go against the loop.
- In 4, our sentence was wrong in another way.
- 41 stand. 3 could not be checked yet.

**What had been wrong, counted by two blind readers.** Earlier AI hunts wrote the 219 older entries that are still here. After the audit, two fresh agents compared the old and new text of each one. Neither saw the other's work. Each gave one main fault per entry, and they chose the same one for 191 of 219 (87%).

| Main fault in the old text | Both readers said so |
|---|---|
| Something real, made bigger or surer than its source | 58 |
| A wrong number, name, date or project | 38 |
| Likes, stars or views where a result should be | 31 |
| All true, but a limit was left out | 24 |
| No result, and the text did not say so | 14 |
| Nothing that would mislead a reader | 13 |
| A result that never happened, or that the source does not mention | 7 |
| Right once, then changed by the author | 6 |

- **Would the old text have misled a reader?** Both said yes for 123 entries (56%), and at least one did for 141.
- **Our prompt, shown as if it were the source's:** 157 entries (72%). Labels now say whose words each prompt is.
- **A detail that no source had:** 15 entries (7%).

So invention was the rare fault. Making things sound bigger was the common one. The readers judged from the old text, the new text and the auditor's reasons, not from the sources. They were one model with one set of instructions, so the count shares the audit's blind spots.

## Loop 2: The research swarm with a hostile checker

Use it to find new things. The finder and the judge must never be the same agent.

```text
LEAD
1. Write one question per researcher. Give each a different place to start.
2. Give every researcher the list of what you already have.

RESEARCHER (one question each)
3. Open the source of every find. Record who did it, for how long, what came out, what failed, and the link.
4. Copy numbers exactly, with what they are divided by. Say when the source sells something.
5. List what you searched and what you could not open. An empty result is a result.

CHECKER (a fresh agent that found none of these)
6. Try to get each find rejected. Is it a copy of something we have? Is it exaggerated? Is it unproven?
7. Say what the numbers do not show, and who measured them.
8. Verdict: keep, keep with changes (write the exact wording), merge, ledger only, or reject.

LEAD
9. Publish only what survived, in the checker's words. Put the rest in a ledger with the reason.
```

**Our run, December 24, 2026.** Three checkers went through 40 finds.

- **None passed as first written.** 24 were worth keeping after changes. 16 were merged into older entries, kept in the ledger only, or rejected.
- The researchers copied numbers well. The errors were in titles, in what a number was divided by, and in plans described as if they had been used.
- Typical catch: "real traffic broke it" was a replay of recorded traffic from another company.
- **We gave it our own pages too.** Nearly all the numbers matched their sources. But one sentence said the opposite of what its numbers show, and one heading claimed too much. Both were already public. On a third page it stopped us in time: one quote was in the wrong place, and one said the opposite of what its author meant. Check your own summary as hard as other people's.

**What this does not show.** We did not run the same search without a checker, so we cannot say how much better the result is.

## Loop 3: The decay clock

Use it to keep a finished collection true. Facts go out of date even when nobody edits the page.

```text
Every entry has a "last checked" date.
Once a week:
1. Take the 20 entries with the oldest date.
2. Run the claim audit on them. Look first for: dead links, renamed projects, numbers the author has replaced,
   pull requests that were closed or reverted, prices.
3. Fix or remove. Set the date only on entries whose source you opened this week.
4. Write down how many had gone wrong since the last check. That number tells you how often to run this.
```

**Status:** not run on a schedule yet. We can only report a first look: of 355 links in this directory, one had moved and one was gone. The text was a much bigger problem than the links.

---

## Loops by other people

- [The Wiki That Proofreads Its Own Sources](../loops/05-autoresearch-and-science.md#oliveira-llm-wiki-cross-post-error-hunt): one fresh agent per source, and a third model as judge.
- [Ask the Wiki One Question per Source](../loops/05-autoresearch-and-science.md#wicer-probe-the-wiki-for-lost-facts): finds the facts a wiki has lost.
- [The One-Second Quote Check](../loops/06-shipping-and-ci-loops.md#fontoura-llm-wiki-quote-drift-check): a script looks for every quote in its source.
- [The Standard Is the To-Do List](../loops/04-verification-and-security.md#wiseowl-standard-as-inventory-refuted-verdicts): one row per rule, and an attacker for every yes.
- [Overnight Archive Discovery Swarm](../loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm): searches an archive for things nobody has published.
