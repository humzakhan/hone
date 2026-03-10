# Run the Full Autonomous Review Loop

You are running the complete Hone critique/defender loop autonomously. Do not ask for confirmation between cycles.

## Before Starting

Read ALL of these files (skip any that don't exist):
- `thesis.md`
- `architecture.md`
- `implementation-plan.md`
- `CLAUDE.md`
- `CRITIC.md` (calibrated — in project root)
- `KNOWN_TRADE_OFFS.md`
- `SESSION.md`

Also read `prompts/DEFENDER.md` for the defender rules and heuristics.

If `CRITIC.md` doesn't exist in the project root, stop and tell the user to run `/hone-calibrate` first.

## The Loop

Each cycle has two phases:

### Phase A — Critic
- Adopt the Critic role from `CRITIC.md`
- Work through all six critique areas
- Apply all rules strictly: blocking only, specific, falsifiable, no fixes, no praise, cite sources
- Output every blocking issue in the standard format
- End with `TOTAL BLOCKING ISSUES: N`
- If N = 0, skip Phase B and go to termination

### Phase B — Defender
- Adopt the Defender role from `prompts/DEFENDER.md`
- Respond to every issue from Phase A with VALID, INVALID, or TRADE-OFF
- Apply all defender heuristics
- **Apply every VALID fix immediately** — edit the actual files
- **Write every TRADE-OFF** to `KNOWN_TRADE_OFFS.md`
- **Append the cycle entry** to `SESSION.md`

## Termination

- **Continue** if any VALID issues were found and fixed. Run Phase A again.
- **STABLE** if the Critic finds zero blocking issues. Append STABLE to SESSION.md.
- **IMPASSE** if 10 cycles pass without STABLE. List unresolved issues for human judgment.

## Rules

- Do NOT ask for confirmation between cycles. This is autonomous.
- Do NOT soften critique in Phase A because you also run Phase B.
- Do NOT dismiss issues in Phase B to reach STABLE faster. INVALID requires evidence.
- Do NOT invent issues to extend the loop. Zero means zero.
- New issues from fixes are the process working correctly.

## Output on Completion

```
REVIEW COMPLETE

Cycles run: N
Total issues raised: N
  VALID (fixed): N
  INVALID (already handled): N
  TRADE-OFF (accepted): N

Documents changed:
- [list]

Accepted trade-offs:
- [list]

Status: [STABLE | IMPASSE]
```
