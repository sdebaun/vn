# Developer Guide

For product context, see [PRODUCT.md](./PRODUCT.md). For stack decisions, see [STACK.md](./STACK.md).

**Current state: Pre-code. The commands below work once the project is bootstrapped.**

---

## Project Bootstrap

First steps to get from empty repo to running code:

1. **Init pnpm workspace** — create `pnpm-workspace.yaml` with `/apps/*` and `/packages/*`
2. **Install SST v3** — `pnpm add sst@latest`
3. **Create `sst.config.ts`** — define app name, stages (dev/production), Aurora + Neon database resources, Next.js site
4. **Create Next.js app** — `pnpm create next-app apps/web` with App Router, TypeScript
5. **Set up Drizzle** — create `packages/db` with schema for MVP tables (workspace, person, consent, event, rsvp), generate first migration
6. **Set up tRPC** — create `apps/api` with event and RSVP routers
7. **Configure Better Auth** — OAuth providers (Google, Discord, Apple) with Drizzle adapter
8. **Wire it up** — link database to API and web app via SST, run `pnpm dev`

---

## Quick Start

```bash
pnpm install
pnpm dev          # sst dev — local Lambda + Next.js with live reload
pnpm test         # vitest — unit tests
pnpm test:e2e     # playwright test — E2E tests
pnpm typecheck    # tsc --noEmit
pnpm lint         # eslint
pnpm format       # prettier
pnpm migrate      # run Drizzle migrations
```

---

## Repository Layout

```
/apps/web           — Next.js web UI (SSR + PWA)
/apps/api           — tRPC API (Lambda function)
/packages/workers   — Lambda workers (async jobs)
/packages/domain    — Domain models + services
/packages/adapters  — External integrations (email, Discord, SMS, push)
/packages/db        — Drizzle schema + migrations
/packages/shared    — Logger, utilities
/docs               — Product and stack documentation
```

---

## Code Quality Standards

### TypeScript

- Strict mode enabled, no `any` types (use `unknown` + type guards)
- Zod for runtime validation, generated from Drizzle schema via `drizzle-zod`
- Type-check in CI (`tsc --noEmit` — SST skips this for speed)

### Testing

- **E2E (Playwright):** Use role-based selectors (`getByRole`, `getByLabel`) — enforces accessible markup
- **Unit (vitest):** Test domain logic and adapters, mock external services
- Tests for critical flows: RSVP submission, email consent, event creation

### Accessibility

- `eslint-plugin-jsx-a11y` catches common a11y issues at lint time
- Playwright role-based selectors enforce semantic HTML
- No dead ends in UI — every screen answers "what do I do next?"

---

## Commit Messages

**Format:** `<type>: <description>`

**Types:** `feat:` (new feature), `fix:` (bug fix), `refactor:` (no behavior change), `docs:` (documentation), `test:` (tests), `chore:` (build/deps)

---

## PR Workflow

1. Create PR -> CI runs lint, typecheck, tests, deploys preview
2. Each PR gets isolated database (Neon branch) and preview URL
3. Merge to main -> auto-deploy to production
4. Preview environments cleaned up automatically on PR close
