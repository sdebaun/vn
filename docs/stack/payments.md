# Payments

**Decision:** Stripe Checkout for one-time platform donations. No subscriptions, no workspace billing.

See [@docs/PRODUCT.md](../PRODUCT.md) for the product rationale behind the donation-based revenue model.

## Technical Overview

**Use case:** Accept one-time donations to sustain the platform

**Technology:** Stripe Checkout (not Stripe Billing, not custom integration)

**Why Stripe Checkout:**
- Pre-built, PCI-compliant payment UI (no custom card forms)
- Handles success/cancel redirects, webhooks for payment confirmation
- Simple integration (create session, redirect user, handle webhook)
- Well-documented, battle-tested

**Alternatives considered:**
- **Stripe Billing:** Overkill for simple one-time donations, designed for SaaS subscriptions
- **PayPal:** Worse UX, more complicated refunds, less reliable webhooks
- **Crypto payments:** Too volatile, poor UX, adds compliance complexity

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

## Post-MVP: Recurring Donations

**Stripe Checkout supports recurring payments via Subscription mode:**

```ts
// Create recurring donation checkout
const session = await stripe.checkout.sessions.create({
  mode: 'subscription', // instead of 'payment'
  line_items: [{
    price: 'price_recurring_25', // Stripe Price ID for $25/month plan
    quantity: 1
  }],
  success_url: `${process.env.APP_URL}/donate/success?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `${process.env.APP_URL}/donate/cancelled`
})
```

**Benefits:**
- Predictable revenue
- Lower transaction fees (2.9% + $0.30 vs 2.9% + $0.30 per transaction, but fewer transactions)
- Customer portal for self-service cancellation (no manual refunds)

**Implementation note:** Requires additional webhook handling for `customer.subscription.deleted` events.

---

**Related:**
- [Integrations](./integrations.md) - SMS and Email costs
- [Infrastructure](./infrastructure.md) - Database schema
- [Observability](./observability.md) - Monitoring payment webhook failures
