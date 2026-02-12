# Roadmap

Deferred features, validation work, and future directions. Nothing here blocks the current MVP (events + RSVP + email notifications).

---

## Next (Post-MVP, Validated Need)

Features to build once the MVP is live and we have real users providing feedback.

- **Web push notifications:** PWA install flow, service worker, VAPID keys, push as primary free channel
- **SMS verification:** One-time SMS to force PWA install on mobile (Twilio, ~$0.0079/volunteer)
- **Discord webhook fanout:** One-way announcement posting to Discord channels
- **Role definitions + assignment:** Named roles per event (marshal, medic, legal observer), manual assignment with skill hints
- **Check-in:** QR code scan or manual list, attendance recording
- **Debrief surveys:** Structured post-event feedback, volunteer tagging for follow-up
- **Campaign containers:** Reusable templates for recurring event types (weekly food distribution, monthly march)
- **Multi-channel consent tracking:** Per-channel opt-in/out (email, push, SMS, Discord)
- **Announcement fanout:** Compose once, deliver to all opted-in channels in parallel
- **Public event pages with SSR:** Rich preview cards when RSVP links shared on social media

## Future (Unvalidated, Needs Research)

Features that sound good but haven't been validated with real organizers.

- **Auto-assignment:** ML-based role matching (skills + past performance + availability)
- **Two-way chat bridging:** Discord/Matrix chat sync (requires moderation infrastructure)
- **WhatsApp integration:** Constrained by platform policies, expensive Business API
- **Signal integration:** No official API, human-in-the-loop only (copy/paste templates)
- **Native mobile apps:** React Native/Expo, only if PWA hits hard limitations
- **Advanced check-in:** NFC badges, Bluetooth mesh for poor connectivity areas
- **Per-workspace fundraising:** Stripe Connect so workspaces can accept their own donations
- **Vouch-based trust model:** Graph-based workspace access instead of manual approval
- **Recurring donations:** Stripe Billing subscription mode
- **Cross-org volunteer discovery:** Opt-in network for trusted mutual aid coalitions
- **OpenTelemetry:** Distributed tracing across services (only when 5+ services exist)
- **Self-hosting:** Terraform modules, Docker Compose for on-premises deployment
- **Multi-region deployment:** EU/Asia hosting for data residency compliance
- **Passkeys/WebAuthn:** For returning users, post-MVP auth enhancement
- **Magic links:** Fallback auth for privacy-conscious users
- **Background sync:** Queue offline actions via Background Sync API
- **App shortcuts:** Quick actions from PWA home screen

## Rejected (Won't Build)

- **Secure messaging:** We're coordination, not secrecy. Use Signal.
- **End-to-end encryption:** Misleading given threat model (screenshots, device compromise, platform logs)
- **Features for wrongdoing:** Lawful organizing and mutual aid only

---

## Validation TODO

Before building "Next" tier features, validate with real organizers:

- [ ] Interview 5-10 current organizers (mutual aid, street actions, community events)
- [ ] Shadow an organizer through one full event cycle (planning -> execution -> debrief)
- [ ] Test assumptions: Which notification channels matter most? Is multi-platform copy/paste still painful? Do organizers care about consent tracking? How do they think about role assignment?
- [ ] Synthesize findings, update PRODUCT.md and this roadmap

## Success Metrics (Define When We Have Users)

- Organizer time saved per event (target: 5+ hours vs spreadsheet workflow)
- Volunteer return rate (target: 30%+ for subsequent events)
- RSVP-to-attendance conversion (target: 60%+)
- Platform sustainability (target: $5,000/month donations for full-time maintainer + infra)

---

## Open Technical Questions

- **Compliance:** Which jurisdictions matter for data residency (GDPR/CCPA)?
- **Database scaling:** When to revisit Aurora vs plain RDS?
- **Build performance:** Benchmark Bun/Deno if toolchain slowness becomes painful?
- **SMS providers:** Twilio vs AWS SNS cost/deliverability at scale?
- **Bridging depth:** How much two-way chat integration is acceptable vs broadcast-only?
