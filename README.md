# Hone

**v1.0.0** · Initial Release

A framework for hardening project specifications through adversarial critique loops. Find the holes in your design before they become expensive to fix.

## What Makes This Different

Critique loops are a great idea — Hone builds on that idea by adding **state**.

Your project is either **STABLE** or it isn't. The loop runs until the Critic finds zero blocking issues — only then does the spec reach STABLE and implementation can begin. If the loop can't converge after 10 cycles, it declares **IMPASSE** and surfaces the unresolved issues for human judgment.

It's a convergence loop with a defined termination condition. Fixes create new surface area. The Critic reviews again. The loop only stops when there's nothing left to find — or when it proves the design needs a human.

```
         ┌─────────────────────────────────────────┐
         │                                         │
         ▼                                         │
    ┌─────────┐     ┌──────────┐     VALID issues? │
    │  CRITIC  │────▶│ DEFENDER │─── YES ───────────┘
    │ find holes│    │ fix or   │
    └─────────┘     │ accept   │─── NO ──▶ STABLE
                    └──────────┘
                         │
                    10 cycles? ──▶ IMPASSE
```

## The Problem

Specifications tend to hide their weaknesses. Assumptions go untested. Failure modes go unconsidered. Phase ordering creates hidden dependencies. By the time these problems surface during implementation, fixing them costs 10x what it would have cost to catch them upfront.

## How It Works

Hone runs the **RALPH loop** — a disciplined process that separates critique from defense into distinct roles, then runs them in cycles until the spec converges to STABLE.

```
R — Research      Define the problem. Write the thesis. Ground every claim.
A — Architect     Design the solution. Write architecture + implementation plan.
L — Loop          Run critique/defender cycles until STABLE.
P — Polish        Finalize all documents. Update agent instructions.
H — Harden        Lock the spec. Begin implementation only after this point.
```

The key insight: critique and defense work best when separated. When the same person generates objections and defends against them, the strongest objections tend to get suppressed. Hone keeps these roles apart so both sides can do their best work.

## Quick Start

### Option A: Claude Code (recommended)

Clone this repo and copy the commands into your project:

```bash
# From your project directory
git clone https://github.com/humzakhan/hone.git /tmp/hone
cp -r /tmp/hone/.claude/commands/* .claude/commands/
cp -r /tmp/hone/prompts ./hone-prompts
```

Then use the slash commands:

```
/hone-calibrate    Generate a project-specific CRITIC.md from your thesis
/hone-review       Run the full autonomous critique/defender loop
/hone-critic       Run a single critic pass (manual mode)
/hone-defender     Run a single defender pass (manual mode)
```

### Option B: Any LLM

Copy the prompts from `prompts/` and paste them into any LLM session. The prompts are self-contained markdown — they work with Claude, GPT, or any model that can follow structured instructions.

1. Write your `thesis.md` (use `templates/thesis.md` as a starting point)
2. Paste `prompts/CALIBRATE.md` into a session with your thesis to generate a calibrated CRITIC.md
3. Write `architecture.md` and `implementation-plan.md`
4. Paste `prompts/REVIEW_SESSION.md` into a session with all your documents to run the loop

## The Critique/Defender Loop

Each cycle has two phases:

**Phase A — Critic:** Reads all documents and produces a numbered list of blocking issues. Each issue must be specific, falsifiable, and cite the exact document section. The focus is purely on finding gaps — no suggestions, no praise.

**Phase B — Defender:** Responds to every issue with one of three verdicts:
- **VALID** — The issue is real. Fix the documents now.
- **INVALID** — Already handled. Cite exactly where.
- **TRADE-OFF** — Real limitation, accepted given constraints. Log it.

Every VALID fix changes the documents — which means new surface area for the Critic to review. The loop continues until one of two terminal states:

- **STABLE** — The Critic finds zero blocking issues. Every surviving decision is either demonstrably sound or explicitly logged as an accepted trade-off. You're ready to build.
- **IMPASSE** — 10 cycles without convergence. The design has open questions that would benefit from human judgment before moving forward.

## The Six Critique Areas

Every critique covers these areas, calibrated to your project's specific claims:

1. **Core Assumptions** — claims stated as facts that are unproven or likely wrong
2. **Failure Modes** — components that fail with no defined recovery behavior
3. **Sequencing Problems** — phase ordering that creates hidden dependencies
4. **Intelligence/Automation Reliability** — automated components that behave unexpectedly
5. **Data/State Model Gaps** — things the data model cannot represent correctly
6. **Operational Gaps** — things that break in production with no one watching

## What It Produces

| File | Purpose |
|---|---|
| `thesis.md` | What the project is, why it exists, what it is not |
| `architecture.md` | Every major technical decision with rationale |
| `implementation-plan.md` | Sequential phases with verifiable done criteria |
| `CLAUDE.md` | Agent instructions and invariants |
| `CRITIC.md` | Calibrated critique prompt (project-specific) |
| `DEFENDER.md` | Verdict and fix prompt |
| `KNOWN_TRADE_OFFS.md` | Accepted limitations with rationale |
| `SESSION.md` | Critique cycle audit log |

## Why Calibration Matters

Generic critique prompts find generic problems. Calibrated ones find the problems that matter to *your* project.

**Generic:** "What technical assumptions might be wrong?"

**Calibrated:** "The thesis claims the First Truth experience delivers a useful insight within 90 seconds of account connection. Enrichment is async and takes ~30s per batch of 25. What is the actual time-to-First-Truth for a user with 18 months of history?"

The calibrated version is testable. The generic version is not. Run `/hone-calibrate` (or `prompts/CALIBRATE.md`) before your first critique cycle.

## Repo Structure

```
hone/
├── README.md                    ← You are here
├── FRAMEWORK.md                 ← Full methodology reference
├── prompts/
│   ├── CALIBRATE.md             ← Thesis → calibrated CRITIC.md
│   ├── CRITIC.md                ← Generic critic template
│   ├── DEFENDER.md              ← Defender prompt (domain-agnostic)
│   └── REVIEW_SESSION.md        ← Autonomous loop orchestrator
├── .claude/
│   └── commands/
│       ├── hone-calibrate.md    ← /hone-calibrate
│       ├── hone-critic.md       ← /hone-critic
│       ├── hone-defender.md     ← /hone-defender
│       └── hone-review.md       ← /hone-review
└── templates/
    ├── thesis.md                ← Starting point for your thesis
    ├── KNOWN_TRADE_OFFS.md      ← Trade-off log format
    └── SESSION.md               ← Session log format
```

## Origin

Hone grew out of building [Jay](https://github.com/humzakhan/jay), a self-hosted personal finance agent. Every part of this framework was shaped by real usage first, then generalized into something reusable.

## Version History

| Version | Date | Notes |
|---------|------|-------|
| **v1.0.0** | 2026-03-22 | Initial release — RALPH loop, calibrated critique prompts, Claude Code slash commands, templates, and full framework reference. |

## License

MIT
