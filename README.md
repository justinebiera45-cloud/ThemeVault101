# ThemeVault

A Next.js starter for a digital marketplace selling website themes and templates.

## Included

- Responsive storefront and product search/category filters
- Supabase email/password authentication
- Admin-only product management
- Supabase database schema with Row Level Security
- Private `theme-files` storage bucket integration
- PayMongo checkout session starter for GCash and Maya
- PayMongo webhook endpoint starter
- Paid-order-gated signed downloads
- Vercel-ready Next.js app

## 1. Requirements

- Node.js 20 or newer
- A Supabase project
- A PayMongo account with GCash and Maya enabled
- A Vercel account

## 2. Install

```bash
npm install
cp .env.example .env.local
```

Fill `.env.local` with your own Supabase and PayMongo values. Never commit `.env.local`.

## 3. Configure Supabase

1. Open Supabase SQL Editor.
2. Run `supabase/schema.sql`.
3. In Storage, create a **private** bucket named `theme-files`.
4. Create an account using `/login`.
5. In Authentication > Users, find that account's UUID.
6. In SQL Editor, run:

```sql
update public.profiles
set role = 'admin'
where id = 'YOUR_AUTH_USER_UUID';
```

Only promote your own trusted account. Never let users choose their own role.

## 4. Add environment variables

Copy `.env.example` to `.env.local` and set:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` (server only; never expose)
- `PAYMONGO_SECRET_KEY`
- `PAYMONGO_WEBHOOK_SECRET`
- `NEXT_PUBLIC_SITE_URL`

Use PayMongo test credentials first. Configure the webhook URL as:

`https://YOUR_DOMAIN/api/webhooks/paymongo`

Subscribe to the checkout session payment-paid event in the PayMongo dashboard. Verify the exact webhook event payload and signature format against your PayMongo account's current documentation before enabling live payments.

## 5. Run locally

```bash
npm run dev
```

Open http://localhost:3000.

## 6. Deploy to Vercel

1. Push this project to GitHub.
2. Import the repository into Vercel.
3. Add all `.env.local` variables in Vercel Project Settings > Environment Variables.
4. Deploy.
5. Set `NEXT_PUBLIC_SITE_URL` to your deployed domain and redeploy.

## Important security and launch checklist

- The service-role key is server-only. Do not prefix it with `NEXT_PUBLIC_`.
- Admin status is stored in `profiles.role`; promote an account manually in SQL.
- Keep the Storage bucket private.
- Upload ZIP files to `theme-files` and save their object path in `products.storage_path`.
- Use PayMongo test mode first. Do not accept real payments until webhook signature verification and event payload mapping have been tested against real test events.
- The webhook handler is a starter. Confirm event shape and verify the checkout/payment amount and currency against the order before production use.
- Add rate limiting, logging, refund handling, email receipts, duplicate-webhook idempotency and stronger checkout reconciliation before launch.
- This starter is not a guarantee of income. You need rights to every theme you sell and clear customer licensing terms.
