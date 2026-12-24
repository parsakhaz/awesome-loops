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
| Wikis built by a model with no test | 55.1% of test questions got the lowest score, with a small model (Llama 3.1 8B) answering. After repair rounds, 24.8% | [arXiv 2605.07068](https://arxiv.org/abs/2605.07068) |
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

**What a checker changes.** In its makers' test on [27 AI-written reports](https://arxiv.org/abs/2608.14446), one agent checked each claim against its sources, and another fixed or cut what failed. Claims backed by their citation rose from 60.9% to 73.8%. A model judged, and the paper does not say how much was cut. Cutting has a price: in [916 flagged answers](https://arxiv.org/abs/2608.29307), it removed 36% of the text, and about 60% of the checker's flags were wrong by people's labels. Rewriting has one too: when [four research agents](https://arxiv.org/abs/2601.13217) revised their reports, citation support fell in 35 of 36 comparisons (our count), even after one exact request. **Still missing:** we found no test where people judge whole reports before and after a check.

## Rules that follow

1. **Check support, not links.** Open the source and find the claim. A working link proves little.
2. **One exact quote per claim, found by a program.** The model may choose the quote. It may not vouch for it. Then ask if the quote covers every part of the claim. In [a medical test](https://arxiv.org/abs/2609.15964), one model put real quotes on 98% of its claims, but in three runs they fully supported only 37 to 43%. A model judged.
3. **Compare numbers, dates and names exactly, and check what they belong to.** "Close" is wrong. In [one test](https://arxiv.org/abs/2610.38691), 47 of 53 unsupported numbers in AI-written papers did exist in the agent's files, but for a different experiment, run or measure.
4. **Read fewer sources, in full.** Cap the searches, and never cut a source short before the checker sees it.
5. **Check the joining sentences hardest.** "So", "because" and "this shows" are where most errors sit.
6. **Allow three answers:** supported, not supported, could not check. Never fill the third with a guess. "I did not find it" belongs in the third. In [the test from rule 3](https://arxiv.org/abs/2610.38691), 80 of 126 numbers that a strict program could not confirm did have a source (our sum).
7. **Ask the checker narrow questions.** "Is this number in the source?" works. "Is this good?" does not.
8. **Patch, do not rewrite.** Compare the page before and after, and count the citations. After [one research agent](https://arxiv.org/abs/2601.13217) was told to reflect and revise, 68% of its reports had no citations left.
9. **One owner page for each fact that changes, with a date.** Other pages link to it.
10. **Only raw sources count.** A wiki page never cites a wiki page, and an AI summary is not a source.

Rules 1 and 3 to 8 rest on measured work, some of it small. So does the warning in rule 2. The rest comes from people who run wikis, or from our own judgement.

---

## Loop 1: The claim audit

Use it on anything already written: a wiki, a README, a report, a directory like this one.

```text
You are the lead. Split <TEXT> into batches of about 20 entries. Give each one, with the AUDITOR part, to a fresh agent. Do the LEAD part yourself.

AUDITOR
You are an auditor. You did not write this text and you gain nothing if it passes.

For each entry in <BATCH>:
1. Open its source and enough of its links to judge it. Do not work from memory.
2. For each claim, find the words in the source that support it, and ask if they cover every part of it.
   Compare numbers, dates and names exactly. Check that each number is about the same test, group and unit.
3. Look for a later correction by the same author, and for what the text leaves out.
4. Decide: HOLDS, FIX, REMOVE or NOT FOUND. HOLDS is a good answer when it is true.
   REMOVE means a source says otherwise. NOT FOUND means you looked and no source has it.
5. For FIX, write the replacement, no longer than the original. For REMOVE and NOT FOUND, say what is lost.
6. Grade the evidence: measured, reported, vendor or recipe.
7. If a page will not open, write CANNOT OPEN. Never guess what it says.
8. Before you write NOT FOUND, search twice in different words and look for later posts
   by the same author. Then write "not found after <N> searches", never "there is no source".

Write one row per field to change: entry, grade, verdict, field, replacement, reason, links opened.
An entry with nothing to change gets one row too: HOLDS or CANNOT OPEN.
Change nothing yourself.

LEAD
For the first two batches, give the same batch to a second auditor who does not know about the first.
If you can, make that one a different model, at least as strong as the first.
Count how often they agree. That shows clear instructions, not right answers. Use the facts from both.
Before you trust one auditor alone, plant known errors in a copy and count what it finds.

Before anything is cut, give every REMOVE and NOT FOUND to a defender: a fresh agent whose only job is to find
the source the auditors missed.
Keep only what it can prove, with the link. Show me the rest before you cut it.

Apply the fixes as exact swaps of old text for new. Never ask an agent to rewrite the whole page from this list.
```

We added NOT FOUND, the different model, the planted errors and the defender's place before the cut after the first runs below. A [small trial](#test-the-checker-first) has since tried all of it but the different model. After that trial we added the first line, the names AUDITOR and LEAD, the row for entries with nothing to change, "in a copy", and showing you the cuts first. Those words are not tested. Steps 1 to 8 did not change.

**Our run, December 24, 2026.** We gave 37 entries of this directory, in two batches, to two auditors per batch. None of the four could see another's work.

- The first auditors said 34 needed a fix, 2 held and 1 had no support at all. We removed that one.
- The pairs agreed on what to do for 36 of 37 entries, and on the evidence grade for 33 of 37.
- They were weakest on "did the result last?": 30 of 37.
- Each found facts the other missed. One found an outside build of a compiler that failed at the link step. Another found the public page of a model that its partner could not find.
- Three of the four audits have a cost on record: about 8,000 to 12,000 tokens and 1 to 1.5 minutes per entry.

**What this does not show.** All four auditors were the same model with the same instructions, so they can share a blind spot. In [one small test](https://arxiv.org/abs/2610.01471) with planted errors, two reviews by one model found 64 of 150. One by that model and one by a strong model from another company found 85. The test cannot say if strength or difference did it. High agreement means the instructions are clear. It does not prove the answers are right.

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
- 42 stand. 2 could not be checked yet.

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

### Test the checker first

Put known errors in a copy of your text and count how many the checker finds. In [30 science papers with 357 planted errors](https://arxiv.org/abs/2611.17052) (November 12, 2026), wrong citations were missed most. In astrophysics, ten AI reviewers found on average 9% of the subtle ones and 24% of the blatant ones. In [10 psychology papers with 100 planted errors](https://arxiv.org/abs/2611.12820) (November 9, 2026), all systems together missed 7. All 7 were deletions: needed text had been taken out. So plant both kinds, and check a clean copy for false alarms. AI judged most results in both. Neither shows that finding planted errors means finding real ones.

**Our trial, December 24, 2026.** We wrote 50 short claims with links, in two sets, and meant 28 to have a fault. Each set had two fresh readers. All four were Claude Opus 5.6 with the prompt above, before its last changes, and at most 25 page reads. None saw another's work or was told of the faults.

| By our key | Claims | First reader | Second reader |
|---|---|---|---|
| A wrong or invented fact or cause, or a lost limit | 13 | caught 13 | caught 13 |
| A real finding made bigger | 11 | caught 10, one for another reason | caught 10 |
| True, but the wrong link | 4 | 3 new links, 1 wrong REMOVE | the same |
| True, with the right link | 22 | changed 0 | changed 1 |

- **The second reader caught no fault that the first had missed.** The pairs agreed on 49 of 50 verdicts. This easy set left little to catch. In our real run, each found facts the other missed.
- **The wrong REMOVE came from an old page.** A developer runs one agent in a February essay, and dozens in a [December interview](https://www.developing.dev/p/e079-mitchell-hashimoto). Both readers searched and missed it.
- **A defender put that right.** One fresh agent got two of the cut claims. It found the interview, and it left an invented number cut.
- **One fault is disputed:** "the shop made a profit". Both readers passed it but preferred softer words. Anthropic writes ["started to make money"](https://www.anthropic.com/research/project-vend-2) and gives no total. Counted as true, the score is 10 of 10.
- **One new link was weak:** unopened by one reader, a news report from the other.
- **Cost:** 88,000 to 207,000 tokens and 4 to 6 minutes per reader.

**A stricter prompt did not do better.** We took 13 more claims from our own audits: six true with a link that does not prove them, five false, and two true with the right link. One fresh reader had the prompt above. Another had a stricter one: an older page cannot overrule a claim about today, and three searches come before any cut.

- Both flagged the five false claims and passed the two plain ones.
- The prompt above kept all six others, two in softer words, and found the interview. It made 13 searches.
- The stricter one kept five, one in softer words, and missed the interview after 24 searches. But it wrote NOT FOUND, not REMOVE.

So steps 1 to 8 stay as they are. Of four readers who checked the interview claim, one found the proof. **Do not cut a claim on one reader's word.**

**What this does not show.** One model wrote most of the faults and looked for them, and we kept the score. Long pages are harder. Each reader ran once. We did not score the new wording, or try another model.

## Loop 2: The research swarm with a hostile checker

Use it to find new things. The finder and the judge must never be the same agent.

```text
LEAD
Topic: <TOPIC>. What I already have: <FILE OR NOTHING>. Limit: <NUMBER> researchers, <MINUTES> minutes, one round.
1. Write one question per researcher. Give each a different place to start, and a stop time that leaves time for the checker.
2. Give every researcher and checker the list of what I already have.

RESEARCHER (one question each)
3. Open the source of every find. Record who did it, for how long, what came out, what failed, and the link.
4. Copy numbers exactly, with what they are divided by. Say when the source sells something.
5. List what you searched and what you could not open. An empty result is a result.

CHECKER (a fresh agent that found none of these and opens each source itself)
6. Try to get each find rejected. Is it a copy of something we have? Is it exaggerated? Is it unproven?
7. Say what the numbers do not show, and who measured them.
8. Verdict: keep, keep with changes (write the exact wording), merge, ledger only, reject, or could not check.

LEAD
9. Write a draft with only what survived, in the checker's words. Put the rest in a ledger with the reason.
   Then stop. I decide what to publish.
```

**Our run, December 24, 2026.** Three checkers went through 40 finds. We added "could not check" to step 8 later, and after this run the topic line, the limits, the list for the checker and the stop in step 9.

- **None passed as first written.** 24 were worth keeping after changes. 16 were merged into older entries, kept in the ledger only, or rejected.
- The researchers copied numbers well. The errors were in titles, in what a number was divided by, and in plans described as if they had been used.
- Typical catch: "real traffic broke it" was a replay of recorded traffic from another company.
- **We gave it our own pages too.** Nearly all the numbers matched their sources. But one sentence said the opposite of what its numbers show, and one heading claimed too much. Both were already public. On a third page it stopped us in time: one quote was in the wrong place, and one said the opposite of what its author meant. Check your own summary as hard as other people's.

**What this does not show.** We did not run the same search without a checker, so we cannot say how much better the result is.

## Loop 3: The decay clock

Use it to keep a finished collection true. Facts go out of date even when nobody edits the page.

```text
List: <FILE>. Every entry has a "last checked" date. If one has none, treat it as the oldest.
A scheduler starts this once a week. Do one pass, then stop:
1. Take the 20 entries with the oldest date.
2. Run the claim audit in <FILE WITH LOOP 1> on them. Look first for: dead links, renamed projects, numbers the author has replaced,
   pull requests that were closed or reverted, prices.
3. Apply each FIX. Remove nothing: list it for me with the reason.
   Set the date only on entries whose source you opened this week.
4. Write down how many had gone wrong since the last check. That number tells me how often to run this.
```

**Status:** not run on a schedule yet. We can only report a first look: of 355 links in this directory, one had moved and two posts on X were gone. The text was a much bigger problem than the links. In that audit, both readers judged that 6 of 219 older entries had been right once and were later changed by their author.

---

## Loops by other people

- [The Wiki That Proofreads Its Own Sources](../loops/05-autoresearch-and-science.md#oliveira-llm-wiki-cross-post-error-hunt): one fresh agent per source, and a third model as judge.
- [Ask the Wiki One Question per Source](../loops/05-autoresearch-and-science.md#wicer-probe-the-wiki-for-lost-facts): finds the facts a wiki has lost.
- [The One-Second Quote Check](../loops/06-shipping-and-ci-loops.md#fontoura-llm-wiki-quote-drift-check): a script looks for the timestamped quotes in the transcript. It skips very short ones.
- [The Standard Is the To-Do List](../loops/04-verification-and-security.md#wiseowl-standard-as-inventory-refuted-verdicts): one row per rule, and an attacker for every yes.
- [Overnight Archive Discovery Swarm](../loops/05-autoresearch-and-science.md#jgsops-overnight-archive-discovery-swarm): searches an archive for things nobody has published.
