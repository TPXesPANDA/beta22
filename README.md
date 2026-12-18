# Point Table Pro (React + Vite + Supabase)

## Setup
1. Create a free project at supabase.com.
2. Supabase → SQL Editor → paste and run `supabase/migrations/001_init.sql`, then `supabase/migrations/002_plans.sql`.
3. Supabase → Project Settings → API: copy the Project URL and the anon public key.
4. `cp .env.example .env` and fill in both values.
5. `npm install`, then `npm run dev`. `npm run build` creates `dist/` for any static host.
6. Sign up in the app, then in the SQL Editor run:
   `update public.profiles set role = 'super_admin' where email = 'you@example.com';`

Supabase → Authentication → URL Configuration: add your site URL (needed for email confirmation and password-reset links).

## How it works
- Everyone can browse the home page and theme previews. Signing in is required to use anything: clicking a theme, the editor, dashboard, save or export opens the sign-in prompt (`src/auth/guestGuard.js`). Each user's tournaments, themes and settings are stored in `user_data` (one row per user, protected by Row Level Security).
- `src/lib/sync.js` mirrors the editor's localStorage keys (`ptm*`) to that row. Local data from before accounts existed is adopted by the first account that signs in; if that account already has data, the local copy is kept in `pt_prelogin_backup`.
- Roles (`user`, `admin`, `super_admin`), suspension, maintenance mode and the activity log are enforced in the database, not just the UI.
- The service worker no longer caches cross-origin (API) requests.

## Free trial, subscriptions and limits
Run `001_init.sql`, `002_plans.sql`, then `003_subscriptions.sql` (in that order).

- **Trial:** every new account gets all features for 7 days (length: Admin panel → Settings). The account menu shows a live countdown.
- **Free plan:** when the trial ends the account becomes Free automatically. Saved work is never deleted: over a limit, users can still open, edit and delete, just not add more. Premium themes are locked.
- **Subscriptions:** plans (monthly, yearly, lifetime, custom) are created and edited in Admin panel → Plans: name, price, currency, length, buy link, and what each plan includes.
- **Limits** (tournaments, teams, players, custom themes, exports/month, uploads/month, premium themes) can be set for the Free plan, for each plan, and for any single user.
- **Admin panel** (account button → Admin panel): Overview (stats, revenue), Users (search, suspend, activate, ban, extend/cancel trial, upgrade/downgrade, individual limits, notes, activity), Plans, Payments, Activity, Settings (trial length, Free limits, maintenance).
- **Security:** every admin action is a database function that checks the caller's role; the Admin panel screen is only a front end. Users cannot edit their own plan, limits, ban status or role. Admin notes live in a table users cannot read.
- **Enforcement:** tournaments, teams, players and custom themes are enforced by a database trigger on saved data; exports and uploads are counted by `consume_feature`; the theme lock and the friendly upgrade prompts live in `src/plan/planGuard.js`.
- **Payments:** the Buy button opens the plan's payment link. Activation is manual for now: after the customer pays, open Users → Subscription → Upgrade to plan (tick “Record payment”). To activate automatically, a payment-provider webhook (a Supabase Edge Function using the service key) can call the same `admin_grant_plan` function.

## Managing the site
See `ADMIN-GUIDE.md` (Supabase dashboard and hosting) and `supabase/admin-snippets.sql` (ready-to-run admin actions).
