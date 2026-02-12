# Product Definition

**Current state: Pre-code. Implementation starts from scratch.**

---

## The Problem

**Based on direct organizing experience (Indymedia, Occupy, community councils, sparks.network) — not fresh user research.**

Community organizers face coordination problems:

- **Spreadsheets for everything:** RSVPs, role assignments, attendance — all manual, all fragile, all lost between events
- **Copy/paste hell:** Same announcement posted to Discord, email, Signal, Twitter. Miss one channel, someone doesn't show up.
- **No institutional memory:** Who has medic training, who's reliable, who showed up last time — evaporates unless someone updates the spreadsheet
- **High barriers:** "Join our Discord, fill out this form, then we'll add you to WhatsApp" — friction at every step
- **Existing tools fail:** Commercial tools cost money (Mobilize: $200/mo+). Secure messaging tools (Signal) have no structure. Both promise things they can't deliver.

**These are hypotheses. See [ROADMAP.md](./ROADMAP.md) for validation plan.**

---

## Our Solution

NewPlatform is **coordination infrastructure** for street and community organizers. Not another chat app.

- A **switchboard** for identity, consent, roles, and announcements
- A **bridge** that connects to where people already are (email, Discord, SMS, facebook)
- A **source of truth** for events, roles, rosters, and attendance

| Problem         | Existing Tools                 | NewPlatform                              |
| --------------- | ------------------------------ | ---------------------------------------- |
| Cost            | Paywalls, subscriptions        | Free forever, donation-funded            |
| Friction        | Require app installs, accounts | Public RSVP links, OAuth                 |
| Fragmentation   | Copy/paste to 5 platforms      | Broadcast once, fanout to all            |
| Memory          | Spreadsheets, manual tracking  | Structured: who attended, who has skills |
| Privacy theater | "Encrypted" branding           | Honest: assume compromise                |

---

## Core Principles

### 1. Accessibility Over Security

- Optimize for reach and low friction
- Assume all communications are compromised
- No "encrypted" or "secure" branding — ever
- Harm reduction UX, not protection promises

### 2. Free at Point of Use

- No paywalls, no subscriptions, no freemium tiers
- Donation-funded when the platform needs revenue
- Never block access

### 3. Boring & Compatible

- Standard tech (Node.js, Postgres, React)
- Low operational burden
- Designed for handoff — clear docs, standard patterns

---

## MVP Scope: Events + RSVP + Email

The first build. Everything else is in [ROADMAP.md](./ROADMAP.md).

**What we're building:**

1. **Workspaces** — container for an organizer group (invite-only)
2. **Events** — title, date/time, location, description
3. **RSVP collection** — public link, OAuth sign-in (Google, Discord, Apple), email consent
4. **Email notifications** — RSVP confirmation, event reminders via AWS SES

**What we're explicitly NOT building yet:**

- Web push, SMS, Discord fanout (see Roadmap: Next)
- Role definitions, assignment, check-in (see Roadmap: Next)
- Campaigns, debriefs, auto-assignment (see Roadmap: Future)
- Donations page, cost tracking (build when needed)

For concrete user flows, see [@user-stories.md](./user-stories.md).

---

## Threat Model

NewPlatform is **coordination, not secrecy.**

Assume anything sent through NewPlatform can be: screenshotted, forwarded, logged by third parties, obtained via compromised accounts/devices/law enforcement.

**UI must communicate:**

> Assume compromise. Don't post sensitive plans or personal data.

**Guardrails (harm reduction, not protection):**

- Persistent banner on announcement composition
- Optional content warnings (addresses, phone numbers, emails)
- Onboarding acknowledgement: "I understand this platform is for coordination, not secure communication."

**Data minimization:**

- Default to minimal fields
- Short default retention for logs (30-180 days, workspace-configurable)
- Export + purge prominent and easy
- Users can export and delete their data anytime

---

## Data Model (MVP)

- **Workspace:** Group/org container (invite-only, admin-approved organizers)
- **Person:** Minimal identity — handle, email, phone (optional). Never require real names.
- **Consent:** Per-channel opt-in (email for MVP, more channels later)
- **Event:** Title, date/time, location, description, belongs to workspace
- **RSVP:** Person + Event + consent selections + status

Future entities (see [ROADMAP.md](./ROADMAP.md)): Campaign, Role, Assignment, Announcement, CheckIn, Debrief.

---

## UX Rules

- Default to low-friction onboarding: OAuth, public RSVP links
- Never require real names (handle + email, that's it)
- Make consent obvious and reversible: checkboxes, not fine print
- Every screen answers "what do I do next?" — no dead ends
- Progressive disclosure: don't ask for info we don't need yet

---

## Workspace Trust Model (MVP)

- Workspaces are invite-only (admin sends invite link or manually adds)
- Organizer/admin roles require manual approval
- Public RSVP links per event (anyone can RSVP) but don't grant workspace access
- No vouch graph in MVP (see Roadmap: Future)

---

## Revenue Model

This is a volunteer open-source project. Platform costs are ~$87/month at moderate scale.

When the platform has real users and needs sustainable funding: Stripe Checkout for one-time donations, transparent cost display. No paywalls ever.

---

## Open Questions

- **Compliance:** Which jurisdictions matter for data residency (GDPR/CCPA)?
- **Data retention:** Auto-expire logs by default, or require workspace admins to set policies?
- **Workspace trust:** Manual approval forever, or build vouch graph later?
