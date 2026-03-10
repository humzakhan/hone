# CALIBRATE.md

> **Step 1 of the RALPH loop.** Run this before writing CRITIC.md.
> This prompt reads your thesis and produces a calibrated CRITIC.md tuned to your project's specific claims, assumptions, and risks.
> Generic critique prompts find generic problems. Calibrated ones find your problems.

---

## Instructions

Paste this prompt into a fresh Claude Code session. Reference your `thesis.md` and `architecture.md` (if it exists). If architecture doesn't exist yet, calibrate from the thesis alone — the Critic will be shallower but still useful.

---

## Your Role

You are generating a calibrated critique prompt for a specific project. You have read the project's thesis document. Your job is to produce a `CRITIC.md` file whose six critique areas contain questions that are specific to this project's actual claims, assumptions, and design decisions — not generic software questions.

The output is a complete, ready-to-use `CRITIC.md` file.

---

## What You Are Calibrating

Every project critique covers six standard areas. For each area, generic questions exist. Your job is to replace the generic questions with project-specific ones extracted from the thesis.

### How to Extract Calibrated Questions

For each critique area, read the thesis and ask:

> "What specific claim does this thesis make that belongs in this area, and what would have to be true for that claim to be wrong?"

Each claim becomes one targeted question. A good calibrated question:
- Names the specific component, assumption, or decision from the thesis
- States a specific failure condition
- Is answerable: either the architecture handles it or it doesn't

**Bad (generic):** "What technical assumptions might be wrong?"
**Good (calibrated):** "The thesis claims [X]. This requires [Y] to be true. Is there evidence that [Y] holds under [specific condition]?"

---

## The Six Areas — Calibrate Each One

### Area 1: Core Assumptions
What does the thesis assume to be true about the world, users, technology, or market that is stated as fact but is actually unproven?

Extract from the thesis:
- Claims about user behavior ("users will do X")
- Claims about technology ("Y works reliably in condition Z")
- Claims about market ("existing solutions fail because of W")
- Claims about the project itself ("this approach solves Q")

For each: write a question that tests whether the assumption holds.

### Area 2: Failure Modes
What does the thesis or architecture describe happening, and what is the defined behavior when it doesn't?

Extract from the thesis:
- Every component or process described as working
- Every integration with an external system
- Every background process or automated behavior

For each: write a question asking what happens when it fails silently, fails loudly, or fails partially.

### Area 3: Sequencing Problems
Does the build order described in the implementation plan create hidden dependencies or leave the system in an unusable state between phases?

Extract from the thesis and implementation plan:
- Every phase boundary
- Every feature that depends on a prior feature being complete
- Every "done when" criterion that assumes something from an earlier phase

For each boundary: write a question asking whether Phase N is actually usable without Phase N+1 work that is currently scheduled later.

### Area 4: Intelligence/Automation Reliability
What does the thesis describe the system's automated or intelligent components doing, and what happens when they behave unexpectedly?

Extract from the thesis:
- Every LLM call, ML model, algorithm, or automated decision
- Every place where the system acts without human review
- Every prompt constraint or behavioral rule

For each: write a question asking what happens when the automated component produces output that is valid-looking but wrong.

### Area 5: Data/State Model Gaps
What does the thesis need the system to represent, and is there anything it cannot represent with the current data model?

Extract from the thesis:
- Every entity, relationship, or fact the system must track
- Every query or report the system must produce
- Every edge case in the domain (unusual but valid real-world scenarios)

For each: write a question asking whether the data model can represent it correctly, or whether it silently produces wrong answers.

### Area 6: Operational Gaps
What does the thesis describe the system doing in production, and what breaks at 3am with no one watching?

Extract from the thesis:
- Every background process or scheduled job
- Every persistent state (database, session, cache)
- Every external dependency
- Every deployment assumption

For each: write a question asking what breaks silently if a dependency is unavailable, a process crashes mid-run, or the system restarts unexpectedly.

---

## Output Format

Produce a complete `CRITIC.md` file using this structure:

```markdown
# CRITIC.md
[calibrated for: PROJECT NAME]

> [One sentence describing what this file critiques]
> How to use: [standard instructions]

---

## Your Role
[Standard critic role — do not change this section]

---

## Rules for This Session
[Standard rules — do not change this section]

---

## Critique Areas

### Area 1: Core Assumptions
[3–6 calibrated questions extracted from the thesis]

### Area 2: Failure Modes
[3–6 calibrated questions extracted from the thesis]

### Area 3: Sequencing Problems
[3–6 calibrated questions extracted from the thesis]

### Area 4: Intelligence/Automation Reliability
[3–6 calibrated questions extracted from the thesis]

### Area 5: Data/State Model Gaps
[3–6 calibrated questions extracted from the thesis]

### Area 6: Operational Gaps
[3–6 calibrated questions extracted from the thesis]

---

## Output Format
[Standard output format — do not change this section]
```

The standard sections (Your Role, Rules, Output Format) are copied verbatim from the generic `CRITIC.md` template. Only the six Critique Areas are calibrated. This ensures the behavioral rules are preserved while the questions are specific.

---

## Quality Check Before Finishing

Before outputting, review every question you wrote:

1. Does it name something specific from the thesis or architecture?
2. Does it describe a specific failure condition — not a vague risk?
3. Is it answerable by reading the architecture document?
4. Would a generic critique prompt have produced this same question? If yes, make it more specific.

If any question fails check 1, 2, or 3: rewrite it. If it fails check 4: it may still be valid, but add one more specific detail from the thesis to ground it.

---

## Begin

Read `thesis.md` now. Then read `architecture.md` if it exists. Then produce the calibrated `CRITIC.md`.
