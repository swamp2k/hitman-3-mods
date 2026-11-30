# Repository Instructions

`AGENTS.md` is the single source of truth for agent and repository instructions in `hitman-3-mods`.

## Current Repository State

- **Tracked files:** `AGENTS.md`, `CLAUDE.md`, `NOW.md`, `docs/AGENT_LOG.md`, and placeholder `myfile`.
- **Missing / unverified:** No mod source code, `README.md`, `HANDOVER.md`, package manifests, build/deploy scripts, tests, CI workflows, or nested instruction files are currently present in the repository.
- **Commands:** No verified build, lint, test, or deploy commands exist yet. Do not invent or assume toolchain commands until mod source files and setup instructions are added.

## Instruction Files

- Keep all repository-wide agent guidance in `AGENTS.md`.
- `CLAUDE.md` must contain only the `@AGENTS.md` import notice and must not hold separate project-specific rules.
- Leave nested instruction files (if added in the future) unchanged unless the user explicitly authorizes changes to them.

## Session Workflow & Handoff

- **Session start:** Read root `NOW.md` and `docs/AGENT_LOG.md` (when present) at the start of every session. Also read `HANDOVER.md` and `README.md` when present, along with any applicable instructions, before making changes.
- **Session bookmark (`NOW.md`):** Keep `NOW.md` current as work progresses and update it before ending every session, preserving relevant content. Use the fields `Doing`, `State`, `Next step`, `Blocked by`, and `Updated (YYYY-MM-DD)`. Base entries on verified findings and explicitly mark uncertainty.
- **Agent log (`docs/AGENT_LOG.md`):** Before finishing a task or handing off work, append a concise entry (`Date`, `Agent used`, `Summary of changes`, `Gotchas/Decisions`, `Next steps`) and update `AGENTS.md` if project structure or verified commands change.
