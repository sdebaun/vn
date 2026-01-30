# Stack & Tooling Decisions

**Last updated:** 2026-01-30

## Quick Reference

### Core Stack Summary

| Layer                  | Choice                           | Why                                      | Cost               |
| ---------------------- | -------------------------------- | ---------------------------------------- | ------------------ |
| **Runtime**            | Node.js LTS                      | Native Lambda support, largest ecosystem | $0                 |
| **Package Manager**    | pnpm                             | Fast, disk-efficient, monorepo support   | $0                 |
| **Tooling**            | ESLint + Prettier + vitest       | Accessibility plugins, battle-tested     | $0                 |
| **API**                | tRPC                             | End-to-end type safety, zero boilerplate | $0                 |
| **Infrastructure**     | SST v3 + AWS                     | TypeScript-native IaC, local dev story   | Variable           |
| **Database (prod)**    | Aurora Serverless v2 + RDS Proxy | Auto-scaling, connection pooling         | ~$54/mo            |
| **Database (preview)** | Neon branches                    | Unlimited PR databases                   | $19/mo             |
| **ORM**                | Drizzle + Zod                    | Type-safe, lightweight, Zod integration  | $0                 |
| **Auth**               | Better Auth (OAuth)              | Production-ready, Drizzle adapter        | $0                 |
| **Frontend**           | Next.js App Router               | SSR for preview cards, SST support       | Variable           |
| **Testing**            | Playwright                       | Modern E2E, accessibility-friendly       | $0                 |
| **File Storage**       | S3 + CloudFront                  | Presigned URLs, CDN for images           | ~$5/mo             |
| **Email**              | AWS SES                          | Cheap, reliable, AWS-native              | ~$0                |
| **SMS**                | Twilio                           | Better deliverability than SNS           | ~$9/mo             |
| **Payments**           | Stripe Checkout                  | One-time donations, cost tracking        | 2.9% + $0.30       |
| **Logging**            | Pino + CloudWatch                | Structured JSON, fast, works everywhere  | $0                 |
| **Error Tracking**     | Sentry                           | Stack traces, alerts, free tier          | $0 (<5k errors/mo) |
| **CI/CD**              | GitHub Actions                   | Already there, OIDC for AWS, free        | $0 (public repo)   |

**Total fixed costs:** ~$87/month (Aurora $54 + Neon $19 + Twilio $9 + S3/misc $5)

---

## Detailed Documentation

### Runtime & Tooling

See @docs/stack/runtime-and-tooling.md

Node.js LTS, pnpm, TypeScript, ESLint, Prettier, vitest.

**Key decisions:**

- Node.js over Bun/Deno for Lambda compatibility and ecosystem
- pnpm over npm/Yarn for speed and workspace support
- ESLint + Prettier over Biome for accessibility plugins (`jsx-a11y`)

---

### Infrastructure

See @docs/stack/infrastructure.md

SST v3, AWS, Aurora Serverless v2 (production), Neon (PR previews), Drizzle ORM, schema migrations.

**Key decisions:**

- Hybrid database strategy: Aurora for prod ($54/mo), Neon branches for PR previews ($19/mo vs $270/mo for per-PR Aurora)
- RDS Proxy for connection pooling ($11/mo, worth it for simplicity)
- Drizzle ORM with `drizzle-zod` for type-safe queries and validation

---

### Auth & Async Jobs

See @docs/stack/auth-and-jobs.md

Better Auth (OAuth), SQS + Lambda workers, outbox pattern.

**Key decisions:**

- OAuth (Google, Discord, Apple) for accessibility over magic links
- Better Auth over OpenAuth (still beta) and Auth.js (long beta, unclear future)
- Outbox pattern for reliable announcement fan-out

---

### Frontend

See @docs/stack/frontend.md

Next.js App Router, Playwright E2E tests, PWA strategy for mobile.

**Key decisions:**

- Next.js for SSR (rich preview cards for RSVP links shared on social media)
- Playwright for E2E tests (role-based selectors encourage accessible markup)
- PWA for MVP mobile, defer React Native/Expo

---

### File Storage

See @docs/stack/file-storage.md

S3 with presigned URLs, two buckets (public + private), CloudFront CDN.

**Key decisions:**

- Presigned URLs for direct S3 uploads (no Lambda payload limits)
- Public bucket + CloudFront for event images (fast global delivery)
- Private bucket for training materials, credentials (presigned download URLs)

---

### Integrations

See @docs/stack/integrations.md

AWS SES (email), Twilio (SMS), Discord webhooks, multi-channel consent model.

**Key decisions:**

- Multi-channel strategy: Email (required), SMS (opt-in), Discord (optional)
- Twilio over AWS SNS for better SMS deliverability ($2.45/mo difference worth it)
- No platform coercion: volunteers choose their notification channels

---

### Payments & Cost Tracking

See @docs/stack/payments.md

Stripe Checkout (donations), per-workspace cost tracking (SMS, email), soft-ask UX.

**Key decisions:**

- Platform donations (one-time via Stripe), not workspace fundraising (Stripe Connect deferred)
- Track SMS/email costs per workspace, display in dashboard
- Never block access: transparency and soft-asks, subsidize mutual aid

---

### Observability

See @docs/stack/observability.md

Pino (structured logging), Sentry (error tracking), CloudWatch (metrics + alarms).

**Key decisions:**

- Pino for fast, structured JSON logging (works in Next.js + Lambda + workers)
- Sentry for error aggregation and stack traces (free tier: 5k errors/mo)
- CloudWatch for metrics and alarms (free built-in metrics, $0 for <10 alarms)
- Skip OTel, Datadog, X-Ray for MVP

---

### CI/CD

See @docs/stack/cicd.md

GitHub Actions, AWS OIDC (no long-lived keys), PR preview deployments, E2E tests in CI.

**Key decisions:**

- GitHub Actions for everything (already there, 2000 free minutes/mo for private repos)
- AWS OIDC for secure credential-less deploys
- Per-PR preview environments via SST stages (`pr-42`, `pr-43`)
- Migrations before deploy, E2E tests against preview env

---

### Architecture & Patterns

See @docs/stack/architecture.md

Monorepo layout, ports & adapters, outbox pattern, API architecture, "Why not X?" rationale.

**Key decisions:**

- Next.js API routes for HTTP, separate Lambda workers for async jobs
- Ports & adapters: domain logic isolated from integrations
- Outbox pattern for reliable message fan-out
- Rationale for rejecting Bun, Deno, Yarn, Remix, Prisma, etc.

---

## Philosophy & Principles

### Accessibility-First

- OAuth over magic links (faster, no email lag, mobile-friendly)
- SMS for urgent updates (works on any phone, no app required)
- Multi-channel consent (volunteers choose how to be reached)
- SSR for RSVP links (rich preview cards increase conversion)
- PWA over native app (no app store friction, instant updates)

### Assume Compromise

- No security theater: explicitly tell users this is "coordination, not secrecy"
- OAuth is fine: we're not promising privacy
- Cost tracking transparency: show workspaces their accumulated costs
- Never block access: soft-ask donations, subsidize mutual aid

### Boring & Compatible

- Node.js over Bun/Deno (native Lambda, largest ecosystem)
- pnpm over Yarn (standard `node_modules`, no PnP footguns)
- ESLint + Prettier over Biome (accessibility plugins matter)
- Next.js over Remix (larger ecosystem, more contributors know it)
- Drizzle over Prisma (lighter, faster, fewer opinions)

### MVP-Appropriate Choices

- Aurora + Neon hybrid (prod data in our account, cheap PR previews)
- CloudWatch + Sentry (free tiers, no vendor lock-in)
- GitHub Actions (already there, no separate CI service)
- Twilio SMS (better deliverability, $2.45/mo difference worth it)
- Skip OTel, X-Ray, Datadog until we have 5+ services

---

## When to Revisit

- **If SST gains first-class Bun support:** Reconsider Bun for toolchain DX
- **If Lambda cold starts become a measured bottleneck:** Benchmark Bun containers
- **If Aurora costs are painful:** Downgrade to plain RDS Postgres (~$15/mo)
- **If Next.js server/client boundary becomes painful:** Migrate to Remix
- **If we add a mobile app:** Extract API to standalone service
- **If OpenAuth reaches v1.0:** Migrate from Better Auth
- **If compliance requires data outside AWS:** Reconsider cloud strategy
- **If we need multi-region or advanced database features:** Aurora benefits matter more

---

## Open Questions

(From [CLAUDE.md](../CLAUDE.md) — answer these as we learn more)

- Which jurisdictions and compliance constraints matter (GDPR/CCPA)?
- What's the stance on SMS providers (cost vs. deliverability trade-offs)?
- What level of bridging is acceptable vs broadcast-only?
- How much data retention do we want by default (auto-expire announcements/logs)?
- What's our initial "workspace trust" model (vouching, manual approval, or none)?

---

## Contributing to Stack Docs

- Keep decisions documented with rationale and alternatives considered
- Update cost estimates as we learn actual usage patterns
- Add "Why not X?" sections when rejecting alternatives
- Link between docs liberally (easy navigation)
- Keep STACK.md (this file) as the entry point / table of contents
- Detailed implementation goes in domain-specific files (`docs/stack/*.md`)
