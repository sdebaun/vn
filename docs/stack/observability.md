# Observability

**Decision:** CloudWatch Logs + Sentry + Pino for structured logging.

## The MVP Stack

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

## Logging: Pino

**Decision:** Use Pino for structured logging.

### Why Pino over alternatives

- **Fastest Node.js logger:** Minimal overhead, important for Lambda cold starts
- **Structured JSON by default:** CloudWatch Logs Insights can query JSON fields
- **Child loggers:** Propagate context (requestId, userId) across all logs in a request
- **Works everywhere:** Next.js API routes, Server Components, Lambda workers, migration scripts
- **Lightweight:** ~10KB bundle size
- **Better than Winston:** Faster, smaller, simpler API. Winston is slower (~50KB) and has transports we don't need.
- **Better than AWS Powertools Logger:** Powertools is Lambda-only. Pino works in Next.js too.
- **Better than no library:** Raw `console.log` lacks log levels, structured formatting, context propagation.

### Setup

```bash
pnpm add pino
pnpm add -D pino-pretty  # Pretty dev output
```

### Configuration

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

### Usage pattern (with child loggers for context)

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

### Dev output (pino-pretty)

```
[12:00:00.000] INFO (newplatform): RSVP submission started
    requestId: "abc-123"
[12:00:00.200] INFO (newplatform): RSVP saved successfully
    requestId: "abc-123"
    rsvpId: "rsvp-789"
```

### Production output (JSON, CloudWatch)

```json
{"level":"INFO","time":1706553600000,"service":"newplatform","requestId":"abc-123","msg":"RSVP submission started"}
{"level":"INFO","time":1706553600200,"service":"newplatform","requestId":"abc-123","rsvpId":"rsvp-789","msg":"RSVP saved successfully"}
```

### CloudWatch Logs Insights queries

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

## Error Tracking: Sentry

**Decision:** Use Sentry for error tracking and alerting.

### Why Sentry over CloudWatch Logs alone

- **Aggregates errors:** Shows "this error happened 50 times" instead of 50 log lines
- **Stack traces with source maps:** Actual TypeScript line numbers, not compiled JS
- **Context:** Which user, which event, request data that caused error
- **Alerts:** Slack/email when errors spike
- **Free tier:** 5,000 errors/month (plenty for MVP)

### Setup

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

## Metrics: CloudWatch Metrics

**What you get automatically (no code needed):**
- **Lambda:** Invocations, duration, errors, throttles, cold starts
- **API Gateway:** Requests, latency, 4xx/5xx errors
- **SQS:** Queue depth, messages sent/received, age of oldest message
- **RDS:** Database connections, CPU, storage, read/write IOPS

**Viewing:**
- AWS Console → CloudWatch → Metrics
- Create dashboards (drag-and-drop)

### Custom metrics (optional)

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

## Alerts: CloudWatch Alarms

**Decision:** Set up alarms for critical issues.

### MVP alarms

1. **Lambda error rate > 5%** → Alert
2. **SQS queue depth > 100 messages** (stuck jobs) → Alert
3. **RDS connections > 80** (approaching 90 limit) → Alert
4. **API Gateway 5xx errors > 10 in 5 minutes** → Alert

### SST configuration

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

## What We're NOT Doing (MVP)

**Skip these (add post-MVP if needed):**

- ❌ **Datadog/New Relic:** Expensive ($15-100+/month), overkill for MVP. CloudWatch + Sentry covers our needs.
- ❌ **Distributed tracing (AWS X-Ray):** Complex, not needed until debugging cross-service latency issues. Sentry performance monitoring is simpler.
- ❌ **Custom dashboards:** CloudWatch auto-dashboards are sufficient for MVP.
- ❌ **Log aggregation (Elasticsearch/Grafana):** Overkill. CloudWatch Logs Insights handles querying.
- ❌ **Uptime monitoring (Pingdom/UptimeRobot):** CloudWatch alarms on 5xx errors are sufficient.

## Post-MVP Considerations

- **OpenTelemetry (OTel):** If you have 5+ services and manual log correlation becomes painful, add OTel for distributed tracing. Provides standardized traces across Next.js → Lambda → SQS → Workers with automatic timing. Trade-off: 2-4 hours setup, ~50-100KB bundle size, need OTel backend (AWS X-Ray, Honeycomb, Grafana). For MVP, manual correlation via Pino's `requestId` is sufficient.
- **Sentry performance monitoring:** Already enabled via `tracesSampleRate: 0.1` in config above. Provides basic distributed tracing (Next.js + Lambda) without full OTel complexity. Free tier: 100k performance events/month.
- Custom CloudWatch dashboard for real-time metrics visualization
- AWS X-Ray for distributed tracing (alternative to OTel, AWS-native but vendor lock-in)

---

**Related:**
- [Auth & Jobs](./auth-and-jobs.md) for monitoring async workers
- [Integrations](./integrations.md) for monitoring delivery failures
- [CI/CD](./cicd.md) for alerting on deployment failures
