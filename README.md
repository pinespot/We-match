# We-Match

A mobile-first, Tinder-style dating web app. Next.js (App Router) + Tailwind + Supabase + Flutterwave.

## ⚠️ Security first

This project ships with **zero real credentials**. Every key is read from environment
variables. Before you deploy:

1. Copy `.env.local.example` to `.env.local` and fill in your **own** keys for local dev.
2. In Netlify: Site settings → Environment variables → add the same keys with real values.
3. Never commit `.env.local` (already gitignored).
4. If any key was ever pasted into a chat, doc, or public repo, **rotate it immediately**
   in the Supabase / Flutterwave dashboards before going live.

## 1. Install

```bash
npm install
```

## 2. Set up Supabase

1. Create a project at supabase.com.
2. Go to SQL Editor, paste the entire contents of `supabase/schema.sql`, and run it.
3. Go to Storage → New bucket → name it `profile-photos` → set **Public** → create.
   (The schema.sql file includes the storage policies for this bucket — re-run those
   specific `create policy` statements after creating the bucket if they errored on
   first run because the bucket didn't exist yet.)
4. Go to Authentication → Providers → Email → **turn OFF "Confirm email"** so signups
   get instant access, per the "Simple Email and Password login (instant access)" spec.
5. Go to Database → Replication → enable replication on the `messages` table (or confirm
   the `alter publication supabase_realtime add table messages;` line at the bottom of
   schema.sql ran successfully).
6. Copy your Project URL and anon public key into `.env.local` as
   `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
7. Copy your service_role key (Settings → API) into `SUPABASE_SERVICE_ROLE_KEY`.
   **This key must never be exposed to the browser** — it's only used in
   `app/api/payments/webhook` and `app/api/cron/expire-plans`.

## 3. Set up Flutterwave

1. Get your test (then live) keys from the Flutterwave dashboard → Settings → API.
2. Set `NEXT_PUBLIC_FLUTTERWAVE_PUBLIC_KEY` and `FLUTTERWAVE_SECRET_KEY` in `.env.local`.
3. Set a random string as `FLUTTERWAVE_WEBHOOK_SECRET_HASH` — paste the same string into
   Flutterwave dashboard → Settings → Webhooks → "Secret Hash" field.
4. Set the webhook URL in the Flutterwave dashboard to:
   `https://YOUR_DOMAIN/api/payments/webhook`

## 4. Set up the expiry cron

The `/api/cron/expire-plans` route needs to be hit daily to downgrade expired premium
users. Use Netlify Scheduled Functions, or any external cron service (cron-job.org,
GitHub Actions, etc.) configured to:

```
POST https://YOUR_DOMAIN/api/cron/expire-plans
Header: x-cron-secret: YOUR_CRON_SECRET
```

Note: the swipe route (`/api/swipe`) also independently re-checks `premium_expires_at`
on every request, so even if the cron is delayed, expired users can't sneak in extra
swipes — the cron just keeps the `is_premium` flag visually accurate.

## 5. Run locally

```bash
npm run dev
```

Visit http://localhost:3000 — you'll land on `/login`.

## 6. Deploy to Netlify

1. Push this repo to GitHub.
2. In Netlify: New site from Git → select repo.
3. Build command: `next build` — Netlify's Next.js plugin handles the rest automatically.
4. Add all env vars from `.env.local.example` under Site settings → Environment variables
   (with your real values).
5. Set up the Flutterwave webhook and cron job to point at your live Netlify URL
   (steps 3–4 above).

## Project structure

```
app/
  (auth)/login, signup          — auth pages
  (main)/discover                — swipe deck
  (main)/matches                 — match list
  (main)/chat/[matchId]          — realtime chat
  (main)/profile                 — edit profile + photos
  (main)/upgrade, upgrade/callback — pricing + payment redirect
  api/swipe                      — server-enforced swipe counter
  api/payments/initiate          — starts Flutterwave checkout
  api/payments/webhook           — verifies payment, grants premium
  api/cron/expire-plans          — daily downgrade job
components/                      — SwipeDeck, SwipeCard, PaywallModal,
                                    PhotoUpload, ChatWindow
config/plans.ts                  — single source of truth for pricing
lib/supabase/                    — client.ts (browser), server.ts (RSC),
                                    admin.ts (service-role, server-only)
lib/flutterwave.ts                — Flutterwave API helpers
supabase/schema.sql               — full DB schema, RLS, triggers, RPC
```

## Business logic summary

- **Free swipe limit:** 12 swipes, enforced server-side in `api/swipe/route.ts` by
  reading `profiles.swipes_used` fresh from the DB on every request — never trusted
  from client state.
- **Premium plans:** configured in `config/plans.ts`. Edit prices/durations there only.
- **Payment flow:** client calls `api/payments/initiate` → redirected to Flutterwave →
  Flutterwave calls `api/payments/webhook` server-to-server → webhook re-verifies the
  transaction directly with Flutterwave's API (never trusts the webhook payload alone)
  → grants `is_premium = true` and resets `swipes_used`.
- **Expiry:** `premium_expires_at` is checked live on every swipe request; a daily cron
  also flips `is_premium` back to false for hygiene/UI accuracy.
- **Messaging:** allowed pre-match (sender just needs to be the authenticated user —
  enforced via RLS `messages_insert_own` policy), with Supabase Realtime pushing new
  messages instantly via Postgres change subscriptions.
