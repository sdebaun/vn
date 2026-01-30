# Auth & Async Jobs

## Authentication: Better Auth

**Decision:** Use **Better Auth** with OAuth providers (Google, Discord, Apple).

### OAuth Providers

- Google (most common, works on all phones)
- Discord (organizers already use this for coordination)
- Apple (required for iOS users who don't want Google)

### Rationale

- **Accessibility over security:** OAuth is fast, mobile-friendly, and leverages existing sessions. People are already logged into Google/Discord on their phones.
- **Consistent with threat model:** We're not promising privacy. OAuth doesn't compromise a position we're not taking.
- **Meet people where they are:** Target users already have these accounts.
- **Better UX than magic links:** No waiting for email, no app-switching, works offline (if already authenticated).

### Why Better Auth

- **Production-ready:** Stable (not beta), actively maintained, growing community
- **Modern successor:** Absorbing Auth.js (formerly NextAuth) and Lucia communities as both transition/deprecate
- **Type-safe DX:** Built for modern TypeScript projects, clear docs
- **Drizzle integration:** First-class adapter for our Drizzle + Postgres stack
- **Built-in security:** Rate limiting, password policies, MFA support (for post-MVP)
- **Works with SST + Next.js:** No special SST integration needed—just works with Lambda + Next.js API routes

### Implementation

```ts
// packages/auth/config.ts
import { betterAuth } from "better-auth"
import { drizzleAdapter } from "better-auth/adapters/drizzle"
import { db } from "@/db/client"

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "pg"
  }),
  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!
    },
    discord: {
      clientId: process.env.DISCORD_CLIENT_ID!,
      clientSecret: process.env.DISCORD_CLIENT_SECRET!
    },
    apple: {
      clientId: process.env.APPLE_CLIENT_ID!,
      clientSecret: process.env.APPLE_CLIENT_SECRET!
    }
  }
})
```

### User flow

1. Click event RSVP link
2. "Sign in to RSVP" → Google/Discord/Apple buttons
3. One-tap OAuth (if already logged in), or quick auth flow
4. Back to form, pre-filled with email from OAuth
5. Submit RSVP

### Post-MVP

- Add magic links as fallback for privacy-conscious users
- Add passkeys (WebAuthn) for returning users
- Consider SMS verification for high-trust roles (medics, legal observers)
- Migrate to OpenAuth if/when it reaches v1.0 (currently beta as of Jan 2025)

### Alternatives considered

- **OpenAuth (SST):** Promising, built by SST team for serverless, standards-based OAuth 2.0. Rejected for MVP because it's still in beta (v0.4.x, Dec 2024) with API being finalized. Will revisit when production-ready.
- **Auth.js v5 (formerly NextAuth):** Large community, many OAuth providers. Rejected because v5 is still in beta (long beta cycle), now "part of Better Auth" (unclear future), not serverless-first.
- **Lucia:** Simple, lightweight auth library. Rejected because it's being deprecated (March 2025), creator recommending migration to Better Auth.
- **Auth0/Clerk:** Enterprise features we don't need, recurring SaaS costs ($25+/month), vendor lock-in. Better Auth gives us OAuth + session management with zero recurring cost and full control.

**Why not magic links for MVP?**
Too slow (email delivery lag), too much friction (app-switching), terrible mobile UX. Magic links are a privacy feature, not an accessibility feature. We can add them post-MVP for users who need them.

## Async Jobs & Fan-out

**Decision:** SQS + Lambda workers with outbox pattern for reliable message delivery.

### Architecture

**HTTP API (Next.js API Routes):**
- RSVP submission
- Event creation
- Role assignment
- Check-in submission
- Announcement creation (writes to outbox, enqueues to SQS)

**Async Workers (Lambda functions consuming SQS):**
- Announcement fan-out (Discord, Email, SMS delivery)
- Retry logic for failed deliveries
- Scheduled jobs (event reminders, debrief prompts)

### Rationale

- **MVP simplicity:** One app (Next.js) handles web UI + API, rather than separate API service
- **Most operations are simple CRUD:** Next.js API routes are perfect for RSVP/event/role endpoints
- **Async jobs need separation anyway:** Fan-out, retries, and scheduled tasks run as separate Lambda workers (SQS consumers, EventBridge triggers)
- **Can extract API later:** If we add a mobile app or third-party integrations, we can move HTTP endpoints to a separate API service. Start simple.

### Example flow (announcement fan-out)

```
User → Next.js API route → DB (outbox table) → SQS queue → Lambda worker → Discord/Email/SMS
                        ↓
                   Return 202 Accepted
```

### SST Setup

```ts
// sst.config.ts
const fanoutQueue = new sst.aws.Queue("FanoutQueue")

const fanoutWorker = new sst.aws.Function("FanoutWorker", {
  handler: "packages/workers/announcement-fanout.handler",
  link: [db, fanoutQueue]
})

fanoutQueue.subscribe(fanoutWorker.arn)

const web = new sst.aws.Nextjs("Web", {
  link: [db, fanoutQueue]
})
```

### Outbox Pattern

**Why outbox:**
- Guarantees at-least-once delivery (idempotent retries)
- Decouples API response time from external service latency
- Safe retries if Discord/Twilio/SES is down

**Database schema:**
```ts
export const outbox = pgTable('outbox', {
  id: uuid('id').primaryKey().defaultRandom(),
  eventType: text('event_type').notNull(), // 'announcement.send'
  payload: jsonb('payload').notNull(),
  status: text('status').notNull(), // 'pending', 'processing', 'completed', 'failed'
  attempts: integer('attempts').default(0),
  createdAt: timestamp('created_at').defaultNow(),
  processedAt: timestamp('processed_at')
})
```

**API route (enqueue):**
```ts
// apps/web/app/api/announcements/route.ts
export async function POST(request: Request) {
  const data = await request.json()

  // Write to outbox
  const [outboxEntry] = await db.insert(outbox).values({
    eventType: 'announcement.send',
    payload: data,
    status: 'pending'
  }).returning()

  // Enqueue to SQS
  await sqs.send(new SendMessageCommand({
    QueueUrl: process.env.FANOUT_QUEUE_URL,
    MessageBody: JSON.stringify({ outboxId: outboxEntry.id })
  }))

  return Response.json({ id: outboxEntry.id }, { status: 202 })
}
```

**Worker (process):**
```ts
// packages/workers/announcement-fanout.ts
export async function handler(event: SQSEvent) {
  for (const record of event.Records) {
    const { outboxId } = JSON.parse(record.body)

    // Mark as processing
    await db.update(outbox)
      .set({ status: 'processing' })
      .where(eq(outbox.id, outboxId))

    try {
      const [entry] = await db.select().from(outbox).where(eq(outbox.id, outboxId))

      // Send to Discord, Email, SMS
      await sendAnnouncement(entry.payload)

      // Mark as completed
      await db.update(outbox)
        .set({ status: 'completed', processedAt: new Date() })
        .where(eq(outbox.id, outboxId))
    } catch (error) {
      // Mark as failed, increment attempts
      await db.update(outbox)
        .set({
          status: 'failed',
          attempts: sql`${outbox.attempts} + 1`
        })
        .where(eq(outbox.id, outboxId))

      // Re-throw to trigger SQS retry
      throw error
    }
  }
}
```

### Scheduled Jobs (EventBridge)

For recurring tasks (daily reminders, debrief prompts):

```ts
// sst.config.ts
const reminderWorker = new sst.aws.Function("ReminderWorker", {
  handler: "packages/workers/send-reminders.handler"
})

new sst.aws.Cron("DailyReminders", {
  schedule: "cron(0 9 * * ? *)", // 9am daily
  job: reminderWorker
})
```

### Alternative considered

- **Separate API service (API Gateway + Lambda):** Cleaner separation, easier to add mobile app. Rejected for MVP because it adds deployment complexity and boilerplate (API Gateway events, response formats). Can revisit if we need third-party API access or multi-platform clients.

---

**Related:**
- [Infrastructure](./infrastructure.md) for database and SST setup
- [Integrations](./integrations.md) for Discord, Email, SMS implementation
- [Observability](./observability.md) for monitoring worker failures
