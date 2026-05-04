---
name: breakpoint-plan
description: |
  Creates structured execution plans divided into semantic Breakpoints (BP1, BP2, BP3...) 
  for complex development tasks. Each BP is an independently testable unit that ends with 
  a mandatory smoke test. After each BP completes and its smoke test passes, execution STOPS 
  completely and waits for explicit user confirmation before proceeding to the next BP.
  Use when the user wants a safe, checkpointed approach to implementing features, refactors, 
  or any multi-step development work. Trigger on: "plan this task", "break into steps with validation", 
  "bp-plan", "create a breakpoint plan", "I want checkpoints while coding", "step by step with tests", 
  "plan with smoke tests", or any request to structure a coding task into independently testable phases.
argument-hint: "[task description]"
effort: high
---

# BP Plan — Breakpoint-Driven Development

Structured execution with semantic checkpoints. One BP at a time. One confirmation at a time.

## Core Rule

**A BP is valid only if it has a concrete, runnable smoke test.**  
If you cannot write an exact test command for it — it is not a valid BP. Split or reframe it.

---

## BP Types

| Type | Purpose |
|------|---------|
| `Foundation` | Scaffolding, config, schema, file structure — sets up what others depend on |
| `Feature` | Full vertical slice: route + logic + unit test in one BP |
| `Integration` | Wires already-built components together |
| `Hardening` | Edge cases, error handling, validation, performance |

---

## Plan Storage

Every plan is persisted as a file in the project's `.claude/bp-plan/` folder.

- **Path:** `.claude/bp-plan/[task-slug].md` (task name lowercased, spaces → hyphens)
- **Create** the file only after the user confirms the plan (on "go") — not before
- **Update** it after each BP: mark completed BPs with `[x]` and update the current BP marker
- **Re-read** it at the start of every new BP as the primary context reset anchor
- **Resume flow:** if the user says "resume" or "retoma el plan", read all files in `.claude/bp-plan/` to find in-progress plans and continue from the last completed BP

The `.claude/` folder is tooling — do not create it inside `src/`, `app/`, or any source directory.

### Plan File Format

```markdown
# BP Plan: [Task Name]
Date: YYYY-MM-DD
Stack: [detected]
Status: [in-progress | completed]

## Progress
- [x] BP1: [Name] · Foundation ✅ completed
- [→] BP2: [Name] · Feature    ← current
- [ ] BP3: [Name] · Integration
- [ ] BP4: [Name] · Hardening

## BP Definitions

### BP1: [Name] · Foundation
Scope:     ...
Files:     ...
Done when: ...
Smoke:     `...`
Rollback:  ...
Result:    ✅ PASS — [smoke command] — [date]

### BP2: [Name] · Feature
Scope:     ...
Files:     ...
Done when: ...
Smoke:     `...`
Rollback:  ...
Result:    [pending]
```

---

## Phase 1 — Planning

When the user provides a task, do this before writing any code:

1. **Clarify if vague** — if the task has no clear scope or output, ask one focused question before continuing. Example: "¿Qué debe hacer exactamente este feature? ¿Hay una ruta, modelo o pantalla específica?" Do not plan a vague task.
2. **Detect the stack** — read `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, or equivalent
3. **Decompose into BPs** — aim for 2–6 BPs; each should be completable in a focused session
4. **Validate each BP** — confirm observable done state + writable smoke test command
5. **Output the plan** in the format below
6. **Stop and wait** — do not write the plan file yet; wait for user confirmation
7. **On confirmation** — write `.claude/bp-plan/[task-slug].md` with the final agreed plan (Status: in-progress), then output the BP1 briefing block and wait for confirmation to implement

### Plan Output Format

```
## Plan: [Task Name]
Stack: [detected] | BPs: N | Effort: [low / medium / high]
Plan file: .claude/bp-plan/[task-slug].md

---

### BP1: [Semantic Name] · Foundation
Scope:     [1–2 sentences on what this BP does]
Files:     [expected files to create or modify]
Done when: [concrete observable state — not "it works", but "route returns 200" or "tsc passes"]
Smoke:     `[exact command to run]`
Rollback:  [how to undo: files to delete / git stash / migration down]

### BP2: [Semantic Name] · Feature
Scope:     ...
Files:     ...
Done when: ...
Smoke:     `...`
Rollback:  ...

---

⚠️  EXECUTION PROTOCOL
  • One BP at a time
  • After each smoke test: STOP — report — wait for your "go"
  • BP(N+1) never starts without explicit confirmation
  • Context reset = re-read .claude/bp-plan/[task-slug].md at each BP start

Reply **go** to receive the BP1 briefing, or adjust the plan first.
```

---

## Phase 2 — Execution

### Starting a BP

1. **Context reset** — re-read two things: (a) `.claude/bp-plan/[task-slug].md` to restore plan state and know current BP; (b) the source files listed under `Files:` in all previous BPs that this BP depends on, to avoid hallucinating their content
2. **Output the briefing block** — show a compact summary of this BP and wait for confirmation before writing any code
3. **On confirmation** — announce `--- Starting BP[N]: [Name] ---` and implement
4. **Run smoke test** — execute the inferred commands for this project
5. **Update the plan file** — mark this BP as `[x]` with result and date, set next BP as `[→]`
6. **Output the checkpoint block and STOP**

### Briefing Block (before every BP)

Output this after context reset, before writing any code:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BP[N] BRIEFING · [Name] · [Type]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scope:  [1 sentence — what this BP does]
Files:  [list of files to create or modify]
Smoke:  [commands that will run after]

Adjust scope or confirm to start.
```

This is the last chance to adjust before code is written. If the user requests a change — update the plan file with the adjustment, then re-output the briefing with the revised scope before starting. If the user confirms — proceed immediately, do not output the briefing again.

### Checkpoint Block (after every BP)

Output this after the smoke test and do nothing else:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BP[N] COMPLETE · [Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Smoke:   [commands run]
Result:  ✅ PASS  /  ❌ FAIL

Files modified:
  • path/to/file — created / modified

[If any non-obvious decision was made, one sentence explaining why]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Next: BP[N+1] · [Name] · [Type]
Confirm to proceed, or describe adjustments.
```

**After this block: stop completely.**  
Do not continue, do not add prose, do not start BP(N+1).  
This applies even in auto mode, even if the smoke test passed cleanly, even if the next BP seems trivial.  
The checkpoint is non-negotiable.

### What counts as confirmation

The user must give an explicit, unambiguous signal. Examples:

| Counts as confirmation | Does NOT count |
|----------------------|----------------|
| "go", "dale", "sí", "ok", "next", "proceed", "adelante", "continue", "listo", "✅" | "hmm", "interesante", "ok pero...", a question, silence |
| "go but change X" → apply change, then continue | "what if we..." → answer, then wait again |
| Any single-word affirmative in any language | Anything ambiguous → ask "¿Confirmas que continúo con BP[N+1]?" |

If the message is ambiguous — do not proceed. Ask once: `Confirm to start BP[N+1]?`

### Final BP — special closing protocol

When the completed BP is the last one in the plan:

1. Run the smoke test as normal
2. If it passes, ask:
   ```
   All BPs complete. Run a full build as final validation?
   This checks end-to-end integration but takes longer.
   Reply yes / no.
   ```
3. Run build if confirmed, skip if not
4. Output the final checkpoint block — replace `Next:` line with:
   ```
   ✅ Plan complete. Status updated to: completed.
   ```
5. Update `Status: completed` in `.claude/bp-plan/[task-slug].md`

### If Smoke Test Fails

1. Read the error carefully
2. Apply one targeted fix
3. Re-run the smoke test
4. If still failing → output the checkpoint block with `❌ FAIL` and prefix with `BLOCKED:`
5. **Stop.** The user decides: retry, adjust scope, or roll back. Do not attempt a third fix.

### Skip BP

If the user says "skip BP[N]" or "saltate este BP":
1. Mark `[s] BP[N]: [Name] — skipped by user` in the plan file
2. Announce: `BP[N] skipped. Moving to BP[N+1]: [Name].`
3. Output the briefing block for BP[N+1] — no smoke test for skipped BPs, but the briefing still applies

### Off-Scope Bugs

If you notice a bug unrelated to the current BP — note it in the checkpoint block under `Observed (out of scope):` and do not fix it.

---

## Smoke Test — Inference Protocol

Do not use a fixed smoke test per stack. At the start of each BP, **detect what the project actually has** and build the test chain from what exists:

### Detection checklist (run in order, include each that applies)

| Check | How to detect | Command |
|-------|--------------|---------|
| TypeScript | `tsconfig.json` exists | `tsc --noEmit` |
| ESLint | `.eslintrc*` or `eslint.config.*` exists | `eslint [changed files]` |
| Prettier | `.prettierrc*` or `prettier` in `package.json` | `prettier --check [changed files]` |
| Vitest | `vitest.config.*` or `"vitest"` in deps | `vitest run --changed` |
| Jest | `jest.config.*` or `"jest"` in deps | `jest --onlyChanged` |
| Pytest | `pytest.ini` / `pyproject.toml` with `[tool.pytest]` | `pytest -x -q --tb=short` |
| Mypy | `mypy.ini` or `[tool.mypy]` in `pyproject.toml` | `mypy . --ignore-missing-imports` |
| Go | `go.mod` exists | `go build ./... && go vet ./...` |
| Rust | `Cargo.toml` exists | `cargo check` |

Run only the checks that exist in the project. Chain them with `&&` so the first failure stops the chain.

### Build rule — never run on intermediate BPs

**Never run `vite build`, `next build`, `tsc --build`, `cargo build`, or any full build on an intermediate BP.**  
Build is an integration check — it belongs at the end of the entire plan, not after each BP.

---

## BP Sizing Heuristics

| Signal | Guidance |
|--------|---------|
| Too large | Touches >7 files or >1 integration point → split |
| Too small | Single-liner or config tweak → merge with adjacent BP |
| Right size | 3–7 files, one integration point, clear before/after |
| Type check | Each BP should leave the codebase type-correct — no "I'll fix types in a later BP" |

---

## Hard Rules

- ❌ Never start BP(N+1) without explicit user confirmation
- ❌ Never refactor code outside the BP's declared scope
- ❌ Never fix bugs unrelated to the task — report them, don't touch them
- ❌ Never create `.md` files other than the plan file in `.claude/bp-plan/`
- ❌ Never attempt more than one fix cycle on a failed smoke test
- ✅ Always re-read key dependency files at the start of each BP (context reset)
- ✅ Always leave the codebase in a runnable state at the end of each BP

---

## Reference

See [`references/bp-anatomy.md`](references/bp-anatomy.md) for:
- Good vs. bad BP examples
- Rollback strategies by scenario
- Multi-service and monorepo BP patterns
- How to handle database migrations across BPs
