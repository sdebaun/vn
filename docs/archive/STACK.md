# Stack & Tooling

Quick reference. For detailed rationale and "why not X" decisions, see `docs/stack/`.

---

## Core Stack

| Layer                  | Choice                           | Cost               |
| ---------------------- | -------------------------------- | ------------------ |
| **Runtime**            | Node.js LTS                      | $0                 |
| **Package Manager**    | pnpm                             | $0                 |
| **Tooling**            | ESLint + Prettier + vitest       | $0                 |
| **API**                | tRPC                             | $0                 |
| **Infrastructure**     | SST v3 + AWS                     | Variable           |
| **Database (prod)**    | Aurora Serverless v2 + RDS Proxy | ~$54/mo            |
| **Database (preview)** | Neon branches                    | $19/mo             |
| **ORM**                | Drizzle + Zod                    | $0                 |
| **Auth**               | Better Auth (OAuth)              | $0                 |
| **Frontend**           | Next.js App Router               | Variable           |
| **Testing**            | Playwright + vitest              | $0                 |
| **File Storage**       | S3 + CloudFront                  | ~$5/mo             |
| **Email**              | AWS SES                          | ~$0                |
| **SMS**                | Twilio                           | ~$9/mo             |
| **Payments**           | Stripe Checkout                  | 2.9% + $0.30       |
| **Logging**            | Pino + CloudWatch                | $0                 |
| **Error Tracking**     | Sentry                           | $0 (<5k errors/mo) |
| **CI/CD**              | GitHub Actions                   | $0 (public repo)   |

**Total fixed costs:** ~$87/month (Aurora $54 + Neon $19 + Twilio $9 + S3/misc $5)

---

## Detailed Documentation

- [@architecture.md](./stack/architecture.md) — Patterns, API architecture, all technology decisions & rejections
- [@infrastructure.md](./stack/infrastructure.md) — SST, database, CI/CD, runtime, file storage
- [@integrations.md](./stack/integrations.md) — Auth, email, SMS, push, payments, observability
- [@frontend.md](./stack/frontend.md) — Next.js, Playwright, PWA
