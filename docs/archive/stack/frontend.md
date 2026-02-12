# Frontend

For technology rejections and "why not X" rationale, see [architecture.md](./architecture.md).

---

## Framework: Next.js App Router

Public event RSVP links need rich preview cards when shared on social media — SSR makes this possible. SST has first-class Next.js support via `sst.aws.Nextjs`. Mix Server Components (public pages) with client-heavy React (authenticated dashboards).

Deployed to Lambda (or containers for streaming) with CloudFront in front, via SST.

---

## Testing: Playwright + vitest

**Playwright for E2E:** Role-based selectors (`getByRole`, `getByLabel`) enforce accessible markup. Run against production build, not dev server. Trace/screenshot/video captured on failure in CI.

**vitest for unit tests:** Fast, Jest-compatible API, built-in TypeScript support. Test domain logic, utilities, and adapters. Mock external services.

MVP smoke suite: create event -> RSVP -> confirm email.

---

## Mobile: PWA

Progressive Web App is the MVP mobile strategy. Single codebase (same Next.js app), instant updates (no app store approval), no install friction.

PWA enables web push notifications (the primary free notification channel, not in MVP) via service worker + Web App Manifest (`display: "standalone"`, home screen icon, splash screens).

**Browser support:** iOS Safari 16.4+ (March 2023), all modern Android, all desktop browsers. 93% coverage.

Build native apps (React Native/Expo) only if we hit a hard PWA limitation: NFC for check-in, Bluetooth mesh, or advanced camera features.
