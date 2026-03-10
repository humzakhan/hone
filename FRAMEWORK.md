# The Spec-to-Stable Framework

> A reusable methodology for taking any complex project from raw idea to implementation-ready specification.
> Extracted from the Jay project. Valid for software, product, system design, business models, research projects — any domain where decisions made early are expensive to undo later.

---

## What This Framework Is

Most projects fail not because of bad execution but because of bad specification. The assumptions were wrong. The failure modes were never considered. The phases were ordered incorrectly. The design was internally consistent but wrong about reality.

This framework is a disciplined process for finding and fixing those problems before a single line of production work begins. It produces:

1. A **thesis document** — what the project is, why it exists, what problem it solves, what it is not
2. An **architecture document** — how it works, every major decision and its rationale
3. An **implementation plan** — what gets built in what order, with verifiable done criteria per phase
4. An **agent instructions document** — how an AI coding agent (or new team member) should operate within the project
5. A **known trade-offs log** — every accepted limitation, documented with rationale
6. A **session log** — full audit trail of every critique cycle and every decision

The loop that produces these documents is called the **RALPH loop**: Research, Architect, Loop (critique), Polish, Harden.

---

## The RALPH Loop

```
R — Research      Define the problem. Write the thesis. Ground every claim.
A — Architect     Design the solution. Write architecture + implementation plan.
L — Loop          Run critique/defender cycles until zero blocking issues remain.
P — Polish        Update agent instructions. Finalize all documents.
H — Harden        Lock the spec. Begin implementation only after this point.
```

The loop in step L is what makes this different from ordinary planning. You do not proceed to P until the Critic finds nothing blocking. You do not proceed to H until the documents reflect all fixes. Implementation begins only at H.

---

## Step 1: Calibrate the Prompts from the Thesis

**This step happens before running any critique.** Raw critique prompts are generic. A calibrated critique prompt finds the actual holes in your actual design — not generic software problems.

### How to Calibrate

Read your thesis document. For each of the six standard critique areas, extract the project-specific questions that the thesis raises but doesn't fully answer.

**Standard critique areas (always present):**
1. Core Assumptions — what the project assumes to be true about the world, users, or technology
2. Failure Modes — what happens when each component breaks
3. Sequencing Problems — whether the build order creates hidden dependencies
4. Intelligence/Automation Reliability — what happens when the smart parts behave unexpectedly
5. Data/State Model Gaps — what the data model cannot represent
6. Operational Gaps — what breaks in production with no one watching

**Calibration process:**
- For each area, read the thesis and ask: "What specific claims does this thesis make that could be wrong?"
- For each claim, write one targeted question in the critique prompt
- The question should be falsifiable: either the architecture answers it or it doesn't

**Example calibration:**

Generic question: "What technical assumptions might be wrong?"

Thesis-calibrated question: "The thesis claims the First Truth experience delivers a viscerally useful insight within 90 seconds of account connection. The architecture requires enrichment to complete before First Truth runs. Enrichment is async and takes ~30 seconds per batch of 25. What is the actual time-to-First-Truth for a user with 18 months of transaction history? Is '90 seconds' accurate?"

The calibrated version is testable. The generic version is not.

---

## Step 2: The Five Core Documents

Every project running this framework produces these five documents. The names can change. The content cannot.

### Document 1: Thesis (`thesis.md`)

**Purpose:** Define the problem and the solution in plain language. Establish what the project is and is not. Ground every design decision that follows.

**Must contain:**
- The specific problem being solved (not "the market needs X" but "people fail to do Y because of Z")
- The core thesis: one sentence that is falsifiable and specific
- What the solution is and how it works at a high level
- What the solution explicitly is not (scope boundaries)
- Who it is for — specific personas with specific problems, not demographics
- Why existing solutions fail to solve the problem
- What success looks like

**Quality check:** Someone who has never heard of the project should read this and be able to say whether a given feature belongs in it or not.

---

### Document 2: Architecture (`architecture.md`)

**Purpose:** Every significant technical decision, documented with rationale. Not a tutorial. Not code. Decisions and their reasons.

**Must contain:**
- System overview diagram (even ASCII)
- Technology stack with rationale per choice
- Data model (every table or schema, with field-level notes on non-obvious decisions)
- Component interactions (how the pieces talk to each other)
- Security model (threat model appropriate to the project's actual context)
- Deployment model
- What the system explicitly does not do

**Quality check:** A competent engineer with no prior context should be able to read this and build the system. Not implement it — understand it well enough to implement it.

---

### Document 3: Implementation Plan (`implementation-plan.md`)

**Purpose:** Sequential phases. Each phase ends with a working, testable artifact. No phase begins until the previous one is verified.

**Must contain:**
- Phase-by-phase build sequence
- For each phase: specific tasks, not vague goals
- For each phase: a "done when" criteria that can be verified end-to-end
- An explicit list of what is deferred (what not to build yet and why)

**Quality check:** Each "done when" must be verifiable without reading any other document. "The agent gives accurate answers" is not verifiable. "Ask 'how much did I spend on food last month?' and receive the correct figure from the database" is.

---

### Document 4: Agent Instructions (`CLAUDE.md` or equivalent)

**Purpose:** How an AI coding agent or new contributor operates within the project. The invariants. The conventions. The things that must never be violated.

**Must contain:**
- Project description (one paragraph — what it is, what it is not)
- The non-negotiable rules (invariants that, if broken, break the product)
- Technology stack conventions
- File and structural conventions
- Testing requirements
- Common mistakes to avoid
- The "when unsure" decision tree

**Quality check:** An AI agent reading only this document should be able to make correct decisions about 80% of implementation questions without asking. The remaining 20% should be edge cases, not core behaviors.

---

### Document 5: Known Trade-offs (`KNOWN_TRADE_OFFS.md`)

**Purpose:** Every accepted limitation, documented. Not a bug list. A record of deliberate decisions to accept a constraint given the project's context.

**Must contain per entry:**
- What the limitation is (specific and falsifiable)
- Why it was accepted (the constraint that makes it acceptable)
- What mitigates the impact
- What would trigger revisiting the decision

**Quality check:** Someone reading this should understand not just what was accepted but why — so they can evaluate whether the original context still applies when circumstances change.

---

## Step 3: The Critique/Defender Loop

This is the core of the framework. Run it until the Critic finds nothing blocking.

### The Critic Role

The Critic reads all documents and produces a numbered list of blocking issues only. Each issue must be:
- **Blocking:** If unaddressed, it will cause failure or significant rework
- **Specific:** Names the exact component, section, or assumption
- **Falsifiable:** Either the architecture handles this or it doesn't — no ambiguity
- **Cited:** References the exact document section it targets

The Critic does not suggest fixes. Does not praise. Does not list preferences. Finds holes.

### The Defender Role

The Defender responds to every issue with one of three verdicts:

- **VALID** — the issue is real. The documents must be updated. The fix is produced in the same session, not deferred.
- **INVALID** — the issue is already handled. The Defender cites exactly where.
- **TRADE-OFF** — the issue is real but accepted given the project's constraints. It is logged in `KNOWN_TRADE_OFFS.md`.

### The Loop Termination Condition

Continue if any VALID issues were found. Fixes introduce new surface area — the Critic must review again.

Stop when the Critic finds zero VALID issues. All remaining issues are INVALID (already handled) or TRADE-OFF (accepted and logged).

**Hard stop at 10 cycles.** If STABLE is not reached in 10 cycles, declare IMPASSE and list every unresolved VALID issue for human judgment.

---

## Step 4: The Session Log (`SESSION.md`)

Every critique cycle is logged. The log is append-only. It is never edited retroactively.

**Per entry:**
- Cycle number and date
- Issues raised (total)
- Verdicts: VALID count, INVALID count, TRADE-OFF count
- Documents changed
- Outstanding items

**Terminal entries:**
- `STABLE` — loop ended cleanly, all blocking issues resolved or logged
- `IMPASSE` — loop hit 10 cycles, unresolved issues require human judgment

---

## Step 5: The Autonomous Review Session

To run the full loop autonomously in a single Claude Code session, use a `REVIEW_SESSION.md` prompt that:

1. Instructs Claude to read all documents before starting
2. Defines Phase A (Critic) and Phase B (Defender) clearly
3. Instructs Claude to apply fixes immediately, not defer them
4. Defines the termination condition precisely
5. Prohibits pulling punches in Phase A because of Phase B
6. Prohibits dismissing issues in Phase B to reach STABLE early
7. Sets the hard stop at 10 cycles

The session produces updated documents, `KNOWN_TRADE_OFFS.md`, and a `SESSION.md` log. It does not require human input between cycles.

---

## Adapting This Framework to Other Domains

The framework is domain-agnostic. The six critique areas are universal but their specific questions must be calibrated to the project. Here is how the areas translate across domains:

| Standard Area | Software Project | Business/Product | Research Project | System Design |
|---|---|---|---|---|
| Core Assumptions | Technical assumptions about APIs, infrastructure, data | Market assumptions about user behavior, willingness to pay | Methodological assumptions about data, causality | Load assumptions, failure rate assumptions |
| Failure Modes | Component crashes, data loss, race conditions | Revenue model breaks, user churn, supply chain | Confounds, measurement error, sample bias | Cascade failures, bottlenecks, split-brain |
| Sequencing | Phase ordering, hidden dependencies | Go-to-market order, hiring sequence | Experiment ordering, data collection timing | Rollout order, migration sequencing |
| Automation Reliability | LLM behavior, background workers | Pricing algorithms, automated workflows | Statistical models, ML reliability | Auto-scaling, load balancers |
| Data/State Model | Schema gaps, type errors, missing fields | Metrics that don't measure what you think | Operationalization gaps, proxy variable problems | State machine completeness, event model gaps |
| Operational | Production failures, monitoring gaps | Ops processes, support load, runbooks | Reproducibility, data provenance | Observability, runbook completeness |

The questions change. The process does not.

---

## The Full File Set

A project running this framework produces exactly these files:

```
thesis.md                  — What and why
architecture.md            — How it works
implementation-plan.md     — What gets built in what order
CLAUDE.md                  — How to work within the project (agent instructions)
CRITIC.md                  — Calibrated critique prompt
DEFENDER.md                — Verdict and fix prompt
REVIEW_SESSION.md          — Autonomous loop orchestration prompt
KNOWN_TRADE_OFFS.md        — Accepted limitations (created during loop)
SESSION.md                 — Critique cycle audit log (created during loop)
```

Nine files. No more. No less. Each has a single purpose. None overlap.

---

## Quality Signals

**The framework is working if:**
- The Critic finds real issues in cycle 1 (if it finds nothing, the questions weren't calibrated well enough)
- The Defender marks at least one issue VALID per cycle (if everything is INVALID, the Defender is not being honest)
- The documents change between cycles (fixes are being applied, not just acknowledged)
- STABLE is reached in 3–6 cycles for a well-scoped project

**The framework is failing if:**
- The Critic produces vague or generic issues (calibration was skipped)
- The Defender marks everything INVALID with long justifications (defensiveness, not defense)
- Documents don't change between cycles (fixes are being deferred)
- The loop runs 10 cycles without STABLE (the scope is too large or the project has a fundamental problem that needs human judgment before the loop can close)

---

## Why This Works

The insight behind the framework is that critique and defense are most honest when separated. A person defending a decision while simultaneously generating objections to it will unconsciously suppress the strongest objections. A person only generating objections, knowing someone else will defend, will find the real holes.

The autonomous version simulates this separation by running the Critic role with explicit instructions to ignore the Defender phase, then running the Defender role with explicit instructions to be honest rather than efficient.

The RALPH loop — Research, Architect, Loop, Polish, Harden — is the sequence that makes the outputs trustworthy. Each step depends on the previous one being complete. You cannot architect before you have researched. You cannot polish before the loop closes. You cannot harden before polishing. The sequence is not arbitrary.

The framework does not guarantee a correct design. It guarantees that the design has been subjected to systematic, documented critique and that every surviving decision is either demonstrably sound or explicitly accepted as a known limitation. That is the strongest guarantee available before building anything.
