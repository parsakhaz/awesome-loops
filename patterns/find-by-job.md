# Find a Loop by Job

> Start from the job you have, not from the name of a loop.

[← Back to README](../README.md) · [Loop Anatomy](anatomy-of-a-loop.md) · [Research and Wiki Loops](research-and-wiki-loops.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

1. Find your job and open the loop.
2. Read the whole entry. Where the table says "read the note first", the note is the line "Worth knowing" under the prompt. It gives you a line to add before you paste.
3. Change every name in the prompt that belongs to somebody else's project.
4. Set a limit in rounds or hours, and [a money limit outside the prompt](anatomy-of-a-loop.md#one-minute-before-you-paste). Many of these prompts have neither.

We chose these loops by reading the entries. Nobody ran them for this page. The grade says how strong the evidence is, from best to weakest: `measured` (public method and numbers), `reported` (the people who ran it say so), `vendor` (only the seller says so), `recipe` (no published result). Two loops are our own and have no grade.

| I want to... | Start with | What it needs from you, and what to watch | Grade |
|---|---|---|---|
| Make a slow app or program faster | [Measure First, Fix the Biggest Cause](../loops/02-performance-swarms.md#anthropic-python-markdown-measure-first-speedup) | Change the first sentence: say what is slow and how you measure it. Tests that pass. | vendor |
| Find the slow database queries in an app | [API Route to Database Query Audit](../loops/02-performance-swarms.md#api-db-query-index-audit) | A copy of the database. Never give it the live one. | recipe |
| Speed up one slow database query overnight | [Overnight Query Hunt](../loops/02-performance-swarms.md#posthog-campaign-lanes-query-autoresearch) | A throwaway database with anonymised data. You set an end time and a spending limit. | reported |
| Remove dead code | [Proof-First Legacy Code Purge](../loops/03-architecture-and-purges.md#emanuele-deep-test-legacy-purge) | Tests that pass today. It removes tests too, so read everything it took out. | reported |
| Swap an old library or API for a new one | [Bounded API Migration](../loops/06-shipping-and-ci-loops.md#single-codex-goal-api-migration) | Put your own old and new names and your own check commands in the prompt. Tests that pass. | reported |
| Update npm packages that have security holes | [One-by-One Dependency Upgrade](../loops/04-verification-and-security.md#npm-audit-one-by-one-loop) | A build and tests that pass. It stops after 10 turns, so look at what is left. | recipe |
| Rebuild an old server that nobody understands | [The Old Server Is the Answer Key](../loops/06-shipping-and-ci-loops.md#cyberagent-old-server-is-the-answer-key) | A copy of the old server that you can run. People review every design. That team needed a little over a year. | reported |
| Stop tests that fail at random | [Flaky Test Repair With a Computed Pass Count](../loops/06-shipping-and-ci-loops.md#eon-statistically-confirmed-test-repair) | A record of past test runs. A rare failure needs many clean runs. A person merges. | reported |
| Find bugs in my code before users do | [Take Back Only the Fix, and the Test Must Fail](../loops/04-verification-and-security.md#vittorio-romeo-sdl-take-back-the-fix-test-must-fail) | The prompt has no spending limit, so set one and start with one folder. You judge 20 of the results. | measured |
| Try every feature of my app like a user | [User-Story Spreadsheet Test and Fix](../loops/04-verification-and-security.md#tomosman-canonical-user-story-qa-loop) | Read the note first. A test copy of the app, not the live one. | reported |
| Check my own code for security holes | [Cloudflare's Security Audit Skill](../loops/04-verification-and-security.md#cloudflare-security-audit-skill-v2) | Install the skill first. The entry gives $17 to $51 for a medium project. Confirm each finding yourself. | reported |
| Have a second agent review my code | [Theo's sol-loop](../loops/04-verification-and-security.md#theo-sol-loop-adversarial-review) | The linked skill, access to a second AI model, and tests the agent can run. | reported |
| Get a pull request through its checks | [Pull Request Babysitter](../loops/06-shipping-and-ci-loops.md#pr-babysitter-multi-pr) | Read the note first: it runs every 15 minutes with no end. Put the label `agent-watch` on the pull request. You merge. | reported |
| Work through a pile of open issues | [One Label In, One Merge Request Out](../loops/06-shipping-and-ci-loops.md#liberec-issue-to-merge-honest-ledger) | You label each issue that is ready. Automatic tests, and a nightly run that you set up. You merge. | measured |
| Stop an agent from saying "done" too early | [The Iron Law](../loops/04-verification-and-security.md#obra-iron-law-verification-before-completion) | Put it in your agent's rules file. One command that proves the work is done. | reported |
| Make a prompt better by itself | [GEPA: Rewrite a Prompt From Its Failed Runs](../loops/07-growth-ops-and-personal.md#self-improving-client-delivery-loop) | Past tasks with known right answers. Set a limit, because the prompt has none. | reported |
| Lower the cost of an AI agent that I built | [Harness Audit and Prompt Audit](../loops/03-architecture-and-purges.md#anthropic-unhobbling-harness-prompt-audit) | The agent's code, Claude Code, and test tasks to run before and after. It proposes changes and you approve them. | vendor |
| Find out why an alert went off at night | [Investigate the Alert Before Anyone Opens It](../loops/04-verification-and-security.md#whatsapp-waops-every-alert-investigated) | Something that starts the agent when an alert fires. Logs it can read but not change. Check the cause it names. | reported |
| Keep docs up to date with the code | [Weekly Code-vs-Docs Routine](../loops/06-shipping-and-ci-loops.md#anthropic-cross-repo-docs-routine) | Claude Code in the cloud. It is made for docs in a separate repo. It runs every week, and you review each pull request. | vendor |
| Make an ugly design look better | [100 Rounds, and the Original Can Win](../loops/01-delusional-mega-prompts.md#voxyz-100-round-original-can-win) | A project in git, and a spending limit. The model judges its own work, so compare the first and last version yourself. | reported |
| Make a web app work for people with disabilities | [Accessibility Until Clean](../loops/04-verification-and-security.md#a11y-and-visual-regression-loop) | The prompt checks only changed pages, so name your own pages. A person must also try it by keyboard. | recipe |
| Answer a research question with real sources | [The Research Swarm With a Hostile Checker](research-and-wiki-loops.md#loop-2-the-research-swarm-with-a-hostile-checker) | Your topic, and a limit on researchers and minutes. You decide what to publish. | no grade, our own |
| Check a wiki or notes against their sources | [The Claim Audit](research-and-wiki-loops.md#loop-1-the-claim-audit) | Sources that the agent can open. Start with a small part. You see what it could not prove before it is cut. | no grade, our own |
| Check a report before I send it | [Two AI Reviewers and a Fresh Grade](../loops/07-growth-ops-and-personal.md#mollick-review-team-and-a-pile-nobody-fixes) | The request and its files. You check a random sample. For everyday work, one more look without reviewers did as well. | measured |
| Change slides exactly as somebody asked | [The Judge's Complaint Is the Next Instruction](../loops/07-growth-ops-and-personal.md#ace-slides-complaint-is-the-next-instruction) | The original deck, and a judge model from another company. You look at the finished deck. | measured |
| Match invoices and receipts to payments | [Leave Every Doubt Open](../loops/07-growth-ops-and-personal.md#mateev-imoto-books-leave-every-doubt-open) | A practice month with known answers. You check a sample, and a trained person checks everything about tax. | reported |
| Run ads for a small shop | [Twelve Products Advertised, One Kept](../loops/07-growth-ops-and-personal.md#enrich-labs-shop-twelve-products-one-kept) | The shop in this entry made no profit. Set the most you may lose. You approve each launch. | vendor |
| Help a support bot solve more tickets | [Why Did This Ticket Go to a Human?](../loops/07-growth-ops-and-personal.md#ambrook-pylon-why-did-a-human-get-this-ticket) | A support bot that you have already, saved chats, and a person who approves every change. | reported |

**Nothing here yet:** a loop that lowers a cloud bill, and a loop that sorts and answers email. We looked and found no entry that does either job.
