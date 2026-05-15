# odd-pipeline

Outcome-Driven Development (ODD) pipeline for Claude Code — orchestrates planning, implementation with real build feedback, and review through specialized agents and skills. Language-agnostic with per-project configuration.

## What is ODD?

ODD replaces TDD's closed loop ("agent writes test, agent implements to pass it, test passes → correct by definition") with an open loop anchored to ground truth outside the code under test.

**Goal → Criteria → Tests → Outcomes**

Every assertion must cite an external source (fixture file, reference implementation, published spec). Tests are hypotheses about outcomes, not specifications.

## Skills

| Skill | Stage | Description |
|-------|-------|-------------|
| `/init-project` | 0 | Settle repo constitution: domain language, architecture, tooling config. Run once per project. |
| `/define-outcomes` | 0.5 | Interactive planning via Socratic grilling. Produces PHASE_PLAN.md. |
| `/drive-outcomes <plan-path>` | 1+2 | Core implementation engine. Explore against real fixtures, produce forensic TASKS.md, implement in git branches with build feedback. |
| `/make-judgement <tasks-path>` | 2 | Cross-group validation against TASKS.md. Produces review.md + fix-tasks.md. |
| `/debug-outcomes` | 3 | Debug systems that pass acceptance tests but produce wrong output. |
| `/diagnose-tests` | — | Scan existing test suites for placebo patterns before adopting ODD. |
| `/file-issue` | — | File a bug report or feature request for odd-pipeline itself. |

## Agents

- **software-architect**: Architectural guidance and code review with first-principles thinking
- **implementation-executor**: Implements tasks in git branches with build-feedback loop
- **strict-code-reviewer**: Rigorous review against tasks, architecture, and ODD principles

## Quick Start

```bash
# Stage 0: Initialize your project
/odd-pipeline:init-project

# Stage 0.5: Define what the next phase should accomplish
/odd-pipeline:define-outcomes

# Stage 1+2: Drive the implementation
/odd-pipeline:drive-outcomes plans/phase-01/PHASE_PLAN.md

# Stage 2: Review what was built
/odd-pipeline:make-judgement plans/phase-01/TASKS.md
```

## Configuration

After running `/init-project`, your project's `CONTEXT.md` gains a **Tooling** section that all downstream skills read to determine language-specific build, test, and lint commands.
