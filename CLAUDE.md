## Pipeline Stages

0. `/odd-pipeline:init-project` — Stage 0. Settle repo constitution and tooling config. Produces CONTEXT.md + ADRs.
0.5 `/odd-pipeline:define-outcomes` — Interactive planning via Socratic grilling. Produces PHASE_PLAN.md.
1. `/odd-pipeline:drive-outcomes <plan-path>` — Stage 1+2. Session A: forensic TASKS.md. Session B: implementation in git branches with build feedback.
2. `/odd-pipeline:make-judgement <tasks-path>` — Cross-group validation against TASKS.md.
3. `/odd-pipeline:debug-outcomes` — Debug systems that pass acceptance tests but produce wrong output.

Key design principles:
- **Build system as oracle**: build commands catch wiring issues, not static plan constraints
- **Git as oracle**: agents use git directly, not through wrapper scripts
- **Markdown over JSON**: no schema validation, no splitter scripts
- **Review before commit**: each task auto-reviewed before committing, clean history
- **ODD over TDD**: every test assertion anchored to ground truth external to the code under test
