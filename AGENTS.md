# AGENTS.md

Guidance for AI coding agents working in **sigi**.

## Project overview

A pure symbolic stack language with a C++20 compiler frontend that emits C source.


- Language: C++
- Default branch: main

## Working rules

- Inspect the README, manifests, CI workflows, and nearby code before editing.
- Preserve existing architecture, naming, formatting, and error-handling conventions.
- Use project scripts for validation; never claim checks you did not run.
- Build incrementally: keep the build directory and its caches so only what changed is rebuilt. A failed step never restarts the whole build from scratch: fix that step and resume.
- Keep changes scoped and update tests or documentation when behavior changes.
- Use feature branches and pull requests.
- Treat generated files, credentials, deployment configuration, and release metadata as sensitive.

## Recent history

Document exponent-form floating-point literals; Remove unsupported generated-C CLI flag from smoke test; Document exponent-form numeric literal support; Test exponent-form floats and checked character conversion; Recognize exponent-only decimal literals as floating-point numbers; Document checked runtime conversions in README; Pass the expected status to generated-C smoke test; Verify character output uses checked conversion helper

<!-- allowed-agents -->
## Allowed agents

Only **Claude** (Anthropic) and **Mistral** (Mistral AI) may be used as coding agents in this repository. This rule supersedes any earlier agent-attribution guidance in this file. This limit keeps the repository's contributor list clean: every agent credited in a commit trailer appears as a contributor. It governs commit metadata only, so outside contributors may use any tool, as long as their commits credit only the agents listed here.

- Agent-assisted commits must credit only one of those agents:
  - `Co-Authored-By: Claude <noreply@anthropic.com>`
  - `Co-Authored-By: Mistral Vibe <vibe@mistral.ai>`
- Allowed agent footers are `🤖 Generated with [Claude Code](https://claude.com/claude-code)` and `🤖 Generated with [Mistral Vibe](https://mistral.ai)`.
- Do not add `Co-Authored-By:` trailers, `Generated with` footers, author names, or committer identities for any other agent or AI tool.
- Do not credit another agent in commit metadata.
