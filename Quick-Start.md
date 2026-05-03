# Quick-Start

From clone to running locally in under fifteen minutes.

## Prerequisites

- Node.js 20+
- A free Supabase project (https://supabase.com)
- A free Resend account for email (https://resend.com)
- Optional: Groq API key for the Jarvis AI assistant (https://console.groq.com)

## 1. Clone and install

```bash
git clone https://github.com/sarmakska/staff-portal.git
cd staff-portal
npm install
```

## 2. Create a Supabase project

In the Supabase dashboard:

1. Create a new project. Note the project URL and the anon + service-role keys.
2. Open the SQL Editor.
3. Run every migration in `supabase/migrations/` in order. There are nine numbered files; run them oldest first.

## 3. Configure environment

Copy `.env.example` to `.env.local` and fill in:

```
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=staff@yourdomain.com
GROQ_API_KEY=gsk_...           # optional, only for Jarvis
NEXT_PUBLIC_APP_URL=http://localhost:3000
CRON_SECRET=any-random-string
```

## 4. Create the first user

In the Supabase dashboard, go to Authentication → Users → Add user. Use your own email. Then in the SQL Editor:

```sql
update public.profiles
set role = 'admin', is_active = true
where email = 'you@yourdomain.com';
```

## 5. Run

```bash
npm run dev
```

Open http://localhost:3000 and sign in with the email you created. The first sign-in is via magic link sent through Resend.

## 6. Production deploy (Vercel)

```bash
vercel --prod
```

Add the same env vars in the Vercel dashboard. The cron jobs in `vercel.json` are picked up automatically — they run every five minutes for forgotten clock-out detection, daily for absence reminders and birthday alerts, weekly for IT ticket cleanup.

## Common issues

- **Magic link arrives but the redirect lands at /auth/error**: check `NEXT_PUBLIC_APP_URL` matches your deployed origin (no trailing slash).
- **PDF generation 500s on Vercel**: the runtime is Node, not Edge. Check the route file declares `export const runtime = 'nodejs'`.
- **Jarvis returns garbage**: confirm `GROQ_API_KEY` is set and the model name in `app/api/chat/route.ts` is one Groq currently serves.

## Next steps

- [Architecture](Architecture) — module layout and data flow
- [Roadmap](Roadmap) — what's coming next
