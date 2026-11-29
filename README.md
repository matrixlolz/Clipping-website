<div align="center">

# Apex Clipping

**A UGC / clipping campaign platform — brands fund campaigns, creators submit clips, admins approve and pay out by views.**

Built with Next.js 14 (App Router), Supabase Auth, MySQL and the Whop SDK.

</div>

---

> ## 🔐 Security notice — read this first
>
> A `.env` file containing **live credentials** (Whop API key, a Supabase
> `service_role` JWT, and MySQL host/user/password) was committed to this
> repository's history. It has been removed from tracking and added to
> `.gitignore`, but **removing a file does not revoke a secret** and the old
> commits still contain it.
>
> Rotate all of them before doing anything else:
>
> | Secret | Where to rotate |
> |---|---|
> | `WHOP_API_KEY` | Whop dashboard → Developer → your app → API keys |
> | `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Project Settings → API → *Roll service role key* |
> | MySQL password | Hostinger/hPanel → MySQL → change user password |
> | `NEXT_PUBLIC_WHOP_APP_ID` | not secret, no action needed |
>
> Then set the new values in your hosting provider's environment settings —
> never in a committed file.

---

## Overview

Apex Clipping is a two-sided marketplace for short-form content:

- **Brands** create a campaign, set a budget and a reward rate (per 1,000 views or
  per platform), describe the content they want, and fund it.
- **Creators** browse campaigns, link their TikTok / Instagram / YouTube accounts,
  submit clip URLs, and accumulate earnings as views are tracked.
- **Admins** review submissions, verify social accounts, approve brand
  applications, and manage payouts.

The app also ships as a **Whop-embeddable experience**, so each Whop company gets
a scoped storefront at `/experiences/[experienceId]/…`.

---

## Features

### Brands

- Multi-step launch wizard (settings → content requirements → funding) with a live preview
- Campaign dashboard: budget, spend, impressions, submission pipeline
- Per-platform reward configuration (TikTok / Instagram / YouTube / X)
- Brand application flow for new accounts

### Creators

- Categorised campaign feed (Gaming, Fitness, Tech, Music, Food, …) with filters
  and a per-campaign leaderboard
- Clip submission with platform selection and view tracking
- Earnings view per campaign, eligibility checks, payout requests
- Social account linking with bio-code proof of ownership

### Admins

- Dashboard: total spend, pending payouts, active campaigns, brand pipeline
- Submission review (approve / reject with reason), drill-down by campaign and by user
- Campaign-level and user-level payout management
- Brand application and social account moderation

---

## Architecture

There are **two data paths**, and this trips people up when setting the project up:

```
Browser (React / TanStack Query)
   │
   ├── /api/*  ──────────────► Next.js route handlers ──► MySQL (mysql2)
   │   campaigns, campaign-thumbnail,             (MYSQL_* env vars)
   │   campaign-draft, whop/*
   │
   └── NEXT_PUBLIC_API_URL ──► external REST backend ──► MySQL
       /auth/*, /profiles/*, /query, campaigns,       (NOT in this repo)
       social-accounts
```

- **Route handlers inside this repo** (`src/app/api/**`) connect to MySQL directly
  on the server and handle campaign creation, thumbnails, drafts and Whop lookups.
- **Client-side hooks** (`useAuth`, `useCampaigns`, `useSocialAccounts`,
  `Views/Profile.tsx`, `Settings.tsx`) call a separate REST API whose base URL is
  `NEXT_PUBLIC_API_URL`. **That backend is not included here** — without it,
  sign-in, profiles and most campaign/social data will not load.

Supabase is used for its auth/JWT surface and generated DB types
(`src/integrations/supabase/types.ts`); the campaign data lives in MySQL.

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router), React 18, TypeScript |
| Styling | Tailwind CSS, shadcn/ui, Radix UI, Framer Motion, next-themes |
| Client data | TanStack Query |
| Auth | Supabase Auth + JWT, bcryptjs, `jsonwebtoken`, Whop SDK |
| Database | MySQL via `mysql2` (server-side), Supabase Postgres types |
| Forms / validation | React Hook Form, Zod |
| Charts | Recharts |
| Bio verification | Python 3, Apify actors, instaloader, Google API client |
| Deployment | Vercel-compatible; GitHub Actions cron for view refresh |

---

## Requirements

| | |
|---|---|
| Node.js | 18 or newer |
| npm | ships with Node (a `bun.lockb` is also present if you prefer Bun) |
| Supabase project | for auth + generated types |
| MySQL database | 8.0+ (the schema is **not** included — see below) |
| Whop app | an `app_...` id, see [WHOP_SETUP.md](WHOP_SETUP.md) |
| External API backend | reachable at `NEXT_PUBLIC_API_URL` (not in this repo) |
| Python 3.12+ | only for `scripts/verify_*_bio.py` |

---

## Getting started

### 1. Install

```bash
npm install
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Fill in `.env`:

| Variable | Purpose | Needed by |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | `src/integrations/supabase/client.ts` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase anon/public key | same |
| `SUPABASE_SERVICE_ROLE_KEY` | privileged Supabase calls (server only) | server helpers |
| `MYSQL_HOST` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_DATABASE` | MySQL connection | `src/app/api/**` |
| `NEXT_PUBLIC_WHOP_APP_ID` | Whop app id (`app_...`) | Whop embed + install URL |
| `WHOP_API_KEY` | server-side Whop API calls | `src/app/api/whop/**` |
| `NEXT_PUBLIC_API_URL` | base URL of the external REST backend | `src/integrations/mysql/api.ts` |
| `APIFY_TOKEN` | Apify token for bio verification | `scripts/verify_*_bio.py` |

`/api/campaigns` throws `MySQL is not configured (MYSQL_HOST, MYSQL_USER, MYSQL_DATABASE)`
if the `MYSQL_*` triple is missing, so at minimum set those to boot the app.

### 3. Database

There are no migrations in this repo. You need a MySQL schema providing at least
the tables the route handlers and hooks query: `campaigns`, `submissions`,
`social_accounts`, `users`/`profiles`, `user_roles`, `payouts`, `notifications`,
`brand_applications`. Read `src/integrations/mysql/api.ts` and
`src/lib/campaign-create-payload.ts` for the exact column names the code expects.

### 4. Run

```bash
npm run dev        # http://localhost:3000
```

| Script | Does |
|---|---|
| `npm run dev` | dev server |
| `npm run build` | production build |
| `npm run start` | serve the production build |
| `npm run lint` | `next lint` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run clean` | delete `.next` |

`run.py` is a convenience wrapper that runs `npm run clean && npm run build && npm start`.

---

## Routes

| Path | Purpose |
|---|---|
| `/` | redirects to `/campaigns` |
| `/campaigns`, `/campaigns/[id]` | campaign feed and detail |
| `/dashboard` | creator dashboard |
| `/earnings` | wallet and payout requests |
| `/launch` | brand campaign launch wizard |
| `/profile`, `/settings`, `/social-accounts` | account management |
| `/brand-application` | brand onboarding form |
| `/admin` | admin dashboard |
| `/admin/submissions`, `/admin/submissions/[campaignId]` | submission review |
| `/admin/payouts`, `/admin/payouts/campaign/[campaignId]` | payout management |
| `/admin/brands`, `/admin/social-accounts` | moderation queues |
| `/experiences/[experienceId]/…` | Whop-embedded storefront (home, dashboard, launch, mycampaigns) |

### API route handlers

| Route | Method | Purpose |
|---|---|---|
| `/api/campaigns` | GET/POST | list / create campaigns (Whop access-checked on POST) |
| `/api/campaigns/[id]` | GET/PATCH | single campaign |
| `/api/campaign-draft/[id]` | GET | resumable launch-wizard draft |
| `/api/campaign-thumbnail` | POST | store a campaign thumbnail |
| `/api/campaign-thumbnail/[id]/[file]` | GET | serve a stored thumbnail |
| `/api/whop/me`, `/api/whop/company`, `/api/whop/products` | GET | Whop viewer/company/product lookups |

---

## Project structure

```
Clipping-website/
├── src/
│   ├── app/                    # App Router: pages + route handlers
│   │   ├── api/                # MySQL / Whop route handlers (server)
│   │   ├── admin/              # admin pages
│   │   ├── campaigns/          # campaign feed + detail
│   │   ├── experiences/[experienceId]/   # Whop-embedded app
│   │   ├── launch/             # launch wizard route
│   │   ├── layout.tsx, providers.tsx, page.tsx
│   ├── components/
│   │   ├── app/                # sidebars/shell for the app
│   │   ├── campaigns/          # launch wizard steps, leaderboard, filters
│   │   ├── customer/           # Whop-embedded customer shell
│   │   ├── notifications/      # notification bell
│   │   ├── providers/          # WhopBusinessProvider
│   │   └── ui/                 # shadcn/ui primitives (49 files)
│   ├── context/                # AppModeContext (brand / creator / customer)
│   ├── hooks/                  # useAuth, useCampaigns, useWallet, useStats, …
│   ├── integrations/
│   │   ├── mysql/              # client.ts (server), api.ts (browser → REST)
│   │   └── supabase/           # client + generated types
│   ├── lib/                    # auth, validation, whop helpers, taxonomy, routes
│   ├── views/                  # screen-level components rendered by app/ pages
│   ├── middleware.ts           # dev-only Whop token mirroring for /experiences
│   └── index.css               # Tailwind entry + theme tokens
├── scripts/                    # Python bio-verification (CLI + tiny HTTP servers)
├── public/                     # static assets and stored campaign thumbnails
├── .github/workflows/update-views-cron.yml
├── next.config.js              # server externals + allowed dev origins
├── WHOP_SETUP.md               # Whop app setup checklist
└── package.json
```

---

## Whop integration

The app is a Whop-embeddable experience:

- Whop SSO and access-level detection (admin vs member)
- Campaigns are tagged with `whop_company_id` and scoped per company
- Embed-token capture for running inside the Whop iframe
  (`src/components/campaigns/WhopEmbedTokenCapture.tsx`)
- Install URL format: `https://whop.com/apps/<app_id>/install`

`src/middleware.ts` mirrors the `?whop-dev-user-token=` query param into an
`x-whop-user-token` header **in development only**, because the SDK only reads the
header. Production iframe traffic must send the header itself.

See [WHOP_SETUP.md](WHOP_SETUP.md) for permission scopes and the re-approval flow.

---

## Bio-verification scripts

These confirm that a creator actually owns the social account they linked, by
checking for a one-time code in the account's bio.

```bash
cd scripts
pip install -r requirements.txt

export APIFY_TOKEN=...

python verify_tiktok_bio.py    --username <user> --code <code>
python verify_instagram_bio.py --username <user> --code <code>
python verify_youtube_bio.py   --username <user> --code <code>
```

The `*_server.py` variants expose the same checks over a small local HTTP server
for the backend to call. Each script reads `APIFY_TOKEN` (TikTok also accepts
`TIKTOK_API_KEY`) and falls back to an error object if the token is absent.

## View-count cron

`.github/workflows/update-views-cron.yml` runs daily at 06:00 UTC and posts to a
Supabase edge function (`/functions/v1/update-all-views`) using the
`SUPABASE_ANON_KEY` repository secret. The function itself is not in this repo.

---

## Known issues & limitations

- **`.env` was committed.** See the security notice at the top. Keys must be rotated;
  the file is now untracked and gitignored.
- **No database migrations.** Schema creation is manual, and the required columns are
  only discoverable by reading the queries.
- **The external REST backend is missing.** Auth, profiles, and most campaign and
  social-account reads depend on `NEXT_PUBLIC_API_URL`. Without it the UI renders but
  data calls fail.
- **TypeScript is deliberately loose.** `tsconfig.json` sets `strict: false`,
  `noImplicitAny: false`, `strictNullChecks: false`, so `npm run typecheck` will not
  catch null-safety bugs.
- **Committed build artefacts.** Thumbnails under `public/<uuid>/uploads/` are stored
  in git; in production these should go to object storage.
- **No tests.** There is no test runner and no CI beyond the view-count cron.
- **Version pinning is loose.** All dependencies use `^` ranges.

---

## License

Private — all rights reserved. Contact the repository owner for usage or licensing.

<div align="center">

Built with Next.js · Tailwind · shadcn/ui · Supabase · MySQL · Whop · Apify

</div>
