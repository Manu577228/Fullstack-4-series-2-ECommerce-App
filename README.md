# E-Commerce App

A storefront learning project using Next.js App Router, Sanity and Stripe Checkout.

## Stack

Next.js 13.4.4, React 18, TypeScript, Tailwind CSS, Sanity 3 and Stripe.

## Architecture

```text
Storefront → product catalog / Sanity
Cart → POST /api/checkout → inventory validation → Stripe Checkout
```

- `app/products/[slug]`: product detail page.
- `app/cart`: cart page.
- `app/studio`: Sanity Studio page.
- `app/api/checkout/route.ts`: validates cart items against configured inventory and creates a Stripe Checkout session.
- `config/inventory.ts`: inventory configuration.

## Local setup

Install dependencies with `npm ci`. Configure `.env.local` with your own Sanity project ID and dataset (`NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`) and Stripe test secret (`STRIPE_SECRET_KEY`). Review the remaining integration configuration before running checkout. Never commit secret keys.

```bash
npm run dev
```

Open http://localhost:3000.

## Checks

```bash
npm run lint
npm run typecheck
npm run build
```

## Screenshots

![Storefront](Sample-UI-1.PNG)

## Known limitations

The checkout route references a fixed Stripe shipping-rate ID; replace it with a rate from your own test account before testing checkout. Payment and deployment have not been verified in this documentation update. Review trusted redirect origins and dependency security before production use.

See [LICENSE](LICENSE).
