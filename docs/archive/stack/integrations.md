# Integrations

Covers: authentication, email, SMS, web push, Discord, payments, observability.

For technology rejections and "why not X" rationale, see [architecture.md](./architecture.md).

---

## Authentication: Better Auth

OAuth providers: Google, Discord, Apple. One-tap sign-in for users already logged into these services.

- **Drizzle adapter** for our Postgres stack
- Built-in rate limiting, session management
- No recurring cost (vs Auth0 at $25+/mo)

Future additions (see [ROADMAP.md](../ROADMAP.md)): magic links, passkeys, OpenAuth migration.

---

## Email: AWS SES

Primary notification channel for MVP. RSVP confirmations and event reminders.

- 62,000 emails/month free tier
- Already on AWS, minimal setup
- Simple API via `@aws-sdk/client-ses`

---

## SMS: Twilio (Verification Only)

One-time SMS per volunteer to verify phone and force PWA install on mobile. NOT used for ongoing notifications (that's web push, which is free).

- **Cost:** $1/mo phone rental + $0.0079 per SMS
- At 100 new volunteers/month: ~$1.79/month
- Better deliverability than AWS SNS for verification codes

---

## Web Push Notifications (Not MVP)

Free, instant, rich notifications via browser Push API. 93% browser coverage (iOS 16.4+, all modern Android).

- `web-push` npm library handles VAPID, encryption, browser differences
- Service worker handles push events and notification clicks
- Dead subscription cleanup on 410 Gone responses
- **Cost:** $0/notification (vs SMS at $0.0079 each)

Not in MVP scope — email first. See [ROADMAP.md](../ROADMAP.md).

---

## Discord Webhooks (Not MVP)

One-way announcement posting to Discord channels. Workspace admin configures webhook URL, announcements fan out automatically.

Not in MVP scope. See [ROADMAP.md](../ROADMAP.md).

---

## Async Jobs: SQS + Lambda Workers

Outbox pattern for reliable message delivery. API writes to outbox table (transaction-safe), enqueues to SQS, Lambda worker processes and fans out to channels.

- At-least-once delivery with idempotent retries
- Decouples API response from external service latency
- EventBridge cron for scheduled jobs (reminders, debrief prompts)

---

## Payments: Stripe Checkout

One-time platform donations when we need revenue. Pre-built PCI-compliant payment UI, no custom card forms.

- Create Checkout session -> redirect user -> handle webhook on completion
- Transparent cost display on donation page
- **Not in MVP** — build when the platform has real users. See [ROADMAP.md](../ROADMAP.md).

---

## Observability

### Logging: Pino

Structured JSON logging. Fastest Node.js logger, works in Next.js + Lambda + workers. Child loggers propagate context (requestId, userId) across all logs in a request. `pino-pretty` for readable dev output.

### Error Tracking: Sentry

Aggregates errors with source maps (TypeScript line numbers), context (user, request data), and alerting. Free tier: 5k errors/month.

- `@sentry/nextjs` for the web app
- `@sentry/aws-serverless` wraps Lambda handlers

### Metrics & Alarms: CloudWatch

Free built-in metrics for Lambda (invocations, duration, errors), RDS (connections, CPU), SQS (queue depth). Set up alarms for: Lambda error rate > 5%, SQS queue depth > 100, RDS connections > 80, API 5xx errors > 10 in 5 minutes.

Skip OTel, Datadog, X-Ray until we have 5+ services. Pino `requestId` correlation is sufficient for MVP.
