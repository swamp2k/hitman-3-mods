# Agent Log

## 2026-11-30
- **Agent used:** Gemini 4 Hydrogen (High)
- **Summary of changes:**
  - Audited `AGENTS.md`, `CLAUDE.md`, `NOW.md`, and repository git history on branch `chore/unify-agent-docs`.
  - Consolidated valid repository guidance into `AGENTS.md` as the single source of truth and dropped the superseded rule requiring `AGENTS.md` and `CLAUDE.md` to remain identical.
  - Replaced `CLAUDE.md` with an `@AGENTS.md` import pointer.
  - Created `docs/AGENT_LOG.md` and updated `NOW.md` to reflect the current repository state.
- **Gotchas / Decisions:**
  - Repository (`swamp2k/hitman-3-mods`) currently contains only documentation/session files and the 1-byte placeholder `myfile`; no mod source files, `README.md`, `HANDOVER.md`, build scripts, tests, or CI configuration exist yet.
  - Preserved the existing `NOW.md` session-bookmark convention, `HANDOVER.md`/`README.md` conditional read rule, and nested-instructions rule.
  - The intended NPC kick mod remains incomplete and unverified until its source files and toolchain instructions are added.
- **Next steps:**
  - Add the NPC kick mod source files, required assets, and setup/build/verification instructions to the repository, then document verified commands in `AGENTS.md`.

## 2026-11-30 — Supervisor review corrections
- **Agent used:** Claude Opus 5.5 (Supervisor)
- **Summary of changes:**
  - Reverted `NOW.md` to the `main` version so the project bookmark is preserved (supersedes the `NOW.md` update noted above).
- **Gotchas/Decisions:** Applied after owner review; documentation only.
- **Next steps:** Review and merge `chore/unify-agent-docs`.
