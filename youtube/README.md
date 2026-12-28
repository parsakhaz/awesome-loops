# YouTube Transcript Scour: Curated Index of Loop Talks & Builder Walkthroughs

> Scoured **160 unique YouTube videos** across 16 searches. The table links the talks to the prompts, checks and results the speakers described.

[← Back to README](../README.md) · [Meta-Loop (`loop-hunter`)](../meta/loop-hunter.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## Highest-Signal Videos & Extracted Loops

| Video | Speaker / Channel | Views | Key Loop / Architecture Extracted |
|---|---|---:|---|
| [*I think I'm addicted to Neon*](https://www.youtube.com/watch?v=fpjDwg-1ATA) | Theo (`t3.gg`) | | `[NBR]` 16-PR byte-reduction swarm (-69.1% to -77%), Thanos Snap v2 (-424k LOC), 12h mobile -86% latency, Proof-of-Possibility Neon → Claude handoff |
| [*Your prompts should feel delusional*](https://www.youtube.com/watch?v=DkNUoPbqdQ4) | Theo (`t3.gg`) | | `@poteto`'s delusional prompts, PR `#22557` Thanos Snap v1 (-11k tests), `#24899`, `#49160`, `ts-rust`, psychosis-score self-audit |
| [*Rethinking Claude Code Best Practices*](https://www.youtube.com/watch?v=vlfCjWuv4es) | Lydia Hallie (Anthropic · AI Engineer) | 1.36M | Minimalist `CLAUDE.md` (only what the model can't discover), distributed oversight, automated verification gates |
| [*OpenClaw: The Viral AI Agent*](https://www.youtube.com/watch?v=YFjfBk8HI5o) & [*I ship code I don't read*](https://www.youtube.com/watch?v=8lF7HmQ_RgY) | Peter Steinberger (`@steipete`) | 1.36M / 533k | 5–10 parallel local terminals over clean modular boundaries + fast CLI verification loops. [Since August 2026](https://x.com/steipete/status/2094290652649636173) the team uses one shared agent instead |
| [*He Asked AI To Make Money. It Did.*](https://www.youtube.com/watch?v=l0Vqm0ZIySc) | Chris Koerner (OpenClaw Experiment) | 1.24M | $100 budget → a viral video → $10 deposits from 617 people → $8,374 a month at day 13, by the owner's count. What happened later is in [the entry](../loops/07-growth-ops-and-personal.md#openclaw-100-dollar-autonomous-business) |
| [*AutoResearch and the Loopy Era*](https://www.youtube.com/watch?v=kwSVtQ7dziU) | Andrej Karpathy (*No Priors*) | 1.07M | "The Loopy Era": fixed-budget autonomous experiment loops & `program.md` research orgs |
| [*No Vibes Allowed: Complex Codebases*](https://www.youtube.com/watch?v=rmvDxxNubIg) | Dex Horthy (HumanLayer · AI Engineer) | 706k | Frequent Intentional Compaction + **RPI** (Research → Plan → Implement) staying strictly under 40% context. The author later gave a talk on [what RPI got wrong](https://www.youtube.com/watch?v=YwZR6tc7qYg) |
| [*mattpocock/skills*](https://www.youtube.com/watch?v=M6mYodf0dJM) · [*21k-line feature*](https://www.youtube.com/watch?v=jVBlkOF8sHk) · [*v1.3 /retro*](https://www.youtube.com/watch?v=BsJGo1wFTvQ) | Matt Pocock | 955k / 469k / 384k | `/implement-spec` DAG frontier subagents, `/retro` session-log environment upgrades, `/loop-me`, `/improve-codebase-architecture`, `/perfect-docs` |
| [*Build a proactive agent workflow*](https://www.youtube.com/watch?v=eSP7PLTXNy8) | Claude Official | 421k | Anthropic's cross-repo weekly `/schedule` Routine comparing source commits against a separate docs repo |
| [*We Cut 80% of Claude Code's Prompt*](https://www.youtube.com/watch?v=qyPCVqFUyDo) | Boris Cherny (Anthropic · YC) | 410k | The 6-month blank-slate prompt & harness wipe loop, strip legacy model patches every frontier generation |
| [*How Anthropic builds software in 2026*](https://www.youtube.com/watch?v=9oNvKMd7xJo) | Katelyn Lesse (Anthropic · Pragmatic Eng) | 321k | Shadow-traffic differential replay (Python → Rust rewrite in 5–6 months) + PR risk classifiers + AI on-call |
| [*Harness Engineering*](https://www.youtube.com/watch?v=am_oeAoUhew) | Ryan Lopopolo (OpenAI · AI Engineer) | 271k | "Token billionaire" operational loops: PII log sweeps, runbooks → permanent code fixes, bare-minimum JIT context |
| [*Software Factory That Improves Itself*](https://www.youtube.com/watch?v=nKjPBAw_N_0) | Zach Lloyd (Warp · AI Engineer) | 223k | Inner cloud SDLC loop + outer-loop evaluator that grades runs and patches the factory's own skills |
| [*Claude Code + Karpathy Autoresearch*](https://www.youtube.com/watch?v=4Cb_l2LJAW8) | Nick Saraev | 181k | 24×/day cold-email & ad-creative autoresearch (`orchestrator.py`) meant to climb live reply and conversion rates. We found no result from it that we could check |
| [*The Ralph Wiggum Loop from 1st Principles*](https://www.youtube.com/watch?v=4Nna09dG_c0) | Geoffrey Huntley | 127k | $10.42/hr software dev economics, fresh-context backpressure, invalidating human-centric processes |
| [*Claude Code Hooks*](https://www.youtube.com/watch?v=J5B9UGTuNoM) · [*Pi Durable*](https://www.youtube.com/watch?v=DNDYYHsypZg) · [*Pi-to-Pi*](https://www.youtube.com/watch?v=PIdETjcXNIk) | IndyDevDan | 125k / 87k / 72k | `PreToolUse` safety guards + `Stop`-hook transcript logging; `Jev` event classifier → on-call `durable-pi`; flat P2P cross-machine agent mesh |
| [*What Comes After Loops?*](https://www.youtube.com/watch?v=nAubbmlhPfI) · [*Missing Primitive for Swarms*](https://www.youtube.com/watch?v=5Sui_OnSRlY) | OpenAI DevDay 2026 · Lou Bichard (Ona) | 76k / 9k | Beyond linear loops into persistent async agents, explicit coordination buses, and graph engineering |
| [*This Meta-Harness Changes Everything*](https://www.youtube.com/watch?v=141biWM1mlE) | Stanford IRIS Lab (Prompt Engineering) | 18k | **Meta-Harness**: 10M-token raw-trace filesystem outer loop bridging a 6× performance gap on identical model weights |
| [*Exo: Harnesses See Own Code & Logs*](https://www.youtube.com/watch?v=5lFD-34dhqE) | Alex Krentsel (UC Berkeley · Latent Space) | 17k | OS-split recursive self-improving harness (protected mechanism kernel + evolvable policy layer) |
| [*FastRender with Wilson Lin*](https://www.youtube.com/watch?v=bKrAcTf2pL4) | Simon Willison & Wilson Lin (Cursor) | 11k | Up to 2,000 parallel agents building a Rust browser engine via planner-worker trees |

## What carries across talks

- **Set a budget first.** Karpathy limits each experiment. Huntley prices the time a loop spends running.
- **Give parallel workers clear boundaries.** Steinberger split work by module. Lin used planners to divide a browser engine into tasks.
- **Keep the evidence between runs.** IndyDevDan logs transcripts with hooks. Pocock uses past sessions to improve the next one.
- **Check what shipped.** Theo’s fastest mobile prototype and the [smaller fix that merged](../theo/README.md) were different changes. A demo can give you a target for a second pass.
