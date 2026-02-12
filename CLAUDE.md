# CLAUDE.md

**Instructions for AI assistants working in this repository.**

**Current state: Pre-code. Implementation starts from scratch following these docs.**

---

## What You're Building

**NewPlatform:** An accessibility-first coordination platform for street and community organizers.

**Your job:** Build a practical product that reduces organizer friction without pretending to provide secure communications.

**MVP scope:** Events + RSVP + email notifications. That's it.

**For the voice and spirit of what we're building:** Read [@VISION.md](./VISION.md).

---

## Read Order

Before writing any code, read in this order:

1. **This file** — constraints and pointers
2. **[@docs/PRODUCT.md](./docs/PRODUCT.md)** — what we're building, why, MVP scope, data model
3. **[@docs/STACK.md](./docs/STACK.md)** — quick reference table of technology choices
4. **[@docs/stack/architecture.md](./docs/stack/architecture.md)** — patterns, API architecture, all "why not X" decisions
5. **[@docs/DEVELOPING.md](./docs/DEVELOPING.md)** — bootstrap steps, code standards, workflows

These docs are your source of truth. Reference them, don't duplicate their content.

---

## Critical Constraints (Never Violate)

### Security & Privacy

- This platform is **coordination, not secrecy**
- **Never promise privacy or security** in UI copy or feature descriptions
- Show persistent warnings about assuming compromise
- No "encrypted" or "secure" branding

### Accessibility

- Optimize for reach and low friction over security
- Use role-based selectors in tests (enforces accessible markup)

### Cost

- Platform must remain **free for all workspaces**
- Minimize per-user variable costs
- Never add features that scale costs linearly with usage

### Compliance

- Never build features for wrongdoing (only lawful organizing and mutual aid)
- Data minimization (minimal fields, short retention by default)
- Exportable + deletable data (users control their data)

---

## When Stuck

1. **Product questions:** Check [@docs/PRODUCT.md](./docs/PRODUCT.md)
2. **Technical questions:** Check [@docs/STACK.md](./docs/STACK.md) and `docs/stack/`
3. **Workflow questions:** Check [@docs/DEVELOPING.md](./docs/DEVELOPING.md)
4. **Deferred features:** Check [@docs/ROADMAP.md](./docs/ROADMAP.md)
5. **Implementation examples:** Grep existing code for patterns
6. **Still stuck:** Ask the human, don't guess
