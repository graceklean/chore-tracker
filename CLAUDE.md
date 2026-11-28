# Chore Tracker

Kid-friendly daily chore tracker, used every day in production.

- **Stack:** Next.js 15 (app router), React 18, TypeScript, Tailwind 3, lucide-react icons.
- **Data:** Supabase table `chores`, accessed from the client in `components/ChoreTracker.tsx` via `lib/supabase.ts`. The README's "localStorage" note is out of date.
- **Env:** `.env.local` (gitignored) holds `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`. Production values live in Vercel → Project → Settings → Environment Variables.
- **Deploy:** Vercel builds automatically from `main` on GitHub (`graceklean/chore-tracker`). Pushing to `main` ships to production.
- **Dev:** `npm run dev`, then http://localhost:3000. Run `npm run build` to check types before pushing.

## Cautions
- Local dev talks to the same Supabase database as production, so toggling chores locally changes real data.
- Previously developed in WSL at `~/projects/chore-tracker-app`; this Windows folder is now the working copy.
