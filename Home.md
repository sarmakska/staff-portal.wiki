# StaffPortal

A complete, self-hosted, open-source staff management platform built with Next.js, Supabase, and Tailwind CSS.

StaffPortal gives a small-to-medium organisation a single role-based portal for attendance, leave, timesheets, expenses, visitors, wellness, and IT support, with an optional conversational AI assistant. You run it on your own Supabase project and Vercel deployment, so staff data never leaves infrastructure you control. This page is the deep reference. For a fast install, jump to [Quick-Start](Quick-Start); for the module-level breakdown, see [Architecture](Architecture); for what is planned, see [Roadmap](Roadmap).

## What it does

| Area | Capability |
|------|------------|
| Attendance | Clock in/out, work-from-home toggle, late-arrival detection, correction requests |
| Timesheets | Weekly hours against contracted hours, Excel export |
| Leave | Annual, sick, maternity/paternity, unpaid; multi-step approval; PDF certificates; withdrawal with balance reversal |
| Expenses | Claims with receipt upload, category and merchant, PDF claim forms |
| Purchase requests | Submit and route to admin for approval |
| Visitors | Pre-registration with QR references, host email on check-in, PDF passes, reception desk, public kiosk |
| Wellness | Mood check-ins, breathing exercises, stretch reminders, admin dashboard |
| IT support | Ticket submission and tracking, auto-cleanup of resolved tickets via cron |
| Admin | Users, departments, schedules, leave allowances, corrections, audit log, analytics with CSV export, bank reconciliation |
| AI assistant (Jarvis) | Optional conversational assistant aware of your attendance, leave, expenses, and team |

## Architecture in depth

StaffPortal is a single Next.js App Router application. There is no separate backend service: data access happens through React Server Components and server actions that talk to Supabase directly, and a small set of API route handlers cover the AI assistant and scheduled jobs.

```mermaid
flowchart TD
    subgraph Client
        Browser["Staff browser"]
        Kiosk["Public kiosk (/kiosk)"]
    end
    subgraph App["Next.js on Vercel"]
        MW["middleware.ts: session refresh + role guard"]
        RSC["Server components + pages"]
        Actions["Server actions (lib/actions)"]
        ChatAPI["/api/chat (Jarvis)"]
        CronAPI["/api/cron/* handlers"]
    end
    subgraph Supabase
        Auth["Supabase Auth"]
        DB[("PostgreSQL + Row Level Security")]
        Storage["Storage (receipts, assets)"]
    end
    Resend["Resend (transactional email)"]
    Groq["Groq API (optional LLM)"]
    Scheduler["Vercel Cron / GitHub Actions"]

    Browser --> MW --> RSC
    Kiosk --> RSC
    RSC --> Actions --> DB
    Actions --> Auth
    Actions --> Storage
    ChatAPI --> Groq
    ChatAPI --> DB
    CronAPI --> DB
    CronAPI --> Resend
    Scheduler -->|Bearer CRON_SECRET| CronAPI
```

### Request and auth flow

1. Every request passes through `middleware.ts`, which refreshes the Supabase session cookie via `@supabase/ssr` and redirects unauthenticated users to the login page.
2. Authenticated pages render as server components. They read data through server actions in `lib/actions`, which use a request-scoped Supabase client carrying the user's session.
3. Authorisation is enforced twice: the middleware gates routes by role, and Postgres Row Level Security policies filter every row by the authenticated user and their role. The service-role key is used only in trusted server contexts (cron handlers, admin operations) and is never shipped to the client.
4. The public kiosk at `/kiosk` is the one route that bypasses login. It uses scoped server actions for clock in/out and visitor check-in only.

### Roles

| Role | Access |
|------|--------|
| `employee` | Own attendance, timesheets, leave, expenses, diary, calendar, announcements |
| `reception` | Employee access plus visitors, reception desk, kiosk settings |
| `director` | Employee access plus analytics, all timesheets (read-only), staff summary |
| `accounts` | Employee access plus all timesheets (read-only), expense reports |
| `admin` | Full access |

### Scheduled jobs

Cron endpoints under `/api/cron/*` are authenticated with an `Authorization: Bearer <CRON_SECRET>` header so only your scheduler can trigger them. Drive them with Vercel Cron (`vercel.json`), the bundled GitHub Actions workflows, or any external scheduler.

| Job | Endpoint | Suggested schedule |
|-----|----------|--------------------|
| Birthday reminders | `/api/cron/birthday-reminder` | Daily 08:00 |
| Absent reminders | `/api/cron/absent-reminder` | Daily 10:00 |
| Missing attendance | `/api/cron/missing-attendance` | Daily 18:00 |
| Forgotten clock-out | `/api/cron/forgotten-clockout` | Daily 20:00 |
| Stretch reminder | `/api/cron/stretch-reminder` | Weekdays 14:00 |
| IT ticket cleanup | `/api/cron/it-ticket-cleanup` | Weekly |

## Real-world examples

### Onboarding a new employee

An admin creates the account under Admin then User Management, assigns the `employee` role and a department, and sets contracted hours and working days under Work Schedule Management. The new starter signs up with the seeded email domain, verifies their address, and lands on a personalised dashboard showing leave balances and the week's hours. Their leave allowance is set under Leave Allowances, including any carry-forward cap.

### Submitting and approving an expense claim

An employee opens Expenses, enters the merchant, category, and amount, and uploads a receipt photo, which is stored in Supabase Storage. A Resend email notifies the approver. The approver reviews and approves in the admin UI, and a PDF claim form is generated on demand by PDFKit. The claim then appears in the accounts export for bank-statement reconciliation.

### Front-desk visitor check-in

Reception pre-registers a visitor, which generates a QR reference. On arrival the visitor is checked in at the reception desk or the public kiosk, the host receives an email notification, and a printable PDF visitor pass is produced. Resolved records age out automatically.

## Configuration

All configuration is via environment variables. Copy `.env.local.example` to `.env.local` and fill in real values. The required set is the Supabase URL and keys, the Resend API key and from-address, the public app URL, and `CRON_SECRET`. The Groq API key and notification routing addresses are optional. Never commit `.env.local` or expose `SUPABASE_SERVICE_ROLE_KEY` or `CRON_SECRET` to the client.

## Troubleshooting

**Build fails locally with missing environment variables.** The production build reads public Supabase variables at build time. Ensure `.env.local` exists, or pass placeholder values on the command line as the CI workflow does. A successful build does not require live credentials.

**Login redirect loop or "invalid redirect URL".** Your Supabase auth configuration does not match the app URL. Under Authentication then URL Configuration, set the Site URL and add `<your-url>/auth/callback` to the redirect URLs for both `http://localhost:3000` in development and your production domain.

**Signup is rejected.** The app restricts signups to a configured email domain. Check `NEXT_AUTH_DOMAIN` in your environment and make sure the address you are testing ends with that domain.

**Cron endpoints return 401.** The scheduler is not sending the bearer token, or it does not match. Confirm `CRON_SECRET` is set in the deployment environment and that your scheduler sends `Authorization: Bearer <CRON_SECRET>`.

**Emails are not delivered.** The `RESEND_FROM_EMAIL` must use a domain verified in Resend. Unverified domains are silently dropped. Verify the domain in the Resend dashboard and check the API key is valid.

**The AI assistant does not respond.** Jarvis is optional and disabled without `GROQ_API_KEY`. Add a valid key, or comma-separate several keys for load balancing. The provider is OpenAI-compatible and can be swapped in `app/api/chat/route.ts`.

**RLS errors or empty data for a valid user.** A user is missing a role or department, so Row Level Security filters everything out. Check the user's row in the Supabase table editor and confirm the role and department are set.

## Read next

- [Quick-Start](Quick-Start): install on your own Supabase and Vercel
- [Architecture](Architecture): module map, data flow, and cron detail
- [Roadmap](Roadmap): planned features

## Project links

- Repository: https://github.com/sarmakska/staff-portal
- Product page: https://sarmalinux.com/products/staff-portal
- Licence: MIT
