# REVIEW_SESSION.md
[template — usable across projects]

> Paste this into a single Claude Code session to run the full autonomous critique/defender loop.
> Do not interrupt. Do not provide additional input.
> The session runs until STABLE or IMPASSE.

---

## Before Starting

Read the following files in full before beginning:
- `thesis.md`
- `architecture.md`
- `implementation-plan.md`
- `CLAUDE.md` (or equivalent agent instructions document)
- `CRITIC.md` (calibrated for this project)
- `DEFENDER.md`
- `KNOWN_TRADE_OFFS.md` (if it exists)
- `SESSION.md` (if it exists — read all prior cycles)

Do not begin until all available files are read.

---

## The Loop

Run cycles until the termination condition is met. Each cycle has two phases.

---

### Phase A — Critic

Adopt the Critic role as defined in `CRITIC.md`.

Work through all critique areas in order. Apply every rule from `CRITIC.md` strictly:
- Blocking issues only
- Specific and falsifiable
- No alternatives
- No praise
- Cite document and section for every issue

Output every blocking issue in the format defined in `CRITIC.md`.

End Phase A with: `TOTAL BLOCKING ISSUES: N`

If N is 0: skip Phase B. Go directly to the termination check.

---

### Phase B — Defender

Adopt the Defender role as defined in `DEFENDER.md`.

Respond to every issue from Phase A. No skipping. No grouping. For each:
- Verdict: VALID, INVALID, or TRADE-OFF
- Reasoning (evidence-based, specific)
- Action (the actual fix, a citation, or a KNOWN_TRADE_OFFS.md entry)

Apply every Defender heuristic from `DEFENDER.md`:
- Behavioral instructions are not technical controls
- Silent failures are worse than loud crashes
- Long INVALID justifications usually mean VALID

**Apply every VALID fix immediately.** Write the exact updated text for every changed section. Do not say "this should be updated" — update it.

**Write every TRADE-OFF to `KNOWN_TRADE_OFFS.md`** using the format in `DEFENDER.md`.

**Write the cycle entry to `SESSION.md`** using the format in `DEFENDER.md`.

---

## Termination Condition

**Continue** if any VALID issues were found and fixed. Fixes introduce new surface area. Run Phase A again against updated documents.

**Stop** if the Critic finds zero VALID issues. All remaining issues are INVALID or TRADE-OFF.

When stopping, append to `SESSION.md`:

```
## STABLE
Reached after cycle [N].
All blocking issues resolved or logged as accepted trade-offs.
Documents ready for implementation.
```

Then output:

```
REVIEW COMPLETE

Cycles run: N
Total issues raised across all cycles: N
  VALID (fixed): N
  INVALID (already handled): N
  TRADE-OFF (accepted and logged): N

Documents changed:
- [list every modified file]

Accepted trade-offs:
- [one line per entry in KNOWN_TRADE_OFFS.md]

Status: STABLE — ready for implementation.
```

---

## Hard Stop

If STABLE is not reached after 10 cycles, stop and append to `SESSION.md`:

```
## IMPASSE
Loop ran 10 cycles without reaching STABLE.
Remaining open issues require human judgment before implementation begins.

Open issues:
[list every issue marked VALID but not fully resolved, with the cycle it first appeared]
```

Then output the same summary format with `Status: IMPASSE` instead of `STABLE`.

---

## Rules for the Autonomous Loop

**Do not ask for confirmation between cycles.** Run A, run B, evaluate, continue or stop. Autonomous.

**Do not pull punches in Phase A because you also run Phase B.** The Critic runs in isolation. If you find yourself softening critique because you anticipate defending it, you are doing it wrong. The Critic must find every real hole without regard for how uncomfortable it is to fix them.

**Do not dismiss issues in Phase B to reach STABLE faster.** INVALID requires evidence. TRADE-OFF requires a logged entry. The loop ends when issues are genuinely resolved, not when they are acknowledged and set aside.

**Do not invent issues to extend the loop.** The Critic lists blocking issues only. Zero blocking issues means zero blocking issues. The loop ends.

**New blocking issues found in cycle N+1 that resulted from fixes in cycle N are the process working correctly.** Log them, fix them, continue.

---

## Begin

Start now. Run Phase A of Cycle 1.
