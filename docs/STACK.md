# Stack & Tooling Decisions

This document captures the technical stack choices for NewPlatform, including the rationale behind each decision.

## Core Stack

### Runtime: Node.js (LTS)

**Decision:** Use Node.js LTS as the runtime for both local development and AWS Lambda production.

**Rationale:**
- Maximum AWS Lambda + SST v3 compatibility (native runtime, no custom layers or containers)
- Every SST v3 example, component, and tutorial assumes Node.js
- Largest ecosystem for integrations (Discord, email providers, Twilio, etc.)
- Battle-tested libraries for production use
- Contributors are most likely to know Node.js

**Alternatives considered:**
- **Bun:** Appealing toolchain (fast installs, native TS, built-in test runner) but requires Docker containers for Lambda deployment, adding complexity. SST doesn't have first-class Bun support. Could revisit if:
  - Bun gains native SST support
  - Lambda cold starts become a measured bottleneck
  - Bun ecosystem matures significantly
- **Deno:** Beautiful runtime with native TS and security model, but AWS Lambda doesn't support it natively and SST v3 isn't designed for it. Would require Deno Deploy (leaving AWS) or custom runtimes. Not worth fighting the stack.

### Package Manager: pnpm

**Decision:** Use `pnpm` for package management.

**Rationale:**
- Faster than npm (disk-space efficient via content-addressable store + symlinks)
- Workspace support for monorepo structure (`/apps`, `/packages`)
- Strict dependency resolution (prevents phantom dependencies)
- Uses standard `node_modules` (compatible with all tooling)
- Actively maintained and growing adoption
- Drop-in replacement for npm (SST examples use npm, just swap commands)

**Alternatives considered:**
- **npm:** Default choice, works fine, but slower installs and no disk deduplication
- **Yarn Classic (v1):** Frozen/maintenance mode, no future development
- **Yarn Berry (v2+):** Plug'n'Play (PnP) breaks compatibility with many tools; would require `nodeLinker: "node-modules"` workaround, losing the benefits. Adds config complexity for no gain with SST.

### TypeScript Tooling

**Development workflow:**

SST handles TypeScript execution and bundling:
- **`sst dev`** — Local dev with live reloading (replaces `tsx watch` or similar)
- **`sst deploy`** — Builds and deploys (uses esbuild internally for bundling)

**Additional tooling:**

```json
{
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-next": "^14.2.0",        // Next.js recommended rules
    "eslint-plugin-jsx-a11y": "^6.9.0",    // Accessibility linting
    "eslint-config-prettier": "^9.1.0",    // Disable ESLint formatting rules
    "prettier": "^3.2.5",                   // Code formatting
    "typescript": "^5.7.2",                 // Type checking
    "vitest": "^2.1.8"                      // Unit testing (fast, Jest-compatible API)
  }
}
```

**Typical package.json scripts:**

```json
{
  "scripts": {
    "dev": "sst dev",
    "deploy": "sst deploy",
    "test": "vitest",
    "test:e2e": "playwright test",
    "typecheck": "tsc --noEmit",
    "lint": "eslint . --ext .ts,.tsx",
    "format": "prettier --write ."
  }
}
```

**Configuration:**

```js
// .eslintrc.js
module.exports = {
  extends: [
    'next/core-web-vitals',        // Next.js recommended rules
    'plugin:jsx-a11y/recommended', // Accessibility rules
    'prettier'                      // Disable formatting rules that conflict with Prettier
  ],
  rules: {
    'no-console': ['warn', { allow: ['warn', 'error'] }], // Use Pino logger instead
  }
}

// .prettierrc.js
module.exports = {
  semi: false,
  singleQuote: true,
  trailingComma: 'es5'
}
```

**Common commands:**
- `pnpm dev` → `sst dev` — Run infrastructure + app locally with hot reload
- `pnpm test` → `vitest` — Unit tests with built-in TypeScript support
- `pnpm typecheck` → `tsc --noEmit` — Type checking (SST doesn't do this automatically)
- `pnpm lint` → `eslint . --ext .ts,.tsx` — Linting (TypeScript, React, Next.js, accessibility)
- `pnpm format` → `prettier --write .` — Code formatting

**Rationale:**
- **SST does bundling/transpilation:** Don't need `tsx`, `ts-node`, or manual esbuild config
- **Type checking is separate:** SST doesn't type-check (for speed), so run `tsc --noEmit` in CI
- **vitest for unit tests:** Fast (uses esbuild), Jest-compatible API, built-in TS support
- **ESLint + Prettier:** Battle-tested, massive ecosystem, Next.js has official config
  - Next.js-specific rules (`eslint-config-next`)
  - Accessibility rules (`eslint-plugin-jsx-a11y`) — critical for "accessibility-first" product
  - React hooks rules (built into `next/core-web-vitals`)
- **Why not Biome?** Biome (Rust-based, faster, one tool) is appealing but lacks Next.js-specific rules, accessibility plugins, and mature React ecosystem. For MVP, ESLint's ecosystem wins over Biome's speed (2-3 seconds vs 200ms on small codebase doesn't matter).

**What you DON'T need:**
- `tsx` or `ts-node` (SST handles TypeScript execution)
- `esbuild` or `webpack` config (SST bundles for you)
- `nodemon` or similar (SST dev has live reload built-in)

## Infrastructure

### Deployment: SST v3

**Decision:** Use [SST v3](https://sst.dev) for infrastructure-as-code and deployment.

**Rationale:**
- TypeScript-native infrastructure definitions
- Seamless local dev (`sst dev`) with live Lambda invocations
- Component-based approach (simpler than raw CDK)
- Handles Lambda bundling, environment variables, secrets management
- Per-PR preview environments are straightforward

**Workflows:**
- Local dev: `sst dev`
- Deploy: `sst deploy`
- Infra code lives in `/sst.config.ts` and `/infra/**`

### Cloud Platform: AWS

**Decision:** AWS for all infrastructure (Lambda, RDS, SQS, EventBridge, etc.)

**Rationale:**
- SST v3 is built for AWS (Lambda, DynamoDB, RDS, etc.)
- Want everything in our AWS account for:
  - Cost tracking
  - Data residency control
  - VPC isolation (if needed later)
  - Compliance (audit trails in CloudWatch)

### Database: Aurora Serverless v2 (Production) + Neon (PR Previews)

**Decision:** Hybrid database strategy — Aurora for production, Neon branches for PR previews.

**Production: Aurora Serverless v2 + RDS Proxy**

- **Aurora Serverless v2:** Auto-scaling Postgres in your AWS account
- **RDS Proxy:** Connection pooling for Lambda functions
- **Cost:** ~$54/month (Aurora $43 + Proxy $11)

**Why Aurora for production:**
- All production data stays in our AWS account (compliance, control)
- Auto-scaling for future growth
- SST v3 first-class support via `aws.postgres()` component
- Proven reliability for production workloads

**RDS Proxy rationale:**
- Zero-config connection pooling (no per-Lambda tuning)
- Prevents connection exhaustion (90 max connections shared across API + workers)
- Automatic failover if we add read replicas
- IAM authentication option
- $11/month for simplicity is worth it

**PR Previews: Neon Branches**

- **Neon branches:** Instant database branches (copy-on-write) via SST's `@sst-provider/neon`
- **Cost:** $19/month for unlimited branches
- **True isolation:** Each PR gets its own database (no data conflicts)
- **Instant creation:** No spin-up time (vs 1-2 min for Aurora)
- **Automatic cleanup:** SST destroys branch when PR closes

**Why Neon for previews:**
- **Cost:** $19/month unlimited vs $54/month per Aurora instance (5 PRs = $270 Aurora vs $19 Neon)
- **Speed:** Instant branch creation, no waiting for database provisioning
- **True isolation:** Each PR has clean database state, independent schema migrations
- **SST-managed:** No manual API calls, SST handles branch lifecycle

**SST Configuration:**

```ts
// sst.config.ts
export default $config({
  app(input) {
    return {
      name: "newplatform",
      removal: input?.stage === "production" ? "retain" : "remove",
    }
  },
  async run() {
    const isProd = $app.stage === "production"

    let db

    if (isProd) {
      // Production: Aurora in your AWS account
      db = new sst.aws.Postgres("Database", {
        engine: "postgres15.5",
        scaling: {
          min: "0.5 ACU",
          max: "2 ACU"
        },
        proxy: true // RDS Proxy for connection pooling
      })
    } else {
      // PR previews: Neon branch (SST-managed)
      const neon = await import("@sst-provider/neon")

      const branch = new neon.Branch("PreviewBranch", {
        projectId: process.env.NEON_PROJECT_ID!,
        name: $app.stage, // "pr-42", "dev", etc.
      })

      const endpoint = new neon.Endpoint("PreviewEndpoint", {
        projectId: process.env.NEON_PROJECT_ID!,
        branchId: branch.id,
      })

      const database = new neon.Database("PreviewDB", {
        projectId: process.env.NEON_PROJECT_ID!,
        branchId: branch.id,
        name: "newplatform",
      })

      db = {
        url: endpoint.connectionString,
        // ... resource linking for SST
      }
    }

    new sst.aws.Nextjs("Web", {
      link: [db],
      environment: {
        DATABASE_URL: db.url
      }
    })
  }
})
```

**Deployment workflow:**

```bash
# Production
pnpm sst deploy --stage production  # Uses Aurora

# PR preview
pnpm sst deploy --stage pr-42  # Creates Neon branch "pr-42"

# Cleanup (when PR closes)
pnpm sst remove --stage pr-42  # Destroys Neon branch
```

**Total cost:**
- Production Aurora + Proxy: $54/month
- Neon (unlimited PR branches): $19/month
- **Total: $73/month**

**vs per-PR Aurora:** 5 open PRs × $54 = $270/month

**Trade-offs:**
- **Preview data in Neon's AWS account:** Not in your account, but acceptable for ephemeral preview data
- **Two database providers:** Aurora + Neon adds slight complexity, but SST abstracts it well
- **Production data stays in your AWS account:** Where it matters

**Alternatives considered:**
- **Aurora for all environments:** True, but $54/month per PR preview is prohibitively expensive ($270+/month for 5 PRs)
- **Shared staging Aurora for all PRs:** Cheap ($54/month total), but no isolation (PRs can conflict, migrations tricky)
- **Plain RDS Postgres:** Cheaper than Aurora (~$15/month), but no auto-scaling and still expensive per-PR
- **Neon for production too:** Preview data in their account is fine, but production data should stay in ours

### Schema Migrations

**Decision:** Use **Drizzle ORM** for schema management and migrations.

**Rationale:**
- **TypeScript-native schema:** Define schema in TypeScript, not SQL or separate DSL
- **Auto-generate migrations:** `drizzle-kit generate:pg` diffs schema and creates SQL migration files
- **Type-safe queries:** Autocomplete and type checking for database queries
- **Zod integration:** Use `drizzle-zod` to generate validation schemas from database schema (single source of truth)
- **Lightweight:** Smaller bundle than Prisma (better for Lambda cold starts)
- **Serverless-friendly:** Built for edge functions and Lambda
- **Review-able migrations:** Generated SQL files can be reviewed before applying

**Workflow:**

1. **Update schema:**
   ```ts
   // packages/db/schema.ts
   export const events = pgTable('events', {
     id: uuid('id').primaryKey().defaultRandom(),
     title: text('title').notNull(),
     scheduledAt: timestamp('scheduled_at').notNull(),
   })
   ```

2. **Generate migration:**
   ```bash
   pnpm drizzle-kit generate:pg
   # Creates migration file in packages/db/migrations/
   ```

3. **Review generated SQL** (commit to git)

4. **Run migration:**
   ```bash
   pnpm migrate  # Runs migration script
   ```

**SST Integration:**

Migrations run per-stack (dev, staging, prod, PR previews):

- **Local dev (`sst dev`):** Run migrations on startup via hook or manual script
- **CI/CD:** Run migrations in CI before `sst deploy`:
  ```yaml
  - name: Run migrations
    run: pnpm migrate
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
  - name: Deploy
    run: pnpm sst deploy
  ```

**Migration script example:**
```ts
// packages/db/migrate.ts
import { drizzle } from 'drizzle-orm/node-postgres'
import { migrate } from 'drizzle-orm/node-postgres/migrator'
import { Pool } from 'pg'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })
const db = drizzle(pool)
await migrate(db, { migrationsFolder: './migrations' })
```

**Validation (Drizzle + Zod):**

Use `drizzle-zod` to generate Zod schemas from Drizzle tables:

```ts
// packages/db/schema.ts
import { createInsertSchema, createSelectSchema } from 'drizzle-zod'
import { z } from 'zod'

export const insertEventSchema = createInsertSchema(events, {
  title: z.string().min(1).max(200),
  scheduledAt: z.coerce.date()
})

export const selectEventSchema = createSelectSchema(events)

// Type inference
export type InsertEvent = z.infer<typeof insertEventSchema>
export type Event = z.infer<typeof selectEventSchema>
```

**Benefits:**
- Single source of truth (Drizzle schema → Zod validation)
- Runtime validation + compile-time types stay in sync
- Can refine/override fields with custom Zod validation

**Alternatives considered:**
- **Kysely:** Type-safe query builder with built-in migrations. More SQL control (you write migrations manually), but more boilerplate. Valid if you don't trust auto-generated migrations.
- **Prisma:** Most mature ORM, polished migration workflow, Prisma Studio GUI. Rejected because of heavy bundle size (bad for Lambda cold starts) and opinionated workflow.
- **Raw SQL + migration runner:** Maximum control, minimal dependencies. Rejected because no type safety and manual type-sync burden.

### Auth & Jobs

**Auth (MVP):**

Use **Better Auth** with OAuth providers (Google, Discord, Apple).

**Providers:**
- Google (most common, works on all phones)
- Discord (organizers already use this for coordination)
- Apple (required for iOS users who don't want Google)

**Rationale:**
- **Accessibility over security:** OAuth is fast, mobile-friendly, and leverages existing sessions. People are already logged into Google/Discord on their phones.
- **Consistent with threat model:** We're not promising privacy. OAuth doesn't compromise a position we're not taking.
- **Meet people where they are:** Target users already have these accounts.
- **Better UX than magic links:** No waiting for email, no app-switching, works offline (if already authenticated).

**Why Better Auth:**
- **Production-ready:** Stable (not beta), actively maintained, growing community
- **Modern successor:** Absorbing Auth.js (formerly NextAuth) and Lucia communities as both transition/deprecate
- **Type-safe DX:** Built for modern TypeScript projects, clear docs
- **Drizzle integration:** First-class adapter for our Drizzle + Postgres stack
- **Built-in security:** Rate limiting, password policies, MFA support (for post-MVP)
- **Works with SST + Next.js:** No special SST integration needed—just works with Lambda + Next.js API routes

**Implementation:**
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

**User flow:**
1. Click event RSVP link
2. "Sign in to RSVP" → Google/Discord/Apple buttons
3. One-tap OAuth (if already logged in), or quick auth flow
4. Back to form, pre-filled with email from OAuth
5. Submit RSVP

**Post-MVP:**
- Add magic links as fallback for privacy-conscious users
- Add passkeys (WebAuthn) for returning users
- Consider SMS verification for high-trust roles (medics, legal observers)
- Migrate to OpenAuth if/when it reaches v1.0 (currently beta as of Jan 2025)

**Alternatives considered:**
- **OpenAuth (SST):** Promising, built by SST team for serverless, standards-based OAuth 2.0. Rejected for MVP because it's still in beta (v0.4.x, Dec 2024) with API being finalized. Will revisit when production-ready.
- **Auth.js v5 (formerly NextAuth):** Large community, many OAuth providers. Rejected because v5 is still in beta (long beta cycle), now "part of Better Auth" (unclear future), not serverless-first.
- **Lucia:** Simple, lightweight auth library. Rejected because it's being deprecated (March 2025), creator recommending migration to Better Auth.
- **Auth0/Clerk:** Enterprise features we don't need, recurring SaaS costs ($25+/month), vendor lock-in. Better Auth gives us OAuth + session management with zero recurring cost and full control.

**Why not magic links for MVP?**
Too slow (email delivery lag), too much friction (app-switching), terrible mobile UX. Magic links are a privacy feature, not an accessibility feature. We can add them post-MVP for users who need them.

**Async jobs / fan-out:**
- SQS + Lambda (or EventBridge)
- Use outbox pattern (database table → queue) for reliable retries
- Ensures announcement fan-out is safe and idempotent

## Frontend

### Framework: Next.js (App Router)

**Decision:** Next.js (App Router) for the web app, deployed on AWS via SST.

**Rationale:**
- **Public event RSVP links need good preview cards.** When organizers share event links on Discord/Twitter/WhatsApp, SSR ensures rich previews (event title, date, description) instead of blank loading states. This increases RSVP conversion.
- **SST has first-class Next.js support** via `sst.aws.Nextjs` component. Path of least resistance.
- **Mix SSR and CSR:** Use Server Components for public pages (SEO/previews), client-heavy React for authenticated dashboards.
- **React ecosystem:** Most common skill among potential contributors.
- **Built-in routing, code splitting, image optimization:** Less boilerplate than assembling these pieces manually.

**Alternatives considered:**
- **Vite + React SPA (CSR only):** Simpler deployment (static files to S3), cheaper (no compute per request), clearer frontend/backend separation. But: no SSR means bad preview cards for public event links, which hurts RSVP conversion. Could work if we built a separate tiny SSR service just for event pages, but that's more complex than just using Next.js.
- **Remix:** Cleaner SSR mental model (loader/action functions), better form handling. SST supports it via `sst.aws.Remix`. Valid alternative if Next.js server/client boundary becomes painful. Smaller ecosystem though.

**Deployment:**
```ts
// sst.config.ts
new sst.aws.Nextjs("Web", {
  path: "./apps/web",
  environment: {
    DATABASE_URL: db.url,
  }
})
```

SST deploys Next.js to Lambda (or containers for App Router streaming), CloudFront in front.

### Testing: Playwright

**Decision:** Use Playwright for end-to-end tests.

**Rationale:**
- Modern, fast, cross-browser support
- Better DX than Selenium/Cypress
- Role-based selectors (`getByRole`, `getByLabel`) encourage accessible markup
- SST can spin up ephemeral preview envs for E2E testing in CI

**Approach:**
- Keep an MVP smoke suite: create event → RSVP → assign role → send announcement → check-in → debrief
- Run against production build of Next.js app (not dev server)
- Capture trace/screenshot/video on failure in CI

## File Storage

**Decision:** S3 with presigned URLs for uploads, two buckets (public + private).

**Architecture:**

1. **Public bucket + CloudFront CDN**
   - Event images (used in preview cards)
   - Campaign logos, banners
   - Public downloadable assets (flyers)
   - CloudFront CDN for fast global delivery

2. **Private bucket**
   - Training materials (PDFs, docs)
   - Role checklists
   - Volunteer credentials (medic certs, legal observer proof)
   - Announcement attachments (workspace-only)
   - Access via presigned URLs (short-lived, user-specific)

**Upload mechanism: Presigned URLs**

Client requests presigned URL from API → Uploads directly to S3 → Saves file key to database

**Why presigned URLs over proxy upload:**
- **Scalable:** No Lambda payload limits (6MB sync, 250MB async), S3 handles any file size
- **Cheap:** No Lambda execution costs for uploads, just S3 PUT ($0.005 per 1000 requests)
- **Fast:** File doesn't pass through Lambda, direct to S3

**Upload flow:**
```ts
// 1. API route generates presigned URL
export async function POST(request: Request) {
  const { filename, contentType, isPublic } = await request.json()

  const bucket = isPublic ? process.env.PUBLIC_BUCKET : process.env.PRIVATE_BUCKET
  const key = `uploads/${userId}/${Date.now()}-${filename}`

  const command = new PutObjectCommand({
    Bucket: bucket,
    Key: key,
    ContentType: contentType,
  })

  const uploadUrl = await getSignedUrl(s3Client, command, { expiresIn: 300 })
  return Response.json({ uploadUrl, fileKey: key })
}

// 2. Client uploads directly to S3
await fetch(uploadUrl, {
  method: 'PUT',
  body: fileBlob,
  headers: { 'Content-Type': 'image/jpeg' }
})

// 3. Save fileKey to database
await db.insert(events).values({ title: 'Event', imageUrl: fileKey })
```

**Download flow (private files):**
```ts
// Generate short-lived presigned download URL
const command = new GetObjectCommand({
  Bucket: process.env.PRIVATE_BUCKET,
  Key: fileKey
})

const downloadUrl = await getSignedUrl(s3Client, command, { expiresIn: 300 })
return Response.json({ downloadUrl })
```

**File validation:**
- **Client-side:** File type (images, PDFs), size limits (5-10MB)
- **Server-side:** Content-Type check, file size validation
- **No virus scanning for MVP** (expensive, overkill unless handling untrusted uploads at scale)

**Image optimization:**

Next.js `<Image>` component with CloudFront remote pattern:
```ts
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: cdn.domain, // CloudFront domain
      }
    ]
  }
}
```

**SST configuration:**
```ts
const publicBucket = new sst.aws.Bucket("PublicFiles", {
  public: true,
  transform: {
    bucket: {
      cors: [{
        allowedHeaders: ["*"],
        allowedMethods: ["GET", "PUT", "POST"],
        allowedOrigins: ["*"],
        maxAge: 3000
      }]
    }
  }
})

const privateBucket = new sst.aws.Bucket("PrivateFiles")

const cdn = new sst.aws.Cdn("CDN", {
  origins: [{ domainName: publicBucket.domain }]
})

const web = new sst.aws.Nextjs("Web", {
  link: [publicBucket, privateBucket, cdn]
})
```

**File size limits:**
- Event images: 5MB max
- PDFs (training materials): 10MB max
- Credentials: 5MB max

**Cost estimate:**
- S3 storage: $0.023/GB/month (first 50TB)
- S3 PUT requests: $0.005 per 1000
- CloudFront data transfer: $0.085/GB (first 10TB/month)
- **Realistic MVP cost:** < $5/month for storage + bandwidth

**Alternatives considered:**
- **Proxy upload through Lambda:** Simpler client code, but Lambda payload limits (6MB), slower, more expensive. Rejected because presigned URLs scale better.
- **UploadThing:** Drop-in file upload library with UI components. Free tier (2GB storage/bandwidth), $10/month after. Rejected because files stored in their S3 (vendor lock-in), not cost-effective when we're already on AWS.

## Integrations

### MVP integrations (broadcast-only):

**Decision:** Multi-channel notification strategy with volunteer choice.

**Channels:**

1. **Email (required)** - AWS SES
   - Use case: Event invites, role confirmations, reminders, debriefs
   - Cost: ~$0 (SES: $0.10 per 1000 emails, free tier covers MVP)
   - Required for RSVP (primary identifier)

2. **SMS (optional, opt-in)** - Twilio
   - Use case: Urgent updates, check-in codes, day-of coordination
   - Cost: ~$0.01/message ($8.90 per 1000 messages including phone number rental)
   - Volunteers opt-in during RSVP

3. **Discord (optional)** - Webhook or bot
   - Use case: Real-time coordination (for volunteers already in Discord server)
   - Cost: $0
   - Self-reported during RSVP, no forced platform adoption

**Rationale:**
- **No platform coercion:** Volunteers aren't forced to join Discord for urgent notifications
- **Accessibility over security:** SMS works on any phone, no app/data plan required
- **Right channel for the job:** Email for non-urgent, SMS for urgent, Discord for real-time
- **Volunteer choice:** Opt-in model respects preferences and privacy

**SMS Provider Decision: Twilio**

**Why Twilio over AWS SNS:**
- **Better deliverability:** Established carrier relationships, dedicated phone number, better spam filtering
- **Simpler setup:** Buy number → get API keys → done (vs SNS + Pinpoint configuration)
- **Reply handling:** Can receive replies if needed (SNS direct publish cannot)
- **A2P 10DLC support:** Can register for verified sender status and higher throughput
- **Better debugging:** Twilio console has clearer delivery logs and error messages
- **Negligible cost difference:** ~$2.45/month more for 1000 messages, worth it for reliability

**Implementation comparison:**

```ts
// Twilio (simpler, better deliverability)
import twilio from 'twilio'

const client = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
)

await client.messages.create({
  to: phoneNumber,
  from: process.env.TWILIO_PHONE_NUMBER,
  body: message
})

// AWS SNS (cheaper, worse deliverability without Pinpoint)
import { SNSClient, PublishCommand } from '@aws-sdk/client-sns'

const sns = new SNSClient({ region: process.env.AWS_REGION })
await sns.send(new PublishCommand({
  PhoneNumber: phoneNumber,
  Message: message,
  MessageAttributes: {
    'AWS.SNS.SMS.SMSType': {
      DataType: 'String',
      StringValue: 'Transactional'
    }
  }
}))
```

**Cost analysis (1000 messages/month):**
- Twilio: $1/month (phone) + $7.90 (messages) = **$8.90**
- SNS direct: $0 (no phone) + $6.45 (messages) = **$6.45** (poor deliverability)
- SNS + Pinpoint: $2/month (phone) + $6.45 (messages) = **$8.45** (complex setup)

**Migration path:** If cost becomes an issue at scale (>10k messages/month), migrate to AWS SNS + Pinpoint.

**Consent model:**
```ts
// RSVP form
{
  email: string // Required
  phone?: string // Optional
  smsOptIn: boolean // Explicit consent for SMS
  inDiscord: boolean // Self-reported
}
```

### Non-MVP (deferred):
- Two-way chat bridging (Discord/Matrix) — only if we accept operating chat infrastructure + moderation
- WhatsApp (constrained by platform policies)
- Signal (human-in-the-loop workflows: copy/paste templates, store admin-provided invite links)
- Native mobile push notifications (requires React Native app)

## Payments & Cost Tracking

**Decision:** Platform donations via Stripe + cost tracking per workspace.

**MVP scope:**
1. **Platform donations** (priority) - Allow individuals to donate to sustain the platform
2. **Cost tracking** - Track per-workspace costs (SMS, email usage) and display accumulated costs vs donations

**Deferred for post-MVP:**
- Stripe Connect for workspace fundraising
- Storage cost tracking (S3 usage per workspace)
- Automated billing/payment required for high-usage workspaces

### Philosophy

**Key principles:**
- **Never block access:** Platform is free at the point of use, regardless of donation status
- **Transparency:** Show workspaces their accumulated costs (SMS, email, storage)
- **Soft-ask donations:** Suggest donations when workspace costs exceed donations received
- **Subsidize mutual aid:** Accept that some workspaces will never donate (by design)
- **Simplicity:** No complex billing, no forced tiers, no paywalls

**Donation UX:**
- "This workspace has incurred $12.50 in messaging costs. Donate to help sustain the platform?"
- One-time donation via Stripe Checkout (no recurring subscriptions for MVP)
- Track donations at workspace level, not user level (organizers donate on behalf of workspace)

### Database Schema

```ts
// packages/db/schema.ts
import { pgTable, uuid, decimal, text, timestamp, jsonb } from 'drizzle-orm/pg-core'

// Track per-workspace costs (SMS, email, storage)
export const costEvents = pgTable('cost_events', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id),
  type: text('type').notNull(), // 'sms', 'email', 'storage'
  amount: decimal('amount', { precision: 10, scale: 4 }).notNull(), // $0.0079 per SMS
  metadata: jsonb('metadata'), // { phoneNumber, messageId, etc. }
  createdAt: timestamp('created_at').defaultNow().notNull()
})

// Track donations to the platform
export const donations = pgTable('donations', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').references(() => workspaces.id), // nullable for platform donations
  amount: decimal('amount', { precision: 10, scale: 2 }).notNull(), // $10.00
  stripePaymentIntentId: text('stripe_payment_intent_id').unique(), // For webhook matching
  donorEmail: text('donor_email'), // From Stripe Checkout
  status: text('status').notNull(), // 'pending', 'succeeded', 'failed'
  createdAt: timestamp('created_at').defaultNow().notNull(),
  completedAt: timestamp('completed_at')
})
```

### Implementation: Cost Tracking

**Track SMS costs when sending via Twilio:**

```ts
// packages/adapters/twilio.ts
import { db, costEvents } from '@/db/schema'
import twilio from 'twilio'
import Decimal from 'decimal.js'

const client = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
)

export async function sendSMS({
  workspaceId,
  to,
  body
}: {
  workspaceId: string
  to: string
  body: string
}) {
  const message = await client.messages.create({
    to,
    from: process.env.TWILIO_PHONE_NUMBER,
    body
  })

  // Track cost (Twilio: ~$0.0079 per SMS in US)
  const cost = new Decimal('0.0079')

  await db.insert(costEvents).values({
    workspaceId,
    type: 'sms',
    amount: cost.toString(),
    metadata: {
      messageId: message.sid,
      to: message.to,
      status: message.status
    }
  })

  return message
}
```

**Track email costs (AWS SES: $0.0001 per email):**

```ts
// packages/adapters/ses.ts
import { db, costEvents } from '@/db/schema'
import { SESClient, SendEmailCommand } from '@aws-sdk/client-ses'
import Decimal from 'decimal.js'

const ses = new SESClient({ region: process.env.AWS_REGION })

export async function sendEmail({
  workspaceId,
  to,
  subject,
  body
}: {
  workspaceId: string
  to: string
  subject: string
  body: string
}) {
  const result = await ses.send(new SendEmailCommand({
    Source: process.env.SES_FROM_EMAIL,
    Destination: { ToAddresses: [to] },
    Message: {
      Subject: { Data: subject },
      Body: { Html: { Data: body } }
    }
  }))

  // Track cost (SES: $0.0001 per email)
  const cost = new Decimal('0.0001')

  await db.insert(costEvents).values({
    workspaceId,
    type: 'email',
    amount: cost.toString(),
    metadata: {
      messageId: result.MessageId,
      to
    }
  })

  return result
}
```

### Implementation: Platform Donations

**Donation flow (Stripe Checkout):**

1. User clicks "Donate" button in workspace dashboard
2. API creates Stripe Checkout session
3. User completes payment
4. Stripe webhook confirms payment
5. Record donation in database

**API route: Create Stripe Checkout session**

```ts
// apps/web/app/api/donate/route.ts
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { db, donations } from '@/db/schema'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
})

export async function POST(request: NextRequest) {
  const { workspaceId, amount } = await request.json()

  // Create pending donation record
  const [donation] = await db.insert(donations).values({
    workspaceId,
    amount: amount.toString(),
    status: 'pending'
  }).returning()

  // Create Stripe Checkout session
  const session = await stripe.checkout.sessions.create({
    mode: 'payment',
    payment_method_types: ['card'],
    line_items: [{
      price_data: {
        currency: 'usd',
        unit_amount: Math.round(amount * 100), // Convert to cents
        product_data: {
          name: 'NewPlatform Donation',
          description: 'Support organizing infrastructure'
        }
      },
      quantity: 1
    }],
    metadata: {
      donationId: donation.id,
      workspaceId
    },
    success_url: `${process.env.APP_URL}/donate/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.APP_URL}/donate/cancelled`
  })

  return NextResponse.json({ checkoutUrl: session.url })
}
```

**Stripe webhook handler:**

```ts
// apps/web/app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { db, donations } from '@/db/schema'
import { eq } from 'drizzle-orm'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
})

export async function POST(request: NextRequest) {
  const body = await request.text()
  const sig = request.headers.get('stripe-signature')!

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (err) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
  }

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object as Stripe.Checkout.Session
    const { donationId } = session.metadata!

    // Update donation status
    await db.update(donations)
      .set({
        status: 'succeeded',
        stripePaymentIntentId: session.payment_intent as string,
        donorEmail: session.customer_details?.email,
        completedAt: new Date()
      })
      .where(eq(donations.id, donationId))
  }

  return NextResponse.json({ received: true })
}
```

### UX: Workspace Dashboard

**Display accumulated costs vs donations:**

```tsx
// apps/web/app/workspace/[id]/page.tsx
import { db, costEvents, donations } from '@/db/schema'
import { eq, sum } from 'drizzle-orm'

export default async function WorkspaceDashboard({ params }: { params: { id: string } }) {
  // Calculate total costs
  const [costs] = await db
    .select({ total: sum(costEvents.amount) })
    .from(costEvents)
    .where(eq(costEvents.workspaceId, params.id))

  // Calculate total donations
  const [donationsTotal] = await db
    .select({ total: sum(donations.amount) })
    .from(donations)
    .where(eq(donations.workspaceId, params.id))
    .where(eq(donations.status, 'succeeded'))

  const totalCosts = parseFloat(costs?.total || '0')
  const totalDonations = parseFloat(donationsTotal?.total || '0')
  const balance = totalDonations - totalCosts

  return (
    <div>
      <h1>Workspace Dashboard</h1>

      <div className="cost-summary">
        <h2>Platform Costs</h2>
        <p>Total costs incurred: ${totalCosts.toFixed(2)}</p>
        <p>Total donations: ${totalDonations.toFixed(2)}</p>
        <p>Balance: ${balance.toFixed(2)}</p>

        {balance < 0 && (
          <div className="donation-prompt">
            <p>This workspace has incurred ${Math.abs(balance).toFixed(2)} more in costs than donations received.</p>
            <p>Consider donating to help sustain the platform.</p>
            <button onClick={() => donate(10)}>Donate $10</button>
            <button onClick={() => donate(25)}>Donate $25</button>
            <button onClick={() => donate(50)}>Donate $50</button>
          </div>
        )}
      </div>
    </div>
  )
}
```

### Cost Estimates

**Typical workspace (moderate usage):**
- 100 RSVPs per month (100 emails @ $0.0001 = $0.01)
- 50 SMS reminders per month (50 × $0.0079 = $0.40)
- 5 announcements to 100 people each (500 emails @ $0.0001 = $0.05)
- **Total monthly cost:** ~$0.50/month

**High-usage workspace (weekly actions):**
- 500 RSVPs per month (500 emails = $0.05)
- 300 SMS updates per month (300 × $0.0079 = $2.37)
- 20 announcements to 200 people each (4000 emails = $0.40)
- **Total monthly cost:** ~$3/month

**Platform sustainability:**
- Target: 10% of workspaces donate (covering costs for remaining 90%)
- Suggested donation: $10-50 one-time
- 100 workspaces × $3/month = $300/month platform costs
- 10 donations × $25 = $250/month → sustainable if we retain donors

### Alternatives Considered

**Stripe Connect for workspace fundraising:**
- Allows workspaces to accept donations directly (platform takes small cut)
- Deferred: Complex setup (onboarding, compliance, tax forms), not MVP priority
- Add post-MVP if workspaces request it

**Required payment for high-usage workspaces:**
- Block access if costs exceed donations by $X
- Rejected: Contradicts "accessibility-first" principle and "never block access" commitment
- Better to subsidize from platform donations and seek grants

**Storage cost tracking:**
- Track S3 storage per workspace (GB-months)
- Deferred: S3 costs are negligible for MVP (< $0.50/month total), add later if needed

## Monitoring & Observability

**Decision:** CloudWatch Logs + Sentry + Pino for structured logging.

**The MVP Stack:**

| Tool | Purpose | Cost | Setup Time |
|------|---------|------|------------|
| **CloudWatch Logs** | Lambda/Next.js logs, debugging | ~$0 (< 5GB free) | 0 min (automatic) |
| **Pino** | Structured JSON logging library | $0 | 5 min |
| **Sentry** | Error tracking, stack traces, alerts | $0 (< 5k errors/mo free tier) | 5 min |
| **CloudWatch Metrics** | Lambda/RDS/SQS metrics | $0 (built-in) | 0 min (automatic) |
| **CloudWatch Alarms** | Alerts for errors/limits | ~$0 (< 10 alarms free) | 10 min |

**Total setup:** ~20 minutes
**Total cost:** $0/month for MVP

---

### Logging: Pino

**Decision:** Use Pino for structured logging.

**Why Pino over alternatives:**
- **Fastest Node.js logger:** Minimal overhead, important for Lambda cold starts
- **Structured JSON by default:** CloudWatch Logs Insights can query JSON fields
- **Child loggers:** Propagate context (requestId, userId) across all logs in a request
- **Works everywhere:** Next.js API routes, Server Components, Lambda workers, migration scripts
- **Lightweight:** ~10KB bundle size
- **Better than Winston:** Faster, smaller, simpler API. Winston is slower (~50KB) and has transports we don't need.
- **Better than AWS Powertools Logger:** Powertools is Lambda-only. Pino works in Next.js too.
- **Better than no library:** Raw `console.log` lacks log levels, structured formatting, context propagation.

**Setup:**
```bash
pnpm add pino
pnpm add -D pino-pretty  # Pretty dev output
```

**Configuration:**
```ts
// packages/shared/logger.ts
import pino from 'pino'

const isDev = process.env.NODE_ENV === 'development'

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',

  // Pretty output in dev, JSON in production
  ...(isDev && {
    transport: {
      target: 'pino-pretty',
      options: {
        colorize: true
      }
    }
  }),

  // Customize JSON format
  formatters: {
    level: (label) => ({ level: label.toUpperCase() })
  },

  // Add base context
  base: {
    service: 'newplatform',
    env: process.env.NODE_ENV
  }
})
```

**Usage pattern (with child loggers for context):**
```ts
// In API route
import { logger } from '@/shared/logger'

export async function POST(request: Request) {
  // Create child logger with request context
  const requestLogger = logger.child({ requestId: crypto.randomUUID() })

  requestLogger.info('RSVP submission started')

  try {
    const data = await request.json()
    requestLogger.info({ eventId: data.eventId }, 'Validating RSVP data')

    const validated = insertRsvpSchema.parse(data)
    await db.insert(rsvps).values(validated)

    requestLogger.info({ rsvpId: validated.id }, 'RSVP saved successfully')
    return Response.json({ success: true })

  } catch (error) {
    requestLogger.error({
      error: error.message,
      stack: error.stack
    }, 'RSVP submission failed')
    throw error
  }
}
```

**Dev output (pino-pretty):**
```
[12:00:00.000] INFO (newplatform): RSVP submission started
    requestId: "abc-123"
[12:00:00.200] INFO (newplatform): RSVP saved successfully
    requestId: "abc-123"
    rsvpId: "rsvp-789"
```

**Production output (JSON, CloudWatch):**
```json
{"level":"INFO","time":1706553600000,"service":"newplatform","requestId":"abc-123","msg":"RSVP submission started"}
{"level":"INFO","time":1706553600200,"service":"newplatform","requestId":"abc-123","rsvpId":"rsvp-789","msg":"RSVP saved successfully"}
```

**CloudWatch Logs Insights queries:**
```
# Find all errors
fields @timestamp, msg, error, stack
| filter level = "ERROR"
| sort @timestamp desc

# Track specific request
fields @timestamp, msg, eventId, rsvpId
| filter requestId = "abc-123"
| sort @timestamp asc
```

---

### Error Tracking: Sentry

**Decision:** Use Sentry for error tracking and alerting.

**Why Sentry over CloudWatch Logs alone:**
- **Aggregates errors:** Shows "this error happened 50 times" instead of 50 log lines
- **Stack traces with source maps:** Actual TypeScript line numbers, not compiled JS
- **Context:** Which user, which event, request data that caused error
- **Alerts:** Slack/email when errors spike
- **Free tier:** 5,000 errors/month (plenty for MVP)

**Setup:**
```bash
pnpm add @sentry/nextjs @sentry/aws-serverless
```

```ts
// sentry.server.config.ts
import * as Sentry from "@sentry/nextjs"

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // Sample 10% of requests for performance monitoring
})
```

```ts
// Lambda workers
import * as Sentry from "@sentry/aws-serverless"

export const handler = Sentry.wrapHandler(async (event) => {
  // Your code - errors auto-captured
})
```

**Cost:** $0 for MVP (free tier), $26/month if exceeding 5k errors/month

---

### Metrics: CloudWatch Metrics

**What you get automatically (no code needed):**
- **Lambda:** Invocations, duration, errors, throttles, cold starts
- **API Gateway:** Requests, latency, 4xx/5xx errors
- **SQS:** Queue depth, messages sent/received, age of oldest message
- **RDS:** Database connections, CPU, storage, read/write IOPS

**Viewing:**
- AWS Console → CloudWatch → Metrics
- Create dashboards (drag-and-drop)

**Custom metrics (optional):**
```ts
import { CloudWatchClient, PutMetricDataCommand } from "@aws-sdk/client-cloudwatch"

const cloudwatch = new CloudWatchClient({})

await cloudwatch.send(new PutMetricDataCommand({
  Namespace: "NewPlatform",
  MetricData: [{
    MetricName: "AnnouncementsSent",
    Value: 1,
    Unit: "Count",
    Dimensions: [{ Name: "Channel", Value: "SMS" }]
  }]
}))
```

**Cost:** First 10 custom metrics free, then $0.30/metric/month

---

### Alerts: CloudWatch Alarms

**Decision:** Set up alarms for critical issues.

**MVP alarms:**
1. **Lambda error rate > 5%** → Alert
2. **SQS queue depth > 100 messages** (stuck jobs) → Alert
3. **RDS connections > 80** (approaching 90 limit) → Alert
4. **API Gateway 5xx errors > 10 in 5 minutes** → Alert

**SST configuration:**
```ts
// SNS topic for alerts
const alertTopic = new aws.sns.Topic("Alerts")

new aws.sns.TopicSubscription("AlertEmail", {
  topic: alertTopic.arn,
  protocol: "email",
  endpoint: "alerts@example.com"
})

// Example alarm: Lambda errors
new aws.cloudwatch.MetricAlarm("FanoutWorkerErrors", {
  comparisonOperator: "GreaterThanThreshold",
  evaluationPeriods: 2,
  metricName: "Errors",
  namespace: "AWS/Lambda",
  period: 300, // 5 minutes
  statistic: "Sum",
  threshold: 10,
  alarmActions: [alertTopic.arn],
  dimensions: {
    FunctionName: fanoutWorker.name
  }
})
```

**Cost:** First 10 alarms free, then $0.10/alarm/month

---

### What We're NOT Doing (MVP)

**Skip these (add post-MVP if needed):**

- ❌ **Datadog/New Relic:** Expensive ($15-100+/month), overkill for MVP. CloudWatch + Sentry covers our needs.
- ❌ **Distributed tracing (AWS X-Ray):** Complex, not needed until debugging cross-service latency issues. Sentry performance monitoring is simpler.
- ❌ **Custom dashboards:** CloudWatch auto-dashboards are sufficient for MVP.
- ❌ **Log aggregation (Elasticsearch/Grafana):** Overkill. CloudWatch Logs Insights handles querying.
- ❌ **Uptime monitoring (Pingdom/UptimeRobot):** CloudWatch alarms on 5xx errors are sufficient.

**Post-MVP considerations:**
- **OpenTelemetry (OTel):** If you have 5+ services and manual log correlation becomes painful, add OTel for distributed tracing. Provides standardized traces across Next.js → Lambda → SQS → Workers with automatic timing. Trade-off: 2-4 hours setup, ~50-100KB bundle size, need OTel backend (AWS X-Ray, Honeycomb, Grafana). For MVP, manual correlation via Pino's `requestId` is sufficient.
- **Sentry performance monitoring:** Already enabled via `tracesSampleRate: 0.1` in config above. Provides basic distributed tracing (Next.js + Lambda) without full OTel complexity. Free tier: 100k performance events/month.
- Custom CloudWatch dashboard for real-time metrics visualization
- AWS X-Ray for distributed tracing (alternative to OTel, AWS-native but vendor lock-in)

---

## CI/CD

**Decision:** GitHub Actions for continuous integration and deployment.

**Why GitHub Actions:**
- ✅ Already where the code is (no separate service)
- ✅ Free for public repos, 2000 minutes/month for private repos
- ✅ SST has good support (examples, documentation)
- ✅ Built-in secrets management
- ✅ Easy PR preview environments
- ✅ OIDC support for AWS (no long-lived credentials)

**Pipeline:**

### On Pull Request:
1. **Lint** (`pnpm lint`)
2. **Type check** (`pnpm typecheck`)
3. **Unit tests** (`pnpm test`)
4. **Deploy preview** (SST deploys to `pr-${number}` stage)
5. **E2E tests** (Playwright against preview environment)
6. **Comment on PR** with preview URL

### On Push to Main:
1. Lint, type check, unit tests (same as PR)
2. **Run migrations** (against production database)
3. **Deploy to production** (SST deploy to `production` stage)

**Key decisions:**

**AWS OIDC (no long-lived credentials):**
```yaml
permissions:
  id-token: write  # Required for OIDC

- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}  # IAM role, not keys
```

Setup: Create GitHub OIDC provider in AWS IAM → Create IAM role → Add role ARN to GitHub secrets. More secure than storing AWS access keys.

**PR previews (ephemeral environments):**
```bash
pnpm sst deploy --stage pr-${{ github.event.pull_request.number }}
```

Each PR gets isolated stack: `pr-42.example.com`, `pr-43.example.com`

Cleanup on PR close:
```yaml
# .github/workflows/cleanup-previews.yml
on:
  pull_request:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - name: Remove preview stack
        run: pnpm sst remove --stage pr-${{ github.event.pull_request.number }}
```

**Migrations before deploy:**
```yaml
- name: Run migrations
  run: pnpm migrate
  env:
    DATABASE_URL: ${{ secrets.PRODUCTION_DATABASE_URL }}

- name: Deploy to production
  run: pnpm sst deploy --stage production
```

Order matters: Migrations first (schema changes), then deploy (expects new schema).

**E2E tests against preview:**
```yaml
e2e-tests:
  needs: deploy-preview  # Wait for preview deployment
  steps:
    - name: Run E2E tests
      run: pnpm test:e2e
      env:
        BASE_URL: https://pr-${{ github.event.pull_request.number }}.example.com
```

**Simplified workflow example:**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test

  deploy-preview:
    if: github.event_name == 'pull_request'
    needs: lint-and-test
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      - run: pnpm install --frozen-lockfile
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: pnpm migrate
        env:
          DATABASE_URL: ${{ secrets.PREVIEW_DATABASE_URL }}
      - run: pnpm sst deploy --stage pr-${{ github.event.pull_request.number }}

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: lint-and-test
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      - run: pnpm install --frozen-lockfile
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: pnpm migrate
        env:
          DATABASE_URL: ${{ secrets.PRODUCTION_DATABASE_URL }}
      - run: pnpm sst deploy --stage production
```

**Required GitHub secrets:**
- `AWS_ROLE_ARN` (for OIDC authentication)
- `PRODUCTION_DATABASE_URL`
- `PREVIEW_DATABASE_URL`
- `SENTRY_DSN`
- OAuth credentials (Google, Discord, Apple client IDs/secrets)
- Twilio credentials

**Cost:**
- Public repo: Free unlimited minutes
- Private repo: 2000 free minutes/month, then $0.008/minute
- Typical usage (10 PRs/week × 5 min each): ~200 min/month (within free tier)

**What we're NOT doing:**
- ❌ **Staging environment:** PR previews are sufficient for testing
- ❌ **Deployment approvals:** Merge to main = auto-deploy (add approvals later if needed)
- ❌ **Matrix builds:** Only targeting Node 20 LTS
- ❌ **Docker builds:** SST handles bundling
- ❌ **Separate CI service** (CircleCI, Jenkins): GitHub Actions does everything we need

**Rollback strategy:**
- **Code rollback:** Revert commit, merge to main, auto-deploys
- **Database rollback:** Write backward-compatible migrations (no breaking schema changes). If migration breaks, restore from RDS snapshot (manual, last resort).

---

## Architecture Patterns

### API Architecture

**Decision:** Use **Next.js API Routes** for HTTP endpoints + **separate Lambda workers** for async jobs.

**HTTP API (Next.js API Routes):**
- RSVP submission
- Event creation
- Role assignment
- Check-in submission
- Announcement creation (writes to outbox, enqueues to SQS)

**Async Workers (Lambda functions consuming SQS):**
- Announcement fan-out (Discord, Email delivery)
- Retry logic for failed deliveries
- Scheduled jobs (event reminders, debrief prompts)

**Rationale:**
- **MVP simplicity:** One app (Next.js) handles web UI + API, rather than separate API service
- **Most operations are simple CRUD:** Next.js API routes are perfect for RSVP/event/role endpoints
- **Async jobs need separation anyway:** Fan-out, retries, and scheduled tasks run as separate Lambda workers (SQS consumers, EventBridge triggers)
- **Can extract API later:** If we add a mobile app or third-party integrations, we can move HTTP endpoints to a separate API service. Start simple.

**Example flow (announcement fan-out):**
```
User → Next.js API route → DB (outbox table) → SQS queue → Lambda worker → Discord/Email
                        ↓
                   Return 202 Accepted
```

**SST setup:**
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

**Alternative considered:**
- **Separate API service (API Gateway + Lambda):** Cleaner separation, easier to add mobile app. Rejected for MVP because it adds deployment complexity and boilerplate (API Gateway events, response formats). Can revisit if we need third-party API access or multi-platform clients.

### Other Patterns

- **Ports and adapters:** Core domain is integration-agnostic; external systems behind adapters
- **Event/outbox pattern:** Fan-out for announcements uses outbox table → queue for safe retries
- **Modular monorepo:**
  - `/apps/web` — Next.js web UI (includes API routes)
  - `/packages/workers` — Lambda workers for async jobs
  - `/packages/domain` — domain models + services
  - `/packages/adapters` — Discord, email, etc.
  - `/packages/db` — schema + migrations

## Why Not X?

**Why not Bun everywhere?**
Bun has a nicer toolchain (fast installs, native TS, built-in test runner), but using it in AWS Lambda requires Docker containers. This adds deployment complexity, slower uploads, and container cold-start overhead. SST doesn't optimize for container deploys. The tooling benefit (maybe 2-3 hours saved over MVP) doesn't justify 15+ hours debugging Bun + SST integration. We can revisit if Bun gains native SST/Lambda support.

**Why not Deno?**
Deno has beautiful native TypeScript and a security model, but AWS Lambda doesn't support it natively and SST v3 isn't designed for it. We'd be fighting the framework. Not worth it.

**Why not Yarn?**
Yarn Classic (v1) is frozen/unmaintained. Yarn Berry (v2+) uses Plug'n'Play by default, which breaks compatibility with many tools unless you configure `nodeLinker: "node-modules"`—at which point you're just using a more complex npm. pnpm gives us speed + disk efficiency without breaking compatibility.

**Why not Vite + React SPA?**
Simpler deployment and cheaper (S3 static hosting), but public event RSVP links would have terrible preview cards when shared on social media. SSR matters for conversion. If we didn't have public-facing pages, SPA would be the right choice.

**Why not Remix?**
Remix has a cleaner SSR model than Next.js and better form handling. It's a valid alternative. We chose Next.js because it has a larger ecosystem, more contributors will know it, and SST examples are Next.js-first. If Next.js server/client boundary becomes painful, Remix is the obvious pivot.

**Why not Neon for database?**
Neon is great for database branching and ephemeral environments, but the database lives in Neon's AWS account, not ours. We want data in our own account for compliance, cost tracking, and control.

**Why Aurora over plain RDS Postgres?**
Aurora is overkill for MVP, but we're optimizing for SST's ephemeral stack model (easy schema migrations, per-PR databases) and future auto-scaling. If cost becomes an issue, downgrading to plain RDS Postgres (~$15/month vs ~$43/month) is straightforward.

## When to Revisit These Decisions

- **If SST gains first-class Bun support:** Reconsider Bun for toolchain DX
- **If Lambda cold starts become a measured bottleneck:** Benchmark Bun containers vs Node runtime
- **If Aurora costs are painful:** Downgrade to plain RDS Postgres or reconsider Neon
- **If we need multi-region or advanced database features:** Aurora's benefits become more relevant
- **If compliance requires data outside AWS:** Reconsider entire cloud strategy

---

**Last updated:** 2026-01-29
**TL;DR:** Node.js + pnpm + SST v3 + Next.js + Aurora + Drizzle + Better Auth + Twilio + Pino + Sentry. Boring, compatible, ships fast.
