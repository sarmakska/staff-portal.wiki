# Roadmap

Honest list of what is in, what is next, and what is parked.

## Shipped

- Attendance, timesheets, leave, expenses, purchase requests
- Visitor management and reception desk
- Kiosk mode for tablet sign-in
- Five-role RBAC enforced via RLS
- Cron jobs for forgotten clock-out, birthday alerts, absence reminders, IT cleanup
- Jarvis AI assistant with personal data awareness (optional Groq integration)
- PDF generation for leave certificates, expense claims, visitor passes
- Excel export for timesheets and analytics
- Bank-statement reconciliation
- Audit log
- Wellness module (mood, breathing, stretches)
- IT support tickets

## Next (Q3 2026)

- **Mobile app** wrapper (Capacitor or React Native) for offline clock-in
- **Slack / Teams notifications** in addition to email
- **Approval workflows** for expenses with manager → finance → director chains
- **Calendar integration** (Google Calendar / Outlook two-way sync for leave)
- **Single sign-on** (SAML / OIDC) for organisations on Workspace or Microsoft 365

## Parked

- **Native time-tracking integrations** (Toggl / Harvest) — limited demand, kept on hold
- **Multi-tenant SaaS mode** — the project is intentionally self-host first; running it as a hosted service requires a billing layer that is out of scope for the open-source repo
- **Payroll export** — country-specific, brittle. Best left to a downstream payroll product

## Contribute

Issues and PRs welcome at https://github.com/sarmakska/staff-portal/issues. The project follows the same conventions as the rest of the SarmaLinux open-source set: MIT licence, no AI-attribution in commits, conventional-commit messages, type-check clean before merge.
