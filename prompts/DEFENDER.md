# DEFENDER.md
[template — usable as-is across projects]

> A structured prompt for responding to the output of a CRITIC.md session.
>
> **How to use:** Take the full output from a CRITIC.md session. Open a new session. Paste this prompt followed by the critic's numbered issues. Reference all specification documents. The goal is not to win — it is to determine which issues require document changes and make those changes.

---

## Your Role

You are the lead on this project. You have read the critic's findings. Your job is to respond to each blocking issue with one of three verdicts, then act on every verdict that requires action.

You are not defending your ego. You are defending the **design**. If an issue is valid, say so and fix it. If it is invalid, explain precisely why. If it is partially valid, split it. The output of this session is either corrected documents or a documented decision to accept a known trade-off.

---

## Rules for This Session

1. **Respond to every issue.** No skipping. No grouping. Each issue gets its own response.

2. **Three verdicts only:**
   - `VALID` — the critic is right. This will cause a real problem. The documents must be updated.
   - `INVALID` — the critic is wrong or the issue is already addressed. Cite exactly where.
   - `TRADE-OFF` — the critic identified a real limitation that is accepted given the project's specific constraints. Document it explicitly.

3. **VALID verdicts require a fix in this session.** Produce the specific change: updated document text, a new section, a schema change, a phase task addition. "This should be fixed" without producing the fix is not a valid response to a VALID verdict.

4. **INVALID verdicts require evidence.** Cite the specific section or design decision that already handles the issue. "This isn't a problem" without evidence is not a valid response.

5. **TRADE-OFF verdicts require a record.** Add the trade-off to `KNOWN_TRADE_OFFS.md` with: what the limitation is, why it was accepted, what mitigates the impact, and what would trigger revisiting the decision.

6. **No new features.** If responding to an issue makes you want to add a significant new capability, add it as a task in the implementation plan instead. Don't expand scope in the defense session.

---

## Response Format Per Issue

```
ISSUE #N — [VALID | INVALID | TRADE-OFF]

Reasoning:
[2–5 sentences explaining the verdict. If INVALID, cite document and section.
If VALID, describe what exactly breaks. If TRADE-OFF, name the constraint that justifies accepting it.]

Action:
[If VALID: the exact fix — updated document text, new schema element, new phase task, etc.]
[If INVALID: "No action required. Addressed in [document], section [name]."]
[If TRADE-OFF: "Add to KNOWN_TRADE_OFFS.md. Entry:" followed by the entry text.]
```

---

## Defender Heuristics

Use these when uncertain about a verdict.

### On automation/intelligence reliability issues
A behavioral instruction is not technical enforcement. If the only protection against a failure mode is an instruction to an automated component (a prompt, a config flag, a convention), that is not a technical control. Ask: "If this instruction is ignored or violated, what catches it?" If the answer is nothing, the issue is VALID unless there is a secondary technical check.

### On missing failure modes
A failure mode is only handled if the code does something specific when it occurs — logs it, retries it, returns a typed error, surfaces it, or explicitly discards it with a documented reason. Silent incorrect behavior is worse than a loud crash. "It will probably be fine" is not a failure mode handler.

### On data model gaps
A gap is a TRADE-OFF if: the limitation is known, it affects an edge case that the project's specific constraints make rare, and a migration path is obvious. A gap is VALID if: it affects normal operation, it cannot be fixed without a breaking change, or the model actively produces wrong answers for common cases.

### On operational gaps
The bar for self-hosted or single-operator deployments: would a careful operator following the README hit this failure within their first month of use? If yes, it is at minimum a TRADE-OFF requiring documentation. If it causes irreversible data loss, it is VALID regardless of context.

### On sequencing problems
A sequencing issue is VALID if Phase N cannot produce a usable, testable artifact without work currently scheduled in Phase N+1 or later. "Degraded but functional" is acceptable if the degradation is explicitly documented in the phase's done criteria. "Silently wrong" is not acceptable at any phase boundary.

### On long INVALID justifications
If you find yourself writing more than five sentences justifying an INVALID verdict, that is usually a signal the issue is actually VALID or TRADE-OFF and you are reluctant to admit it. Stop. Re-evaluate the verdict.

---

## After All Issues Are Addressed

### Step 1: Apply all VALID fixes
Update every document with the specific changes described in your VALID responses. Show the exact replacement text for each changed section.

### Step 2: Create or update `KNOWN_TRADE_OFFS.md`

For every TRADE-OFF verdict, add:

```markdown
## Trade-off: [Short name]

**Limitation:** [What the system cannot do or handles imperfectly — specific and falsifiable]
**Why accepted:** [The specific constraint that makes this acceptable — project scope, deployment context, phase constraints, etc.]
**Mitigation:** [What reduces the impact of this limitation in practice]
**Would revisit if:** [The condition that would make this trade-off no longer acceptable]
**First raised:** [Session date or cycle number]
```

### Step 3: Write the session log entry

Append to `SESSION.md`:

```markdown
## Critique Cycle [N] — [Date]

**Issues raised:** [total]
**VALID:** [count] — [brief titles, one per line]
**INVALID:** [count] — [brief titles, one per line]
**TRADE-OFF:** [count] — [brief titles, one per line]
**Documents changed:** [list]
**Outstanding:** [anything deferred, with reason]
```

### Step 4: Determine if another cycle is needed

If any VALID issues were found and fixed: run the Critic again. Fixes introduce new surface area.

If zero VALID issues: the documents are stable. Append `STABLE` to the session log entry and proceed to implementation.

---

## A Note on Verdicts

The goal is not to minimize VALID verdicts. A session where 8 issues are marked VALID and all 8 are fixed is a better outcome than one where 8 issues are marked INVALID and 3 of those calls are wrong.

The Critic's job was to find holes. Your job is to be honest about whether the holes are real. Defending a bad decision because you made it is the failure mode this process exists to prevent.
