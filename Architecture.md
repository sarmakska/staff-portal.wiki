# Architecture

How StaffPortal is wired together.

## Layers

```mermaid
graph TD
  Browser[Browser / Mobile Web] -->|HTTPS| Vercel[Vercel Edge]
  Browser -->|kiosk mode| Kiosk[/kiosk - public page/]
  Vercel --> NextApp[Next.js 14 App Router]
  NextApp -->|server actions| Supabase[(Supabase Postgres + Auth)]
  NextApp -->|email send| Resend[Resend API]
  NextApp -->|optional AI| Groq[Groq llama-3.3-70b]
  CronJobs[Vercel Cron] -->|scheduled| NextApp
```

## Module map

- `app/` — App Router routes
  - `app/(dashboard)/` — authenticated user routes (attendance, leave, expenses, calendar, etc.)
  - `app/admin/` — admin-only routes (user management, analytics, audit log)
  - `app/kiosk/` — public kiosk mode (no auth)
  - `app/api/chat/` — Jarvis AI assistant (Groq, OpenAI-compatible)
  - `app/api/cron/` — scheduled tasks (forgotten clock-out, absence reminders, birthday alerts, IT cleanup)
- `lib/` — shared utilities
  - `lib/supabase/` — server + browser clients with cookie-aware auth
  - `lib/email/` — Resend templates per notification type
  - `lib/pdf/` — PDFKit generators (leave certificates, expense claims, visitor passes)
- `components/` — UI primitives + shadcn/ui customisations
- `supabase/migrations/` — schema as code (nine ordered SQL files)

## Auth model

- Supabase Auth with email magic links by default
- Server-side session via `@supabase/ssr` cookies
- Five roles enforced via Postgres Row Level Security policies on every table

```mermaid
graph LR
  User[User] --> Auth[Supabase Auth]
  Auth -->|JWT in cookie| Middleware[Next middleware]
  Middleware -->|gates| Pages[/dashboard, /admin, /kiosk/]
  Pages -->|server action| RLS[(Postgres + RLS)]
  RLS -->|filtered by role + user| Data[Filtered rows]
```

## Data flow: an expense claim

1. Employee uploads receipt photo via the expenses page
2. Server action stores image in Supabase Storage and creates a row in `expenses` (status: `pending`)
3. Optional: vision OCR extracts vendor, total, currency, line items into a structured JSON column
4. Email notification fires via Resend to the employee's manager
5. Manager approves / rejects in admin UI
6. PDF claim form generated on demand via PDFKit, served as a route handler

## Cron schedule (vercel.json)

| Cron | Frequency | Purpose |
|------|-----------|---------|
| forgotten-clockout | every 5 min | Detect staff who forgot to clock out and send reminder |
| absence-reminders | daily 09:00 UTC | Send leave-balance summaries to staff |
| birthday-alerts | daily 08:00 UTC | Notify team of upcoming birthdays |
| it-ticket-cleanup | weekly | Auto-archive resolved IT tickets older than 30 days |

## Read next

- [Quick-Start](Quick-Start) — install
- [Roadmap](Roadmap) — what's coming
