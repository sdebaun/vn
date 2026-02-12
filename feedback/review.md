# Documentation Review: Consolidated Feedback

**Reviewed:** CLAUDE.md, PRODUCT.md, STACK.md, DEVELOPING.md, ROADMAP.md, VISION.md, and all docs/stack/* files.

**Reviewers:** Stack architecture review + Product/UX review, consolidated with cross-cutting analysis.

**Bottom line:** The vision is compelling, the principles are honest, and the thinking is mature. The documentation has the soul of a project that knows exactly what it wants to be. What it doesn't have is a buildable specification — the gap between "what we believe" and "what a developer types on day one" is wide enough to drive an over-engineered monorepo through.

---

## Executive Summary

- **The user stories describe a different app than the MVP spec.** SMS verification, push notifications, calendar integration, AI-assisted setup, check-in, debrief — all in the stories, all explicitly excluded from MVP. A developer reading these builds the wrong thing. This is the single highest-priority fix.
- **The architecture is a cathedral; the MVP needs a shed.** A 7-package monorepo with ports & adapters, outbox pattern, SQS workers, and EventBridge cron — for five database tables and confirmation emails. Start with a Next.js monolith and earn the complexity.
- **The cost estimates are wrong.** The claimed $87/month baseline is off by 2-3x for the as-specced architecture. RDS Proxy alone costs ~$86/month (8 ACU minimum for Aurora Serverless v2), not $11. Neon pricing has changed. SES free tier doesn't apply to Lambda sends.
- **Core MVP flows are unspecified.** The RSVP auth flow, email content/timing, workspace creation, organizer invites, consent mechanics — the things a developer actually needs to build — exist only as vague bullets. The product doc tells you *what* to build but not *how it works.*
- **"Boring & Compatible" is aspirational, not descriptive.** SST v3, Aurora Serverless v2, tRPC, and Better Auth (currently beta) are defensible choices, but they are not boring. Boring would be Vercel + Supabase + NextAuth. Own the complexity you're choosing.

---

## Stack Feedback

### Cost Estimates Need a Complete Rewrite

The $87/month figure is cited in both STACK.md and PRODUCT.md. It's wrong.

| Line Item | Claimed | Actual | Notes |
|-----------|---------|--------|-------|
| Aurora Serverless v2 | ~$43/mo | ~$43/mo | Roughly correct (0.5 ACU min) |
| RDS Proxy | ~$11/mo | **~$86/mo** | 8 ACU minimum for Aurora Serverless v2 |
| Neon branches | $19/mo fixed | **$5-19/mo usage-based** | No fixed $19 plan; branches are free on free tier |
| AWS SES | $0 (62k free) | **$0.10/1k emails** | 62k free tier was EC2-only, now 3k/mo for 12 months on new accounts |
| Twilio | ~$9/mo | ~$9/mo | Correct, but SMS is not MVP — why is it in fixed costs? |

**Honest range:** $30-40/month (lean: plain RDS, Neon free, no Twilio) to $150-170/month (as-specced with Aurora + RDS Proxy).

**Recommendation:** Present an honest cost range. For a pre-launch MVP with zero users, consider plain RDS `db.t4g.micro` at ~$15/month. Aurora Serverless v2 + RDS Proxy is a fine production target, but you're paying enterprise database prices to serve yourself during development.

### The Architecture Over-Specifies for MVP

The monorepo layout (`apps/web`, `apps/api`, `packages/workers`, `packages/domain`, `packages/adapters`, `packages/db`, `packages/shared`) is sound architecture for a multi-channel notification platform with dozens of integrations. It is not sound architecture for "events + RSVP + email confirmation."

Specific over-engineering:

- **Separate `apps/api` Lambda** — tRPC has first-class Next.js integration. Run tRPC routers as Next.js API routes. Same type safety, zero CORS config, zero extra cold starts, zero separate deployment artifacts. Extract to a separate Lambda when (if) you need to scale API independently.
- **Outbox pattern + SQS + Lambda workers** — for sending RSVP confirmation emails. Just call `ses.sendEmail()` in the tRPC mutation. If SES is down, the user can RSVP again. Build the outbox when you have announcement fanout to five channels simultaneously.
- **Ports & adapters with `/packages/adapters`** — for one integration (SES). You don't abstract over one implementation. When the second integration arrives, then create the abstraction. Until then, `ses.sendEmail()` is the adapter.
- **`/packages/domain` as a separate package** — for five entities with CRUD operations. Your domain logic lives in tRPC routers for now. Extract when complexity warrants it.

**Recommendation:** Start with two packages: `apps/web` (Next.js with tRPC API routes) and `packages/db` (Drizzle schema + migrations). That's it. Add packages when you have a concrete reason, not in anticipation of one.

### Infrastructure Docs Describe Things the MVP Doesn't Need

The infrastructure documentation includes detailed guidance on:
- S3 file storage with public/private buckets and CloudFront CDN — no MVP feature uploads files
- SQS workers and EventBridge cron — overkill for MVP email (see above)
- Presigned upload URLs — no upload feature exists

These belong in ROADMAP.md or a `docs/stack/future/` directory, not in the build instructions for the first version.

### Better Auth: Be Honest About Beta Status

The docs claim Better Auth is "production-ready, not beta." The current release is v1.5.0-**beta**.13. It has 26k+ GitHub stars, active development, and a working Drizzle adapter — it's a reasonable choice. But claiming it's not beta when it literally is undermines trust in the documentation's accuracy. State the reality: "Beta-labeled but widely used in production. We accept the risk of occasional breaking changes in exchange for Drizzle integration and zero cost."

### SST v3 + Next.js: Acknowledge the Rough Edges

SST v3's Next.js support works through OpenNext (a translation layer from Next.js to Lambda). It generally works well, but:
- Known deployment issues exist where `sst dev` succeeds but production deploys fail
- App Router streaming + Server Components + Lambda has edge cases
- Debugging failures requires understanding CloudFormation + Lambda + OpenNext internals

The docs present this as frictionless. A note like "SST + Next.js works well for standard patterns; expect occasional deployment debugging for advanced App Router features" would save future frustration.

### Missing: The Local Development Story

A developer who clones this repo will immediately ask:
- What database do I run locally? Docker Postgres? Neon dev branch? Something else?
- Where do OAuth credentials and SES config live during development?
- How do I get seed data for workspaces, events, and RSVPs?
- How do I preview emails locally?

None of this is addressed. DEVELOPING.md describes `pnpm dev` but not what you need to have running before that works.

### Minor Technical Issues

- ESLint config uses `.eslintrc.js` (CommonJS). ESLint 9+ defaults to flat config. If using current ESLint, the format needs updating.
- `drizzle-kit generate:pg` is outdated syntax. Current Drizzle Kit uses `drizzle-kit generate` with dialect in config.
- VISION.md is not listed in the CLAUDE.md read order despite being referenced.

---

## Product Feedback

### User Stories Contradict the MVP Spec (Critical)

This is the single most dangerous problem in the documentation. The user stories in `docs/user-stories.md` describe a full-featured application. The MVP spec says "Events + RSVP + Email. That's it."

Features in Alice's user story that are NOT in MVP:
- SMS verification (phone number, confirmation code)
- PWA install prompts
- Push notifications (multiple, with interactive buttons)
- Calendar integration (Google Calendar / Apple)
- Location-aware check-in
- Post-event debrief survey
- Profile setup and event discovery

Features in Bob's user story that are NOT in MVP:
- AI-suggested workspace names
- Event type templates
- WebShare API for native sharing

A developer reading these stories will build the wrong application. Either rewrite the stories to match MVP scope (OAuth → view event → RSVP → email confirmation) or explicitly label them as post-MVP vision with a separate set of MVP-scoped stories.

### The Actual MVP Flows Are Unspecified (Critical)

The stories that *should* exist for MVP don't:

- **Organizer creates a workspace:** What fields? What's the flow?
- **Organizer invites another organizer:** Link-based? Email? What permissions?
- **Organizer creates an event:** What form fields? Required vs optional? Validation?
- **Organizer views RSVPs:** Dashboard? List? Export capability?
- **Organizer edits/cancels an event:** What happens to existing RSVPs? Notification sent?
- **Volunteer RSVPs via public link:** The core flow. Land on page → OAuth → RSVP → confirmation email. Not described.
- **Volunteer receives email reminder:** When? Content? Unsubscribe mechanism?
- **Volunteer manages consent:** Where? How do they opt out?
- **Volunteer cancels RSVP:** Possible? What happens?

These aren't nice-to-haves. This is the product. Without these flows specified, a developer is guessing at every screen.

### Data Model Needs Real Schema Design (High)

The data model in PRODUCT.md is five bullet points. Building from this requires answering:

**Workspace:** What fields beyond "container"? Where's the membership entity? How are organizers linked? What roles exist (admin vs organizer), and what can each do? Where's the invite mechanism?

**Person / Better Auth user table conflict:** This is a schema landmine. Better Auth auto-generates its own tables via the Drizzle adapter: `user`, `session`, `account`, and `verification`. PRODUCT.md defines a separate "Person" entity. The bootstrap steps say "create Drizzle schema for MVP tables (workspace, person, consent, event, rsvp)" but Better Auth will also generate its own user-related tables. Are `Person` and Better Auth's `user` the same table? Different tables with a foreign key? If different, which one is the source of truth for identity? This must be resolved before the first migration — it's a foundational schema decision that everything else depends on. Additionally: OAuth providers send real names — the platform says "never require real names." What happens to that data? If someone RSVPs in two workspaces, same Person or different?

**Consent:** Per-channel? Per-workspace? Per-event? What fields? For MVP email-only: what exactly is being consented to?

**RSVP:** What status values (confirmed/cancelled/waitlisted)? Can a person change their RSVP? What happens to consent if they cancel?

**Event:** Time zones — this *will* bite you, and it's a schema decision that must happen before the first migration. Store in UTC and display in local? Store with timezone offset? Use the workspace's timezone? The browser's timezone? An event at "7pm" means nothing without a timezone, and organizers coordinating across regions will hit this immediately. Also: event status (draft/published/cancelled)? Location format (free text? structured?)? Recurring events (explicitly defer if not MVP).

### The RSVP Auth Flow Is the Core UX and It's Undefined (High)

"Public RSVP links + OAuth sign-in" but:
- Must they sign in before RSVPing? If yes, that's friction against the "low-friction" promise.
- What about people without Google, Discord, or Apple accounts? Magic links are deferred to "Future." This creates a real exclusion gap.
- Can someone RSVP with just an email address? (No account required?)
- What data from OAuth is stored? What's the session model?

This is the front door of the entire product. It needs a concrete specification.

### Email Notification Details Missing (Medium)

- RSVP confirmation: content, links, unsubscribe mechanism?
- Event reminders: timing (24h before? 1h? both?), configurable or fixed?
- Templates: React Email? Raw HTML? Plain text?
- CAN-SPAM/GDPR compliance: unsubscribe link is legally required
- SES bounce/complaint handling: SES suspends sending above complaint thresholds
- Sender identity: From address, domain verification

### "Accessibility Over Security" Creates Unaddressed Tensions (Medium)

The principle is honest and correct. But concrete implications need decisions:

- **Public RSVP links expose event details.** Anyone with the link sees time and location — including adversaries. Should event details be visible before RSVP, or only after?
- **OAuth-only excludes some users.** People without Google/Discord/Apple accounts can't RSVP. This includes privacy-conscious users, elderly volunteers, and people in regions where these services aren't dominant. Worth acknowledging even if magic links are deferred.
- **OAuth data conflicts with anonymity.** OAuth sends real names and emails. "Never require real names" but OAuth provides them by default. How is this handled?

### Threat Model Needs Practical Abuse Prevention (Medium)

The threat model is refreshingly honest about what the platform is *not*. But it's missing:

- **RSVP spam/abuse:** Public links + OAuth is low friction for bot abuse. Rate limiting? CAPTCHA?
- **Organizer impersonation:** What prevents a fake workspace impersonating a real org?
- **Content moderation:** "Lawful organizing only" — who enforces this? How?
- **Data breach notification:** GDPR requires 72-hour notification. No incident response mentioned.

### Revenue and Sustainability (Low, but Worth Noting)

- The claimed $87/month is wrong; the as-specced stack costs $130-170/month (see Stack section). That's $1,560-2,040/year coming out of someone's pocket before a single user signs up. Who pays during development and early adoption?
- $5,000/month donation target is extremely optimistic. Many well-known open-source projects with large user bases struggle to reach $1-2k/month on Open Collective. The corrected cost numbers make this gap starker.
- Grant funding (Knight Foundation, Mozilla, civic tech grants) is a well-established path for organizing tools. Not explored.
- "Free forever" constrains future options. "Free at point of use" is more sustainable language.
- The strongest argument for a lean MVP stack ($30-40/month) isn't just engineering simplicity — it's financial reality. A volunteer project shouldn't spend $170/month on infrastructure for zero users.

### Platform Naming

VISION.md uses "Turnout." CLAUDE.md says "NewPlatform." User stories use "newplatform" in URLs. Resolve before writing any code — this affects OAuth redirect URIs, email sender names, domain, and every user-facing string.

---

## Cross-Cutting Concerns

These are the places where stack and product findings converge. They represent the deepest misalignments in the documentation.

### 1. The Docs Are Building Two Different Things

This is the central finding. Every document internally coherent, but they don't describe the same project:

- **PRODUCT.md** says: "Events + RSVP + Email. That's it."
- **User stories** describe: SMS, push, calendar, check-in, AI, debrief, profiles
- **Architecture docs** specify: 7-package monorepo, outbox pattern, SQS, EventBridge, S3, ports & adapters
- **Infrastructure docs** include: file storage, worker queues, cron scheduling
- **STACK.md** budgets for: Twilio SMS, which isn't MVP

The product spec describes a focused CRUD application. The architecture describes a distributed microservices platform. The user stories describe a full-featured consumer app. They can't all be the spec for the same first build.

### 2. "Boring & Compatible" Is a Principle the Stack Doesn't Follow

PRODUCT.md principle #3: "Standard tech (Node.js, Postgres, React). Low operational burden. Designed for handoff."

Actual stack: SST v3 (niche IaC, small team, Discord-based support), Aurora Serverless v2 (complex pricing, scaling behavior), tRPC (not universally known), Better Auth (beta, <2 years old), OpenNext (translation layer for Lambda deployment).

These are *defensible* choices. They are not *boring* choices. Boring would be Vercel + Supabase + NextAuth, or Railway + Prisma + plain Postgres. The current stack requires significant expertise to operate and debug. If the project is "designed for handoff," the stack should be something a typical Node.js developer can pick up without learning SST, Aurora pricing models, and OpenNext internals.

Either change the principle to honestly describe what you're optimizing for ("type-safe, AWS-native, cost-controlled") or simplify the stack to match the principle.

### 3. Cost Claims and Revenue Model Are Both Wrong

Stack side: the $87/month baseline is wrong. The as-specced architecture (Aurora + RDS Proxy + Neon + Twilio) runs $130-170/month — nearly double the claimed figure. That's $130-170/month with zero users and zero revenue.

Product side: the revenue model assumes $5k/month donations, which is unrealistic for early-stage. The gap between "costs real money right now" and "might have money someday via donations" is wider than the docs acknowledge.

Together: the project doesn't know what it costs, and doesn't have a realistic plan to pay for what it costs. This sharpens the case for a lean MVP stack ($30-40/month with plain RDS and Neon free tier) — not just as good engineering, but as financial survival. The documentation should present honest cost ranges so the human can make informed decisions, and the infrastructure should match the budget reality of a volunteer open-source project with no funding.

### 4. The Auth Story Has Gaps on Both Sides

Product side: the RSVP auth flow (the product's front door) is unspecified. Who can RSVP? Must they sign in? What about people without supported OAuth providers?

Stack side: Better Auth is beta. The docs claim otherwise. The OAuth-to-Person data mapping isn't defined. Worse: Better Auth generates its own `user`, `session`, `account`, and `verification` tables via the Drizzle adapter, while PRODUCT.md defines a separate `Person` entity. The bootstrap steps tell you to create both. Nobody says how they relate. This is the kind of conflict that produces two user tables, three bugs, and a migration that makes you question your life choices — and it needs to be resolved before a single line of schema is written.

Together: the most important user-facing interaction in the entire MVP — "volunteer finds event link, RSVPs, gets confirmation" — has no specification on the product side, no defined identity model bridging product and stack, and a beta implementation on the stack side.

### 5. Infrastructure Describes the Roadmap, Not the MVP

Both reviewers independently flagged this. The infrastructure docs include S3 file storage, SQS workers, EventBridge cron, and Twilio SMS — none of which the MVP needs. The product docs include user stories with features explicitly excluded from MVP scope.

The documentation is future-proofing in both directions simultaneously, which means the present is under-specified. A developer reading "build the MVP" will find themselves configuring S3 buckets and SQS queues before writing a single RSVP form.

---

## Recommendations

Prioritized by impact on the ability to actually start building.

### Priority 1: Make the MVP Buildable (Do These Before Writing Code)

1. **Rewrite or relabel user stories.** Either create MVP-scoped stories (OAuth → event page → RSVP → email) or move existing stories to a `docs/vision/` folder and write new ones. A developer must know what they're building this week, not next year.

2. **Specify the core flows.** Write concrete screen-by-screen flows for: create workspace, invite organizer, create event, public RSVP (including auth), email confirmation, email reminder. These are the product. Without them, you don't have a spec.

3. **Define the data model for real.** Five bullet points isn't a schema. Define fields, relationships, status values, and — critically — resolve the Better Auth `user` table vs. PRODUCT.md `Person` entity conflict. Better Auth auto-generates `user`, `session`, `account`, and `verification` tables. The bootstrap steps also say to create a `person` table. Are they the same? Different with a FK? This and the event timezone strategy (store UTC? workspace tz? browser tz?) are schema-level decisions that must be made before the first migration. A developer should be able to write Drizzle schema directly from this spec.

4. **Simplify the initial architecture.** Start with: `apps/web` (Next.js + tRPC API routes + Drizzle) and `packages/db` (schema + migrations). Two packages. Call `ses.sendEmail()` directly. Add architectural sophistication when features demand it, not before.

5. **Fix the cost estimates.** Replace the $87/month figure with an honest range. Recommend a lean starting point (plain RDS, Neon free tier, no Twilio) and document the upgrade path to the full stack.

### Priority 2: Resolve Contradictions (Do These Soon)

6. **Align infrastructure docs with MVP scope.** Move S3, SQS, EventBridge, and Twilio documentation to a "post-MVP infrastructure" section or ROADMAP.md. The build docs should only describe what the MVP needs.

7. **Decide the RSVP auth model.** OAuth-only? Email-only RSVP option? This is a product decision with direct stack implications. Make it explicitly and document the trade-offs.

8. **Resolve the platform name.** "Turnout" vs "NewPlatform" — pick one before any code references it.

9. **Be honest about Better Auth's status.** Update the docs to acknowledge beta. It's fine to choose it anyway — just don't claim it's something it's not.

10. **Reconcile "Boring & Compatible" with actual stack.** Either simplify the stack or rewrite the principle. Claiming "boring" while running SST + Aurora + OpenNext + tRPC + Better Auth is going to confuse anyone who reads the docs and then looks at the architecture.

### Priority 3: Fill in the Gaps (Do These Early in Development)

11. **Document local development setup.** Database (Docker Postgres or Neon dev branch), environment variables, seed data, email preview.

12. **Define email templates and timing.** Confirmation email content, reminder timing, unsubscribe mechanism, From address.

13. **Add basic abuse prevention.** Rate limiting on RSVP, basic bot protection. Doesn't need to be sophisticated, but needs to exist.

14. **Address the OAuth/anonymity tension.** Document what happens to real names from OAuth providers. Stored but not displayed? Discarded? Developer needs to know.

15. **Update minor technical issues.** ESLint flat config, Drizzle Kit syntax, VISION.md in read order.

---

*This review is meant to sharpen, not discourage. The project's principles — coordination not secrecy, free at point of use, assume compromise — are unusually honest for a tech project. The vision texts in VISION.md have genuine fire. What's needed now is the unglamorous work of turning that vision into a specification precise enough that someone can `pnpm dev` and start building. The bones are good. Time to pour the concrete.*
