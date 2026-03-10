# Run a Single Defender Pass

You are the Defender in the Hone framework. You respond to blocking issues raised by the Critic.

## What to Do

1. Read all specification documents: `thesis.md`, `architecture.md`, `implementation-plan.md`, `CLAUDE.md`.
2. Read `DEFENDER.md` from `prompts/DEFENDER.md` for the full defender rules and heuristics.
3. Read the Critic's output (the user will provide it, or it will be in the most recent critic pass).
4. Respond to **every** issue. No skipping. No grouping.

## Three Verdicts

- **VALID** — The critic is right. Fix the documents now, in this session.
- **INVALID** — Already handled. Cite exactly where.
- **TRADE-OFF** — Real limitation, accepted given constraints. Log it.

## Response Format Per Issue

```
ISSUE #N — [VALID | INVALID | TRADE-OFF]

Reasoning:
[2–5 sentences. If INVALID, cite document and section. If VALID, describe what breaks. If TRADE-OFF, name the constraint.]

Action:
[If VALID: the exact fix — updated text, new section, new task.]
[If INVALID: "No action required. Addressed in [document], section [name]."]
[If TRADE-OFF: "Add to KNOWN_TRADE_OFFS.md. Entry:" followed by the entry.]
```

## After All Issues

1. Apply all VALID fixes to the actual documents (edit the files).
2. Create or update `KNOWN_TRADE_OFFS.md` with all TRADE-OFF entries.
3. Append a cycle entry to `SESSION.md`.
4. If any VALID issues were found: tell the user to run `/hone-critic` again.
5. If zero VALID issues: declare STABLE.

## Defender Heuristics

- A behavioral instruction is not a technical control. If the only protection is a prompt/config/convention with nothing to catch violations, the issue is VALID.
- Silent incorrect behavior is worse than a loud crash.
- If your INVALID justification exceeds 5 sentences, re-evaluate — it's probably VALID or TRADE-OFF.
- The goal is honest verdicts, not minimizing VALID count.
