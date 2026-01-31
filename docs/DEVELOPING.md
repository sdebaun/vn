# Developer Guide

**Practical workflows, patterns, and common tasks for working in this codebase.**

For product context, see [PRODUCT.md](./PRODUCT.md). For technical stack decisions, see [STACK.md](./STACK.md).

---

## Quick Start

```bash
# Install dependencies
pnpm install

# Start local dev (live Lambda + database)
pnpm dev

# Run tests
pnpm test              # Unit tests (vitest)
pnpm test:e2e          # E2E tests (Playwright)
pnpm typecheck         # Type checking
pnpm lint              # Linting
```

---

## Development Workflow

### Local Development

**Start the full stack locally:**

```bash
pnpm dev
```

This runs:
- Local Lambda functions (live invocations)
- Next.js dev server with hot reload
- Connects to your database (dev stage)

**Environment setup:**

1. Copy `.env.example` to `.env.local`
2. Add secrets via SST: `pnpm secret:set TWILIO_ACCOUNT_SID "..."`
3. Run migrations: `pnpm migrate`

### Deployment

```bash
# Deploy to production
pnpm deploy --stage production

# Deploy PR preview
pnpm deploy --stage pr-42

# Cleanup preview environment
pnpm remove --stage pr-42
```

**SST stages:**
- `dev` — Your local development environment
- `pr-42` — Ephemeral preview environment for PR #42
- `production` — Production environment

### Infrastructure

- Infra code lives in `/sst.config.ts` and `/infra/**`
- Use SST Secrets for sensitive values: `pnpm secret:set KEY "value"`
- Never hardcode secrets in code
- Database migrations live in `/packages/db/migrations`
- Always run migrations before deploying (CI does this automatically)

---

## Code Quality Standards

### General Principles

- **Small, reviewable changes:** Keep PRs focused (< 500 lines if possible)
- **Tests for critical flows:** Consent, announcement fanout, role assignment, RSVP submission
- **Explicit configuration:** Document all config, no magic values
- **No secrets in code:** Use SST Secrets or environment variables
- **Migration scripts:** Always include migrations when changing database schema

### Testing Strategy

**E2E tests (Playwright):**

```bash
pnpm test:e2e                    # Run all E2E tests
pnpm test:e2e --headed           # Watch tests run in browser
pnpm test:e2e --debug            # Debug mode with breakpoints
```

**Guidelines:**
- MVP smoke suite: create event → RSVP → assign role → send announcement → check-in → debrief
- Use role-based selectors (`getByRole`, `getByLabel`) over CSS selectors
- Run against production build, not dev server
- Capture trace/screenshot/video on failure (automatic in CI)

**Unit tests (vitest):**

```bash
pnpm test                        # Run all unit tests
pnpm test --watch                # Watch mode
pnpm test --coverage             # Generate coverage report
```

**Guidelines:**
- Test domain logic, utilities, adapters
- Keep tests fast (mock external services)
- Aim for high coverage on critical paths (consent, fanout, role assignment)

### TypeScript Standards

- **Strict mode enabled** (no implicit any)
- **No `any` types** (use `unknown` and type guards if needed)
- **Zod for runtime validation** (generate types with `drizzle-zod`)
- **Type-check in CI** (SST doesn't do this automatically)

```typescript
// Good: Zod schema + type inference
export const insertEventSchema = createInsertSchema(events, {
  title: z.string().min(1).max(200),
  scheduledAt: z.coerce.date()
})

export type InsertEvent = z.infer<typeof insertEventSchema>

// Bad: Manual type definitions that can drift
export type InsertEvent = {
  title: string
  scheduledAt: Date
}
```

---

## Architecture Patterns

### Ports & Adapters

**Core domain logic is integration-agnostic.** All external systems (Discord, Twilio, SES, push notifications) live behind adapters in `/packages/adapters`.

**Example:**

```typescript
// packages/domain/announcement.ts
export async function sendAnnouncement(
  announcement: Announcement,
  adapters: {
    push: MessageAdapter
    email: MessageAdapter
    discord?: MessageAdapter
  }
) {
  const recipients = await getRecipients(announcement)

  await Promise.all([
    adapters.push.send(recipients.withPush, announcement),
    adapters.email.send(recipients.all, announcement),
    adapters.discord?.send(announcement)
  ])
}
```

**Benefits:**
- Swap integrations without changing domain code
- Easy to test (mock adapters)
- Clear separation of concerns

### Outbox Pattern

**For reliable message fan-out:**

1. Write to database outbox table (transaction-safe)
2. Enqueue message to SQS
3. Lambda worker processes from SQS
4. Fan out to all channels (push, email, Discord)
5. Mark outbox entry as completed

See [architecture.md](./stack/architecture.md) for implementation details.

### Type Safety Chain

**Single source of truth:**

```
Drizzle schema → Zod validation → tRPC procedures → Client types
```

**Example:**

```typescript
// 1. Drizzle schema
export const events = pgTable('events', {
  id: uuid('id').primaryKey().defaultRandom(),
  title: text('title').notNull(),
})

// 2. Zod validation (auto-generated from Drizzle)
export const insertEventSchema = createInsertSchema(events)

// 3. tRPC procedure
export const eventsRouter = router({
  create: protectedProcedure
    .input(insertEventSchema)
    .mutation(async ({ input }) => {
      return await db.insert(events).values(input).returning()
    })
})

// 4. Client types (auto-inferred)
const createEvent = api.events.create.useMutation()
```

**Benefits:**
- Change schema once, types update everywhere
- Impossible for types to drift from runtime
- Refactor fearlessly (TypeScript catches all call sites)

---

## Common Tasks

### Adding a New Integration

**Example: Adding Slack webhook integration**

1. **Create adapter:**

```typescript
// packages/adapters/slack.ts
import type { MessageAdapter } from './types'

export const slackAdapter: MessageAdapter = {
  async send(recipients, message) {
    await fetch(webhookUrl, {
      method: 'POST',
      body: JSON.stringify({
        text: message.content,
        blocks: [/* rich formatting */]
      })
    })
  }
}
```

2. **Add to fanout worker:**

```typescript
// packages/workers/announcement-fanout.ts
import { slackAdapter } from '@/adapters/slack'

await sendAnnouncement(announcement, {
  push: webPushAdapter,
  email: sesAdapter,
  discord: discordAdapter,
  slack: slackAdapter // New!
})
```

3. **Add tests:**

```typescript
// packages/adapters/slack.test.ts
import { expect, test, vi } from 'vitest'

test('sends message to Slack webhook', async () => {
  global.fetch = vi.fn().mockResolvedValue({ ok: true })

  await slackAdapter.send(recipients, message)

  expect(fetch).toHaveBeenCalledWith(webhookUrl, expect.any(Object))
})
```

4. **Document:** Add section to [integrations.md](./stack/integrations.md)

### Changing Database Schema

1. **Update Drizzle schema:**

```typescript
// packages/db/schema.ts
export const events = pgTable('events', {
  id: uuid('id').primaryKey().defaultRandom(),
  title: text('title').notNull(),
  description: text('description'), // New field!
  scheduledAt: timestamp('scheduled_at').notNull(),
})
```

2. **Generate migration:**

```bash
pnpm drizzle-kit generate:pg
```

This creates a SQL file in `packages/db/migrations/XXXX_add_description.sql`.

3. **Review generated SQL:**

```sql
-- Migration file (auto-generated)
ALTER TABLE "events" ADD COLUMN "description" text;
```

Commit this file to git.

4. **Run migration locally:**

```bash
pnpm migrate
```

5. **Deploy:** CI will run migration before deploying.

**Important:** Write backward-compatible migrations. Never:
- Drop columns (deprecate instead, drop later)
- Add NOT NULL columns without defaults
- Rename columns (add new, migrate data, drop old)

### Adding a tRPC Endpoint

1. **Add procedure to router:**

```typescript
// apps/api/trpc/routers/events.ts
export const eventsRouter = router({
  create: protectedProcedure
    .input(insertEventSchema)
    .output(selectEventSchema)
    .mutation(async ({ input, ctx }) => {
      const [event] = await ctx.db
        .insert(events)
        .values({
          ...input,
          workspaceId: ctx.user.workspaceId
        })
        .returning()

      return event
    })
})
```

2. **Client types update automatically:**

```typescript
// apps/web/app/events/new/page.tsx
const createEvent = api.events.create.useMutation()

// TypeScript knows:
// - input shape (InsertEvent)
// - output shape (Event)
// - auth requirement (protectedProcedure)
```

3. **Add tests:**

```typescript
// Unit test for logic
test('creates event with workspace ID', async () => {
  const event = await createEvent(input)
  expect(event.workspaceId).toBe(user.workspaceId)
})

// E2E test for flow
test('organizer creates event', async ({ page }) => {
  await page.goto('/events/new')
  await page.getByLabel('Title').fill('March')
  await page.getByRole('button', { name: 'Create' }).click()
  await expect(page.getByText('Event created')).toBeVisible()
})
```

### Adding Environment Variables

1. **Add to SST config:**

```typescript
// sst.config.ts
const web = new sst.aws.Nextjs("Web", {
  environment: {
    DATABASE_URL: db.url,
    NEW_VAR: process.env.NEW_VAR! // New!
  }
})
```

2. **Add to `.env.example`:**

```bash
NEW_VAR="example value"
```

3. **Set in SST Secrets (if sensitive):**

```bash
pnpm secret:set NEW_VAR "production value" --stage production
```

4. **Use in code:**

```typescript
const value = process.env.NEW_VAR
```

---

## Git & CI/CD

### Commit Messages

**Format:** `<type>: <description>`

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `refactor:` Code restructure (no behavior change)
- `docs:` Documentation only
- `test:` Adding/fixing tests
- `chore:` Build process, dependencies

**Examples:**
```
feat: add Slack webhook integration
fix: handle dead push subscriptions (410 Gone)
refactor: extract fanout logic to domain service
docs: update DEVELOPING.md with migration workflow
```

### Pull Request Workflow

1. **Create PR** → GitHub Actions triggers
2. **CI runs:**
   - Lint (`pnpm lint`)
   - Type check (`pnpm typecheck`)
   - Unit tests (`pnpm test`)
   - Deploy preview (`pnpm deploy --stage pr-42`)
   - E2E tests against preview
3. **Review** → Request changes or approve
4. **Merge to main** → Auto-deploy to production

**Each PR gets:**
- Isolated database (Neon branch)
- Preview URL (`pr-42.example.com`)
- Automatic cleanup when closed

### Deployment

**Automatic:**
- Merge to `main` → Deploy to production (via CI)
- Migrations run before deploy (in CI)

**Manual (if needed):**
```bash
pnpm deploy --stage production
```

**Rollback:**
```bash
git revert <commit-sha>
git push
# Auto-deploys reverted state
```

**Database rollback (last resort):**
- Restore from RDS snapshot (manual, rare)
- Better: Write backward-compatible migrations

---

## Repository Layout

```
/apps/web           — Next.js web UI (SSR + PWA)
/apps/api           — tRPC API (Lambda function)
/packages/workers   — Lambda workers (async jobs)
/packages/domain    — Domain models + services
/packages/adapters  — External integrations (Discord, email, SMS, push)
/packages/db        — Drizzle schema + migrations
/packages/shared    — Logger, utilities
/docs               — Product and stack documentation
/tests              — E2E tests (Playwright)
```

---

## Debugging

### Local Debugging

**Next.js:**
```bash
# Already handled by pnpm dev
# Attach debugger to port 3000
```

**Lambda functions:**
```bash
# pnpm dev runs Lambda locally
# Add breakpoints in your IDE
# Logs appear in terminal
```

**Database queries:**
```typescript
// Enable query logging
import { drizzle } from 'drizzle-orm/node-postgres'

const db = drizzle(pool, {
  logger: true // Logs all SQL queries
})
```

### Production Debugging

**Logs (CloudWatch):**
```bash
# View logs for specific Lambda
pnpm logs FanoutWorker --stage production

# CloudWatch Logs Insights queries
fields @timestamp, msg, error
| filter level = "ERROR"
| sort @timestamp desc
```

**Error tracking (Sentry):**
- Check Sentry dashboard for aggregated errors
- Stack traces include source maps (TypeScript line numbers)
- Context includes user ID, request data

**Metrics (CloudWatch):**
- Lambda: Invocations, duration, errors, throttles
- RDS: Connections, CPU, storage
- SQS: Queue depth, messages sent/received

---

## Troubleshooting

### Common Issues

**"Module not found" errors:**
```bash
# Clear node_modules and reinstall
rm -rf node_modules
pnpm install
```

**Deployment fails:**
```bash
# Check AWS credentials
aws sts get-caller-identity

# Check SST version
pnpm version
```

**Database connection issues:**
```bash
# Check DATABASE_URL is set
echo $DATABASE_URL

# Test connection
psql $DATABASE_URL -c "SELECT 1"
```

**Type errors after schema change:**
```bash
# Regenerate types
pnpm typecheck

# Restart IDE TypeScript server
# (VS Code: Cmd+Shift+P → "Restart TS Server")
```

### Getting Help

1. Check existing code for patterns (grep is your friend)
2. Check stack docs ([STACK.md](./STACK.md) and `docs/stack/*.md`)
3. Check SST docs: https://sst.dev/docs
4. Ask in team chat
5. Open an issue with:
   - What you tried
   - Expected vs actual behavior
   - Relevant logs/errors

---

**Last updated:** 2026-01-30
