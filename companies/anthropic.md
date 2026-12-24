# Anthropic's Landmark Autonomous Loops & Engineering Posts (2025–2026)

> Compiled by crawling Anthropic's full sitemap (`anthropic.com/research`, `anthropic.com/engineering`, `anthropic.com/news`, `claude.com/blog`) and cross-referencing primary technical articles.

[← Back to README](../README.md) · [Other Companies & OSS](industry-and-oss.md) · [Interactive Directory](https://parsakhaz.github.io/awesome-loops/)

---

## Summary Table

| # | Publication | Core Loop Architecture | Headline Receipt |
|---|---|---|---|
| 1 | [**A new dwarf planet, hidden in public data**](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) (Dec 2026) | Bounded archival data-mining discovery prompt (compute cap + fallback magnitude target + shift-and-stack reference) | Discovered a real **700–900km dwarf planet candidate** (~1/3 Pluto); co-authored paper with MIT team |
| 2 | [**Yes, Claude can do Nine Loops**](https://www.anthropic.com/research/yes-claude-can-do-nine-loops) | Frontier symbolic/numerical optimization loop on academic compute | Beat physicist Matt von Hippel's public challenge: computed a **9-loop $\mathcal{N}=4$ super-Yang-Mills scattering amplitude** in under a month |
| 3 | **Claude solves two open problems in black hole physics** | Weeks-long autonomous theoretical physics research loops (Claude Fable 5.2) | Derived exact analytical/numerical solutions for two open problems (Hawking–Page transition & spinless modular bootstrap) |
| 4 | [**Claude-shaped science (BootLoops)**](https://www.anthropic.com/research/claude-shaped-science) | Generalized exact-calculation loop toolkit steered by domain scientists | Built **BootLoops** (Prof. Matthew Schwartz); bridged exact calculation patterns into physics, ecology, and population genetics |
| 5 | **Testing Claude on real-world electronics design** | Prompt → schematics, PCB layout, BOM, firmware, enclosure → ERC/DRC verification loop | With Diode Computers: manufactured working USB speakerphone, voice hub, and virtual pet **without manual schematic edits** |
| 6 | [**Building a C compiler with a team of parallel Claudes**](https://www.anthropic.com/research/building-c-compiler) | **16 parallel Claudes** in isolated Docker containers sharing a Git repo + lockfile claiming + **GCC differential oracle** | **~2,000 sessions, $20k API cost → 100k-LOC Rust C compiler** compiling Linux 6.9 (x86/ARM/RISC-V), SQLite, Redis, and Doom |
| 7 | [**Effective harnesses for long-running agents**](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Two-role handoff loop: **Initializer Agent** (env + `features.json`) → **Coding Agent** (incremental sessions + git/progress artifacts) | Solves context-window amnesia across multi-session autonomous builds |
| 8 | [**Harness design for long-running application development**](https://www.anthropic.com/research/harness-design-long-running-apps) | GAN-inspired **Planner → Generator → Independent Evaluator** loop (read-only evaluator grades live browser UX & taste) | Breaks past single-agent self-grading and subjective UI quality ceilings |
| 9 | [**The components of agent memory ("Dreaming")**](https://www.anthropic.com/research/components-of-agent-memory) (Nov 2026) | Offline batch **"dreaming"** consolidation loop scanning recent session transcripts to fix recurring mistakes & prune stale notes | Enables cross-session self-improvement without bloating active context |
| 10 | [**Migrating our Messages API to Rust**](https://www.anthropic.com/research/migrating-api-to-rust) (Nov 2026) | Live-system migration loop when **verification is harder than generation** (differential replay across production edge cases) | Migrated Anthropic's core production Messages API (serving customers, Claude Code, Cowork) from Python to Rust |
| 11 | **How Anthropic Reviews Code (Multi-Agent PR Review)** | Parallel bug-hunters → **separate voting group** filtering false positives → **blocking security review gate** → overnight fix-up loops | Substantive PR feedback jumped **16% → 54%**, **<1% incorrect**, **84% hit rate** on PRs >1,000 lines (avg 7.5 bugs) |
| 12 | [**Partnering with Mozilla on Firefox security**](https://www.anthropic.com/news/mozilla-firefox-security) & [**Project Glasswing**](https://www.anthropic.com/news/glasswing-initial-update) | Autonomous vulnerability discovery + deterministic reproducer oracle + patch triage loops | **22 Firefox vulns in 2 weeks** (14 high-severity); **10,000+ high or critical vulnerabilities** found by about 50 partners, mostly in their own software, under Project Glasswing |
| 13 | [**How we built Claude Code auto mode**](https://www.anthropic.com/research/claude-code-auto-mode) | Two-layer classifier defense: server-side prompt-injection probe on inputs + action safety classifier on tool calls | High-autonomy unattended loops without `--dangerously-skip-permissions` blast radius |
| 14 | [**Scaling Managed Agents**](https://www.anthropic.com/research/managed-agents) & **Claude Code Routines (`/schedule`)** | Decoupling reasoning "brain" from sandboxed "hands" + cloud cron/webhook/API triggers | 24/7 cloud loops that keep running with your laptop closed |
| 15 | **Claude Fable 5.2 Ownership Prompt Finding** | System-prompt framing: *"You are the owner and long-term maintainer of this codebase, and its design is up to you."* (current wording in [Anthropic's guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)) | Proactive duplicate-code merging & adjacent bug fixing rose from **under 10% to about 75%** of runs, with 70 to 80% more output tokens and some changes nobody asked for |

---

## Deep Lessons Across Anthropic's Publications

1. **Verification asymmetry dictates loop design**: When verification is cheaper than generation (C compiler vs GCC oracle, Lean math, unit tests, dwarf planet moving across exposures), autonomous loops fly. When verification is *harder* than generation (live Messages API migration to Rust, subjective frontend taste), your first engineering job is building the differential replay harness or independent Evaluator.
2. **Never let the author be the sole judge**: Whether in *Harness design for long-running apps* (read-only Evaluator), *Multi-agent code review* (parallel bug hunters + separate voting panel), or `/goal` (fast evaluator model checking exit criteria), separating Maker from Checker is what makes long loops trustworthy.
3. **Offline consolidation ("Dreaming") beats context hoarding**: Instead of stuffing raw logs into `CLAUDE.md`, run an offline batch pass that reads recent transcripts, extracts recurring tool failures, prunes contradictions, and upgrades persistent memory cleanly.
4. **Compute & safety boundaries belong inside the prompt AND the harness**: Even the viral Dwarf Planet prompt specified exact storage caps (`<100 GB`), shared-server etiquette, and a concrete fallback target (`H_V < 4.5 mag`); in production coding, Auto Mode adds classifier guardrails so unattended loops don't delete remote branches or touch prod DBs.
