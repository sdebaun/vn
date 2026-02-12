# Architecture & Patterns

---

## Monorepo Layout

```
/apps/web           — Next.js web UI (SSR for public pages, client for dashboards)
/apps/api           — tRPC API service (single Lambda)
/packages/workers   — Lambda workers for async jobs
/packages/domain    — Domain models + services
/packages/adapters  — External integrations (email, Discord, SMS, etc.)
/packages/db        — Drizzle schema + migrations
/packages/shared    — Logger, utilities
/docs               — Product and stack documentation
```

---

## Core Patterns

### Ports & Adapters

Domain logic is integration-agnostic. All third-party integrations live in `/packages/adapters`. Swap Twilio for SNS by changing one adapter — domain code never knows.

### Outbox Pattern (for message fan-out)

When an announcement is sent: write to outbox table (transaction-safe) -> enqueue to SQS -> Lambda worker processes and fans out to channels -> mark completed. Guarantees at-least-once delivery and decouples API response from external service latency.

### Type Safety Chain

Single source of truth flows one direction:

```
Drizzle schema -> drizzle-zod -> Zod validation -> tRPC procedures -> Client types
```

Change the schema once, types update everywhere. Impossible for runtime to drift from types.

---

## API Architecture

**tRPC** (single Lambda) for HTTP API + separate **Lambda workers** (SQS consumers) for async jobs.

### Why tRPC

End-to-end type safety, zero codegen, zero fetch boilerplate. Change a Zod schema and TypeScript errors appear in every component that uses it. For a pre-MVP codebase that's iterating daily, this matters more than REST's universality.

When we need REST (webhooks, public API, Zapier): add endpoints alongside tRPC using Hono, or auto-generate from tRPC via `trpc-openapi`.

### tRPC Router Structure

One Lambda, routers split by domain: events, rsvps, workspaces (MVP). Future routers: announcements, notifications, roles, checkins. Each router uses `publicProcedure` or `protectedProcedure` from shared tRPC config.

---

## Technology Decisions & Rejections

Every "why not" in one place. Other docs reference this section instead of duplicating rationale.

### Runtime & Tooling

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **Node.js LTS** over Bun/Deno | Native Lambda support, SST assumes Node, largest ecosystem | SST gains Bun support, or cold starts become measured bottleneck |
| **pnpm** over npm/Yarn | Fast, disk-efficient, strict deps, standard node_modules (no PnP footguns) | Never, unless pnpm stops being maintained |
| **ESLint + Prettier** over Biome | Accessibility plugins (jsx-a11y), mature React/Next.js configs | Biome ships jsx-a11y equivalent |
| **TypeScript strict mode** | No implicit any, Zod for runtime validation | Never |

### Framework & API

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **Next.js App Router** over Remix/Vite SPA | SSR for RSVP preview cards on social media, SST first-class support, larger ecosystem | Next.js server/client boundary becomes painful |
| **tRPC** over REST/GraphQL | Zero codegen, types update instantly, less boilerplate. GraphQL is overkill for CRUD. | Need public REST API (add alongside, don't replace) |
| **Drizzle** over Prisma/Kysely/raw SQL | Lighter Lambda bundle, faster, better Zod integration. Prisma too heavy, raw SQL no type safety. | Never, unless Drizzle stops being maintained |

### Infrastructure

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **SST v3 + AWS** | TypeScript IaC, live local dev, per-PR previews | Never (core commitment) |
| **Aurora Serverless v2** over plain RDS | SST ephemeral stack model, auto-scaling. $54/mo vs $15/mo, worth it for DX. | Aurora costs painful at scale |
| **Neon branches** for PR previews | $19/mo unlimited vs $54/mo per Aurora instance. Preview data in Neon's account acceptable for ephemeral envs. | Never (cost-effective for previews) |
| **RDS Proxy** ($11/mo) | Zero-config connection pooling for Lambda. Prevents connection exhaustion. | Never |
| **Neon NOT for production** | Production data stays in our AWS account for compliance and control | Compliance requirements change |

### Auth & Integrations

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **Better Auth** over Auth.js/Lucia/Auth0 | Production-ready, Drizzle adapter, not beta. Auth.js unclear future, Lucia deprecated, Auth0 costs $25+/mo. | OpenAuth reaches v1.0 |
| **OAuth** (Google/Discord/Apple) over magic links | Faster, mobile-friendly, leverages existing sessions. Magic links are slow and terrible on mobile. | Add magic links later for privacy-conscious users |
| **AWS SES** for email | Already on AWS, 62k emails/month free, simple | Never |
| **Twilio** over AWS SNS for SMS | Better deliverability for verification, clearer errors. Worth $2.45/mo premium. | SMS volume makes SNS cost advantage meaningful |
| **Stripe Checkout** for donations | Pre-built PCI-compliant UI, simple integration. No subscriptions needed yet. | Need recurring donations (add Stripe Billing) |
| **Web push** as primary notification | Free ($0/notification vs SMS $0.0079), rich UX, 93% browser coverage | iOS drops PWA push support (unlikely) |

### Observability

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **Pino** for logging | Fastest Node.js logger, structured JSON, works everywhere (Next.js + Lambda) | Never |
| **Sentry** for errors | Aggregation, source maps, alerts. Free tier (5k errors/mo). | Exceed free tier consistently |
| **CloudWatch** for metrics/alarms | Free built-in Lambda/RDS/SQS metrics, <10 alarms free | Need custom dashboards (add Grafana) |
| **Skip** OTel/Datadog/X-Ray | Overkill until 5+ services. Pino requestId correlation sufficient for MVP. | Multiple services need distributed tracing |

### Testing

| Decision | Rationale | Revisit When |
|----------|-----------|-------------|
| **Playwright** for E2E | Role-based selectors enforce accessible markup, modern DX | Never |
| **vitest** for unit tests | Fast, Jest-compatible API, built-in TS support | Never |

---

## When to Revisit (Consolidated)

Triggers that should prompt re-evaluating a decision:

- **SST + Bun:** If SST ships native Bun support, reconsider runtime
- **Cold starts:** If Lambda cold starts are a measured bottleneck, benchmark alternatives
- **Aurora cost:** If $54/mo is painful, downgrade to plain RDS ($15/mo)
- **Next.js pain:** If server/client boundary becomes a productivity drain, evaluate Remix
- **Public API needed:** Add REST alongside tRPC (Hono or trpc-openapi), don't replace
- **tRPC scaling:** If single Lambda becomes bottleneck, split into per-domain Lambdas
- **Compliance:** If data residency requires non-AWS hosting, reconsider entire cloud strategy
- **OpenAuth v1.0:** Evaluate migration from Better Auth
