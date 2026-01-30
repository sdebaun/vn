# CLAUDE.md

This repository contains **NewPlatform**: an _accessibility-first_ coordination platform for street and community organizers.

Claude: your job is to build a practical product that reduces organizer friction without pretending to provide secure communications.

## Product posture (non‑negotiable)

- **Accessibility over security.** We optimize for reach, low friction, and “meet people where they already are.”
- **Assume compromise.** Treat all communications as potentially observed, logged, forwarded, screenshotted, or obtained later.
- **No security theater.** Do not add “encrypted” branding, misleading claims, or vague privacy promises.
- **Harm reduction.** Use UX guardrails to steer users away from posting sensitive info in bridged/public contexts.

## Core concept

NewPlatform is not “another chat app.” It is:

- A **switchboard** for identity, consent, roles, workflows, and announcements.
- A **bridge/router** that can connect to existing comms spaces (e.g., Discord, WhatsApp) for coordination.
- A **canonical source of truth** for: campaigns, events, roles, checklists, rosters, and debriefs.

The actual conversations may happen on external platforms; NewPlatform provides structure, routing, and memory.

## What success looks like

A stressed organizer can:

- Create a campaign/event in minutes using templates.
- Collect RSVPs with explicit consent and minimal friction.
- Assign roles (medic, de-escalation, marshal, comms runner, etc.) using lightweight availability + skills.
- Broadcast updates once to multiple surfaces without copy/paste.
- Run check-in + debrief and retain volunteers afterward.

## Threat/communication model messaging (must be explicit)

NewPlatform is **coordination, not secrecy**.

Assume anything sent through NewPlatform (or bridged destinations) can be:

- screenshotted / forwarded
- logged by third parties
- obtained later via compromised accounts/devices/platform policy/law enforcement

The UI must repeatedly and plainly communicate:

> **Assume compromise.**
> Don’t post sensitive plans, personal data, or anything that could endanger people if exposed.

Guardrails are **harm-reduction nudges**, not protection:

- Persistent banner on bridged/coordination surfaces.
- Optional “this looks like sensitive text” warning based on **simple pattern matching** (addresses, phone numbers, emails, full names when paired with locations).
  - No intent detection.
  - No promises.
  - Workspace admins can disable, warn-only, or block specific patterns.
- Onboarding acknowledgement checkbox.

## Scope boundaries

- **We do not promise secure comms.**
- **We do not build or advise on wrongdoing.** Keep features geared toward lawful organizing and mutual aid logistics.
- **Data minimization, not data denial.** We store roster/workflow data (RSVPs, role assignments, check-ins) because that’s the product.
  - Default to minimal fields.
  - Short default retention for logs.
  - Make export + purge easy and prominent.
- **We support deletion/export.** Users should be able to export their data and delete it.

## Stack

See @docs/STACK.md for detailed technical stack decisions and rationale.

**TL;DR:**
- Node.js (LTS) + pnpm + TypeScript
- tRPC for API (end-to-end type safety)
- SST v3 for infrastructure on AWS
- Aurora Serverless v2 (Postgres) + RDS Proxy
- Next.js (React) for web UI
- Playwright for E2E tests

Claude: assume this stack unless the repo says otherwise.

## First build target (MVP)

### MVP user stories

1. As an organizer, I can create a **Campaign** from a template.
2. I can create an **Event** with an RSVP form (phone/email + consent).
3. I can create **Roles** with required count (e.g., 4 marshals, 2 medics).
4. I can **assign** volunteers to roles and send confirmations.
5. I can post a single **Announcement** that fans out to configured destinations.
6. I can run **check-in** (manual list + simple code/QR) and record attendance.
7. I can send a **debrief** and tag follow-ups (training, next shift, working group).

### MVP integrations

MVP is **broadcast-first**, not two-way chat bridging.

Start with:

- Discord: announcements via webhook/bot (**one-way fanout**).
- Email: announcements via provider (**one-way**).

Later (explicitly non-MVP):

- Two-way bridging (Discord/Matrix/etc.) only if we accept that we are operating chat infrastructure + moderation.
- WhatsApp integration is optional and may be constrained by platform policies.

Signal:

- Do not depend on Signal APIs.
- Support “human-in-the-loop” workflows (copy/paste templates, store invite links provided by admins).

## Architecture preferences

- Prefer a modular, “ports and adapters” approach: core domain is integration-agnostic.
- All external systems are behind adapters.
- Use an event/outbox pattern for fan-out so retries are safe.

## Data model (initial)

- **Workspace**: group/org space.
- **Person**: minimal identity; multiple contact methods.
- **Consent**: explicit per channel/method (email/text/DM).
- **Campaign**: reusable container for repeated action types.
- **Event**: scheduled instance with RSVP + roles + updates.
- **Role**: name, description, required count, training prerequisite.
- **Assignment**: person ↔ role ↔ event.
- **Announcement**: message + destinations + delivery status.
- **CheckIn**: attendance record.
- **Debrief**: structured feedback + incident flags (non-sensitive).

## UX rules

- Default to **low-friction onboarding**.
- Never require real names.
- Make consent obvious and reversible.
- Every screen should answer: “what do I do next?”
- Reduce spreadsheet behavior: fewer exports/imports; make lists usable.

## Development rules for Claude

- Target SST v3 workflows:
  - Local dev: `sst dev`
  - Deploy: `sst deploy`
- Keep infra code in `/sst.config.ts` and `/infra/**` (or repo-standard paths) and use SST v3 components.
- Make small, reviewable PR-sized changes.
- Prefer tests for critical flows (consent, announcements fan-out, role assignment).
- Keep configuration explicit and documented.
- Never hardcode secrets; use SST Secrets / environment variables.
- Include migration scripts when changing schema.

## Testing

- Use **Playwright** (`@playwright/test`) for end-to-end tests.
- Keep an MVP-level **smoke suite** that exercises the critical path:
  - Create event → RSVP → assign role → send announcement → check-in → debrief.
- Prefer **role-based selectors** (`getByRole`, `getByLabel`) over brittle CSS selectors.
- Run E2E against a **production build** of the Next.js app (not the dev server).
- Capture trace/screenshot/video on failure in CI.

## Data retention defaults (MVP)

Defaults should err toward short retention:

- Announcement delivery logs: 30 days
- RSVP + role assignments: 90 days (workspace-configurable)
- Check-in attendance: 90 days (workspace-configurable)
- Debriefs: 180 days (workspace-configurable)

Workspaces must be able to:

- export data
- purge by event/campaign
- set stricter retention windows

## Workspace trust model (MVP)

- Workspaces are invite-only.
- Organizer/admin roles require manual approval.
- Public RSVP links can exist per event, but do not grant workspace access.
- No “vouch graph” in MVP.

## Open questions (log them, don't block build)

- Which jurisdictions and compliance constraints matter (GDPR/CCPA)?
- What's the stance on SMS providers (Twilio, etc.)?

---

## Suggested initial repo layout

- `/apps/web` — web UI
- `/apps/api` — API service
- `/packages/domain` — domain models + services
- `/packages/adapters` — discord/email/etc.
- `/packages/db` — schema + migrations
- `/docs` — product notes

Claude: implement the MVP user stories end-to-end, with Discord + Email announcements first.
