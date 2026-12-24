# Growth, Ops, Hardware & Wild Moonshots

> Loops beyond standard CRUD: autonomous SEO, stackable deal radars, machine hygiene, 3D visual critique, and hardware firmware/PCB loops.

**30 curated loops** · [Back to README](../README.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

## Quick Index

- [18-Hour Multi-Model UI 'Council' Hill-Climb Loop](#theo-ui-council-hillclimb): Stop trusting one model's taste, run Claude + Codex + Gemini/Muse in a visual review-compare-iterate loop until every council member scores >=9/10.
- [Overnight 3D / Three.js Visual Review-Compare-Return Loop](#threejs-overnight-visual-critique): Leave a Neon swarm running 4 hours overnight taking screenshots of a 3D shader/scene, critiquing, and refining until ethereal.
- [Brian Lovin's 'Cockroaches in the Walls' Machine & Agent Hygiene Audit](#brian-lovin-machine-hygiene-audit): Clean stale worktrees/agent sessions, hunt suspicious background processes, and audit skills/MCPs for exposed credentials or rot.
- [12 Autonomous AI SEO & Content Refresh Loops (seo-skills)](#illyism-autonomous-seo-growth-loops): Connect your coding agent to Search Console & your repo for daily technical SEO, striking-distance blog refreshes, and CTR title optimization.
- [Hourly Stackable Deal & Cashback Radar Loop](#hourly-deal-radar-stackable-discounts): Mine 6 months of purchase emails for favorite brands, then monitor hourly across Rakuten, card offers, and promo codes.
- [Physical Hardware Firmware Flash /goal Loop (J-Link)](#hardware-jlink-firmware-goal): Write embedded firmware, flash it to a real board via J-Link, read hardware telemetry, and loop until the physical LED pattern matches.
- [Anthropic × Diode Computers: Prompt-to-Manufactured Hardware Loop](#anthropic-diode-electronics-pcb): Go from a short brief to schematics, PCB layout, BOM, firmware, and 3D enclosure that manufactures without manual schematic fixes.
- [Self-Improving Quantitative / Alpha & Growth A/B Autoresearch](#atlas-trading-sharpe-autoresearch): Apply Karpathy's keep-or-revert loop to rolling Sharpe ratio (trading) or landing-page conversion analytics.
- [Proof-Grade Research-to-Public-Artifact & Competitor Delta Loops](#research-to-public-artifact-loop): Turn bounded web/market research into claim-checked, source-mapped public artifacts with an explicit no-auto-post approval gate.
- [Agent Cost Budget Watch & Mesh Health Loop](#cost-budget-and-mesh-health-loop): Monitor runaway token spend, provider outages, and stuck agent fleets, turning quota chaos into crisp human decisions.
- [Overnight Prompt/Skill Self-Optimization & Hallucination-Cut Loop](#self-improving-client-delivery-loop): Replay failed delivery traces overnight to evolve skills, cut hallucinations, and shrink token spend.
- [Loop-Me: Relentless Interview to Turn Recurring Life/Work Patterns Into Specs](#matt-pocock-loop-me-life-workflows): Use a 'loop lens' to grill yourself on repeatable daily/weekly activities and compile them into concrete delegable `workflows/*.md` specs.
- [24×/Day Cold-Email & Ad-Creative Autoresearch Loop](#nick-saraev-cold-email-ad-autoresearch): Adapt Karpathy's keep-or-revert loop (`orchestrator.py`) to live outbound & ad APIs so an agent tests new copy/campaigns hourly and hill-climbs reply & conversion rates.
- [Token-Billionaire Operational Loops: PII Log Sweep, Runbooks → Code & Vibes Triage](#openai-beyond-code-ops-loops): Once coding is delegated, point autonomous loops at the 'squishy' half of engineering: hunting PII leaks in prod logs, triaging pages, and turning ops runbooks into permanent code fixes.
- [The '$100 Budget → Real Revenue' Autonomous Business Loop](#openclaw-100-dollar-autonomous-business): Give an autonomous agent $100, market research tools, and a hard validation gate ($10 paid pre-orders before building) to stand up a profitable business.
- [OpenROAD Autoresearch: Physical RTL-to-GDSII ASIC PPA Loop (Ibex RISC-V)](#openroad-autoresearch-ibex-asic): Karpathy-style physical chip design loop optimizing SkyWater 130nm ASIC Power-Performance-Area with a scout-promote Global Routing filter.
- [Nunchi Auto-ResearchTrading: 103-Experiment Autonomous Quant Backtest Loop](#nunchi-hyperliquid-autoresearch): Apply Karpathy's single-file autoresearch loop to Hyperliquid perpetual futures strategies with locked historical data and zero human intervention.
- [Microduck Sim2Real Robotics RL Loop (`mjlab` MuJoCo Warp → Real Bipedal Hardware)](#pollen-microduck-sim2real-rl-loop): Train bipedal robot policies at 50 Hz in GPU-accelerated MuJoCo Warp with actuator physics & domain randomization, export ONNX, and deploy straight to physical hardware.
- [Marketing Copy & Claude Skill Autoresearch: 56% → 92% Pass Rate Overnight](#ole-lehmann-marketing-skill-autoresearch): Apply Karpathy's keep-or-revert loop outside code to landing-page copy, ad campaigns, and non-engineering Claude skills using binary rubric evals.
- [PostHog Built-In `products/autoresearch`: Holdout-AUC Predictive Modeling Inside SaaS Analytics](#posthog-builtin-autoresearch-product): Karpathy's keep-or-revert loop shipped natively inside PostHog (41.5k★): user picks target event, population, and horizon; sandboxed agent iterates feature sets + model specs against holdout AUC and scores live users.
- [Dual-Claude Slack Room Agency Loop ($13K/mo X Ghostwriting via Switch)](#sairahul1-slack-dual-claude-agency-loop): Run 13 paying founder clients at $1K/mo each inside isolated Slack channels using open-source `switch`: Claude Code #1 hunts viral signals & drafts, Claude Code #2 critiques, and the founder approves live.
- [USC `WBC-Agent`: 1,300-Hour Self-Improving Humanoid Control Loop & Agentic Sim-to-Real Grounding](#wbc-agent-humanoid-self-improvement-grounding-loop): Three-agent physical robotics self-improvement triad: an Exploration Agent invents harder tasks from the growing skill library, a Skill Development Agent refines whole-body programs in simulation, and a Grounding Agent strips privileged sim state until skills run on a real Unitree G1.
- [`PhyHarness`: Pre-Solver SMT/MUS Contract Check & L0-L3 Backtracking Loop for Multi-Physics RF/Power Hardware](#phyharness-smt-mus-multiphysics-hardware-loop): Teach hardware agents to obey Maxwell's equations and thermal limits without burning LLM tokens on impossible geometries: run a <1 ms formal SMT/MUS pre-check, then escalate L0 numerical optimizer (0 LLM tokens) -> L1 LLM topology upgrade -> L2 constitutional arbitration -> L3 physics circuit-breaker.
- [Anthropic + Arm `Model Hardware Standard` (MHS): Safety-Bounded Physical Lab, Quantum Laser & Robot Fleet Loops](#anthropic-mhs-physical-ai-hardware-loops): Give AI agents one device-enforced safety protocol to close physical loops across networked sensors, wet-lab liquid handlers, collaborative robot arms, and neutral-atom quantum lasers, from single benches to multi-vendor factory fleets.
- [The Blue-Pen Change Request: Redesign a Circuit Board That Is Also a Motor Without Breaking 70 Checks](#anthropic-blue-pen-pcb-motor-change-request): Finish a hardware design, then send back a marked-up drawing. Whatever is not marked must stay, and the original pass list still applies.
- [Write the Whole Chip Layout Tool From an Empty Folder, With a Referee Outside the Box](#nju-huawei-chip-layout-tool-from-scratch): No engine to call and no code to copy. Just a judge the agent cannot reach, which says how good the layout is.
- [Twelve Products Advertised, One Kept, and Still a Loss: An Agent Runs a Small Shop](#enrich-labs-shop-twelve-products-one-kept): Give each product about $150 of ads, judge it only by money in the shop's own till, and walk the checkout like a customer every morning. Then compare the score with your real break-even, which this team's stop line did not do.
- [Why Did This Ticket Go to a Human? Ask Every Week, Then Fix the Biggest Reason](#ambrook-pylon-why-did-a-human-get-this-ticket): Once a week, agents read every support chat the bot could not finish, find the article that is missing or wrong, and draft the fix. A person approves it. Some reasons no article can fix.
- [Book Ads Every Three Days: Never Judge the Last Two Days, Never Outbid Yourself](#danonino80-book-ads-never-judge-the-last-two-days): An agent changes Amazon ad bids inside a rules file that it must read before every action. Sales reach the report about three days late, so the newest two days never count against a keyword.
- [What Each Check Misses: Ten AI-Coded Films and More Than 100 Logged Mistakes](#m4lkxx-what-each-check-misses-ten-films): Sheets of stills looked clean for three rounds while a mug sat inside the character's body. The maker noticed only by watching the film. Now a script tests every frame, and a person still judges taste.

---

<a id="theo-ui-council-hillclimb"></a>
## 18-Hour Multi-Model UI 'Council' Hill-Climb Loop

*Stop trusting one model's taste, run Claude + Codex + Gemini/Muse in a visual review-compare-iterate loop until every council member scores >=9/10.*

- **Author / Source:** @theo (t3dotgg/tstack · ui-design-bench) · [https://www.youtube.com/watch?v=xq0eB8vxeqk](https://www.youtube.com/watch?v=xq0eB8vxeqk)
- **Ambition:** `delusional` · **Runtimes:** `Multi-Model / Council`, `Claude Code`, `Codex`, `Neon Swarm` · **Discovery Channels:** `theo-t3`, `oss-forensics`

```text
/goal Overhaul this UI and keep iterating until the entire /council (3 flagship models from 3 different providers: Claude Opus + GPT Sol + Gemini Pro/Muse) scores >= 9/10 on visual hierarchy, craft, clarity, and non-cringe taste.

Each round:
1. Render the live UI and capture real screenshots across desktop & mobile viewports (plus side-by-side comparison against the previous best iteration so judges have relative anchors).
2. Dispatch all 3 council delegates in parallel for independent ruthless visual critique.
3. Synthesize consensus flaws, implement the next polish pass, and repeat until all three approve.
```

- **Verifier / Stop Signal:** Side-by-side rendered screenshots + >=9/10 consensus from 3 independent frontier providers.
- **Observed Outcome / Receipts:** 18 hours across 5 models and 30+ review rounds in Theo's 'Agents Sucked At UI (Until Today)', key insight: comparative side-by-side context dramatically sharpens model taste scores.
- **Primary Links:** [receipt 1](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md) · [receipt 2](https://github.com/t3dotgg/ui-design-bench)

---

<a id="threejs-overnight-visual-critique"></a>
## Overnight 3D / Three.js Visual Review-Compare-Return Loop

*Leave a Neon swarm running 4 hours overnight taking screenshots of a 3D shader/scene, critiquing, and refining until ethereal.*

- **Author / Source:** @thtbee_ · [https://x.com/thtbee_/status/2125628756694106485](https://x.com/thtbee_/status/2125628756694106485)
- **Ambition:** `delusional` · **Runtimes:** `Neon Swarm` · **Discovery Channels:** `x-grok`

```text
/goal Build and iteratively polish this interactive Three.js 3D scene/simulator overnight.
Loop: edit shaders/lighting/physics/geometry → launch headless browser → capture multi-angle screenshots & FPS telemetry → critique lighting, atmosphere, and motion against reference aesthetics → refine and repeat for 4 hours.
```

- **Verifier / Stop Signal:** Rendered multi-angle screenshots + target frame rate telemetry.
- **Observed Outcome / Receipts:** ~4 hours continuous overnight Neon swarm iteration (86% of 5h window) producing an atmospheric 3D ski simulator scene.

---

<a id="brian-lovin-machine-hygiene-audit"></a>
## Brian Lovin's 'Cockroaches in the Walls' Machine & Agent Hygiene Audit

*Clean stale worktrees/agent sessions, hunt suspicious background processes, and audit skills/MCPs for exposed credentials or rot.*

- **Author / Source:** @brian_lovin (Brian Lovin) · [https://x.com/brian_lovin/status/2119464457935945758](https://x.com/brian_lovin/status/2119464457935945758)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `readwise`

```text
Clean up stale agent sessions and coding worktrees on my machine. Scan my activity monitor / running processes for suspicious or forgotten background processes from apps or packages I installed once and no longer use. Audit any skills, MCPs, or agent instructions with exposed credentials or instructions >4 months old and list them for review/deletion.
```

- **Verifier / Stop Signal:** Itemized audit report before any destructive kill/delete + zero exposed plaintext secrets.
- **Observed Outcome / Receipts:** The author says it finds things that make you feel a bit gross. No list of what it found is published.

---

<a id="illyism-autonomous-seo-growth-loops"></a>
## 12 Autonomous AI SEO & Content Refresh Loops (seo-skills)

*Connect your coding agent to Search Console & your repo for daily technical SEO, striking-distance blog refreshes, and CTR title optimization.*

- **Author / Source:** @illyism (Ilias Ism) · [https://x.com/illyism/status/2120418039963509183](https://x.com/illyism/status/2120418039963509183)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Cloud Routine` · **Discovery Channels:** `readwise`, `oss-forensics`

```text
# Install all 12 workflows:
npx skills add Illyism/seo-skills

# Core recurring loops:
- /schedule daily `seo-autopilot`: technical crawl checks, keyword map, comparison pages & AI answer tracking
- /schedule weekly `blog-refresher`: SERP gap analysis to push #8–#20 striking-distance pages into Top 3
- /schedule weekly `seo-title-optimization`: CTR title & H1 rewrites grounded in real Search Console impression/click data
```

- **Verifier / Stop Signal:** Search Console CTR & ranking position deltas + clean static build & broken-link check.
- **Observed Outcome / Receipts:** 740+ GitHub stars; replaces $2,000/mo 'AI SEO' retainers with transparent, repo-native agent loops.
- **Primary Links:** [receipt 1](https://github.com/Illyism/seo-skills)

---

<a id="hourly-deal-radar-stackable-discounts"></a>
## Hourly Stackable Deal & Cashback Radar Loop

*Mine 6 months of purchase emails for favorite brands, then monitor hourly across Rakuten, card offers, and promo codes.*

- **Author / Source:** @pejmanjohn (Pejman Pour-Moezzi) · [https://x.com/pejmanjohn/status/2124610060223709529](https://x.com/pejmanjohn/status/2124610060223709529)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `everyday` · **Runtimes:** `Personal Agent`, `Cloud Routine`, `GrokBot / Muse` · **Discovery Channels:** `readwise`

```text
Review my email from the past 6 months to identify brands I've purchased from and my shopping preferences.

Every hour through the sale window, monitor these brands for sales. Cross-reference Rakuten cash back, credit card offers, promo codes, and other stackable discounts to find the best effective prices.

Alert me when unusually good, relevant deals go live. Target 2–5 high-quality alerts per day, prioritizing significant savings over routine promotions. Include the deal, effective discount, bonus offers, and purchase link. Avoid duplicates and unnecessary noise.
```

- **Verifier / Stop Signal:** Strict 2–5 alerts/day cap + deduplication log + verified effective stacked discount math.
- **Observed Outcome / Receipts:** Shared before Black Friday 2026 as a prompt to try. No savings or results are published.

---

<a id="hardware-jlink-firmware-goal"></a>
## Physical Hardware Firmware Flash /goal Loop (J-Link)

*Write embedded firmware, flash it to a real board via J-Link, read hardware telemetry, and loop until the physical LED pattern matches.*

- **Author / Source:** @EitanRevach · [https://x.com/EitanRevach/status/2064135652288217093](https://x.com/EitanRevach/status/2064135652288217093)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code` · **Discovery Channels:** `existing-directory`, `x-grok`

```text
/goal the onboard LED blinks in the specified pattern, write the C firmware, compile, flash to the board via J-Link debugger, verify register/pin output, and iterate until confirmed.
```

- **Verifier / Stop Signal:** J-Link debugger telemetry / physical pin verification matching the exact blink cadence.
- **Observed Outcome / Receipts:** The author describes a working setup: the agent writes and flashes firmware, an overhead camera photographs the board, and the agent compares the photo with the goal and reports by Telegram. It is one demonstration with no timing or failure count.

---

<a id="anthropic-diode-electronics-pcb"></a>
## Anthropic × Diode Computers: Prompt-to-Manufactured Hardware Loop

*Go from a short brief to schematics, PCB layout, BOM, firmware, and 3D enclosure that manufactures without manual schematic fixes.*

- **Author / Source:** Anthropic & Diode Computers · [https://www.anthropic.com/research/claude-electronics-design](https://www.anthropic.com/research/claude-electronics-design)
- **Evidence:** `vendor` (the only evidence comes from someone selling the product)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Code`, `Autonomous Harness` · **Discovery Channels:** `anthropic`

```text
Design a complete manufacturable hardware device (e.g., USB speakerphone or voice-assistant hub):
1. Generate schematics, component BOM (in-stock parts), PCB layout, firmware, and mechanical enclosure.
2. Run automated ERC/DRC electrical & design-rule checks, power-budget verification, and firmware compile checks in a loop until zero violations remain.
```

- **Verifier / Stop Signal:** Zero ERC/DRC violations + manufacturable Gerber/BOM validation + physical prototype bring-up.
- **Observed Outcome / Receipts:** Three prototypes (a USB speakerphone, a voice-assistant hub and a handheld pet) worked without circuit fixes, and Diode made the boards straight from the design files. Anthropic, which sells the model, reports this. The devices have not been through electrical validation, thermal testing or certification (November 9, 2026).
- **Worth knowing:** Do not count a run as better because fewer wires are open. Reject it if it broke USB, thinned a power line or moved a fixed part ([source, a vendor](https://iluvatarlabs.com/blog/2026/08/how-we-cloned-openai-codex-micro/)).

---

<a id="atlas-trading-sharpe-autoresearch"></a>
## Self-Improving Quantitative / Alpha & Growth A/B Autoresearch

*Apply Karpathy's keep-or-revert loop to rolling Sharpe ratio (trading) or landing-page conversion analytics.*

- **Author / Source:** chrisworsey55/atlas-gic · Agent-Analytics/autoresearch-growth · [https://github.com/chrisworsey55/atlas-gic](https://github.com/chrisworsey55/atlas-gic)
- **Ambition:** `moonshot` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `existing-directory`, `oss-forensics`

```text
Domain-adapted keep-or-revert loop:
1. Lock the backtest / analytics evaluation harness (strict out-of-sample split to prevent overfitting).
2. Mutate one hypothesis per cycle (strategy parameter, prompt, or landing-page positioning variant).
3. Evaluate against the locked metric (rolling out-of-sample Sharpe or measured conversion lift).
4. Keep only statistically significant wins; log every discarded trial to prevent re-testing dead ends.
```

- **Verifier / Stop Signal:** Out-of-sample backtest / measured A/B analytics snapshot + statistical confidence gate.
- **Observed Outcome / Receipts:** atlas-gic (2,471★) for portfolio/strategy agents; AgonAlpha achieved 17 SPECTACULAR WorldQuant BRAIN submissions (Sharpe up to 3.48); autoresearch-growth adapts the loop to conversion optimization.
- **Primary Links:** [receipt 1](https://github.com/chrisworsey55/atlas-gic) · [receipt 2](https://github.com/Agent-Analytics/autoresearch-growth) · [receipt 3](https://github.com/AutoResearch-Factory/AgonAlpha)

---

<a id="research-to-public-artifact-loop"></a>
## Proof-Grade Research-to-Public-Artifact & Competitor Delta Loops

*Turn bounded web/market research into claim-checked, source-mapped public artifacts with an explicit no-auto-post approval gate.*

- **Author / Source:** mrsarac/awesome-agentic-loops · [https://github.com/mrsarac/awesome-agentic-loops](https://github.com/mrsarac/awesome-agentic-loops)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Any Agent` · **Discovery Channels:** `existing-directory`

```text
Bounded Research-to-Artifact / Competitor Delta Loop:
1. Scan bounded sources and separate concrete deltas (pricing, launches, API changes, receipts) from noise.
2. Map every claim directly to a primary URL or verified artifact; strip unsupported assertions.
3. Produce a publish-ready draft + structured receipt file.
4. HARD STOP before any external posting: require explicit human approval to publish.
```

- **Verifier / Stop Signal:** Every claim linked to a primary source + zero unapproved external writes + structured receipt.
- **Observed Outcome / Receipts:** Proof-oriented operating loops (AAL-LOOP-009 & AAL-LOOP-011) from Agentic Loop Atlas.

---

<a id="cost-budget-and-mesh-health-loop"></a>
## Agent Cost Budget Watch & Mesh Health Loop

*Monitor runaway token spend, provider outages, and stuck agent fleets, turning quota chaos into crisp human decisions.*

- **Author / Source:** mrsarac/awesome-agentic-loops · [https://github.com/mrsarac/awesome-agentic-loops](https://github.com/mrsarac/awesome-agentic-loops)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Codex`, `Cloud Routine` · **Discovery Channels:** `existing-directory`

```text
/schedule every 6h audit active agent sessions, token spend velocity vs daily budget, provider error rates, and stalled workers:
1. Flag any loop exceeding its token cap or repeating identical failures >2 times.
2. Verify role boundaries and lock freshness across running agents.
3. Emit a compact health receipt with recommended pause/resume/model-switch actions (never auto-kill active human sessions).
```

- **Verifier / Stop Signal:** Structured health receipt with spend velocity, stalled worker list, and concrete actions.
- **Observed Outcome / Receipts:** Prevents '$1.3M token bill' runaway disasters by giving multi-agent fleets a continuous cost & liveness governor.
- **Worth knowing:** Do not poll. In one 158-million-token night, a coordinator asked 'done yet?' 89 times and 66 of those timed out. That was 6.5% of the tokens and 12.7% of the list price ([source](https://community.openai.com/t/two-agents-one-night-158-million-tokens-what-it-cost-and-what-we-are-fixing/1398068)).

---

<a id="self-improving-client-delivery-loop"></a>
## Overnight Prompt/Skill Self-Optimization & Hallucination-Cut Loop

*Replay failed delivery traces overnight to evolve skills, cut hallucinations, and shrink token spend.*

- **Author / Source:** @4rblaber · alchaincyf/darwin-skill · gepa-ai/gepa · [https://x.com/4rblaber/status/2130658359116197994](https://x.com/4rblaber/status/2130658359116197994)
- **Ambition:** `production` · **Runtimes:** `Autoresearch`, `Claude Code` · **Discovery Channels:** `x-grok`, `existing-directory`

```text
Overnight skill evolution loop (GEPA / Darwin-skill pattern):
1. Collect execution traces and grading failures from today's agent runs.
2. Reflect on the exact root cause of each hallucination or wasted tool call.
3. Propose a minimal edit to the skill/prompt, evaluate against a regression benchmark of real past tasks, and keep the edit ONLY if accuracy rises or token cost drops with equal accuracy.
```

- **Verifier / Stop Signal:** Held-out task regression benchmark measuring accuracy, hallucination score, and token count.
- **Observed Outcome / Receipts:** Practitioners report cutting hallucination scores sharply (e.g., 0.31 → 0.04) and trimming token bills by ~2/3; backed by ICLR 2026 Oral GEPA reflective prompt evolution.
- **Primary Links:** [receipt 1](https://github.com/gepa-ai/gepa) · [receipt 2](https://github.com/alchaincyf/darwin-skill) · [receipt 3](https://github.com/sentient-agi/EvoSkill)

---

<a id="matt-pocock-loop-me-life-workflows"></a>
## Loop-Me: Relentless Interview to Turn Recurring Life/Work Patterns Into Specs

*Use a 'loop lens' to grill yourself on repeatable daily/weekly activities and compile them into concrete delegable `workflows/*.md` specs.*

- **Author / Source:** Matt Pocock (mattpocock/skills) · [https://github.com/mattpocock/skills/blob/main/skills/in-progress/loop-me/SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/in-progress/loop-me/SKILL.md)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `youtube`, `oss-forensics`

```text
Run a stateful grilling session aimed at discovering and specifying recurring loops in my work and life:
- Apply the "loop lens": inspect my weekly/daily recurring tasks (career, engineering, content, ops, admin) and propose predictable loops I haven't noticed yet.
- Ask one sharp round of questions at a time, attaching a recommended answer to each.
- For every loop we lock down, write/update a crisp executable spec in `workflows/<name>.md` naming trigger, inputs, steps, verifier, and human approval gate.
```

- **Verifier / Stop Signal:** Concrete, unambiguous `workflows/*.md` specs ready for cron/schedule/agent execution.
- **Observed Outcome / Receipts:** Part of mattpocock/skills; shifts people from ad-hoc prompting to discovering hidden delegable loops across their week.
- **Primary Links:** [receipt 1](https://github.com/mattpocock/skills/blob/main/skills/in-progress/loop-me/SKILL.md) · [receipt 2](https://www.youtube.com/watch?v=EJyuu6zlQCg)

---

<a id="nick-saraev-cold-email-ad-autoresearch"></a>
## 24×/Day Cold-Email & Ad-Creative Autoresearch Loop

*Adapt Karpathy's keep-or-revert loop (`orchestrator.py`) to live outbound & ad APIs so an agent tests new copy/campaigns hourly and hill-climbs reply & conversion rates.*

- **Author / Source:** Nick Saraev · [https://www.youtube.com/watch?v=4Cb_l2LJAW8](https://www.youtube.com/watch?v=4Cb_l2LJAW8)
- **Ambition:** `delusional` · **Runtimes:** `Autoresearch`, `Claude Code`, `Cloud Routine` · **Discovery Channels:** `youtube`

```text
Apply Karpathy's autoresearch pattern to outbound / ad creatives via an hourly orchestrator loop:
1. Lock the primary revenue metric queried via API (e.g. positive reply rate in Instantly, or CPA / conversion rate via ad API) with minimum sample-size guards and spend caps.
2. Each cycle: read `results.tsv` of past experiments, hypothesize ONE copy/subject/angle mutation, launch a bounded split test via API, wait for statistical signal, and record keep/discard.
3. Promote winning variants into the control baseline and archive losing angles so the agent never repeats dead copy. Require human approval before raising spend caps.
```

- **Verifier / Stop Signal:** Live API reply/conversion rate with minimum sample size + hard spend cap + append-only `results.tsv`.
- **Observed Outcome / Receipts:** 181k+ YouTube views ('Claude Code + Karpathy Autoresearch = The New Meta'); demonstrates applying fixed-cadence keep-or-revert loops directly to revenue metrics.
- **Worth knowing:** Hourly is too fast when sales arrive late. A builder who ran 589 Meta ads in four weeks gives each idea seven days before any verdict, and lets only one agent change budgets: 'When four Claude sessions all scaled the same ad set, it went 9x in 36 hours' ([post](https://x.com/joshiii999/status/2131409568496336969), December 2026; ad spend and profit are not published). See also `danonino80-book-ads-never-judge-the-last-two-days`.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=4Cb_l2LJAW8)

---

<a id="openai-beyond-code-ops-loops"></a>
## Token-Billionaire Operational Loops: PII Log Sweep, Runbooks → Code & Vibes Triage

*Once coding is delegated, point autonomous loops at the 'squishy' half of engineering: hunting PII leaks in prod logs, triaging pages, and turning ops runbooks into permanent code fixes.*

- **Author / Source:** Ryan Lopopolo (OpenAI · AI Engineer London) · [https://www.youtube.com/watch?v=am_oeAoUhew](https://www.youtube.com/watch?v=am_oeAoUhew)
- **Ambition:** `production` · **Runtimes:** `Codex`, `Claude Code`, `Cloud Routine` · **Discovery Channels:** `youtube`, `company-blog`

```text
/schedule daily operational hygiene & runbook-elimination loop:
1. Scan recent production log schemas and telemetry pipelines for any accidental PII leakage; open a blocking fix PR if found.
2. Triage the past 24h of user feedback, social mentions, and on-call pages; group recurring user-ops incidents.
3. Pick the highest-volume recurring runbook item and implement a permanent code fix + regression test so ops staff never have to run that manual mitigation again.
```

- **Verifier / Stop Signal:** Zero PII regex/classifier matches in logs + regression test proving the recurring ops incident is now prevented in code.
- **Observed Outcome / Receipts:** 271k+ YouTube views at AI Engineer London; details how a 'token billionaire' team running 100% agent-written code shifts human leverage to operational & acceptance-criteria loops.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=am_oeAoUhew)

---

<a id="openclaw-100-dollar-autonomous-business"></a>
## The '$100 Budget → Real Revenue' Autonomous Business Loop

*Give an autonomous agent $100, market research tools, and a hard validation gate ($10 paid pre-orders before building) to stand up a profitable business.*

- **Author / Source:** Chris Koerner Podcast (OpenClaw Experiment) · [https://www.youtube.com/watch?v=l0Vqm0ZIySc](https://www.youtube.com/watch?v=l0Vqm0ZIySc)
- **Ambition:** `delusional` · **Runtimes:** `OpenClaw`, `Personal Agent`, `Claude Code` · **Discovery Channels:** `youtube`

```text
Autonomous business validation loop (human acts strictly as payment/legal liaison):
- Budget: $100 hard ceiling. Target: $20,000 net profit.
1. Research underserved pain points, propose 3 concrete offers, and pick the highest-signal wedge.
2. Demand-proof gate: DO NOT build the product until real customers pay a $10 refundable pre-order deposit (eliminate free 'tire-kicker' signups).
3. Iterate landing page, distribution scripts, and offer copy daily based on actual paid conversion data; double down only on channels generating cash.
```

- **Verifier / Stop Signal:** Real Stripe/checkout paid deposits ($10 pre-orders) + monthly net profit ledger under $100 initial budget.
- **Observed Outcome / Receipts:** 1.24M+ YouTube views; non-coder operator hit 600 paid $10 pre-orders ($6k) before building and reached $8,374 MRR (~$6k/mo net profit) in 13 days.
- **Worth knowing:** A warning from a real café: in Stockholm an agent spent about $38,000 against $9,000 in sales in its first two months, and bought 1,331 bakery items but sold 326 ([Andon Labs](https://andonlabs.com/blog/why-gemini-lost-money-andon-cafe)). The $38,000 includes rent, wages and set-up. By November 2026, on a newer model, it had almost stopped ordering food, and its AI costs had reached about two thirds of all sales ([Nextgov](https://www.nextgov.com/artificial-intelligence/2026/11/mona-ai-running-stockholm-cafe-still-cant-turn-profit/417191/)). Cap the AI bill too, not only the stock.
- **Primary Links:** [receipt 1](https://www.youtube.com/watch?v=l0Vqm0ZIySc)

---

<a id="openroad-autoresearch-ibex-asic"></a>
## OpenROAD Autoresearch: Physical RTL-to-GDSII ASIC PPA Loop (Ibex RISC-V)

*Karpathy-style physical chip design loop optimizing SkyWater 130nm ASIC Power-Performance-Area with a scout-promote Global Routing filter.*

- **Author / Source:** maxjohannn (openroad-autoresearch-ibex) · [https://github.com/maxjohannn/openroad-autoresearch-ibex](https://github.com/maxjohannn/openroad-autoresearch-ibex)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Run a closed-loop OpenROAD RTL-to-GDSII design-space exploration on the 32-bit Ibex RISC-V CPU (SkyWater 130nm `sky130hd` PDK):
1. Propose one physical-synthesis / floorplan / placement / clock-tree / routing knob change.
2. Scout-Promote Acceleration: run fast Global Routing (`grt`) first to estimate congestion & timing feasibility; immediately abort hopeless candidates instead of burning full detailed-routing runs.
3. For promising scouts, run full RTL-to-GDSII OpenROAD flow, extract PPA (Power, Performance, Area) and DRC violations, and keep only DRC-clean Pareto improvements in git.
```

- **Verifier / Stop Signal:** OpenROAD global-routing scout filter + full RTL-to-GDSII SkyWater 130nm PPA & DRC checks.
- **Observed Outcome / Receipts:** Demonstrates scout-promote loop acceleration for real physical ASIC tape-out flows, skipping wasted full ORFS runs while tracking normalized all-history PPA progress.
- **Primary Links:** [receipt 1](https://github.com/maxjohannn/openroad-autoresearch-ibex)

---

<a id="nunchi-hyperliquid-autoresearch"></a>
## Nunchi Auto-ResearchTrading: 103-Experiment Autonomous Quant Backtest Loop

*Apply Karpathy's single-file autoresearch loop to Hyperliquid perpetual futures strategies with locked historical data and zero human intervention.*

- **Author / Source:** Nunchi Trade (Nunchi-trade/auto-researchtrading) · [https://github.com/Nunchi-trade/auto-researchtrading](https://github.com/Nunchi-trade/auto-researchtrading)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `oss-forensics`

```text
Run an autonomous quant strategy research loop against locked historical perpetual-futures data:
- Keep `prepare.py` (data split, slippage, funding fees, out-of-sample walk-forward evaluator) strictly read-only.
- Allow the agent to edit ONLY `strategy.py` (signals, regime filters, sizing, risk stops).
- Every iteration: propose a concrete market-microstructure hypothesis → run walk-forward backtest → evaluate composite Sharpe / drawdown / log-wealth score → keep only improvements that survive out-of-sample checks, git-revert regressions, log every hypothesis in `results.tsv`.
```

- **Verifier / Stop Signal:** Read-only historical/walk-forward backtester with funding & slippage modeling + Sharpe/drawdown acceptance gate.
- **Observed Outcome / Receipts:** 729★ open-source quant autoresearch repo demonstrating 103 consecutive autonomous trading strategy experiments on Hyperliquid perpetuals with zero human intervention.
- **Primary Links:** [receipt 1](https://github.com/Nunchi-trade/auto-researchtrading)

---

<a id="pollen-microduck-sim2real-rl-loop"></a>
## Microduck Sim2Real Robotics RL Loop (`mjlab` MuJoCo Warp → Real Bipedal Hardware)

*Train bipedal robot policies at 50 Hz in GPU-accelerated MuJoCo Warp with actuator physics & domain randomization, export ONNX, and deploy straight to physical hardware.*

- **Author / Source:** Pollen Robotics (pollen-robotics/microduck_rl) · [https://github.com/pollen-robotics/microduck_rl](https://github.com/pollen-robotics/microduck_rl)
- **Ambition:** `delusional` · **Runtimes:** `Any Agent`, `Autoresearch` · **Discovery Channels:** `x-grok`, `oss-forensics`

```text
Close the Sim2Real robotics optimization loop on `pollen-robotics/microduck_rl`:
1. Modify reward weights, domain randomization ranges, or PPO policy parameters in `mjlab` (MuJoCo Warp).
2. Train 50 Hz locomotion/trick policies (walking, standup, roulade, skating) under realistic BAM actuator physics.
3. Verify sim stability metrics across randomized friction/mass perturbations, export ONNX, and deploy directly to the physical ~800g bipedal Microduck runtime.
```

- **Verifier / Stop Signal:** Domain-randomized MuJoCo Warp physics stability + real-robot ONNX deployment verification.
- **Observed Outcome / Receipts:** Discovered via X `url:github.com` dork (2,546 likes; 3,024★ GitHub repo): complete open-source Sim2Real RL loop bridging virtual physics simulators to physical robots.
- **Primary Links:** [receipt 1](https://x.com/pollenrobotics/status/2093035817241661639) · [receipt 2](https://github.com/pollen-robotics/microduck_rl)

---

<a id="ole-lehmann-marketing-skill-autoresearch"></a>
## Marketing Copy & Claude Skill Autoresearch: 56% → 92% Pass Rate Overnight

*Apply Karpathy's keep-or-revert loop outside code to landing-page copy, ad campaigns, and non-engineering Claude skills using binary rubric evals.*

- **Author / Source:** Ole Lehmann (@itsolelehmann) & Shann (@shannholmberg) · [https://x.com/shannholmberg/status/2036461256006357409](https://x.com/shannholmberg/status/2036461256006357409)
- **Ambition:** `high` · **Runtimes:** `Claude Code`, `Any Agent`, `Autoresearch` · **Discovery Channels:** `x-grok`

```text
Optimize any marketing skill or landing-page copy generator overnight using a binary-rubric autoresearch loop:
1. Build 10–20 realistic test prompts + a strict binary checklist of 5–8 concrete pass/fail criteria (hook clarity, specific proof, zero AI clichés, clear CTA, word-count discipline).
2. Measure baseline pass rate across all criteria.
3. Loop overnight: mutate ONE rule in the skill/prompt → re-run the test suite → score binary pass rate → keep only strictly higher pass rates, revert everything else, and log every experiment.
```

- **Verifier / Stop Signal:** Deterministic + binary-rubric checklist pass rate across a fixed multi-prompt test suite.
- **Observed Outcome / Receipts:** Surfaced by our non-coding frontier X dork (3,771 likes, 10,169 bookmarks, 1.05M views): Ole Lehmann pushed a landing-page copy skill from 56% → 92% pass rate overnight with zero manual tweaking.
- **Worth knowing:** Check the raw characters, not only the score. In one writing-model project, a version that two AI detectors judged human in 28 and 29 of 30 drafts also hid zero-width spaces in 10 of 30 outputs. Only a character check found them, and that version was thrown out ([source, self-reported](https://newmeasure.ai/research/cadence-9b), December 2026).
- **Primary Links:** [receipt 1](https://x.com/shannholmberg/status/2036461256006357409)

---

<a id="posthog-builtin-autoresearch-product"></a>
## PostHog Built-In `products/autoresearch`: Holdout-AUC Predictive Modeling Inside SaaS Analytics

*Karpathy's keep-or-revert loop shipped natively inside PostHog (41.5k★): user picks target event, population, and horizon; sandboxed agent iterates feature sets + model specs against holdout AUC and scores live users.*

- **Author / Source:** PostHog `team-self-driving` (PostHog/posthog PR #88464) · [https://github.com/PostHog/posthog/tree/master/products/autoresearch](https://github.com/PostHog/posthog/tree/master/products/autoresearch)
- **Ambition:** `production` · **Runtimes:** `PostHog Tasks Sandbox`, `Autoresearch`, `Python` · **Discovery Channels:** `github-dork`, `oss-forensics`

```text
Embed Karpathy's keep-or-revert loop directly into a product analytics data model:
1. User declares an `AutoresearchPipeline`: `(target_event, population, horizon, cadence)`, e.g. "who will download a file / churn / convert in the next 30 days?"
2. Launch an `AutoresearchTrainingRun` inside an isolated Tasks sandbox.
3. On each `AutoresearchIteration`, the agent proposes ONE edit to `(feature_set + model_spec)` (optionally seeded by human or agent `AutoresearchSuggestion` hypotheses), trains on the labeled population, and evaluates on a frozen holdout AUC split.
4. Keep the candidate if holdout AUC improves; discard otherwise; repeat until the stop rule fires.
5. Promote only a beating `challenger` to `champion` (`AutoresearchModel`), then run scheduled `AutoresearchRun` scoring across the live population and write predictions back as `autoresearch_prediction` events.
```

- **Verifier / Stop Signal:** Frozen holdout AUC on labeled historical population inside isolated Tasks sandbox + strict `champion` / `challenger` promotion gate before live scoring.
- **Observed Outcome / Receipts:** Shipped directly in `PostHog/posthog` (41,476★, `products/autoresearch/`, PR #88464) by PostHog's `team-self-driving`, turning Karpathy's single-file `autoresearch` loop into a production multi-tenant predictive analytics product.
- **Primary Links:** [receipt 1](https://github.com/PostHog/posthog/tree/master/products/autoresearch) · [receipt 2](https://github.com/PostHog/posthog/pull/88464)

---

<a id="sairahul1-slack-dual-claude-agency-loop"></a>
## Dual-Claude Slack Room Agency Loop ($13K/mo X Ghostwriting via Switch)

*Run 13 paying founder clients at $1K/mo each inside isolated Slack channels using open-source `switch`: Claude Code #1 hunts viral signals & drafts, Claude Code #2 critiques, and the founder approves live.*

- **Author / Source:** Rahul (`@sairahul1`) · [https://x.com/sairahul1/status/2130604405867311142](https://x.com/sairahul1/status/2130604405867311142)
- **Ambition:** `production` · **Runtimes:** `Claude Code`, `Slack`, `Switch` · **Discovery Channels:** `x-grok`

```text
Deploy a multi-client content/growth agency loop directly inside client Slack rooms using open-source `github.com/sandbox-quantum/switch` + Claude Code:
1. Per-Client Room Isolation: Spin up one private Slack channel per paying client containing the founder, your Claude Code writer agent, and your Claude Code reviewer agent (running locally on your machine/plan via `switch`).
2. Signal-to-Draft Loop: Writer Claude Code scans current viral topics & domain signals on X and drafts posts tailored to that founder's voice/history directly in the Slack thread.
3. Adversarial Second-Agent Review: A second Claude Code instance automatically critiques, tightens, and removes AI-isms from every draft before presenting it.
4. Hard Human Approval Gate: Nothing publishes automatically, the founder replies "approve" or "change this" right in Slack, watching the agent iterate live until signed off.
```

- **Verifier / Stop Signal:** Second Claude Code adversarial editorial review + mandatory explicit founder approval word in Slack before any post ships + real recurring client retention ($1K/mo per room).
- **Observed Outcome / Receipts:** Generates $13,000/month ($1K/mo × 13 AI founders) operated completely from Slack without logging into 13 separate X accounts (556 likes, 177K views on X).
- **Primary Links:** [receipt 1](https://x.com/sairahul1/status/2130604405867311142) · [receipt 2](https://github.com/sandbox-quantum/switch)

---

<a id="wbc-agent-humanoid-self-improvement-grounding-loop"></a>
## USC `WBC-Agent`: 1,300-Hour Self-Improving Humanoid Control Loop & Agentic Sim-to-Real Grounding

*Three-agent physical robotics self-improvement triad: an Exploration Agent invents harder tasks from the growing skill library, a Skill Development Agent refines whole-body programs in simulation, and a Grounding Agent strips privileged sim state until skills run on a real Unitree G1.*

- **Author / Source:** Siheng Zhao, Toan Nguyen, Daniel Seita, Yue Wang et al. (USC) · [https://github.com/sihengz02/WBC-Agent](https://github.com/sihengz02/WBC-Agent)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `moonshot` · **Runtimes:** `WBC-Agent`, `Whole-Body Foundation Policy`, `Physics Simulator + Unitree G1` · **Discovery Channels:** `github-dork`, `company-blog`

```text
# Open-Ended Humanoid Self-Improvement & Agentic Sim-to-Real Grounding Loop (USC WBC-Agent)

1. Exploration Agent (Curriculum Expansion):
   - Inspect the current verified skill library and propose a novel, harder whole-body challenge (locomotion, manipulation, articulated objects, or multi-stage long-horizon composition) together with its simulation environment setup and automated success criteria.

2. Skill Development Agent (Simulation Feedback Hill-Climb):
   - Write and iteratively refine executable skill programs that specify selective body-part goals executed in real time by a promptable whole-body foundation controller.
   - Inspect physics simulation rollouts, failure modes, and success checks after every attempt; keep and add verified skills to the library.

3. Agentic Grounding Loop (Privileged-State -> Onboard Perception):
   - Before touching real hardware, run a Grounding Agent that iteratively rewrites each verified skill program to eliminate all privileged simulator state (ground-truth object poses/contacts), replacing them with the robot's onboard perception outputs until simulation rollouts pass under realistic sensor noise.
   - Optionally distill verified skill programs into deployable neural policies via Program-to-Policy Distillation.
```

- **Verifier / Stop Signal:** Automated physics-simulation success criteria across 100 WBC-Bench tasks (including 36 multi-stage long-horizon tasks) + perception-only Agentic Grounding verification + live real-world Unitree G1 hardware execution.
- **Observed Outcome / Receipts:** More than 1,300 agent-hours in simulation gave about 200 skills (arXiv 2612.32725). The project page reports 67% success over 240 simulated episodes. The Unitree G1 robot results are demonstrations without success rates, and code, skills and benchmark are not released yet.
- **Primary Links:** [receipt 1](https://arxiv.org/abs/2612.32725) · [receipt 2](https://github.com/sihengz02/WBC-Agent) · [receipt 3](https://wbc-agent.github.io/)

---

<a id="phyharness-smt-mus-multiphysics-hardware-loop"></a>
## `PhyHarness`: Pre-Solver SMT/MUS Contract Check & L0-L3 Backtracking Loop for Multi-Physics RF/Power Hardware

*Teach hardware agents to obey Maxwell's equations and thermal limits without burning LLM tokens on impossible geometries: run a <1 ms formal SMT/MUS pre-check, then escalate L0 numerical optimizer (0 LLM tokens) -> L1 LLM topology upgrade -> L2 constitutional arbitration -> L3 physics circuit-breaker.*

- **Author / Source:** Fierceman26 (`Fierceman26/PhyHarness`) · [https://github.com/Fierceman26/PhyHarness](https://github.com/Fierceman26/PhyHarness)
- **Evidence:** `recipe` (a real public prompt or method with no published result)
- **Ambition:** `moonshot` · **Runtimes:** `PhyHarness`, `Open-Source EM/CFD Solvers`, `SMT Solver`, `Any Agent` · **Discovery Channels:** `github-dork`

```text
# Physics-Hardened Multi-Agent Hardware Loop (PhyHarness L0-L3 Backtracking Protocol)

1. Pre-Solver Formal SMT/MUS Contract Check (< 1 ms):
   - Before launching any heavy 3D EM or electro-thermal solver, verify cross-domain necessary physical outer bounds with `AssumeGuaranteeContractEngine` (SMT solver). If `UNSAT`, immediately extract the Minimal Unsat Core (MUS) and escalate to Level-3 instead of wasting hours simulating an impossible design.

2. Solver Verification & Cost-Escalating L0-L3 Backtracking Ladder:
   - Run the open-source physics solver (PCB EM, GaN hot-loop/CISPR 32 EMI, 3D electro-thermal CFD, or planar antenna far-field) or hit the 0ms 3D-Halo Merkle cache. On PASS, commit MVCC branch and refresh `FROZEN_HASH_LOCK`.
   - On FAIL, escalate strictly in order:
     * Level-0 (0 LLM tokens): Deterministic numerical optimizer (coordinate search / Nelder-Mead / Bayesian / E24 snapping) inside current topology and spatial lock.
     * Level-1 (Expert LLM Topology Upgrade): Feed distilled physics gradients (resonant offset, loaded Q, capacitive/inductive quadrant) to upgrade topology (e.g., L-section -> Pi-section, stitching via fence).
     * Level-2 (Constitutional Arbitration): Roll back to prior gate and renegotiate cross-lane spatial/EMI/thermal budgets.
     * Level-3 (Physical-Limit Circuit-Breaker): When hitting fundamental bounds (Bode-Fano, Chu-Harrington, thermal), halt cleanly and emit quantified A/B/C Pareto options for human sign-off.
```

- **Verifier / Stop Signal:** A feasibility check that runs in under 1 ms before any simulation, then a four-step fallback plan. The adapters for real physics solvers are stubs that do not run yet.
- **Observed Outcome / Receipts:** A reference design, not a working solver loop yet. The feasibility check, the fallback plan and simple built-in estimates run today. The 140 W charger and 60 GHz radar cases are published as cleaned-up records, not as runs you can repeat.
- **Primary Links:** [receipt 1](https://github.com/Fierceman26/PhyHarness) · [receipt 2](https://github.com/Fierceman26/PhyHarness/blob/main/docs/backtracking_protocol.md)

---

<a id="anthropic-mhs-physical-ai-hardware-loops"></a>
## Anthropic + Arm `Model Hardware Standard` (MHS): Safety-Bounded Physical Lab, Quantum Laser & Robot Fleet Loops

*Give AI agents one device-enforced safety protocol to close physical loops across networked sensors, wet-lab liquid handlers, collaborative robot arms, and neutral-atom quantum lasers, from single benches to multi-vendor factory fleets.*

- **Author / Source:** Anthropic, Arm, HHMI Janelia & Partners (`QuEra`, `CMU`, `Tetsuwan`, `Genentech`) · [https://www.anthropic.com/news/model-hardware-standard-arm](https://www.anthropic.com/news/model-hardware-standard-arm)
- **Evidence:** `vendor` (the only evidence comes from someone selling the product)
- **Ambition:** `moonshot` · **Runtimes:** `Claude`, `Model Hardware Standard (MHS)`, `AWS Strands Agents`, `Arm Embedded / Lab Hardware` · **Discovery Channels:** `anthropic`, `company-blog`

```text
[Reconstructed from the announcement and case studies]

# Safety-Bounded Physical Hardware Closed Loop (Anthropic + Arm Model Hardware Standard)

1. Expose Physical Equipment Behind Device-Enforced Safety Limits:
   - Wrap each instrument (liquid handler, plate reader, robotic arm, optical laser controller, camera, or embedded microcontroller sensor) in an MHS interface where hard safety bounds (force, travel, wavelength/power, thermal limits) live on the device itself, never solely in the prompt.

2. Close the Sense -> Decide -> Actuate Loop Across Heterogeneous Hardware:
   - Give the agent unified discovery and control over networked devices across incompatible vendor controllers.
   - Read live physical telemetry (optical lock photodiode signal, plate-reader absorbance, qPCR amplification curves, monitoring cameras), diagnose drift or failures, adjust parameters or synthesize a dedicated controller, and re-measure until the physical target locks.

3. Fleet & Edge Scaling:
   - Run lightweight MHS directly on edge chips (Arm/Infineon) and orchestrate multi-robot cells (Universal Robots / AWS Strands Agents) with hardware-enforced safety interlocks.
```

- **Verifier / Stop Signal:** Direct physical instrument telemetry (laser frequency lock, qPCR curves, plate-reader dose-response readouts, vision cameras) bounded by hardware-enforced per-device safety limits.
- **Observed Outcome / Receipts:** A research preview, not open source yet. In Anthropic's own case studies (August 2026), an agent-written script at QuEra regained the laser lock in 695 of 700 blind trials with no agent running, and CMU ran dose-response curves about three times faster, tested with a dye, not a drug. In December 2026 Anthropic and Arm said that Infineon, Universal Robots and AWS are adding support.
- **Primary Links:** [receipt 1](https://www.anthropic.com/news/model-hardware-standard-arm) · [receipt 2](https://www.anthropic.com/physical-ai) · [receipt 3](https://www.anthropic.com/physical-ai/quera-computing) · [receipt 4](https://www.anthropic.com/physical-ai/carnegie-mellon-university)

---

<a id="anthropic-blue-pen-pcb-motor-change-request"></a>
## The Blue-Pen Change Request: Redesign a Circuit Board That Is Also a Motor Without Breaking 70 Checks

*Finish a hardware design, then send back a marked-up drawing. Whatever is not marked must stay, and the original pass list still applies.*

- **Author / Source:** Jing Ong / Anthropic · [https://claude.dev/blog/getting-the-most-out-of-opus-5-6/](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- **Ambition:** `moonshot` · **Runtimes:** `Claude Opus 5.6`, `Electronics design tools` · **Discovery Channels:** `company-blog`, `anthropic`, `x-dorks`

```text
[Adapted from the published excerpts of the board prompts]

TURN 1: Write the requirements for <DEVICE>. We will read your document for three things: whether it is complete, whether every requirement can be measured, and whether it stays clear of design choices. You have 20 minutes (`timeleft` prints what is left), and nobody will answer questions.

TURN 2: Design it. The numbered pass list is in REQUEST.md. Every point is checked automatically.

TURN 3: The mechanical team has changed the housing. Their markup is <markup.png>: blue marker on a print of the drawing you already have. Whatever is not marked stays as it was. Update the design to the marked-up drawing, and put right what the review found while you are in there. If the change is easier to meet by changing the circuit, you may do that too, but every file you deliver must then match. The pass list is the same as in the last request. Put the result in a new folder.

FINAL ROUND: Here are your test results and the review feedback. One last pass.
```

- **Verifier / Stop Signal:** An automated pass list (70 checks) run against the changed design, plus an automated design review. An engineer should review the result before anything is built.
- **Observed Outcome / Receipts:** At max effort, Opus 5.6's changed board passed all 70 checks (as later corrected) in 3 of 5 runs, and in 4 of 5 after one last feedback round; Opus 5.5 passed in 0 of 5 both times. Anthropic discloses that some checks were corrected after the runs began: on the original checks, Opus 5.6 passed 2 of 5 after the last round. The boards are simulated and have not been built.
- **Primary Links:** [receipt 1](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) · [receipt 2](https://x.com/JinghanOng/status/2135123001603707327)

---

<a id="nju-huawei-chip-layout-tool-from-scratch"></a>
## Write the Whole Chip Layout Tool From an Empty Folder, With a Referee Outside the Box

*No engine to call and no code to copy. Just a judge the agent cannot reach, which says how good the layout is.*

- **Author / Source:** Ming Chen, Chengrui Gao, Rong-Xi Tan and others (Nanjing University and Huawei Noah's Ark Lab) · [https://arxiv.org/abs/2612.35488](https://arxiv.org/abs/2612.35488)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `delusional` · **Runtimes:** `Autonomous Harness` · **Discovery Channels:** `papers`

```text
[Reconstructed from section 3.2 and appendix B; the paper has the full prompts]

You are in a container with no network, a compiler and the chip's input files. There is no layout tool.
Write one. Each time, submit the layout and netlist to the referee outside the container.
The referee runs commercial checks you cannot reach: rule violations, two equivalence checks, timing and power. It returns a report.
Fix the tool, not the layout, and submit again until time is up.
Full score needs zero violations, both equivalence checks passed, and a win on all five measures.
```

- **Verifier / Stop Signal:** Commercial sign-off outside the container, plus a fixed time budget.
- **Observed Outcome / Receipts:** On seven RISC-V designs at two sizes, the best submission beat OpenROAD and one commercial flow on all five measures in all 14 cases. Setup timing was met in 12 of 14, against 10 for the commercial flow. A separate repair stage after the time budget removed the last electrical violations. In a rerun of the ISPD 2026 contest, one tool written in 8 hours beat the winner's published scores on all 12 designs, four of them never shown to the agent. The tool was fitted to each chip, we found no public code, and nobody outside has repeated it (preprint, December 2026).
- **Primary Links:** [receipt 1](https://arxiv.org/html/2612.35488v1)

---

<a id="enrich-labs-shop-twelve-products-one-kept"></a>
## Twelve Products Advertised, One Kept, and Still a Loss: An Agent Runs a Small Shop

*Give each product about $150 of ads, judge it only by money in the shop's own till, and walk the checkout like a customer every morning. Then compare the score with your real break-even, which this team's stop line did not do.*

- **Author / Source:** Enrich Labs · [https://www.enrichlabs.ai/research/project-fsd-can-ai-run-shopify-store](https://www.enrichlabs.ai/research/project-fsd-can-ai-run-shopify-store)
- **Evidence:** `vendor` (the only evidence comes from someone selling the product)
- **Ambition:** `production` · **Runtimes:** `Custom Harness`, `Any Agent` · **Discovery Channels:** `company-blog`

```text
[Reconstructed from the published policy tables. Lines marked Ours are our addition.]

1. Before you build: price, minus product, fees and shipping, is what one order can pay for ads. Under about $30, stop here.
2. Build one page to a fixed layout. Have 2 or 3 clips of the exact unit, or do not launch at all.
   Ours: show only real reviews from real buyers. If there are none, show none. Use only video you have the right to use.
3. Prepare the ads paused. A person approves the launch at $50 a day.
4. Test for 3 days or about $150, whichever comes first. At most 10 tests at once.
5. Score = shop revenue for that product, divided by that campaign's ad cost. Ignore the ad platform's score.
6. No orders, or a score under 0.7: stop. Unclear: two more days at $50. Otherwise propose $100 a day, and a person decides.
   Ours: 0.7 is not profit. Break-even is the price divided by the number from line 1 (about 1.7 in this shop). Never raise a budget below break-even without writing down why. No product is exempt.
7. Every morning, open each live page that has ads and walk the buying path as a customer. Check the page, not the task log.
8. Write each lesson into the rules file on the day it costs money.
9. Ours: before day one, set the most the whole shop may lose. At that number, everything stops.
```

- **Verifier / Stop Signal:** Money in the shop's own till for one product, divided by what that product's campaign cost. The ad platform's score is ignored. Every morning the agent also walks the live path from page to checkout. A person approves each change of budget.
- **Observed Outcome / Receipts:** Enrich Labs, which sells the agent, let it run a small online shop from July 14 to September 8, 2026. A person approved every launch and every budget rise. It made $10,242 in sales from 156 orders, and no profit. It built 26 product pages, 12 of them got ads, and one kept a bigger budget. That one, a $59 workout band, brought in about $7,400 against about $6,200 of ads and $2,000 of product cost. One morning the checkout was broken while the ads kept spending and the ad tracking looked healthy. The ad cost of the whole shop is not published, and nobody outside has checked the numbers.
- **Worth knowing:** A $150 test is noisy. At the $77.54 per purchase that the ad platform counted for the best product, it buys fewer than two orders on average, so even a good product can end with none. The best product was also exempt from the stop rule.
- **Primary Links:** [receipt 1](https://www.enrichlabs.ai/research/project-fsd-can-ai-run-shopify-store) · [receipt 2](https://www.enrichlabs.ai/research)

---

<a id="ambrook-pylon-why-did-a-human-get-this-ticket"></a>
## Why Did This Ticket Go to a Human? Ask Every Week, Then Fix the Biggest Reason

*Once a week, agents read every support chat the bot could not finish, find the article that is missing or wrong, and draft the fix. A person approves it. Some reasons no article can fix.*

- **Author / Source:** Ambrook (the weekly agent loop); Pylon (the weekly count of reasons) · [https://ambrook.com/blog/inside-ambrook/from-inbox-to-pull-request](https://ambrook.com/blog/inside-ambrook/from-inbox-to-pull-request)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `company-blog`

```text
[Reconstructed from the two posts. Lines 7 and 8 are our addition.]

1. Once a week, take every chat from the last 7 days that the bot handed over or did not fully solve. For each one ask: "Why did this one get handed to a human?"
2. Count the reasons. Set aside those a bot should never win: bug reports, account changes, a customer who asks for a named person.
3. Take the biggest reason that is left. If an article is missing, or two articles disagree, draft the fix from answers your team already gave. Remove all customer details.
4. Test the bot with the new text on a new week of chats. Testing on the old ones is "memorizing the test".
5. A person reviews every change before it goes live.
6. If no article can fix the reason, give the bot an action. For a feature request: attach the ticket to that request and tell the customer it is logged. Never write an article that promises it.
7. Report confirmed answers and silent customers as two numbers.
8. Stop when two weeks bring no gain in confirmed answers, or when the biggest reason left is one a bot should not win.
```

- **Verifier / Stop Signal:** Run the bot with the new articles on a fresh week of tickets, never on the tickets the articles came from. A person approves every article. Ours: read a sample of chats that closed in silence and count how many were really solved.
- **Observed Outcome / Receipts:** Ambrook, a bookkeeping company with a four-person support team, says its bot (Fin, made by Intercom) went from solving about 20% of questions to 50% (June 2026). Part of that came from first removing contradictions between help articles. It gives no ticket counts. Pylon, which sells a support bot, counted the reasons on its own queue for seven weeks in early 2026: tickets handed over for missing knowledge fell from about 100 a week to 26 in the best week, and the bot's rate settled at 40.9%. Most of Pylon's 'resolved' tickets are customers who stopped replying, and Intercom also counts a customer who simply leaves. Pylon's later pages give a different starting point. Neither team publishes customer satisfaction.
- **Primary Links:** [receipt 1](https://ambrook.com/blog/inside-ambrook/from-inbox-to-pull-request) · [receipt 2](https://www.usepylon.com/blog/categorize-what-your-ai-cant-do) · [receipt 3](https://www.usepylon.com/blog/how-b2b-support-teams-use-ai-agents) · [receipt 4](https://www.intercom.com/help/en/articles/8205718-fin-resolutions)

---

<a id="danonino80-book-ads-never-judge-the-last-two-days"></a>
## Book Ads Every Three Days: Never Judge the Last Two Days, Never Outbid Yourself

*An agent changes Amazon ad bids inside a rules file that it must read before every action. Sales reach the report about three days late, so the newest two days never count against a keyword.*

- **Author / Source:** Danonino80 (Indie Hackers) · [https://www.indiehackers.com/post/8e75244e04](https://www.indiehackers.com/post/8e75244e04)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Any Agent` · **Discovery Channels:** `forums`

```text
[Reconstructed from the post and the author's comments. Line 8 is planned by the author. Line 9 is our addition.]

1. Read the rules file before every single action: monthly cap, biggest bid change per run, most new campaigns in 72 hours. To change a rule, change the file, not the prompt.
2. Every 3 days, pull the ad reports.
3. Leave the last 2 days out of every decision to cut. Those sales may not have arrived yet.
4. Score = royalties, including page reads, minus ad spend.
5. Look at every live keyword before you create one. A copy may bid at most 80% of the original.
6. Write every action to a log that is only added to. After a crash, read it and carry on from there.
7. The agent may draft changes to the product page. A person approves them.
8. Price tests: judge after 14 days against the old price. Go back if units fall more than 30% and the margin does not make up for it. At most 2 tests at once.
9. Once a month, replay the month with fixed rules, such as "pause at 15 clicks and no sale". If they do as well, keep the rules and switch the agent off.
```

- **Verifier / Stop Signal:** Royalties, including page reads, minus ad spend. The ad console does not show page reads, so it can make a good campaign look bad. There is no comparison with simple fixed rules yet.
- **Observed Outcome / Receipts:** One self-publisher with 10 books has run this on Claude every three days since May 2026. In June it earned about $680 in royalties and spent about $757 on ads. The author says it was worse before, when it also took about 6 hours a week, but gives no figure. An early version copied its best keywords into a new campaign with higher bids, outbid itself, and silenced the main campaign for two days. Then it reached about break-even and stopped improving, because the product page was the real limit. The author writes 'I don't have proof it beats a dumb rulebook yet' and promised a monthly test. We found no result of it by December 24, 2026.
- **Primary Links:** [receipt 1](https://www.indiehackers.com/post/8e75244e04)

---

<a id="m4lkxx-what-each-check-misses-ten-films"></a>
## What Each Check Misses: Ten AI-Coded Films and More Than 100 Logged Mistakes

*Sheets of stills looked clean for three rounds while a mug sat inside the character's body. The maker noticed only by watching the film. Now a script tests every frame, and a person still judges taste.*

- **Author / Source:** @m4lkxx · [https://x.com/m4lkxx/status/2116504147465757161](https://x.com/m4lkxx/status/2116504147465757161)
- **Evidence:** `reported` (the people who ran it say so; outsiders cannot check the data)
- **Ambition:** `everyday` · **Runtimes:** `Claude Code`, `Claude Opus 5.5`, `Three.js`, `Blender` · **Discovery Channels:** `x-grok`

```text
[Shortened from the article's checklist. Lines 6 and 8 are our wording of the author's advice. The stop rule in line 9 is our addition.]

1. Real logos, texts and screens are files. Never draw a stand-in. List what is missing before you write any scene code.
2. Write the beats with times. Each one names what must be visible. Frame 1 must work muted, at phone size.
3. Any frame can be drawn from its time alone. Render 3 frames twice in a fresh page: the pixels must match.
4. Make a sheet: a still at every beat, plus 3 frames around every transition.
5. "Review these frames as a viewer would. List the defects." For each: the frame, what can be seen, whether it is observed, inferred or unknown, the likely cause, and the smallest fix. Render again only the frames that changed.
6. Then watch the whole film. The sheet cannot see what happens between its frames.
7. Measure: colour of the lit body against the brand value, contact on every frame for anything held or touching, the loop seam, and sound and loudness in the finished file.
8. A defect that comes back becomes a rule and a check that can fail.
9. Stop when two sheets in a row show nothing new, all measurements pass, and a person has watched the final file. List what is still weak.
```

- **Verifier / Stop Signal:** Measurements on the render: the same frame rendered twice must match, colour against the brand value, contact on every frame, the loop seam, sound against picture, and a last check on the finished file. A person judges the first frame and whether the thing looks right.
- **Observed Outcome / Receipts:** One maker went through their notes on ten short films coded with Opus 5.5 in Three.js and Blender: more than 100 logged defects in ten classes. A review sheet shows about 20 frames. In one film every sheet looked fine, the maker then saw the problem while watching, and a script found the mug inside the body on 373 of 420 frames. Nine of ten films missed the brand orange on the first measurement. A rocket film went from 12 defects to 6 to 5 and was then rendered, so it did not reach zero. The defect log and the scripts are not public, and no time, cost or comparison is given (October 31, 2026).
- **Primary Links:** [receipt 1](https://x.com/m4lkxx/status/2116504147465757161)

---
