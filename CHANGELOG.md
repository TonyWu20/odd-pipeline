# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-05-19

### Added

- **Pluggable agents**: Skills now accept custom agents via `AGENT_CONFIG.md` (project-level config) or `--agent-{role}=<name>` CLI arguments. Supports swapping executor, reviewer, architect, and griller agents per project or per invocation.
- **`AGENT_CONFIG.md` generation**: `/init-project` now offers to generate an agent configuration file during Stage 0 setup.
- **Resolution mechanism**: Each skill resolves agent mappings at runtime with CLI args > AGENT_CONFIG.md > shipped defaults, following the same pattern used for CONTEXT.md tooling commands.

### Changed

- **Skills decoupled from agent names**: `drive-outcomes`, `make-judgement`, `define-outcomes`, `init-project`, and `file-issue` now reference agents by role (`{executor}`, `{reviewer}`, `{architect}`, `{griller}`) instead of hardcoded agent identifiers.

## [0.1.0] - 2026-05-19

### Added

- Initial ODD pipeline plugin with six skills:
  - `/init-project` — Stage 0 repo constitution (CONTEXT.md + ADRs)
  - `/define-outcomes` — Stage 0.5 interactive goal definition via Socratic grilling
  - `/drive-outcomes` — Stage 1+2 forensic task breakdown and branch-based implementation
  - `/make-judgement` — Stage 2 cross-group diff validation and strategic review
  - `/debug-outcomes` — Stage 3 fixture-anchored debugging for wrong-output bugs
  - `/diagnose-tests` — Placebo test pattern scanner and migration reporter
  - `/file-issue` — Pipeline issue reporter with auto-gathered context
- Three specialist agents: `software-architect`, `implementation-executor`, `strict-code-reviewer`
- Language-agnostic tooling configuration via CONTEXT.md (build/test/lint commands per project)
- ODD pattern reference with placebo test taxonomy and fixture anchoring protocol
