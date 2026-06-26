# Fitness Coach

A mobile-first weightlifting tracker. Log sets (weight, reps, rest), supersets, and
per-exercise progress, with last-session stats and progressive-overload targets.
Data syncs to the cloud (Supabase) with email magic-link login; works offline too.

## Stack
- **Frontend:** single static `index.html` (vanilla JS, Chart.js)
- **Backend / memory:** Supabase (Postgres + Auth) — table `app_state`, one synced row per user, protected by Row Level Security
- **Hosting:** Vercel (production from `main`; every change gets a preview URL)

## Deploy workflow
1. Edit `index.html`.
2. Commit + push to a branch → Vercel publishes a **preview URL** to review.
3. Approve, merge to `main` → promotes to the **production** site.

## Configuration (in `index.html`)
- `SUPABASE_URL` and `SUPABASE_KEY` (publishable key — safe to ship; data is protected by RLS).

## After deploying
Add the production URL to Supabase → Authentication → URL Configuration
(Site URL + Redirect URLs) so magic-link login works on the live domain.
