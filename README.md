# AI & CSE Notes

A course website for sharing materials, articles, updates, and auto-graded quizzes with
students. Built with Next.js (App Router), Markdown content, and Supabase (auth + Postgres)
for quiz accounts and score tracking.

## Adding content

Content is authored as files in `content/` and picked up automatically on the next build/deploy
— no admin panel, just edit and `git push`.

- **Materials**: `content/materials/<course-slug>/<file>.md` — group files by course folder.
- **Articles**: `content/articles/<YYYY-MM-DD-slug>.md`
- **Updates**: `content/updates/<YYYY-MM-DD-slug>.md`
- **Quizzes**: `content/quizzes/<slug>.json`

Each Markdown file needs frontmatter — see the existing sample files in each folder for the
exact fields, or `lib/content/schemas.ts` for the full schema (the build fails loudly if
frontmatter is missing a required field or has the wrong type).

Quiz files are validated against `lib/quiz/schema.ts`. `correct` answers never reach the
browser — grading happens server-side in `app/api/quizzes/[slug]/submit/route.ts`.

## Local development

1. `npm install`
2. Create a free project at [supabase.com](https://supabase.com), then in its **SQL Editor**
   run `supabase/migrations/0001_init.sql` (creates the `profiles`/`quiz_attempts` tables, RLS
   policies, and the new-user trigger).
3. Copy `.env.example` to `.env.local` and fill in your project's **Project URL** and **anon
   public key** (Project Settings → Data API). Never put the `service_role` key in
   `NEXT_PUBLIC_*` env vars.
4. `npm run dev` and open http://localhost:3000.
5. Sign up through the app once, then in the Supabase **Table Editor** open `profiles` and
   change that one row's `role` from `student` to `professor` — that account can now see
   `/dashboard/results`.

## Deploying to Vercel

1. Push this repo to GitHub. Keep it **private** if you'd rather students not browse quiz
   answer keys directly in `content/quizzes/*.json` on GitHub (this doesn't affect the deployed
   site either way, since grading only reads that file server-side).
2. Import the repo at [vercel.com/new](https://vercel.com/new) — it auto-detects Next.js.
3. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` under Project Settings →
   Environment Variables.
4. In Supabase, under Authentication → URL Configuration, add your Vercel domain as a Redirect
   URL (needed for the sign-up confirmation email link).
5. Every push to `main` redeploys and picks up new/edited content automatically.

## Project layout

- `content/` — Markdown/JSON source content (see above)
- `lib/content/` — frontmatter schemas + Markdown → HTML pipeline
- `lib/quiz/` — quiz schema, server-only loader, grading
- `lib/supabase/`, `lib/auth/` — Supabase client helpers and route guards
- `app/(auth)/` — sign-in / sign-up / email-confirmation callback
- `app/(protected)/dashboard/` — professor results dashboard + student "my scores"
- `proxy.ts` — refreshes the Supabase session cookie on every request (Next.js 16 renamed
  `middleware.ts` to `proxy.ts`)
