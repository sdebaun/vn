# Integrations

**Decision:** Web push notifications (primary) + SMS verification (signup) + email (fallback).

## MVP Notification Strategy

### 1. Web Push Notifications (primary) - Free

- **Use case:** All announcements, reminders, updates
- **Cost:** $0 (uses browser Push API + FCM/APNs)
- **Coverage:** 93% of smartphones (iOS 16.4+, all modern Android)
- **Setup:** PWA installation during signup flow
- **Why primary:** Instant, free, rich content (images, actions), deep linking

### 2. SMS (signup verification only) - Twilio

- **Use case:** Phone verification during RSVP to force mobile installation
- **Cost:** $1/month (phone number) + $0.0079 per signup
- **One-time per volunteer:** Send verification link → user taps on phone → installs PWA → enables push
- **After signup:** All notifications via web push (free)

### 3. Email (fallback) - AWS SES

- **Use case:** Users who deny push notifications, confirmation emails, digest updates
- **Cost:** ~$0 (SES: $0.10 per 1000 emails, free tier covers MVP)
- **Why fallback:** Slower than push, but universal (100% coverage)

### 4. Discord (optional) - Webhook

- **Use case:** Real-time coordination for workspaces already using Discord
- **Cost:** $0
- **Setup:** Workspace admin provides webhook URL

## Rationale

### Why Web Push Over SMS for Notifications

**Cost:**
- Web push: $0 per notification
- SMS: $0.0079 per notification
- At 100 workspaces × 200 volunteers × 4 announcements/month: **$0 vs $632/month**

**Reliability:**
- Both require cellular data/signal to deliver
- Web push notifications wake device (same as SMS)
- Both queue when offline, deliver when online

**User experience:**
- Web push: Rich notifications (title, body, image, actions), deep links to event page
- SMS: Plain text only, no deep linking

**Coverage:**
- Web push: 93% (modern smartphones)
- SMS: 100% (any phone)
- **Gap covered by email fallback**

### Why SMS for Signup Verification

**Solves the cross-device problem:**
- User RSVPs on desktop → verification SMS forces them to continue on phone → installs PWA on phone → gets notifications where they matter

**One-time cost:**
- $0.0079 per volunteer (not per announcement)
- 20,000 volunteers over 2 years = $158 total (vs $15,168 for SMS announcements)

**Familiar UX:**
- Phone verification is standard (banking, social media, etc.)
- Users understand "tap link to confirm"

**Guarantees mobile installation:**
- Can't complete RSVP without tapping SMS link on phone
- High conversion to push notification subscription

## SMS Verification Flow

### Implementation

**RSVP submission:**

```ts
// apps/api/trpc/routers/rsvps.ts
export const rsvpsRouter = router({
  create: publicProcedure
    .input(insertRsvpSchema)
    .mutation(async ({ input, ctx }) => {
      // Create pending RSVP
      const verificationCode = crypto.randomUUID()

      const [rsvp] = await db.insert(rsvps).values({
        ...input,
        status: 'pending',
        verificationCode
      }).returning()

      // Send verification SMS
      const verifyUrl = `${process.env.APP_URL}/verify/${verificationCode}`

      await twilio.messages.create({
        to: input.phone,
        from: process.env.TWILIO_PHONE_NUMBER,
        body: `Tap to complete your RSVP and install the app: ${verifyUrl}`
      })

      ctx.logger.info({ rsvpId: rsvp.id }, 'Verification SMS sent')

      return { message: 'Check your phone for a verification link' }
    })
})
```

**Verification page:**

```tsx
// apps/web/app/verify/[code]/page.tsx
export default async function VerifyPage({ params }: { params: { code: string } }) {
  const rsvp = await db.query.rsvps.findFirst({
    where: eq(rsvps.verificationCode, params.code)
  })

  if (!rsvp) {
    return <div>Invalid or expired verification link</div>
  }

  // Mark as confirmed
  await db.update(rsvps)
    .set({ status: 'confirmed', verifiedAt: new Date() })
    .where(eq(rsvps.id, rsvp.id))

  return (
    <div>
      <h1>RSVP Confirmed!</h1>
      <PushNotificationSetup rsvpId={rsvp.id} />
    </div>
  )
}
```

**Push notification setup:**

```tsx
// apps/web/components/PushNotificationSetup.tsx
'use client'

export function PushNotificationSetup({ rsvpId }: { rsvpId: string }) {
  async function enableNotifications() {
    // Request permission
    const permission = await Notification.requestPermission()
    if (permission !== 'granted') return

    // Subscribe to push
    const registration = await navigator.serviceWorker.ready
    const subscription = await registration.pushManager.subscribe({
      userVisibleOnly: true,
      applicationServerKey: VAPID_PUBLIC_KEY
    })

    // Send to server
    await api.notifications.subscribe.mutate({
      rsvpId,
      subscription: subscription.toJSON()
    })
  }

  return (
    <button onClick={enableNotifications}>
      Enable Notifications
    </button>
  )
}
```

### SMS Provider: Twilio

**Why Twilio over AWS SNS:**
- Simpler setup for low-volume verification SMS
- Better deliverability (dedicated phone number)
- Clear error messages for debugging

**Cost (100 new volunteers/month):**
- Phone number rental: $1/month
- Verification SMS: 100 × $0.0079 = $0.79/month
- **Total: $1.79/month**

vs SMS for all announcements (100 workspaces, 200 volunteers, 4 announcements/month):
- 80,000 SMS × $0.0079 = **$632/month**

**Savings: $630/month (99.7% cost reduction)**

## Web Push Notifications Implementation

### Service Worker Setup

```ts
// public/sw.js
self.addEventListener('push', (event) => {
  const data = event.data.json()

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: data.icon || '/icon-192.png',
      badge: '/badge-72.png',
      data: { url: data.url },
      tag: 'announcement',
      requireInteraction: data.urgent || false
    })
  )
})

self.addEventListener('notificationclick', (event) => {
  event.notification.close()
  event.waitUntil(clients.openWindow(event.notification.data.url))
})
```

### Server-Side Push

```ts
// packages/workers/announcement-fanout.ts
import webpush from 'web-push'

webpush.setVapidDetails(
  'mailto:admin@newplatform.org',
  process.env.VAPID_PUBLIC_KEY,
  process.env.VAPID_PRIVATE_KEY
)

export async function sendPushNotifications({
  workspaceId,
  announcement
}: {
  workspaceId: string
  announcement: Announcement
}) {
  // Get all push subscriptions for workspace volunteers
  const subscriptions = await db.query.pushSubscriptions.findMany({
    where: eq(pushSubscriptions.workspaceId, workspaceId)
  })

  await Promise.all(
    subscriptions.map(async (sub) => {
      try {
        await webpush.sendNotification(
          {
            endpoint: sub.endpoint,
            keys: { p256dh: sub.p256dh, auth: sub.auth }
          },
          JSON.stringify({
            title: announcement.title,
            body: announcement.content,
            url: `${process.env.APP_URL}/announcements/${announcement.id}`,
            icon: announcement.imageUrl
          })
        )
      } catch (error) {
        // Remove dead subscriptions (user uninstalled, device reset)
        if (error.statusCode === 410) {
          await db.delete(pushSubscriptions).where(eq(pushSubscriptions.id, sub.id))
        }
      }
    })
  )
}
```

### Browser Support

| Platform | Support | Notes |
|----------|---------|-------|
| iOS Safari | ✅ iOS 16.4+ (March 2023) | Game changer—PWA push now works on iPhone |
| Android Chrome | ✅ Full support | Since 2015 |
| Android Firefox | ✅ Full support | Since 2016 |
| Desktop (all) | ✅ Full support | Works even when browser closed |

**Coverage:** 93% of global browsers (as of Jan 2025)

## Multi-Channel Fanout Strategy

**When organizer sends announcement:**

```ts
// packages/workers/announcement-fanout.ts
export async function fanoutAnnouncement(announcementId: string) {
  const announcement = await db.query.announcements.findFirst({
    where: eq(announcements.id, announcementId),
    with: { workspace: true }
  })

  const recipients = await getWorkspaceVolunteers(announcement.workspaceId)

  // Send via all configured channels in parallel
  await Promise.all([
    // Push notifications (primary, instant, free)
    sendPushNotifications({ workspaceId: announcement.workspaceId, announcement }),

    // Email (fallback for users without push, slower but reliable)
    sendEmailsToRecipients({ recipients, announcement }),

    // Discord (optional, if workspace has webhook configured)
    announcement.workspace.discordWebhook &&
      sendDiscordWebhook({
        webhookUrl: announcement.workspace.discordWebhook,
        content: announcement.content
      })
  ])
}
```

**Email implementation (AWS SES):**

```ts
// packages/adapters/ses.ts
import { SESClient, SendEmailCommand } from '@aws-sdk/client-ses'

const ses = new SESClient({ region: process.env.AWS_REGION })

export async function sendEmail({
  to,
  subject,
  body
}: {
  to: string
  subject: string
  body: string
}) {
  return await ses.send(new SendEmailCommand({
    Source: process.env.SES_FROM_EMAIL,
    Destination: { ToAddresses: [to] },
    Message: {
      Subject: { Data: subject },
      Body: { Html: { Data: body } }
    }
  }))
}
```

**Discord implementation (webhook):**

```ts
// packages/adapters/discord.ts
export async function sendDiscordWebhook({
  webhookUrl,
  content,
  embeds
}: {
  webhookUrl: string
  content: string
  embeds?: any[]
}) {
  await fetch(webhookUrl, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ content, embeds })
  })
}
```

## Privacy & Consent

**Phone numbers:**
- Required for RSVP (verification purposes)
- Used once for verification SMS
- Not used for ongoing notifications (web push is anonymous)
- Can be deleted after verification if user requests

**Push subscriptions:**
- Stored per-device (anonymous, no PII)
- User can revoke in browser settings anytime
- Automatically cleaned up when subscription expires (410 error)

**Email addresses:**
- Required for RSVP (account identifier)
- Used for fallback notifications if push not available
- Used for account recovery

## Non-MVP (deferred)

- **Two-way chat bridging (Discord/Matrix)** — only if we accept operating chat infrastructure + moderation
- **WhatsApp** (constrained by platform policies, expensive)
- **Signal** (no API, human-in-the-loop workflows only)
- **Native mobile app** (PWA covers 93% of use cases, defer React Native unless needed)

---

**Related:**
- [Auth & Jobs](./auth-and-jobs.md) for async fan-out implementation
- [Payments](./payments.md) for SMS cost tracking
- [Observability](./observability.md) for monitoring delivery failures
