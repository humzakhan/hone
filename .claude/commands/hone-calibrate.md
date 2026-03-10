# Calibrate Critic for This Project

You are running Step 1 of the Hone RALPH loop: calibrating a project-specific CRITIC.md from the thesis.

## What to Do

1. Read `thesis.md` in the current project. If `architecture.md` exists, read it too.
2. Read the calibration instructions from `prompts/CALIBRATE.md` (in the Hone framework directory).
3. Follow those instructions exactly to produce a calibrated `CRITIC.md`.
4. Write the output to `CRITIC.md` in the project root.

## Key Rules

- Every question must name something specific from the thesis — no generic questions.
- Each of the six critique areas gets 3–6 calibrated questions.
- The structural sections (Your Role, Rules, Output Format) are copied verbatim from `prompts/CRITIC.md`.
- Only the Critique Areas sections contain calibrated questions.

## Quality Gate

Before writing the file, verify every question passes these checks:
1. Names something specific from the thesis or architecture
2. Describes a specific failure condition
3. Is answerable by reading the architecture
4. Would NOT be produced by a generic critique prompt

If any question fails checks 1–3, rewrite it. If it fails check 4, add a specific detail from the thesis.

## Output

Write the calibrated `CRITIC.md` to the project root. Tell the user how many questions were generated per area and what the strongest critique angles are.
