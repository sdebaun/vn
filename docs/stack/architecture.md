# Architecture & Patterns

## Monorepo Layout

**Modular monorepo structure:**

```
/apps/web           — Next.js web UI (SSR for public pages, client for dashboards)
/apps/api           — tRPC API service (single Lambda)
/packages/workers   — Lambda workers for async jobs
/packages/domain    — Domain models + services
/packages/adapters  — Discord, email, SMS, etc.
/packages/db        — Schema + migrations
/packages/shared    — Logger, utilities
/docs               — Product and stack documentation
```

## Core Patterns

### Ports and Adapters

- **Core domain is integration-agnostic:** Business logic doesn't know about web push, Discord, Twilio, or SES
- **External systems behind adapters:** All third-party integrations live in `/packages/adapters`
- **Swap integrations without changing domain code:** Replace Twilio with SNS by swapping adapter

**Example:**

```ts
// packages/domain/announcement.ts
import type { MessageAdapter } from '@/adapters/types'

export async function sendAnnouncement(
  announcement: Announcement,
  adapters: {
    push: MessageAdapter     // Web push notifications (primary)
    email: MessageAdapter    // Email (fallback)
    discord?: MessageAdapter // Discord webhook (optional)
  }
) {
  // Domain logic (who gets what message, consent checks, etc.)
  const recipients = await getRecipients(announcement)

  // Delegate to adapters (all channels in parallel)
  await Promise.all([
    adapters.push.send(recipients.withPush, announcement),
    adapters.email.send(recipients.all, announcement), // Everyone gets email as fallback
    adapters.discord?.send(announcement) // Optional Discord integration
  ])
}
```

### Event/Outbox Pattern

**For reliable announcement fan-out:**
1. Write to database outbox table (transaction-safe)
2. Enqueue message to SQS
3. Lambda worker processes from SQS and fans out to all channels:
   - Web push notifications (via Web Push API)
   - Email (via AWS SES)
   - Discord webhooks (if configured)
4. Mark outbox entry as completed

**Why outbox:**
- Guarantees at-least-once delivery
- Safe retries if external service is down (e.g., web push endpoint returns 410, Discord webhook fails)
- Decouples API response from external service latency
- Can send to thousands of volunteers without blocking the API response

**Worker handles:**
- Batch push notification sends (parallel, with retry logic)
- Dead subscription cleanup (remove 410 Gone push subscriptions)
- Failed delivery tracking (for debugging/observability)

See [Auth & Jobs](./auth-and-jobs.md) for implementation details and [Integrations](./integrations.md) for multi-channel fanout strategy.

## API Architecture

**Decision:** tRPC API service (single Lambda) + separate Lambda workers for async jobs.

### Why tRPC

**tRPC = TypeScript Remote Procedure Call.** End-to-end type safety from server to client with zero codegen or boilerplate.

**Critical for pre-MVP development:**
- **Schema changes propagate instantly:** Change a Zod schema, TypeScript errors appear in every component that uses it
- **Zero marshaling overhead:** No `fetch()` boilerplate, no `JSON.parse()`, no type assertions, no "as" casts
- **Single source of truth:** Drizzle schema → Zod schemas (via `drizzle-zod`) → tRPC procedures → Client types
- **Refactor fearlessly:** Rename a procedure, find-and-replace works, TypeScript catches all call sites
- **Survives constant iteration:** When requirements change daily, type safety prevents runtime surprises

**Example of the type safety win:**

```ts
// Server: apps/api/trpc/routers/events.ts
export const eventsRouter = router({
  create: protectedProcedure
    .input(insertEventSchema)  // <-- Zod schema from Drizzle
    .output(selectEventSchema)
    .mutation(async ({ input, ctx }) => {
      return await db.insert(events).values(input).returning()
    })
})

// Client: apps/web/app/events/new/page.tsx
const createEvent = api.events.create.useMutation()

// TypeScript knows:
// - What fields are required (title, scheduledAt, etc.)
// - What types they accept (string, Date, etc.)
// - What the response shape is (Event with id, createdAt, etc.)
// - Whether the user is authenticated (protectedProcedure)

createEvent.mutate({
  title: 'March for Justice',
  scheduledAt: new Date('2025-03-15')
})
```

Change `insertEventSchema` to require a `description` field? **Every component that creates events gets a TypeScript error immediately.** No runtime surprises, no "oops I forgot to update the form."

### Architecture

**HTTP API (tRPC Lambda):**
- RSVP submission
- Event creation/retrieval
- Role assignment
- Check-in submission
- Announcement creation (writes to outbox, enqueues to SQS)

**Async Workers (Lambda + SQS):**
- Announcement fan-out (web push, email, Discord delivery)
- Retry logic for failed deliveries
- Scheduled jobs (event reminders, debrief prompts)
- SMS verification (during RSVP signup)

**File structure:**

```
/apps/api
  /trpc
    /routers
      events.ts        # events.create, events.get, events.list
      rsvps.ts         # rsvps.create, rsvps.list (triggers SMS verification)
      announcements.ts # announcements.create (writes to outbox, enqueues fanout)
      notifications.ts # notifications.subscribe (save push subscription)
      roles.ts         # roles.assign, roles.list
      checkins.ts      # checkins.submit, checkins.list
    router.ts          # Combines all routers, exports AppRouter type
    context.ts         # Auth, logger, db per request
    trpc.ts            # tRPC config, publicProcedure, protectedProcedure
  index.ts             # Lambda handler (5 lines)
```

**Deployment:**

- Single Lambda function with function URL
- All tRPC routes handled by one entry point
- SST manages bundling and deployment

### Mobile App Support (Post-MVP)

tRPC has a React Native client. The mobile app uses the exact same API client as the web app:

```ts
// Same code works in web and React Native
import { api } from '@/lib/api'

const { data: events } = api.events.list.useQuery({})
```

Full type safety, same developer experience.

### Public API / Third-Party Integrations (Post-MVP)

When we need REST endpoints for external integrations (Zapier, webhooks), we can:

1. **Add REST endpoints alongside tRPC** (using Hono in the same Lambda)
2. **Auto-generate REST from tRPC** (using `trpc-openapi`)

But for MVP, tRPC-only is sufficient. Our Discord bot (TypeScript) can use the tRPC client directly.

### Alternatives Considered

**Next.js API Routes:** Simpler for tiny projects, but creates tight coupling between UI and API. Migration cost when we need a mobile app: 40-60 hours to extract and rewrite all API calls. Better to separate from day one.

**REST + OpenAPI codegen:** Standard approach, everyone knows it. But for MVP rapid iteration, the codegen step is friction (regenerate types after every schema change, check in generated code). tRPC types are live—change the schema, types update instantly.

**GraphQL:** Powerful for complex data fetching (avoid N+1 queries, field-level permissions). Overkill for CRUD operations. Adds complexity (schema definition language, resolvers, query optimization). tRPC gives us 80% of the benefits (type safety, reduced boilerplate) with 20% of the complexity.

---

## Why Not X?

### Why not Bun everywhere?

Bun has a nicer toolchain (fast installs, native TS, built-in test runner), but using it in AWS Lambda requires Docker containers. This adds deployment complexity, slower uploads, and container cold-start overhead. SST doesn't optimize for container deploys. The tooling benefit (maybe 2-3 hours saved over MVP) doesn't justify 15+ hours debugging Bun + SST integration. We can revisit if Bun gains native SST/Lambda support.

### Why not Deno?

Deno has beautiful native TypeScript and a security model, but AWS Lambda doesn't support it natively and SST v3 isn't designed for it. We'd be fighting the framework. Not worth it.

### Why not Yarn?

Yarn Classic (v1) is frozen/unmaintained. Yarn Berry (v2+) uses Plug'n'Play by default, which breaks compatibility with many tools unless you configure `nodeLinker: "node-modules"`—at which point you're just using a more complex npm. pnpm gives us speed + disk efficiency without breaking compatibility.

### Why not Vite + React SPA?

Simpler deployment and cheaper (S3 static hosting), but public event RSVP links would have terrible preview cards when shared on social media. SSR matters for conversion. If we didn't have public-facing pages, SPA would be the right choice.

### Why not Remix?

Remix has a cleaner SSR model than Next.js and better form handling. It's a valid alternative. We chose Next.js because it has a larger ecosystem, more contributors will know it, and SST examples are Next.js-first. If Next.js server/client boundary becomes painful, Remix is the obvious pivot.

### Why tRPC over REST?

**For MVP, tRPC wins on iteration speed:**

- **REST requires manual type synchronization.** Change the API, manually update client types (or run codegen, check in generated files, review diffs). With tRPC, types update instantly.
- **REST requires fetch boilerplate.** Every API call is 10-15 lines (`fetch`, `JSON.parse`, error handling, type assertion). With tRPC, it's `api.events.create.mutate(data)`.
- **REST types can drift.** OpenAPI schema says one thing, runtime returns another. With tRPC, impossible—same TypeScript source.

**When to add REST:**

- Post-MVP, when we need webhooks (Stripe, Twilio callbacks) or a public API (Zapier, third-party integrations)
- Can run REST endpoints alongside tRPC in the same Lambda (using Hono)
- Can auto-generate REST from tRPC using `trpc-openapi`

**Why not GraphQL?**

GraphQL is powerful for complex data fetching (N+1 query optimization, field-level permissions, schema stitching). But it adds:
- Schema definition language (separate from TypeScript types)
- Resolver boilerplate
- Query optimization complexity
- Client-side caching complexity (Apollo, Relay)

For CRUD operations (events, RSVPs, roles), tRPC gives us type safety without the overhead. If we need advanced data fetching patterns later (mobile app prefetching, offline sync), we can reconsider.

### Why not Prisma?

Prisma has the most mature ORM workflow, polished migrations, and Prisma Studio GUI. Rejected because of heavy bundle size (bad for Lambda cold starts) and opinionated workflow. Drizzle is lighter, faster, and gives us more SQL control.

### Why not plain RDS Postgres?

Plain RDS Postgres is cheaper (~$15/month vs $43/month Aurora). Aurora is overkill for MVP, but we're optimizing for SST's ephemeral stack model (easy schema migrations, per-PR databases) and future auto-scaling. If cost becomes an issue, downgrading to plain RDS is straightforward.

### Why not Neon for production database?

Neon is great for database branching and ephemeral environments, but the database lives in Neon's AWS account, not ours. We want production data in our own account for compliance, cost tracking, and control. Neon is perfect for PR previews though.

---

## When to Revisit These Decisions

- **If SST gains first-class Bun support:** Reconsider Bun for toolchain DX
- **If Lambda cold starts become a measured bottleneck:** Benchmark Bun containers vs Node runtime
- **If Aurora costs are painful:** Downgrade to plain RDS Postgres or reconsider Neon
- **If we need multi-region or advanced database features:** Aurora's benefits become more relevant
- **If compliance requires data outside AWS:** Reconsider entire cloud strategy
- **If Next.js server/client boundary becomes painful:** Migrate to Remix
- **If we need a public REST API:** Add REST endpoints alongside tRPC or generate from tRPC using `trpc-openapi`
- **If tRPC becomes a bottleneck:** Single Lambda for all API calls means one cold start pool. Can split into multiple tRPC routers (events Lambda, rsvps Lambda, etc.) if needed.

---

**Last updated:** 2026-01-30

**Related:**
- [Infrastructure](./infrastructure.md) for database and deployment
- [Auth & Jobs](./auth-and-jobs.md) for outbox pattern implementation
- [Frontend](./frontend.md) for Next.js rationale
