# CI/CD

**Decision:** GitHub Actions for continuous integration and deployment.

## Why GitHub Actions

- ✅ Already where the code is (no separate service)
- ✅ Free for public repos, 2000 minutes/month for private repos
- ✅ SST has good support (examples, documentation)
- ✅ Built-in secrets management
- ✅ Easy PR preview environments
- ✅ OIDC support for AWS (no long-lived credentials)

## Pipeline

### On Pull Request

1. **Lint** (`pnpm lint`)
2. **Type check** (`pnpm typecheck`)
3. **Unit tests** (`pnpm test`)
4. **Deploy preview** (SST deploys to `pr-${number}` stage)
5. **E2E tests** (Playwright against preview environment)
6. **Comment on PR** with preview URL

### On Push to Main

1. Lint, type check, unit tests (same as PR)
2. **Run migrations** (against production database)
3. **Deploy to production** (SST deploy to `production` stage)

## Key Decisions

### AWS OIDC (no long-lived credentials)

```yaml
permissions:
  id-token: write  # Required for OIDC

- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}  # IAM role, not keys
```

**Setup:** Create GitHub OIDC provider in AWS IAM → Create IAM role → Add role ARN to GitHub secrets. More secure than storing AWS access keys.

### PR previews (ephemeral environments)

```bash
pnpm sst deploy --stage pr-${{ github.event.pull_request.number }}
```

Each PR gets isolated stack: `pr-42.example.com`, `pr-43.example.com`

**Cleanup on PR close:**

```yaml
# .github/workflows/cleanup-previews.yml
on:
  pull_request:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - name: Remove preview stack
        run: pnpm sst remove --stage pr-${{ github.event.pull_request.number }}
```

### Migrations before deploy

```yaml
- name: Run migrations
  run: pnpm migrate
  env:
    DATABASE_URL: ${{ secrets.PRODUCTION_DATABASE_URL }}

- name: Deploy to production
  run: pnpm sst deploy --stage production
```

**Order matters:** Migrations first (schema changes), then deploy (expects new schema).

### E2E tests against preview

```yaml
e2e-tests:
  needs: deploy-preview  # Wait for preview deployment
  steps:
    - name: Run E2E tests
      run: pnpm test:e2e
      env:
        BASE_URL: https://pr-${{ github.event.pull_request.number }}.example.com
```

## Complete Workflow Example

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test

  deploy-preview:
    if: github.event_name == 'pull_request'
    needs: lint-and-test
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      - run: pnpm install --frozen-lockfile
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: pnpm migrate
        env:
          DATABASE_URL: ${{ secrets.PREVIEW_DATABASE_URL }}
      - run: pnpm sst deploy --stage pr-${{ github.event.pull_request.number }}

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: lint-and-test
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      - run: pnpm install --frozen-lockfile
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: pnpm migrate
        env:
          DATABASE_URL: ${{ secrets.PRODUCTION_DATABASE_URL }}
      - run: pnpm sst deploy --stage production
```

## Required GitHub Secrets

- `AWS_ROLE_ARN` (for OIDC authentication)
- `PRODUCTION_DATABASE_URL`
- `PREVIEW_DATABASE_URL`
- `SENTRY_DSN`
- OAuth credentials (Google, Discord, Apple client IDs/secrets)
- Twilio credentials

## Cost

- Public repo: Free unlimited minutes
- Private repo: 2000 free minutes/month, then $0.008/minute
- Typical usage (10 PRs/week × 5 min each): ~200 min/month (within free tier)

## What We're NOT Doing

- ❌ **Staging environment:** PR previews are sufficient for testing
- ❌ **Deployment approvals:** Merge to main = auto-deploy (add approvals later if needed)
- ❌ **Matrix builds:** Only targeting Node 20 LTS
- ❌ **Docker builds:** SST handles bundling
- ❌ **Separate CI service** (CircleCI, Jenkins): GitHub Actions does everything we need

## Rollback Strategy

- **Code rollback:** Revert commit, merge to main, auto-deploys
- **Database rollback:** Write backward-compatible migrations (no breaking schema changes). If migration breaks, restore from RDS snapshot (manual, last resort).

---

**Related:**
- [Infrastructure](./infrastructure.md) for SST deployment and database migrations
- [Frontend](./frontend.md) for Playwright E2E tests
- [Observability](./observability.md) for monitoring deployments
