# odd-pipeline

**Outcome-Driven Development** for Claude Code — a language-agnostic pipeline that
anchors every implementation decision to external ground truth. Forked from the
[rust-development-pipeline](https://github.com/TonyWu20/rust-development-pipeline)
and generalized to any language with per-project tooling configuration.

## Why ODD?

In AI-assisted development, TDD creates a **closed loop**: the agent writes a test
based on its understanding, implements to pass it, the test passes, and the
implementation is certified as correct — even when it's wrong. The problem: reality
never entered the system.

ODD breaks the loop by requiring every assertion to be anchored to something
**outside the code under test** — a fixture file, a reference implementation output,
or a published specification.

```
Goal → Criteria → Tests → Outcomes
```

| ODD Step | What Changes |
|----------|-------------|
| Define criteria | Expected values must cite a source, not be invented by the agent |
| Explore | Write snippets against real data **before** committing to criteria |
| Implement | Build to satisfy criteria, not abstract guidance |
| Verify | Run against real fixtures, measure outcomes against criteria |

### The Placebo Test Problem

These patterns look like real tests but provide zero protection:

| Pattern | Why It Fails |
|---------|-------------|
| `assert!(x.is_finite())` | Passes for any real number — only fails on NaN |
| `parse(write(x)) == x` | Symmetric bugs survive round-trip |
| `residual < 10.0` (no source) | Bound chosen to pass, not to discriminate |
| Synthetic data matching parser assumptions | Can never fail on format bugs |

ODD flags every one of them. See [`odd-pattern.md`](skills/drive-outcomes/references/odd-pattern.md)
for the full taxonomy.

## Pipeline Stages

```
Stage 0:  /init-project          → CONTEXT.md + ADRs (repo constitution)
Stage 0.5 /define-outcomes       → PHASE_PLAN.md (goal definition)
Stage 1+2 /drive-outcomes        → Session A: forensic TASKS.md
                                    Session B: implementation on branches
Stage 2:  /make-judgement         → review.md + fix-tasks.md
Stage 3:  /debug-outcomes         → RESOLUTION.md (debug wrong output)
Aux:      /diagnose-tests         → test-diagnostics.md (placebo audit)
Aux:      /file-issue             → GitHub issue (pipeline bug report)
```

## Skills

### `/init-project` — Stage 0
Settle the repo constitution: domain language, architecture, dependency choices,
coding patterns, **tooling configuration**. Run once per project before any other
stage. Produces `CONTEXT.md` (domain glossary + Tooling section) and `docs/adr/`
(architecture decision records).

### `/define-outcomes` — Stage 0.5
Interactive Socratic grilling via first-principle thinking. Questions goals,
scope, assumptions before any code is written. Produces `PHASE_PLAN.md`.

### `/drive-outcomes <plan-path>` — Stage 1+2
The core engine. **Session A**: grill the user on goals and fixture files, write
exploratory snippets against real data, produce a forensic `TASKS.md` with
anchored success criteria. **Checkpoint pause** for user review. **Session B**:
implement tasks on git branches with real build feedback, auto-review for placebo
patterns before every commit.

### `/make-judgement <tasks-path>` — Stage 2 (Review)
Cross-group validation: runtime outcome verification (run tests against declared
fixtures), per-group diff review via `strict-code-reviewer`, strategic review
via `software-architect`. Produces `review.md`, `fix-tasks.md`, `deferred.md`.

### `/debug-outcomes "<symptom>"` — Stage 3
For systems that pass acceptance tests but produce wrong output. Ten-step process:
classify prior claims (EXTERNAL/DERIVED/HYPOTHESIZED), establish anchor criteria,
enumerate divergence surface, verify diagnostics via cross-path self-test, apply
upstream audit gate, loose-then-tighten cycle, implement fix, capture resolution.

### `/diagnose-tests`
Static scan of existing test suites for placebo patterns. Detects vacuous
assertions, circular round-trip, unbounded thresholds, synthetic-only data, and
unused fixture files. Produces a migration report — does not modify files.

### `/file-issue`
Gathers context and files a structured issue on `TonyWu20/odd-pipeline` via
`gh issue create`. User reviews before submission.

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **software-architect** | opus | Architectural guidance, code review, first-principles analysis |
| **implementation-executor** | haiku | Implements tasks on branches with build-feedback loop |
| **strict-code-reviewer** | sonnet | Rigorous verification against tasks, architecture, and ODD principles |

## Configuration: Language-Agnostic by Design

The pipeline is **language-agnostic**. All language-specific details live in the
project's `CONTEXT.md` under a `## Tooling` section produced by `/init-project`:

```markdown
## Tooling

**Language:** rust
**Build command:** cargo check --workspace 2>&1
**Test command:** cargo test --workspace 2>&1
**Lint command:** cargo clippy --workspace -- -D warnings 2>&1
**File extensions:** .rs
**Test file patterns:** tests/**/*.rs src/**/*.rs
**Test filter flag:** -p <package> <test_name>
**Package manager:** cargo
**Package boundaries:** Workspace crates with Cargo.toml at crate roots
```

The same pipeline works for Python, TypeScript, Go, or any language — just
change the Tooling section:

```markdown
**Language:** python
**Build command:** python -m compileall . 2>&1
**Test command:** pytest 2>&1
**Lint command:** ruff check . 2>&1
**File extensions:** .py
**Test file patterns:** tests/**/*.py src/**/*.py
**Test filter flag:** -k <test_name>
**Package manager:** pip
**Package boundaries:** src/ and tests/ directories
```

Downstream skills (`/drive-outcomes`, `/make-judgement`, `/debug-outcomes`)
read CONTEXT.md and dispatch on these configured commands.

## Agent Configuration

The pipeline supports pluggable agents for each role in the ODD cycle.
This lets you swap in domain-specific agents while keeping the pipeline
skeleton unchanged.

### Canonical Roles

| Role | Default agent | Used by |
|------|---------------|---------|
| `executor` | `odd-pipeline:implementation-executor` | `/drive-outcomes` (task implementation) |
| `reviewer` | `odd-pipeline:strict-code-reviewer` | `/make-judgement` (per-group diff validation) |
| `architect` | `odd-pipeline:software-architect` | `/make-judgement`, `/define-outcomes` (strategic review) |
| `griller` | `general-purpose` | `/init-project`, `/define-outcomes`, `/file-issue` (interviewing) |

### Project-Level Config: AGENT_CONFIG.md

Create `AGENT_CONFIG.md` in the project root to override agents for all
pipeline invocations in that project:

```markdown
# Agent Configuration

**executor:** odd-pipeline:implementation-executor
**reviewer:** odd-pipeline:strict-code-reviewer
**architect:** odd-pipeline:software-architect
**griller:** general-purpose
```

This file is optional — when absent, the shipped defaults are used.

### Per-Invocation Overrides

Pass `--agent-{role}=<agent-name>` flags to individual skill invocations.
CLI overrides take priority over `AGENT_CONFIG.md` and defaults:

```
/odd-pipeline:drive-outcomes plan.md --agent-executor=my-org:py-executor
/odd-pipeline:make-judgement tasks.md --agent-reviewer=my-org:reviewer
/odd-pipeline:define-outcomes --agent-griller=my-org:interviewer
```

### Resolution Order

```
CLI args (--agent-{role}=<name>) > AGENT_CONFIG.md > shipped defaults
```

### Creating Custom Agents

Agents are markdown files in the `agents/` directory with frontmatter
(name, description, model). Create a new `.md` file following the format
of the existing agents, then reference it by its namespaced name
(e.g., `my-org:my-executor`) in `AGENT_CONFIG.md` or via CLI flags.

The `/init-project` skill offers to generate `AGENT_CONFIG.md` during
Stage 0 project setup if you want to configure custom agents upfront.

## Quick Start

```bash
# Stage 0: Initialize your project
# (settles domain language, architecture, tooling config)
/odd-pipeline:init-project

# Stage 0.5: Define what the next phase should accomplish
/odd-pipeline:define-outcomes

# Stage 1+2: Drive implementation with ground-truth anchoring
/odd-pipeline:drive-outcomes plans/phase-01/PHASE_PLAN.md

# Stage 2: Review what was built
/odd-pipeline:make-judgement plans/phase-01/TASKS.md
```

## Workflow Example

1. **`/init-project`** — You tell the pipeline about your project's domain,
   architecture, and what build/test/lint commands to use. It writes `CONTEXT.md`
   and optional ADRs.

2. **`/define-outcomes`** — You discuss what the next phase should achieve.
   The pipeline questions assumptions, suggests scope boundaries, produces
   `PHASE_PLAN.md`.

3. **`/drive-outcomes phase-01/PHASE_PLAN.md`** — The pipeline grills you on
   what fixture files exist and what "winning" looks like. It writes exploratory
   snippets against real data, adjusts criteria when reality surprises it, and
   produces a forensic `TASKS.md`. You review and approve. It then implements
   each task on a git branch with real build feedback.

4. **`/make-judgement phase-01/TASKS.md`** — The pipeline runs acceptance tests
   against declared fixtures, reviews the diff per task-group, and reports what
   passed, what needs fixing, and what to defer.

## Key Concepts

- **Fixture Anchoring**: Every test assertion must cite an external source
- **Placebo Taxonomy**: Four categories of worthless tests the pipeline detects
- **Claim Classification**: EXTERNAL / DERIVED / HYPOTHESIZED — only EXTERNAL is
  admissible as a success criterion
- **Discriminator Values**: Thresholds placed so correct/incorrect differ by ≥2×
- **Upstream Audit Rule**: If the algorithm is correct, audit parsers and inputs
- **Diagnostic Self-Verification**: Diagnostic code self-tests via two independent
  paths before its output is trusted

## Branch Strategy

Implementation uses git branches (not worktrees) to isolate task groups:

```bash
git checkout -b impl/<phase-slug>/<group-id>
# ... implement, commit per task ...
git checkout main
git merge --ff-only impl/<phase-slug>/<group-id>
git branch -d impl/<phase-slug>/<group-id>
```

## Differences from rust-development-pipeline

| Aspect | rust-development-pipeline | odd-pipeline |
|--------|--------------------------|--------------|
| Language | Rust only | Any language |
| Build commands | Hardcoded `cargo check/test/clippy` | Read from CONTEXT.md Tooling section |
| Isolation | Git worktrees | Git branches |
| Metrics | Python scripts + hooks | None (lightweight) |
| MCP tools | Used for cargo/git | Dropped — direct CLI |
| Agents | Rust-specific | Generalized, language-agnostic |
| Configuration | Implicitly Rust | Explicit per-project |

## License

MIT
