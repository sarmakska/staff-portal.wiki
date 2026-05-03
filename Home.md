# StaffPortal

A complete open-source staff management platform — built with Next.js 14, Supabase, and Tailwind CSS.

A full-featured HR and workforce management platform you can self-host for your team. Built for small-to-medium businesses that want a modern, clean alternative to expensive HR software.

## What's in the box

**For all staff**
- Personalised dashboard with leave balances, week hours summary, diary reminders
- Attendance: clock in/out, work-from-home toggle, late-arrival logging
- Timesheets with contracted-hours tracking and Excel export
- Leave: annual, sick, maternity/paternity, unpaid; multi-step approval with PDF certificates
- Expenses: claims with receipt upload and PDF claim forms
- Purchase requests with admin approval
- Team-wide calendar (leave, WFH, events, office presence)
- Announcements with email broadcast
- Polls with real-time vote counts
- AI Assistant (Jarvis) — conversational AI with awareness of your attendance, leave, expenses, team

**For reception and admin**
- Visitor pre-registration with QR code references and host email notifications
- Reception desk for quick check-in / check-out
- Visitor PDF passes
- Kiosk mode for self-service at `/kiosk` (no login required)

**Wellness**
- Mood check-ins, breathing exercises, stretch reminders
- Admin wellness dashboard

**IT support**
- Ticket submission and status tracking with auto-cleanup of resolved tickets via cron

**Admin**
- User management, departments, schedules, leave allowances, corrections, audit log
- Email notification settings (per-type toggles)
- Analytics with CSV export
- Bank-statement reconciliation

## Tech stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Database + Auth | Supabase (PostgreSQL + RLS) |
| Styling | Tailwind CSS + shadcn/ui |
| Email | Resend |
| AI (optional) | Groq llama-3.3-70b-versatile |
| PDF | PDFKit |
| Charts | Recharts |
| Excel Export | ExcelJS |
| Deployment | Vercel (recommended) |

## Roles

| Role | Access |
|------|--------|
| `employee` | Own attendance, timesheets, leave, expenses, diary, calendar, announcements |
| `reception` | Employee + visitors, reception desk, kiosk settings |
| `director` | Employee + analytics, all timesheets (read-only), staff summary |
| `accounts` | Employee + all timesheets (read-only), expense reports |
| `admin` | Full access |

## Read next

- [Quick-Start](Quick-Start) — install on your own Supabase + Vercel
- [Architecture](Architecture) — how the modules fit together
- [Roadmap](Roadmap) — what's coming next

## Project links

- Repository: https://github.com/sarmakska/staff-portal
- Site product page: https://sarmalinux.com/products/staff-portal
- Whitepaper: https://sarmalinux.com/products/staff-portal/whitepaper
- How it works: https://sarmalinux.com/products/staff-portal/how-it-works
- Licence: MIT
