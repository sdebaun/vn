# Infrastructure

## Deployment: SST v3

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

## Cloud Platform: AWS

**Decision:** AWS for all infrastructure (Lambda, RDS, SQS, EventBridge, etc.)

**Rationale:**
- SST v3 is built for AWS (Lambda, DynamoDB, RDS, etc.)
- Want everything in our AWS account for:
  - Cost tracking
  - Data residency control
  - VPC isolation (if needed later)
  - Compliance (audit trails in CloudWatch)

## Database: Aurora Serverless v2 (Production) + Neon (PR Previews)

**Decision:** Hybrid database strategy — Aurora for production, Neon branches for PR previews.

### Production: Aurora Serverless v2 + RDS Proxy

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

### PR Previews: Neon Branches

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

### SST Configuration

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

### Deployment workflow

```bash
# Production
pnpm sst deploy --stage production  # Uses Aurora

# PR preview
pnpm sst deploy --stage pr-42  # Creates Neon branch "pr-42"

# Cleanup (when PR closes)
pnpm sst remove --stage pr-42  # Destroys Neon branch
```

### Cost Summary

**Total cost:**
- Production Aurora + Proxy: $54/month
- Neon (unlimited PR branches): $19/month
- **Total: $73/month**

**vs per-PR Aurora:** 5 open PRs × $54 = $270/month

### Trade-offs

- **Preview data in Neon's AWS account:** Not in your account, but acceptable for ephemeral preview data
- **Two database providers:** Aurora + Neon adds slight complexity, but SST abstracts it well
- **Production data stays in your AWS account:** Where it matters

### Alternatives considered

- **Aurora for all environments:** True, but $54/month per PR preview is prohibitively expensive ($270+/month for 5 PRs)
- **Shared staging Aurora for all PRs:** Cheap ($54/month total), but no isolation (PRs can conflict, migrations tricky)
- **Plain RDS Postgres:** Cheaper than Aurora (~$15/month), but no auto-scaling and still expensive per-PR
- **Neon for production too:** Preview data in their account is fine, but production data should stay in ours

## Schema Migrations

**Decision:** Use **Drizzle ORM** for schema management and migrations.

**Rationale:**
- **TypeScript-native schema:** Define schema in TypeScript, not SQL or separate DSL
- **Auto-generate migrations:** `drizzle-kit generate:pg` diffs schema and creates SQL migration files
- **Type-safe queries:** Autocomplete and type checking for database queries
- **Zod integration:** Use `drizzle-zod` to generate validation schemas from database schema (single source of truth)
- **Lightweight:** Smaller bundle than Prisma (better for Lambda cold starts)
- **Serverless-friendly:** Built for edge functions and Lambda
- **Review-able migrations:** Generated SQL files can be reviewed before applying

### Workflow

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

### SST Integration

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

### Migration script example

```ts
// packages/db/migrate.ts
import { drizzle } from 'drizzle-orm/node-postgres'
import { migrate } from 'drizzle-orm/node-postgres/migrator'
import { Pool } from 'pg'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })
const db = drizzle(pool)
await migrate(db, { migrationsFolder: './migrations' })
```

### Validation (Drizzle + Zod)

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

### Alternatives considered

- **Kysely:** Type-safe query builder with built-in migrations. More SQL control (you write migrations manually), but more boilerplate. Valid if you don't trust auto-generated migrations.
- **Prisma:** Most mature ORM, polished migration workflow, Prisma Studio GUI. Rejected because of heavy bundle size (bad for Lambda cold starts) and opinionated workflow.
- **Raw SQL + migration runner:** Maximum control, minimal dependencies. Rejected because no type safety and manual type-sync burden.

---

**Related:**
- [Runtime & Tooling](./runtime-and-tooling.md) for Node.js and pnpm setup
- [CI/CD](./cicd.md) for migration workflow in GitHub Actions
- [Auth & Jobs](./auth-and-jobs.md) for async worker patterns
