# Donations & Sustainability

**Decision:** Platform donations via Stripe. No subscriptions, no paywalls, no complex billing.

## Revenue Model

**Platform is free for all workspaces.** Revenue comes from:

1. **Individual donations** - Tech workers, allies, supporters donate to sustain the platform
2. **Philanthropic donations** - Grants, foundations, one-time large donations
3. **(Post-MVP) Workspace donations** - Organizers can donate on behalf of their workspace to support mutual aid

## Philosophy

### Key principles

- **Free at point of use:** No paywalls, no subscription tiers, no "freemium" upsells
- **Transparent costs:** Show actual platform costs so donors understand where money goes
- **Subsidize organizing:** Platform exists to reduce organizer friction, not extract value
- **Simplicity:** Just donate if you want to support the work
- **Sustainability:** Target $5k/month to pay maintainer + cover infrastructure

### Why No Cost Tracking Per Workspace

**Previous approach (rejected):**
- Track SMS/email costs per workspace
- Show "you've incurred $12.50 in costs"
- Soft-ask donations when costs exceed donations

**Why we dropped this:**
- Creates guilt/obligation ("we're costing the platform money")
- Discourages usage ("should I send this announcement?")
- Complex to implement (cost tracking, quota management)
- **SMS is no longer a significant cost** (only used for signup verification, ~$0.0079 per volunteer one-time)

**New approach:**
- All workspaces are free (no cost tracking, no guilt)
- Platform donations fund infrastructure + mutual aid subsidies
- Transparent about actual costs: "Platform costs ~$100/month to run, donations help us sustain and grow"

## Actual Platform Costs

### Fixed costs (monthly)

- Aurora Serverless v2: $54/month
- Neon (PR preview databases): $19/month
- Twilio (phone number for verification SMS): $1/month
- **Total fixed: $74/month**

### Variable costs (per user growth)

- Verification SMS: $0.0079 per new volunteer (one-time)
- Email: ~$0 (SES free tier covers 62,000 emails/month)
- Web push notifications: $0
- S3 storage: <$5/month

**At 1,000 new volunteers/month:**
- SMS verification: $7.90/month
- **Total variable: ~$8/month**

**Total platform cost at moderate scale: ~$82/month**

### To sustain full-time development

**Target revenue: $5,000/month**
- Infrastructure: $82/month
- Maintainer salary: $4,918/month

**How to get there:**
- 50 donors at $100/month = $5,000
- OR 100 donors at $50/month = $5,000
- OR 200 donors at $25/month = $5,000
- OR mix of individual + philanthropic donations

## Database Schema

```ts
// packages/db/schema.ts
import { pgTable, uuid, decimal, text, timestamp } from 'drizzle-orm/pg-core'

// Track donations to the platform
export const donations = pgTable('donations', {
  id: uuid('id').primaryKey().defaultRandom(),
  amount: decimal('amount', { precision: 10, scale: 2 }).notNull(), // $100.00
  stripePaymentIntentId: text('stripe_payment_intent_id').unique(),
  donorEmail: text('donor_email'),
  donorName: text('donor_name'),
  isRecurring: boolean('is_recurring').default(false), // For post-MVP recurring donations
  status: text('status').notNull(), // 'pending', 'succeeded', 'failed'
  createdAt: timestamp('created_at').defaultNow().notNull(),
  completedAt: timestamp('completed_at')
})
```

## Implementation: Platform Donations

### Donation flow (Stripe Checkout)

1. User clicks "Donate" button in workspace dashboard
2. API creates Stripe Checkout session
3. User completes payment
4. Stripe webhook confirms payment
5. Record donation in database

### API route: Create Stripe Checkout session

```ts
// apps/web/app/api/donate/route.ts
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { db, donations } from '@/db/schema'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
})

export async function POST(request: NextRequest) {
  const { amount, donorName, donorEmail } = await request.json()

  // Create pending donation record
  const [donation] = await db.insert(donations).values({
    amount: amount.toString(),
    donorName,
    donorEmail,
    status: 'pending'
  }).returning()

  // Create Stripe Checkout session
  const session = await stripe.checkout.sessions.create({
    mode: 'payment',
    payment_method_types: ['card'],
    line_items: [{
      price_data: {
        currency: 'usd',
        unit_amount: Math.round(amount * 100), // Convert to cents
        product_data: {
          name: 'NewPlatform Donation',
          description: 'Support free organizing infrastructure for mutual aid and community organizing'
        }
      },
      quantity: 1
    }],
    metadata: {
      donationId: donation.id
    },
    success_url: `${process.env.APP_URL}/donate/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.APP_URL}/donate/cancelled`
  })

  return NextResponse.json({ checkoutUrl: session.url })
}
```

### Stripe webhook handler

```ts
// apps/web/app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { db, donations } from '@/db/schema'
import { eq } from 'drizzle-orm'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
})

export async function POST(request: NextRequest) {
  const body = await request.text()
  const sig = request.headers.get('stripe-signature')!

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (err) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
  }

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object as Stripe.Checkout.Session
    const { donationId } = session.metadata!

    // Update donation status
    await db.update(donations)
      .set({
        status: 'succeeded',
        stripePaymentIntentId: session.payment_intent as string,
        completedAt: new Date()
      })
      .where(eq(donations.id, donationId))
  }

  return NextResponse.json({ received: true })
}
```

## UX: Donation Page

Simple, transparent donation flow:

```tsx
// apps/web/app/donate/page.tsx
export default function DonatePage() {
  const [amount, setAmount] = useState(25)

  async function handleDonate() {
    const res = await fetch('/api/donate', {
      method: 'POST',
      body: JSON.stringify({ amount })
    })
    const { checkoutUrl } = await res.json()
    window.location.href = checkoutUrl
  }

  return (
    <div>
      <h1>Support Free Organizing Infrastructure</h1>

      <div className="transparency">
        <h2>Where Your Donation Goes</h2>
        <p>Platform costs: ~$100/month (servers, database, SMS verification)</p>
        <p>Development: Your donations help us build features and support organizers</p>
        <p>Current monthly donations: $X/month</p>
        <p>Sustain ability goal: $5,000/month (full-time maintenance + growth)</p>
      </div>

      <div className="donation-form">
        <h2>Donate</h2>
        <div className="amount-buttons">
          <button onClick={() => setAmount(10)}>$10</button>
          <button onClick={() => setAmount(25)}>$25</button>
          <button onClick={() => setAmount(50)}>$50</button>
          <button onClick={() => setAmount(100)}>$100</button>
        </div>
        <input
          type="number"
          value={amount}
          onChange={(e) => setAmount(Number(e.target.value))}
        />
        <button onClick={handleDonate}>Donate ${amount}</button>
      </div>

      <div className="impact">
        <h2>Impact</h2>
        <p>$25/month helps us serve 500+ volunteers with free notifications</p>
        <p>$100/month sponsors unlimited organizing for mutual aid groups</p>
        <p>Every dollar keeps this infrastructure free for grassroots organizing</p>
      </div>
    </div>
  )
}
```

## Growth Projections

### Scenario: 1,000 total volunteers across all workspaces

**Monthly costs:**
- Infrastructure (fixed): $74
- Verification SMS (100 new volunteers/month): $0.79
- Email (negligible, free tier): $0
- Web push (free): $0
- **Total: ~$75/month**

**Revenue needed for sustainability:**
- Infrastructure: $75/month
- Full-time maintainer: $5,000/month
- **Target: $5,075/month**

**Donor mix to achieve $5k/month:**
- 25 donors at $100/month = $2,500
- 50 donors at $50/month = $2,500
- **Total: 75 donors = $5,000/month**

OR:
- 10 philanthropic donors at $200/month = $2,000
- 120 individual donors at $25/month = $3,000
- **Total: 130 donors = $5,000/month**

### Why This is Achievable

**Tech worker donors:**
- One good conference talk / blog post about the platform
- "I spend $100/month on Spotify, I can support organizing infrastructure"
- Tax-deductible (if we get 501(c)(3) status post-MVP)

**Philanthropic donations:**
- Grants from tech-focused foundations
- One-time large donations from aligned individuals
- Corporate matching programs

**Organizer donations:**
- Workspaces that have budget can donate to sustain the platform
- "We saved $500 not paying for commercial tools, we can donate $50"

## Post-MVP: Recurring Donations

**Stripe Checkout supports recurring payments:**
- Monthly recurring donations ($10/month, $25/month, $100/month)
- Better than one-time (predictable revenue)
- Can offer "sustainer" badge/recognition for recurring donors

**Implementation:**
```ts
// Create recurring donation checkout
const session = await stripe.checkout.sessions.create({
  mode: 'subscription', // instead of 'payment'
  line_items: [{
    price: 'price_recurring_25', // Stripe Price ID
    quantity: 1
  }]
})
```

## Alternatives Considered

### Subscription tiers / paid features

- Charge for SMS notifications, advanced features, etc.
- Rejected: Creates friction, guilt, and discourages usage
- Web push notifications are free—no reason to charge for them

### Cost tracking per workspace

- Track and display "you've cost us $X"
- Rejected: Creates guilt, discourages usage, complex to implement
- Better to just ask for donations based on impact

### Required payment for high-usage

- Block access if usage exceeds donations
- Rejected: Contradicts "accessibility-first" and "never block access"
- Better to subsidize from general donations and grants

---

**Related:**
- [Integrations](./integrations.md) for SMS and Email implementation
- [Infrastructure](./infrastructure.md) for database schema
- [Observability](./observability.md) for monitoring payment failures
