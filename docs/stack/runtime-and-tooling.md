# Runtime & Tooling

## Runtime: Node.js (LTS)

**Decision:** Use Node.js LTS as the runtime for both local development and AWS Lambda production.

**Rationale:**
- Maximum AWS Lambda + SST v3 compatibility (native runtime, no custom layers or containers)
- Every SST v3 example, component, and tutorial assumes Node.js
- Largest ecosystem for integrations (Discord, email providers, Twilio, etc.)
- Battle-tested libraries for production use
- Contributors are most likely to know Node.js

**Alternatives considered:**
- **Bun:** Appealing toolchain (fast installs, native TS, built-in test runner) but requires Docker containers for Lambda deployment, adding complexity. SST doesn't have first-class Bun support. Could revisit if:
  - Bun gains native SST support
  - Lambda cold starts become a measured bottleneck
  - Bun ecosystem matures significantly
- **Deno:** Beautiful runtime with native TS and security model, but AWS Lambda doesn't support it natively and SST v3 isn't designed for it. Would require Deno Deploy (leaving AWS) or custom runtimes. Not worth fighting the stack.

## Package Manager: pnpm

**Decision:** Use `pnpm` for package management.

**Rationale:**
- Faster than npm (disk-space efficient via content-addressable store + symlinks)
- Workspace support for monorepo structure (`/apps`, `/packages`)
- Strict dependency resolution (prevents phantom dependencies)
- Uses standard `node_modules` (compatible with all tooling)
- Actively maintained and growing adoption
- Drop-in replacement for npm (SST examples use npm, just swap commands)

**Alternatives considered:**
- **npm:** Default choice, works fine, but slower installs and no disk deduplication
- **Yarn Classic (v1):** Frozen/maintenance mode, no future development
- **Yarn Berry (v2+):** Plug'n'Play (PnP) breaks compatibility with many tools; would require `nodeLinker: "node-modules"` workaround, losing the benefits. Adds config complexity for no gain with SST.

## TypeScript Tooling

**Development workflow:**

SST handles TypeScript execution and bundling:
- **`sst dev`** — Local dev with live reloading (replaces `tsx watch` or similar)
- **`sst deploy`** — Builds and deploys (uses esbuild internally for bundling)

**Additional tooling:**

```json
{
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-next": "^14.2.0",        // Next.js recommended rules
    "eslint-plugin-jsx-a11y": "^6.9.0",    // Accessibility linting
    "eslint-config-prettier": "^9.1.0",    // Disable ESLint formatting rules
    "prettier": "^3.2.5",                   // Code formatting
    "typescript": "^5.7.2",                 // Type checking
    "vitest": "^2.1.8"                      // Unit testing (fast, Jest-compatible API)
  }
}
```

**Typical package.json scripts:**

```json
{
  "scripts": {
    "dev": "sst dev",
    "deploy": "sst deploy",
    "test": "vitest",
    "test:e2e": "playwright test",
    "typecheck": "tsc --noEmit",
    "lint": "eslint . --ext .ts,.tsx",
    "format": "prettier --write ."
  }
}
```

**Configuration:**

```js
// .eslintrc.js
module.exports = {
  extends: [
    'next/core-web-vitals',        // Next.js recommended rules
    'plugin:jsx-a11y/recommended', // Accessibility rules
    'prettier'                      // Disable formatting rules that conflict with Prettier
  ],
  rules: {
    'no-console': ['warn', { allow: ['warn', 'error'] }], // Use Pino logger instead
  }
}

// .prettierrc.js
module.exports = {
  semi: false,
  singleQuote: true,
  trailingComma: 'es5'
}
```

**Common commands:**
- `pnpm dev` → `sst dev` — Run infrastructure + app locally with hot reload
- `pnpm test` → `vitest` — Unit tests with built-in TypeScript support
- `pnpm typecheck` → `tsc --noEmit` — Type checking (SST doesn't do this automatically)
- `pnpm lint` → `eslint . --ext .ts,.tsx` — Linting (TypeScript, React, Next.js, accessibility)
- `pnpm format` → `prettier --write .` — Code formatting

**Rationale:**
- **SST does bundling/transpilation:** Don't need `tsx`, `ts-node`, or manual esbuild config
- **Type checking is separate:** SST doesn't type-check (for speed), so run `tsc --noEmit` in CI
- **vitest for unit tests:** Fast (uses esbuild), Jest-compatible API, built-in TS support
- **ESLint + Prettier:** Battle-tested, massive ecosystem, Next.js has official config
  - Next.js-specific rules (`eslint-config-next`)
  - Accessibility rules (`eslint-plugin-jsx-a11y`) — critical for "accessibility-first" product
  - React hooks rules (built into `next/core-web-vitals`)
- **Why not Biome?** Biome (Rust-based, faster, one tool) is appealing but lacks Next.js-specific rules, accessibility plugins, and mature React ecosystem. For MVP, ESLint's ecosystem wins over Biome's speed (2-3 seconds vs 200ms on small codebase doesn't matter).

**What you DON'T need:**
- `tsx` or `ts-node` (SST handles TypeScript execution)
- `esbuild` or `webpack` config (SST bundles for you)
- `nodemon` or similar (SST dev has live reload built-in)

---

**Related:**
- [Infrastructure](./infrastructure.md) for SST v3 and AWS deployment
- [CI/CD](./cicd.md) for GitHub Actions workflow
