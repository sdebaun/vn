# CLAUDE.md

**Instructions for AI assistants working in this repository.**

Start with the Vision:

- **[@./VISION.md](./VISION.md)** — AI-generated inspirational quotes that describe the platform in the voice of various people.

---

## What You're Building

**NewPlatform:** An _accessibility-first_ coordination platform for street and community organizers.

**Your job:** Build a practical product that reduces organizer friction without pretending to provide secure communications.

---

## Documentation Structure

**Before writing any code, read these:**

- **[@docs/PRODUCT.md](./docs/PRODUCT.md)** — What we're building and why (product decisions, user stories, MVP scope)
- **[@docs/STACK.md](./docs/STACK.md)** — How to implement it (technical stack decisions and rationale)
- **[@docs/DEVELOPING.md](./docs/DEVELOPING.md)** — Development workflows, patterns, and common tasks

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
- PWA is MVP mobile strategy (no native apps yet)

### Cost

- Platform must remain **free for all workspaces**
- Web push (free) is primary notification channel, not SMS ($0.0079 per message)
- Never add features that scale costs linearly with usage

### Compliance

- Never build features for wrongdoing (only lawful organizing and mutual aid)
- Data minimization (minimal fields, short retention by default)
- Exportable + deletable data (users control their data)

---

## When Stuck

1. **Product questions:** Check [@docs/PRODUCT.md](./docs/PRODUCT.md)
2. **Technical questions:** Check [@docs/STACK.md](./docs/STACK.md)
3. **Workflow questions:** Check [@docs/DEVELOPING.md](./docs/DEVELOPING.md)
4. **Implementation examples:** Grep existing code for patterns
5. **Still stuck:** Ask the human, don't guess

---

**Last updated:** 2026-01-30
