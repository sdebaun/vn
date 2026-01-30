# Frontend

## Framework: Next.js (App Router)

**Decision:** Next.js (App Router) for the web app, deployed on AWS via SST.

### Rationale

- **Public event RSVP links need good preview cards.** When organizers share event links on Discord/Twitter/WhatsApp, SSR ensures rich previews (event title, date, description) instead of blank loading states. This increases RSVP conversion.
- **SST has first-class Next.js support** via `sst.aws.Nextjs` component. Path of least resistance.
- **Mix SSR and CSR:** Use Server Components for public pages (SEO/previews), client-heavy React for authenticated dashboards.
- **React ecosystem:** Most common skill among potential contributors.
- **Built-in routing, code splitting, image optimization:** Less boilerplate than assembling these pieces manually.

### Alternatives considered

- **Vite + React SPA (CSR only):** Simpler deployment (static files to S3), cheaper (no compute per request), clearer frontend/backend separation. But: no SSR means bad preview cards for public event links, which hurts RSVP conversion. Could work if we built a separate tiny SSR service just for event pages, but that's more complex than just using Next.js.
- **Remix:** Cleaner SSR mental model (loader/action functions), better form handling. SST supports it via `sst.aws.Remix`. Valid alternative if Next.js server/client boundary becomes painful. Smaller ecosystem though.

### Deployment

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

## Testing: Playwright

**Decision:** Use Playwright for end-to-end tests.

### Rationale

- Modern, fast, cross-browser support
- Better DX than Selenium/Cypress
- Role-based selectors (`getByRole`, `getByLabel`) encourage accessible markup
- SST can spin up ephemeral preview envs for E2E testing in CI

### Approach

- Keep an MVP smoke suite: create event → RSVP → assign role → send announcement → check-in → debrief
- Run against production build of Next.js app (not dev server)
- Capture trace/screenshot/video on failure in CI

### Example test

```ts
// tests/e2e/rsvp-flow.spec.ts
import { test, expect } from '@playwright/test'

test('organizer creates event and volunteer RSVPs', async ({ page }) => {
  // Organizer creates event
  await page.goto('/events/new')
  await page.getByLabel('Event title').fill('March for Justice')
  await page.getByLabel('Date').fill('2025-03-15')
  await page.getByRole('button', { name: 'Create Event' }).click()

  await expect(page.getByText('Event created')).toBeVisible()

  // Copy RSVP link
  const rsvpLink = await page.getByTestId('rsvp-link').textContent()

  // Volunteer RSVPs
  await page.goto(rsvpLink!)
  await page.getByLabel('Email').fill('volunteer@example.com')
  await page.getByLabel('Phone (optional)').fill('555-0100')
  await page.getByLabel('I consent to SMS updates').check()
  await page.getByRole('button', { name: 'RSVP' }).click()

  await expect(page.getByText('RSVP confirmed')).toBeVisible()
})
```

### Playwright Configuration

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',

  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 13'] },
    },
  ],

  webServer: {
    command: 'pnpm run build && pnpm run start',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

## Mobile Strategy: PWA (MVP)

**Decision:** PWA (Progressive Web App) is the primary mobile experience, not a post-MVP addition.

### Why PWA is MVP (Not Post-MVP)

**PWAs are critical for our notification strategy:**
- Web push notifications are the **primary notification channel** (free, instant, rich content)
- SMS is only used for signup verification ($0.0079 one-time per volunteer)
- To receive push notifications, users must install the PWA on their phone

**Without PWA:**
- We'd have to use SMS for all notifications ($632/month at scale)
- Or accept that email-only notifications are too slow for urgent updates

**With PWA:**
- One-time SMS verification gets user to install on phone
- All future notifications via web push ($0/month)
- Better UX (rich notifications, deep linking, offline support)

### PWA Features (MVP)

**Core features:**
- **Add to Home Screen:** Native-like icon, full-screen mode
- **Web Push Notifications:** Primary notification channel (see [Integrations](./integrations.md))
- **Service Worker:** Offline support for basic event viewing
- **App Manifest:** Proper app metadata, splash screens, theme colors

**Setup:**

```json
// apps/web/public/manifest.json
{
  "name": "NewPlatform",
  "short_name": "NewPlatform",
  "description": "Coordination platform for organizers",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

```ts
// apps/web/app/layout.tsx
export const metadata = {
  manifest: '/manifest.json',
  appleWebApp: {
    capable: true,
    statusBarStyle: 'default',
    title: 'NewPlatform'
  }
}
```

```ts
// apps/web/app/register-sw.tsx (client component)
'use client'

import { useEffect } from 'react'

export function RegisterServiceWorker() {
  useEffect(() => {
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('/sw.js')
    }
  }, [])

  return null
}
```

### Service Worker (MVP Scope)

**Handles push notifications + basic offline:**

```ts
// public/sw.js
const CACHE_NAME = 'newplatform-v1'

// Install: cache core assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        '/',
        '/manifest.json',
        '/icon-192.png'
      ])
    })
  )
})

// Push notifications (primary feature)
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

// Notification click handler
self.addEventListener('notificationclick', (event) => {
  event.notification.close()
  event.waitUntil(clients.openWindow(event.notification.data.url))
})

// Basic offline support (fetch from cache if offline)
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request)
    })
  )
})
```

### User Flow (Signup → PWA Install → Push Enabled)

1. **Desktop RSVP:** User fills out RSVP on desktop
2. **SMS verification:** "Check your phone for verification link"
3. **Tap SMS link:** Opens mobile browser
4. **Verification page:** "RSVP confirmed! Enable notifications:"
5. **Install prompt:** Browser shows "Add to Home Screen"
6. **Push permission:** After install, request notification permission
7. **Done:** User gets all future announcements via push

**Critical:** SMS verification forces the user onto their phone, which is where we need the PWA installed.

### Browser Support

| Platform | PWA Support | Push Notifications | Notes |
|----------|-------------|-------------------|-------|
| **iOS Safari** | ✅ iOS 16.4+ | ✅ iOS 16.4+ | Game changer (March 2023) |
| **Android Chrome** | ✅ Full | ✅ Full | Since 2015 |
| **Android Firefox** | ✅ Full | ✅ Full | Since 2016 |
| **Desktop** | ✅ Full | ✅ Full | Works on all modern browsers |

**Coverage:** 93% of global browsers (as of Jan 2025)

### Post-MVP PWA Features

- **Offline event details:** Cache full event data for offline viewing
- **Background sync:** Queue actions (check-in) when offline, sync when online
- **App shortcuts:** Quick actions from home screen (new announcement, check-in)
- **Share target:** Share to NewPlatform from other apps

### When to Consider Native Apps

**PWA covers 95% of use cases. Only build native if:**
- Need NFC for contactless check-in at large events
- Need Bluetooth mesh networking for areas with poor connectivity
- iOS Web Push limitations become too restrictive (unlikely, fully supported since iOS 16.4)
- App store presence becomes important for discovery (but PWA can be submitted to stores too)

**For MVP:** PWA is sufficient. Defer React Native/Expo unless we hit a hard limitation.

---

**Related:**
- [Runtime & Tooling](./runtime-and-tooling.md) for TypeScript and testing setup
- [Infrastructure](./infrastructure.md) for SST deployment
- [CI/CD](./cicd.md) for E2E test integration
