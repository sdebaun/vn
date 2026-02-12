# Infrastructure

Covers: SST deployment, database strategy, runtime, CI/CD, file storage.

For technology rejections and "why not X" rationale, see [architecture.md](./architecture.md).

---

## Runtime & Package Manager

**Node.js LTS** for Lambda + local dev. **pnpm** for package management with workspace support.

SST handles TypeScript execution and bundling — no need for `tsx`, `ts-node`, or manual esbuild config. `sst dev` provides live reloading, `sst deploy` builds and deploys.

### Tooling Config

```js
// .eslintrc.js
module.exports = {
  extends: [
    'next/core-web-vitals',
    'plugin:jsx-a11y/recommended',
    'prettier'
  ],
  rules: {
    'no-console': ['warn', { allow: ['warn', 'error'] }],
  }
}
```

```js
// .prettierrc.js
module.exports = {
  semi: false,
  singleQuote: true,
  trailingComma: 'es5'
}
```

### Common Commands

- `pnpm dev` — `sst dev` (local dev with live reload)
- `pnpm test` — `vitest` (unit tests)
- `pnpm test:e2e` — `playwright test` (E2E tests)
- `pnpm typecheck` — `tsc --noEmit` (SST skips type-checking for speed)
- `pnpm lint` — `eslint . --ext .ts,.tsx`
- `pnpm format` — `prettier --write .`

---

## Deployment: SST v3 + AWS

TypeScript-native IaC. Handles Lambda bundling, environment variables, secrets, per-PR preview environments.

- **Local dev:** `sst dev` (live Lambda invocations)
- **Deploy:** `sst deploy --stage <name>`
- **Infra code:** `/sst.config.ts` and `/infra/**`
- **Secrets:** `sst secret set KEY "value"` (never hardcode)

---

## Database Strategy

### Production: Aurora Serverless v2 + RDS Proxy

Auto-scaling Postgres in our AWS account. RDS Proxy ($11/mo) handles connection pooling for Lambda — zero-config, prevents connection exhaustion.

**Cost:** ~$54/month (Aurora $43 + Proxy $11)

### PR Previews: Neon Branches

Instant database branches (copy-on-write) via `@sst-provider/neon`. Each PR gets isolated database, instant creation, automatic cleanup when PR closes.

**Cost:** $19/month for unlimited branches (vs $54/mo per Aurora instance)

**Trade-off:** Preview data lives in Neon's AWS account, not ours. Acceptable for ephemeral data.

### Schema Migrations: Drizzle

Define schema in TypeScript, auto-generate SQL migrations with `drizzle-kit generate:pg`. Review generated SQL, commit to git, run with `pnpm migrate`.

Use `drizzle-zod` to generate Zod validation schemas from Drizzle tables — single source of truth for types and runtime validation.

**Migration discipline:**
- Always backward-compatible (no dropping columns, no NOT NULL without defaults)
- Run migrations before deploy (CI handles this automatically)
- Generated SQL is reviewable and committed to git

---

## CI/CD: GitHub Actions

### Pipeline

**On Pull Request:** lint -> typecheck -> unit tests -> deploy preview (SST to `pr-N` stage) -> E2E tests against preview -> comment with preview URL

**On Push to Main:** lint -> typecheck -> unit tests -> run migrations -> deploy to production

### Key Decisions

- **AWS OIDC** for credentials (no long-lived AWS keys in GitHub secrets)
- **Per-PR preview environments** via SST stages (`pr-42`, `pr-43`) with Neon branches
- **Migrations before deploy** (schema changes must land before code that expects them)
- **Automatic cleanup** on PR close (`sst remove --stage pr-N`)

### Required GitHub Secrets

`AWS_ROLE_ARN`, `PRODUCTION_DATABASE_URL`, `PREVIEW_DATABASE_URL`, `SENTRY_DSN`, OAuth credentials (Google, Discord, Apple), Twilio credentials.

### Rollback

Code: revert commit, merge to main, auto-deploys. Database: write backward-compatible migrations. Last resort: restore from RDS snapshot.

---

## File Storage: S3

Two buckets: **public** (event images, campaign logos, via CloudFront CDN) and **private** (training materials, credentials, via presigned URLs).

Uploads use **presigned URLs** — client uploads directly to S3, no Lambda payload limits, no proxy overhead.

**Cost:** < $5/month for realistic MVP usage.
