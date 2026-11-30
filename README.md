# NETHRION — Fashion Store Starter

A responsive Next.js storefront with editorial styling, product browsing, search/filter/sort, product detail pages, a persistent local cart, and a Stripe Checkout session endpoint.

## 1. Requirements
- Node.js 18.17+ (Node 20 LTS recommended)
- npm
- A Stripe account for live/test checkout

## 2. Run locally
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000.

The storefront and local cart work without payment credentials. Checkout intentionally returns a clear configuration error until Stripe is configured.

## 3. Configure Stripe
1. Create a Stripe account and obtain a **test-mode secret key**.
2. Add it to `.env.local` as `STRIPE_SECRET_KEY=sk_test_...`.
3. Set `NEXT_PUBLIC_SITE_URL=http://localhost:3000`.
4. Restart the development server.
5. Test checkout with Stripe's published test card details. Do not use real card details in test mode.

Before production, configure your Stripe business account, supported payment methods and Indian business/payment compliance. Confirm whether Stripe supports your intended account and settlement setup. Never expose the secret key in client-side code.

## 4. Replace demo content
- Product names, prices, descriptions, sizes and image URLs: `data/products.js`
- Brand story: `app/about/page.js`
- Customer care email and social links: `app/contact/page.js` and `components/SiteFooter.js`
- Homepage campaign imagery and copy: `app/page.js`
- Fonts and full design system: `app/globals.css`

Product images currently use remote Unsplash URLs as visual demo assets. Replace them with properly licensed, optimized product photography before launch.

## 5. Important production work
This is a working storefront starter, not a production-ready business backend. Before accepting real orders:
- Add a database and inventory management (e.g. PostgreSQL/Supabase) instead of the demo in-code catalogue.
- Add Stripe webhook verification and persist paid orders server-side. Do not treat a redirect to the success URL as proof of payment.
- Add shipping rates, tax rules, cancellation/refund workflows, order emails and customer support processes.
- Connect the contact form and newsletter to a trusted server-side service; the current contact form is intentionally marked as demo-only and the newsletter opens an email draft.
- Add authentication only if customer accounts are genuinely required.
- Publish accurate shipping, returns, privacy and terms policies.
- Add analytics with consent where required, rate limiting, input validation, monitoring and backups.
- Run accessibility checks, device/browser QA and Lighthouse before launch.

## 6. Build check
```bash
npm run build
npm start
```
Use `npm run build` to catch production compilation errors before deployment. Deploy to a Node-compatible host such as Vercel after configuring environment variables.
