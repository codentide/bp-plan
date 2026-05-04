# BP Anatomy — Reference Guide

## Good vs. Bad BPs

### ❌ Bad BP — too vague, no smoke test
```
BP1: Set up the backend
Scope: Create the backend structure
Done when: Backend is set up
Smoke: —
```

### ✅ Good BP — concrete, testable
```
BP1: API Scaffold · Foundation
Scope: Create Express app, health route, and TypeScript config
Files: src/app.ts, src/routes/health.ts, tsconfig.json, package.json
Done when: GET /health returns {"status":"ok"} and tsc --noEmit passes
Smoke: `tsc --noEmit && curl -s http://localhost:3000/health`
Rollback: delete src/ and reset package.json to previous
```

---

### ❌ Bad BP — too large (multiple integration points)
```
BP2: Implement auth
Scope: User model, JWT, login route, register route, middleware, email verification
```

### ✅ Good BP — split into vertical slices
```
BP2: User Model + JWT · Foundation
Scope: Prisma user schema, JWT sign/verify utils
Smoke: `tsc --noEmit && npx prisma validate`

BP3: Auth Routes · Feature
Scope: POST /auth/login, POST /auth/register — uses BP2 model
Smoke: `vitest run --changed`

BP4: Auth Middleware · Integration
Scope: protectRoute middleware applied to existing routes
Smoke: `tsc --noEmit && curl -s -o /dev/null -w "%{http_code}" -H "Authorization: Bearer invalid" http://localhost:3000/protected`
```

---

## Rollback Strategies by Scenario

### New files only (most common)
```
Rollback: git clean -fd src/new-module/
```

### Modified existing files
```
Rollback: git checkout -- src/existing-file.ts
```

### Database migration
```
Rollback: npx prisma migrate reset  (dev only)
          npx knex migrate:rollback  (knex)
          alembic downgrade -1       (Python)
```

### Installed packages
```
Rollback: npm uninstall package-name && git checkout -- package-lock.json
```

### Multiple files
```
Rollback: git stash  (if no commit was made)
          git revert HEAD  (if committed)
```

---

## Multi-Service / Monorepo Patterns

When a task spans multiple services (e.g., API + frontend + shared types):

### Option A — Shared types first (recommended)
```
BP1: Shared Types · Foundation  (packages/types/)
BP2: API implements types · Feature  (apps/api/)
BP3: Frontend consumes types · Integration  (apps/web/)
```
Smoke for BP1: `tsc --noEmit -p packages/types/tsconfig.json`

### Option B — Contract-first
Define the API contract (OpenAPI spec or tRPC router types) in BP1, then implement each side independently. Allows parallel work.

### Monorepo smoke tests
Use workspace-scoped commands:
```
pnpm --filter @app/api tsc --noEmit
nx affected:test --base=HEAD~1
turbo run typecheck --filter=...
```

---

## Database Migrations Across BPs

Rule: **one migration per BP maximum**. Never apply a migration and use it in the same BP — that creates a hard dependency that breaks rollback.

Pattern:
```
BP1: Schema · Foundation
  - Write migration file
  - Smoke: `npx prisma migrate deploy --preview-feature` (dry run) or `prisma validate`
  - Do NOT write application code that uses new columns

BP2: Application Code · Feature
  - Write code that uses the new columns
  - Smoke: unit tests against migrated schema
  - Rollback: revert app code; migration rollback is separate
```

---

## When a BP Needs to Be Split Mid-Execution

If during execution you discover a BP is larger than planned:

1. Stop at a stable state (codebase must be runnable)
2. Report in the checkpoint block: `Scope adjustment: BP[N] was larger than planned. Completed [subset]. Suggesting BP[N]b for [remainder].`
3. Propose revised plan in the checkpoint block
4. Wait for user confirmation before continuing

Never silently expand scope or push through a BP that grew unexpectedly.

---

## Context Reset Checklist

At the start of each BP, re-read:
- [ ] Files listed in this BP's `Files:` field that were created/modified in previous BPs
- [ ] The main entry point / router / index if it was touched
- [ ] The type definitions file if it changed (prevents type drift hallucinations)
- [ ] The config/env file if any BP touched it

This takes 3–5 tool calls and prevents the most common failure mode in long agent sessions.
