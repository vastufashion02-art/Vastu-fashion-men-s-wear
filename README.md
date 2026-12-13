# VASTU FASHION MEN'S WEAR — Vercel-ready starter

A Next.js + Supabase starter for a responsive menswear storefront, product-wise payment rules, admin order management and a customer tracking page.

## Important: what is included / what still needs configuration

Included in source:
- Premium charcoal / black / warm-gold responsive storefront.
- Home, About, Gallery, Services and Contact pages.
- Product catalogue read from Supabase.
- Admin login via Supabase Auth; product add/edit and order status/payment review.
- Per-product prepaid discount, advance amount and partial-COD permission.
- Checkout validates payment rules again on the server.
- UPI QR asset and UPI ID `jaishika2001.wallet@phonepe`.
- Customer order tracking lookup by order ID + mobile number.
- Manual courier, AWB and tracking URL fields.
- Per-order Manual / Automatic tracking mode selector.
- Shiprocket webhook receiver endpoint at `/api/shiprocket/webhook?key=YOUR_SECRET`, which appends incoming scan events and maps common shipment statuses when a matching AWB exists.

Must be configured before public launch:
- Supabase project, schema, environment variables and admin user.
- Upload the correct current payment QR into `public/uploads/payment-qr.webp` (the included QR came from the previously supplied project asset; verify it scans to the intended UPI account).
- Add product images and products in Admin.
- Configure Shiprocket booking and webhook delivery in your Shiprocket account. The webhook receiver is included, but you must configure the correct event payload, secret URL and shipment booking flow, then test with a real test shipment. This starter does not automatically create/book a shipment or guarantee that every Shiprocket payload variation is mapped.
- UPI payments are manually verified by checking UTR in your payment app/bank. This starter does not verify UPI payments automatically.
- Razorpay is not activated. Add it later through a server-side order/payment verification flow.
- Configure privacy policy, terms, shipping/return policy, GST/invoice requirements and customer support details before taking public orders.

## Run locally
1. Install Node.js 20 or newer on a computer or cloud development environment.
2. Copy `.env.example` to `.env.local` and fill in Supabase settings.
3. In Supabase SQL Editor, run `supabase/schema.sql`.
4. In Supabase Authentication, create your admin user manually. Do not enable public sign-up.
5. `npm install`
6. `npm run dev`

## Deploy to Vercel
1. Upload this project to a private GitHub repository.
2. Import that repository in Vercel.
3. Add every required `.env.example` variable in Vercel Project Settings → Environment Variables.
4. Deploy. Re-deploy after changing environment variables.
5. Test a sample order, payment verification, admin login, customer tracking and mobile layout before sharing the website.

## Payment calculation
- Prepaid: sum(product price × quantity) minus the configured prepaid discount per unit.
- Partial COD: sum(product advance amount × quantity) is paid now; the remaining cart balance is intended to be collected by courier on delivery.
- Partial COD appears only when every product in the cart allows it.
- A courier shipment must be booked with the COD balance amount (not the full order total). Confirm your courier supports this and its COD remittance terms before shipping.
- Admin must verify the advance payment before confirming / booking a partial-COD order.

## Security notes
- Never expose `SUPABASE_SERVICE_ROLE_KEY`, Shiprocket password/token or Razorpay secret in client-side code.
- The `authenticated` RLS policies assume only trusted staff accounts are created in Supabase Auth. Restrict account creation and review policies before launch.
- Add rate limiting, bot protection, audit logs and stronger admin role checks before scaling.
