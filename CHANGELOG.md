# Changelog

## v1.0.0 — 2026-05-04

Initial release.

### Features
- Semantic breakpoint decomposition (Foundation / Feature / Integration / Hardening)
- Briefing block before each BP — scope, files, and smoke test shown before any code is written
- Hard stop after each BP checkpoint — applies even in auto mode
- Smoke test inference — detects TypeScript, ESLint, Prettier, Vitest, Jest, Pytest, Mypy, Go, Rust automatically
- No build on intermediate BPs — full build reserved for end of plan, user-confirmed
- Plan persistence — saved to `.claude/breakpoint-plan/[task].md`, survives session crashes
- Resume flow — "resume" in a new session picks up from last completed BP
- Skip BP — marks as skipped, moves to next briefing
- Off-scope bug reporting — noted in checkpoint, never touched
