# breakpoint-plan — Breakpoint-Driven Development for Claude Code

Stop your AI agent at meaningful checkpoints. Validate. Continue.

---

## The problem

When you give Claude a complex task in auto mode, it tends to run the whole thing in one shot — refactors things you didn't ask for, loses the thread in long sessions, and if something breaks at step 8 you have no idea what went wrong. `breakpoint-plan` changes that behavior.

## How it works

`breakpoint-plan` decomposes any task into **semantic Breakpoints (BP1, BP2, BP3...)** — independently testable units, each with a concrete smoke test. The agent executes one BP at a time and **cannot proceed without your explicit confirmation**.

```
/breakpoint-plan add JWT authentication to my Express API
         │
         ▼
  ┌─────────────────────────────────────────┐
  │  Plan: JWT Auth                         │
  │  Stack: Node.js / TypeScript  │  BPs: 4 │
  │                                         │
  │  BP1: User Model · Foundation           │
  │  BP2: JWT Utils · Foundation            │
  │  BP3: Auth Routes · Feature             │
  │  BP4: Auth Middleware · Integration     │
  └─────────────────────────────────────────┘
         │  Reply go to receive BP1 briefing
         ▼
  ┌─────────────────────────────────────────┐
  │  BP1 BRIEFING · User Model              │
  │  Scope:  Prisma user schema + migrate   │
  │  Files:  prisma/schema.prisma           │
  │  Smoke:  tsc --noEmit && prisma validate│
  │                                         │
  │  Adjust scope or confirm to start.      │
  └─────────────────────────────────────────┘
         │  Confirmed → agent implements
         ▼
  ┌─────────────────────────────────────────┐
  │  BP1 COMPLETE · User Model              │
  │  Smoke:  tsc --noEmit && prisma validate│
  │  Result: ✅ PASS                        │
  │  Files:  prisma/schema.prisma — created │
  │                                         │
  │  Next: BP2 · JWT Utils · Foundation     │
  │  Confirm to proceed, or adjust.         │
  └─────────────────────────────────────────┘
         │  You validate, then confirm
         ▼
        ...
```

---

## Key behaviors

- **Briefing before each BP** — before writing any code, the agent shows scope, files, and smoke test. Last chance to adjust.
- **Hard stop after each BP** — applies even in auto mode. No exceptions.
- **Smoke tests are inferred** — the agent detects what your project has (`tsconfig.json`, `.eslintrc`, `vitest.config`, `pytest.ini`, etc.) and builds the check chain accordingly. No hardcoded commands.
- **No build on intermediate BPs** — `vite build`, `next build`, and equivalent are reserved for the end of the plan, and only run if you confirm.
- **Plan persists across sessions** — saved to `.claude/breakpoint-plan/[task].md` inside the project. If the session crashes between BP2 and BP3, say "resume" in a new session and it picks up exactly where it left off.
- **Skip a BP** — say `skip BP[N]` and the agent marks it, moves to the next briefing.

---

## Install

```bash
mkdir -p ~/.claude/skills/breakpoint-plan
cp -r skills/breakpoint-plan/* ~/.claude/skills/breakpoint-plan/
```

Or with git:

```bash
git clone https://github.com/codentide/breakpoint-plan.git
mkdir -p ~/.claude/skills/breakpoint-plan
cp -r breakpoint-plan/skills/breakpoint-plan/* ~/.claude/skills/breakpoint-plan/
```

**Project-scoped** (only active in one project):

```bash
mkdir -p .claude/skills/breakpoint-plan
cp -r skills/breakpoint-plan/* .claude/skills/breakpoint-plan/
```

---

## Usage

```
/breakpoint-plan [task description]
```

The skill also triggers automatically when you describe a multi-step task with checkpoints:

> "plan this feature step by step with validation"  
> "break this into independently testable phases"  
> "I want checkpoints while coding this"

### Confirmation

Any clear affirmative works: `go`, `dale`, `sí`, `ok`, `next`, `proceed`, `listo`, `✅`

Ambiguous messages ("hmm", questions, "ok but...") are not treated as confirmation — the agent will ask once before proceeding.

---

## What gets saved

Each plan creates `.claude/breakpoint-plan/[task-slug].md` in your project:

```markdown
# BP Plan: JWT Auth
Date: 2026-05-04
Stack: Node.js / TypeScript
Status: in-progress

## Progress
- [x] BP1: User Model · Foundation ✅
- [→] BP2: JWT Utils · Foundation   ← current
- [ ] BP3: Auth Routes · Feature
- [ ] BP4: Auth Middleware · Integration
```

Add `.claude/breakpoint-plan/` to your `.gitignore` if you don't want plan files committed.

---

## Compatible agents

`breakpoint-plan` follows the [agentskills.io](https://agentskills.io) open standard and works with:

- Claude Code (primary)
- Cursor
- GitHub Copilot (VS Code)
- Gemini CLI
- Amazon Q Developer

---

## BP Types

| Type | Purpose |
|------|---------|
| `Foundation` | Scaffolding, config, schema — sets up what others depend on |
| `Feature` | Full vertical slice: route + logic + unit test |
| `Integration` | Wires already-built components together |
| `Hardening` | Edge cases, error handling, validation, polish |

---

## License

MIT
