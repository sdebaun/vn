# Product Definition

**Last updated:** 2026-01-30

This document defines **what we're building** and **why**.

---

## The Problem

### Knowledge and assumptions

This problem definition is based on:

- **Direct organizing experience** (Indymedia, Occupy movement, community councils, local art nonprofits, 2000s-2015)
- **Building sparks.network** (event volunteer platform, mid-2010s)
- **Analysis of current tools** (Mobilize, Action Network, commercial event platforms, Discord/Signal workflows)

**Gaps in knowledge:** No fresh user research since mid-2010s. Tools have changed (Discord, Slack, modern web push), but have the underlying coordination problems?

**What follows are hypotheses based on past experience, not validated user research.**

### Hypothesized problems

**Based on past experience, we believe community organizers face these coordination problems:**

**Fragmentation and manual labor:**
- **Spreadsheets for everything:** RSVPs tracked in Google Sheets, role assignments in another tab, attendance manually copied after events, no memory of who showed up or what they can do
- **Copy/paste hell:** Same announcement posted to multiple platforms (Discord, email list, Signal chat, Twitter). Miss one channel? Someone doesn't show up.
- **No institutional memory:** After the event, knowledge about who has medic training, who's reliable for de-escalation, who showed up last time — all of that evaporates unless someone manually updates the spreadsheet.

**High barriers to participation:**
- Multi-step onboarding ("Join our Discord, then fill out this Google Form, then we'll add you to the WhatsApp group") creates friction at every step
- No public event pages (Signal/WhatsApp invite links expire, no way to share event details on social media with rich previews)
- Volunteers who want to help don't know where to start

**Existing tools fail organizers:**

**Commercial tools (Slack, Asana, Mobilize, Action Network):**
- Cost money (paywalls block grassroots mutual aid groups)
- Designed for corporate/electoral workflows, not street organizing or mutual aid logistics
- Vendor lock-in (data export is painful or impossible)
- Privacy theater (claims of security that don't hold up under state-level adversaries)

**Secure messaging tools (Signal, Matrix):**
- High friction (require app install before participation)
- Poor discoverability (invite links expire, no public event pages for sharing on social media)
- No structure (chat is ephemeral, no role assignment, no attendance tracking, no memory)
- Misleading security promises (screenshot/forward/device compromise make "secure chat" a false comfort)

**Spreadsheets + manual process:**
- Works for small groups (< 20-30 people), but doesn't scale
- Error-prone (copy/paste mistakes, stale data, broken formulas)
- No automation (every announcement is manual labor, every RSVP is manual data entry)
- Loses volunteers between events (no automated follow-up, no memory of who to reach out to)

### What we think organizers actually need (hypothesis)

- **One place to coordinate** (but not a walled garden—bridge to where people already are)
- **Low friction for volunteers** (public RSVP links, no forced app installs, meet people where they are)
- **Memory and structure** (who showed up, who has skills, what roles need filling, reusable workflows)
- **Broadcast once, reach everywhere** (Discord + email + SMS + web push, without copy/paste)
- **Explicit consent** (volunteers choose their channels, can opt out anytime)
- **Free forever** (mutual aid can't depend on venture capital or paywalls)

**This is a hypothesis. We need to validate it.**

---

## Validation Strategy

### Two-track approach

**Track 1: Build safe infrastructure now** (low-risk assumptions)

These are universally needed regardless of what user research reveals:
- Workspaces (organizers need a container for their work)
- Invites (organizers need to add other organizers)
- Events + RSVP forms (every event needs sign-ups)
- Role definitions (events have roles, even if specific roles vary)
- User accounts + OAuth (authentication is infrastructure)

We can build this foundation while validating higher-risk assumptions.

**Track 2: Validate before building features** (higher-risk assumptions)

These require user research before committing to specific implementations:

1. **Interview 5-10 current organizers** (mutual aid networks, street actions, community events)
   - What tools do you use today? (Spreadsheets? Mobilize? Action Network? Discord bots?)
   - What's the most painful part of coordinating an event?
   - Where do volunteers fall through the cracks?
   - How do you track who showed up, who has skills, who's reliable?

2. **Shadow an organizer through one full event cycle** (planning → execution → debrief)
   - Observe actual workflows, not reported workflows
   - Count hours spent on coordination busywork vs organizing work

3. **Test specific assumptions before building:**
   - Which notification channels matter most? (Discord? Email? SMS? Web push?)
   - Is multi-platform announcement copy/paste still a major pain point?
   - Do organizers care about consent tracking, or is that a privacy-advocate concern?
   - How do organizers think about role assignment? (Auto-assign? Manual? Volunteer self-select?)
   - Does "campaign as reusable container" match mental models, or is that overengineered?
   - What does check-in actually look like? (QR codes? Manual list? Something else?)

### Validation timeline

- **Weeks 1-2:** Build Track 1 infrastructure (workspaces, auth, basic CRUD)
- **Weeks 1-4:** Source and schedule organizer interviews (in parallel)
- **Weeks 3-6:** Conduct interviews, shadow at least one event cycle
- **Week 7:** Synthesize findings, update product definition
- **Week 8+:** Build Track 2 features based on validated assumptions

---

## Our Solution

### NewPlatform: Coordination infrastructure for organizers

NewPlatform is an **accessibility-first coordination platform** for street and community organizers.

**It is not "another chat app."** It is:

- A **switchboard** for identity, consent, roles, workflows, and announcements
- A **bridge/router** that connects to existing comms spaces (Discord, WhatsApp, email, SMS, web push)
- A **canonical source of truth** for campaigns, events, roles, checklists, rosters, and debriefs

**The actual conversations may happen elsewhere.** NewPlatform provides structure, routing, and memory so organizers can focus on organizing, not spreadsheet wrangling.

### How it's different

| Problem | Existing Tools | NewPlatform |
|---------|---------------|-------------|
| **Cost** | Paywalls, subscriptions, freemium tiers | Free forever, donation-funded |
| **Friction** | Require app installs, account creation before participation | Public RSVP links, OAuth, progressive disclosure |
| **Fragmentation** | Copy/paste announcements to 5 platforms | Broadcast once, fanout to all channels |
| **Memory** | Spreadsheets, manual tracking | Structured data: who attended, who has skills, what worked |
| **Privacy theater** | "Encrypted" branding, false promises | Honest threat model: assume compromise, harm reduction UX |
| **Vendor lock-in** | Data export is painful or impossible | Export anytime, self-hostable (post-MVP) |

---

## Vision & Mission

### Vision

**Organizing infrastructure should be free, accessible, and honest.**

Just as mutual aid provides material support without means-testing, organizing tools should be available to everyone without paywalls, coercion, or surveillance capitalism.

### Mission

Build coordination infrastructure that:

1. **Reduces organizer friction** (less spreadsheet wrangling, more organizing)
2. **Meets people where they are** (bridge to Discord/email/SMS, don't force platform adoption)
3. **Preserves institutional memory** (who showed up, who has skills, what roles worked)
4. **Stays free forever** (donation-funded, never paywalled)
5. **Tells the truth about risk** (assume compromise, no security theater)

---

## Core Principles (Non-Negotiable)

### 1. Accessibility Over Security

- **Optimize for reach and low friction.** Meet people where they already are.
- **Assume all communications are compromised.** Treat everything as potentially observed, logged, forwarded, screenshotted, or obtained later via device compromise, platform policy, or law enforcement.
- **No security theater.** Never add "encrypted" branding, misleading claims, or vague privacy promises.
- **Harm reduction, not protection.** Use UX guardrails to steer users away from posting sensitive info, but never promise privacy.

### 2. Free at Point of Use

- **No paywalls, no subscriptions, no freemium tiers.**
- **Never block access.** Transparency and soft-ask donations, subsidize mutual aid from platform donations.
- **Transparent costs.** Show actual platform costs so donors understand where money goes.

### 3. Boring & Compatible

- **Standard tech stack.** Node.js, Postgres, React. Tools most contributors already know.
- **Low operational burden.** Serverless, managed services, minimal moving parts.
- **Designed for handoff.** Clear docs, standard patterns, no exotic dependencies.

---

## What Success Looks Like

### For organizers (primary users)

**Before an event:**
1. Create event from template in **< 2 minutes** (title, date, roles needed)
2. Share public RSVP link (Discord, Twitter, email, flyers with QR code)
3. Volunteers RSVP with **one tap** (OAuth, no forced account creation)
4. Assign roles based on **skills + availability** (not manual spreadsheet matching)
5. Send one announcement, **reaches everyone** (Discord webhook, email, web push, SMS opt-ins)

**Day of event:**
6. Check volunteers in (QR code scan or manual list)
7. Record attendance automatically (no post-event spreadsheet work)

**After event:**
8. Send debrief survey (structured feedback, incident flags)
9. Tag volunteers for follow-up (training, next event, working group)
10. **Platform remembers:** who showed up, who has medic training, who's reliable for marshaling

### For volunteers (secondary users)

1. **Low friction to participate:** Public RSVP link, no app install required, OAuth sign-in
2. **Choose notification channels:** Email, web push, Discord, SMS (opt-in), or none
3. **Explicit consent:** Clear opt-in for each channel, revokable anytime
4. **Get relevant updates:** Role assignments, day-of logistics, safety alerts
5. **No platform lock-in:** Can export data, delete account, opt out of notifications

### Success metrics (post-MVP)

- **Organizer time saved:** 5+ hours/event (vs spreadsheet workflow)
- **Volunteer retention:** 30%+ return rate for subsequent events (vs 10-15% typical)
- **RSVP conversion:** 60%+ RSVP-to-attendance (vs 40% typical)
- **Platform sustainability:** $5,000/month donations (covers full-time maintainer + infra)

---

## How It Works (Key User Flows)

### 1. Event creation (organizer)

1. Organizer clicks "New Event" → chooses template (march, mutual aid distribution, training, community meeting)
2. Fills in: Title, date/time, location, description
3. Adds roles: "4 marshals, 2 medics, 1 legal observer, 3 de-escalation"
4. Saves → Gets public RSVP link + admin dashboard

### 2. RSVP (volunteer)

1. Volunteer clicks RSVP link (from Discord, Twitter, flyer QR code)
2. Sees event details + roles needed
3. Signs in via Google/Discord/Apple OAuth (one tap if already logged in)
4. RSVP form pre-filled with email from OAuth
5. **Consent checkboxes:** "Send me email updates" / "Send me web push" / "Send SMS verification (one-time)"
6. Submits → Gets confirmation + SMS verification link (if opted in)
7. Taps SMS link → Opens on phone → "Install the app to get push notifications"
8. Installs PWA → Enables push notifications → Done

### 3. Role assignment (organizer)

1. Organizer views RSVP list, filtered by availability + skills (from past events or profile)
2. Drags volunteers into role slots (or clicks "auto-assign based on past roles")
3. Sends confirmation: "You're assigned as marshal. Here's the briefing doc."
4. Notification fans out to volunteer's chosen channels (email + web push + Discord DM)

### 4. Announcement (organizer)

1. Organizer writes announcement: "Weather update: bring rain gear. Meet point moved to 3rd St."
2. Checks destinations: Email ✓, Web push ✓, Discord webhook ✓, SMS (opt-ins only)
3. Clicks "Send" → Fans out to all channels in parallel
4. Dashboard shows delivery status (Email: 45 sent, Web push: 38 delivered, Discord: posted)

### 5. Check-in (day of event)

1. Organizer opens check-in page on phone
2. Volunteers scan QR code from their RSVP confirmation, OR organizer taps name from list
3. Check-in recorded, visible in dashboard (real-time count of who's arrived)

### 6. Debrief (after event)

1. Organizer sends debrief survey: "How did it go? Any incidents? Want to help next time?"
2. Volunteers respond (structured fields + free text)
3. Organizer tags responses: "Needs medic training", "Interested in de-escalation working group", "Available for next event"
4. Platform remembers tags for future role assignment

---

## Scope & Boundaries

### MVP Scope (What We're Building First)

**Core workflows:**
1. Event creation (templates, RSVP forms, role definitions)
2. RSVP collection (OAuth, consent tracking, SMS verification)
3. Role assignment (manual, with skill/availability hints)
4. Announcements (fanout to email, web push, Discord)
5. Check-in (QR code + manual list)
6. Debrief (structured survey, follow-up tagging)

**Integrations (broadcast-first, not two-way chat):**
- Web push (primary notification channel, via PWA)
- Email (AWS SES, fallback channel)
- SMS (Twilio, verification only, one-time per volunteer)
- Discord (webhook fanout, one-way announcements)

**Platform features:**
- Public event pages (SSR for rich preview cards when shared)
- OAuth authentication (Google, Discord, Apple)
- Multi-channel consent tracking
- Donation page (Stripe Checkout, transparent costs)

### Explicitly Non-MVP (Deferred, Not Rejected)

**Post-MVP features:**
- **Auto-assignment:** ML-based role matching (skills + past performance + availability)
- **Two-way chat bridging:** Discord/Matrix chat sync (requires moderation infra)
- **WhatsApp integration:** Constrained by platform policies, expensive
- **Signal integration:** No official API, human-in-the-loop only (copy/paste templates)
- **Native mobile app:** PWA covers 93% of use cases, defer React Native/Expo unless we hit hard PWA limitations
- **Advanced check-in:** NFC badges, Bluetooth mesh for poor connectivity areas
- **Workspace fundraising:** Stripe Connect for per-workspace donations (vs platform donations only)
- **Vouch-based trust model:** Graph-based workspace access (vs manual approval)

### Out of Scope (Won't Build)

- **Secure messaging:** We're coordination, not secrecy. Use Signal for sensitive comms.
- **End-to-end encryption:** Misleading promise given threat model (screenshots, device compromise, platform logs).
- **Wrongdoing support:** No features for illegal activity. Lawful organizing and mutual aid only.

---

## Constraints & Trade-offs

### Threat Model & Communication Posture

**Core stance:** NewPlatform is **coordination, not secrecy.**

Assume anything sent through NewPlatform (or bridged destinations) can be:

- Screenshotted / forwarded
- Logged by third parties (Discord, email providers, mobile carriers)
- Obtained later via compromised accounts/devices/platform policy/law enforcement

**UI must repeatedly communicate:**

> **Assume compromise.**
> Don't post sensitive plans, personal data, or anything that could endanger people if exposed.

**Guardrails (harm reduction, not protection):**

- **Persistent banner** on announcement composition, bridged channels
- **Optional content warning:** Simple pattern matching (addresses + names, phone numbers, emails). Workspace admins can configure (disable / warn-only / block).
- **Onboarding acknowledgement:** "I understand this platform is for coordination, not secure communication."

**Scope boundaries:**

- **We do not promise secure comms.**
- **We do not build or advise on wrongdoing.** Features are for lawful organizing and mutual aid logistics.
- **Data minimization, not data denial.** We store roster/workflow data (RSVPs, role assignments, check-ins) because that's the product. But:
  - Default to minimal fields
  - Short default retention for logs (30-180 days, workspace-configurable)
  - Export + purge easy and prominent
- **Deletion/export rights:** Users can export their data and delete it anytime.

### Cost & Sustainability

**Platform costs (monthly):**

- Fixed: $79/month (Aurora $54 + Neon $19 + Twilio $1 + S3 $5)
- Variable: $7.90 per 1,000 new volunteers (SMS verification)
- **Total at moderate scale:** ~$87/month

**Revenue model:**

- Platform is **free for all workspaces** (no paywalls, no subscriptions, no freemium tiers)
- Revenue from **donations only:** Individual donors, philanthropic grants, workspace donations
- **Transparent costs:** Show actual platform costs so donors understand where money goes
- **Sustainability target:** $5,000/month (maintainer salary + infra)

**Why no cost tracking per workspace:**

- Rejected approach: Track SMS/email costs per workspace, show "you've incurred $12.50", soft-ask when costs exceed donations
- Why rejected: Creates guilt ("we're costing money"), discourages usage ("should I send this announcement?"), complex to implement
- New approach: All workspaces free, platform donations fund infra + mutual aid subsidies, transparent about total costs

**Alternatives rejected:**

- Subscription tiers / paid features (creates friction, contradicts "free forever")
- Cost tracking per workspace (creates guilt, discourages usage)
- Required payment for high-usage (contradicts "never block access")

### Multi-Channel Notification Strategy

**Philosophy:** Meet people where they are. No platform coercion.

**Channel priorities:**

1. **Web push (primary):** Free, instant, rich notifications (title, body, image, action buttons)
   - 93% coverage (iOS 16.4+, all modern Android)
   - Requires PWA installation (see Mobile Strategy below)
2. **Email (fallback):** Slower but universal (100% coverage)
   - Free via AWS SES (62,000 emails/month free tier)
3. **SMS (signup verification only):** One-time per volunteer
   - Forces mobile device installation (critical for push notifications)
   - Cost: $0.0079 per signup vs $0.0079 per announcement (632x cost reduction at scale)
4. **Discord (optional):** For workspaces already using Discord
   - Webhook-based, one-way fanout (no chat bridging in MVP)

**Why web push is primary (not email or SMS):**

| Criterion | Web Push | SMS | Email |
|-----------|----------|-----|-------|
| **Cost** | $0/notification | $0.0079/notification | ~$0 (free tier) |
| **UX** | Rich (title, body, image, buttons), deep links | Plain text only | Slow, often ignored |
| **Reliability** | Queues offline, delivers when online | Requires signal to deliver | Queues, eventual delivery |
| **Coverage** | 93% (modern smartphones) | 100% (any phone) | 100% (everyone has email) |

At 100 workspaces × 200 volunteers × 4 announcements/month:
- Web push: **$0/month**
- SMS: **$632/month**

**Gap covered by email fallback.** Push for most people, email for the 7% without modern browsers.

**Consent model:**

- Email: Required (account identifier)
- SMS: Opt-in for verification (one-time)
- Discord: Workspace-level opt-in (admin configures webhook)
- Web push: Per-device opt-in (browser permission prompt)
- **Reversible anytime:** User can disable web push in browser settings, delete email (loses account), admin can remove Discord webhook

### Mobile Strategy: PWA is MVP (Not Optional)

**Why PWA is critical:**

Web push notifications are the primary notification channel. To receive web push on mobile, users must install the PWA.

**Without PWA:**
- We'd have to use SMS for all notifications ($632/month at scale)
- Or accept that email-only notifications are too slow for urgent updates

**With PWA:**
- One-time SMS verification gets user to install on phone
- All future notifications via web push ($0/month)
- Better UX (rich notifications, deep linking, offline support)

**User flow (RSVP → PWA install → push enabled):**

1. Desktop RSVP: User fills out RSVP on desktop
2. SMS verification: "Check your phone for verification link"
3. Tap SMS link: Opens mobile browser
4. Verification page: "RSVP confirmed! Install the app:"
5. Install prompt: Browser shows "Add to Home Screen"
6. Push permission: After install, request notification permission
7. Done: User gets all future announcements via push

**Critical insight:** SMS verification forces the user onto their phone, which is where we need the PWA installed.

**PWA features (MVP):**
- Add to Home Screen (native-like icon, full-screen mode)
- Web Push Notifications (primary notification channel)
- Service Worker (offline support for basic event viewing)
- App Manifest (app metadata, splash screens, theme colors)

**When to consider native apps:**

PWA covers 95% of use cases. Only build React Native/native if:
- Need NFC for contactless check-in at large events
- Need Bluetooth mesh networking for areas with poor connectivity
- iOS Web Push limitations become too restrictive (unlikely, fully supported since iOS 16.4)
- App store presence becomes critical for discovery (but PWA can be submitted to stores too)

**For MVP:** PWA is sufficient. Defer React Native/Expo unless we hit a hard limitation.

---

## Data Model (Initial)

**Core entities:**

- **Workspace:** Group/org space (invite-only, admin-approved organizers)
- **Person:** Minimal identity, multiple contact methods (email, phone, Discord ID)
- **Consent:** Explicit per channel/method (email, SMS, web push, Discord DM)
- **Campaign:** Reusable container for repeated action types (weekly food distribution, monthly march)
- **Event:** Scheduled instance with RSVP + roles + updates
- **Role:** Name, description, required count, training prerequisite (e.g., "medic: 2 needed, requires First Aid cert")
- **Assignment:** Person ↔ role ↔ event (who's doing what at which event)
- **Announcement:** Message + destinations + delivery status (fanout tracking)
- **CheckIn:** Attendance record (who showed up, timestamp)
- **Debrief:** Structured feedback + incident flags (non-sensitive: "went well", "needs more marshals", not "police arrested 3 people")

**Data retention defaults (MVP):**

- Announcement delivery logs: 30 days
- RSVP + role assignments: 90 days (workspace-configurable)
- Check-in attendance: 90 days (workspace-configurable)
- Debriefs: 180 days (workspace-configurable)

**Workspaces must be able to:**
- Export all data (JSON, CSV)
- Purge by event/campaign
- Set stricter retention windows (but not longer than defaults)

---

## UX & Design Rules

- **Default to low-friction onboarding:** OAuth over magic links, public RSVP links over gated sign-up
- **Never require real names:** Handle, email, phone (optional), that's it
- **Make consent obvious and reversible:** Checkboxes, not fine print. "Manage notifications" in every email footer.
- **Every screen should answer: "what do I do next?"** No dead ends, no "coming soon" placeholders.
- **Reduce spreadsheet behavior:** Make lists filterable, sortable, actionable in-platform. Export is fallback, not primary workflow.
- **Progressive disclosure:** Don't ask for info we don't need yet. Skills/availability only when assigning roles, not at RSVP.

---

## Workspace Trust Model (MVP)

- **Workspaces are invite-only** (admin sends invite link or manually adds user)
- **Organizer/admin roles require manual approval** (can't self-promote to admin)
- **Public RSVP links exist per event** (anyone can RSVP), but do not grant workspace access (can't see other events, can't create events)
- **No "vouch graph" in MVP** (post-MVP: graph-based trust, vouching system)

---

## Open Questions

(Log these, don't block build)

- **Compliance:** Which jurisdictions matter for data residency (GDPR/CCPA)? Do we need EU hosting?
- **SMS providers:** Twilio vs AWS SNS cost/deliverability trade-offs at scale (1,000+ volunteers/month)?
- **Bridging depth:** How much two-way chat integration is acceptable vs broadcast-only? (Discord read receipts? Reply threading?)
- **Data retention:** Should we auto-expire announcements/logs by default, or require workspace admins to set policies?
- **Workspace trust:** Manual approval forever, or build vouch graph post-MVP?
- **Self-hosting:** Should we support self-hosted instances (Terraform modules, Docker Compose)? Post-MVP?

---

## Related Documentation

- [STACK.md](./STACK.md) - Technical stack decisions and rationale
- [DEVELOPING.md](./DEVELOPING.md) - Development workflows, patterns, and common tasks
- [CLAUDE.md](../CLAUDE.md) - AI assistant instructions (references this doc)
- [Architecture](./stack/architecture.md) - System architecture and patterns
