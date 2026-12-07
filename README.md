# GovTender Scout

A platform that helps Indian businesses find government tenders they actually qualify for. It stores tenders in Postgres, uses Claude to score each business's eligibility against a tender's criteria, and alerts users by email or WhatsApp when there's a strong match.

> **Status:** working prototype. The database, authentication, AI eligibility scoring and notification pipeline are built and run on 25 sample tenders. Live portal scrapers are the next milestone (see [Roadmap](#roadmap)).

---

## How it works

```
 ┌──────────────────┐     ┌───────────────────┐     ┌────────────────────┐
 │ monitor-tenders  │ ──▶ │  ai-eligibility   │ ──▶ │ send-notification  │
 │ collect listings │     │ Claude scores the │     │ email (Resend) /   │
 │ → tenders table  │     │ match (0–100)     │     │ WhatsApp (Twilio)  │
 └──────────────────┘     └───────────────────┘     └────────────────────┘
          │                         │                          │
          └────────────── Supabase Postgres (RLS) ─────────────┘
```

1. **Collect:** `monitor-tenders` inserts new tender listings into the `tenders` table and logs each run to `monitoring_logs`.
2. **Score:** `ai-eligibility` sends the tender's eligibility criteria and the user's business profile to Claude, which returns a confidence score from 0 to 100. Matches scoring 70 or higher are queued as notifications.
3. **Notify:** `send-notification` delivers queued alerts by email or WhatsApp, including deadline reminders 72 hours and 24 hours before the due date.

---

## Features

**Built**
- Postgres schema of 6 tables with row-level security (RLS) on every table
- Supabase Auth sign-up and login, with a trigger that creates a profile on sign-up
- Input validation via check constraints (for example, Indian mobile numbers)
- Full-text search indexes and SQL views for "expiring soon" and "new" tenders
- AI eligibility scoring with the Claude API
- Email (Resend) and WhatsApp (Twilio) notification functions
- Landing page, sign-up and login pages (Next.js 14)
- 25 sample tenders modelled on real central and state portals (CPPP, GeM, IREPS and others)

**Planned**: see [Roadmap](#roadmap).

---

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| Backend | Supabase (PostgreSQL, Auth), Edge Functions (Deno) |
| AI | Anthropic Claude API |
| Notifications | Resend (email), Twilio (WhatsApp/SMS) |

---

## Database schema

| Table | Purpose |
|---|---|
| `profiles` | Business profile and alert preferences |
| `subscriptions` | Plan tier and feature limits |
| `tenders` | Tender listings, criteria, deadlines, AI match score |
| `user_tender_interactions` | Saves, views and applications per user |
| `notifications` | Queue of email/WhatsApp/in-app alerts |
| `monitoring_logs` | History of each collection run |

Example queries:

```sql
-- Tenders closing soon
SELECT * FROM public.tenders_expiring_soon LIMIT 10;

-- Best AI matches
SELECT title, ai_confidence_score
FROM public.tenders
WHERE ai_eligibility_match = true
ORDER BY ai_confidence_score DESC;
```

---

## Project structure

```
govt_tender/
├── supabase/
│   ├── migrations/001_initial_schema.sql   # schema, RLS, triggers, views
│   ├── seed/001_seed_data.sql              # 25 sample tenders
│   └── functions/
│       ├── monitor-tenders/
│       ├── ai-eligibility/
│       └── send-notification/
├── frontend/                               # Next.js app
├── setup.sh
└── README.md
```

---

## Run it locally

**Prerequisites:** Node.js 18+, the Supabase CLI (`npm install -g supabase`), and a free Supabase project.

```bash
# 1. Database
cd supabase
supabase login
supabase link --project-ref <your-project-ref>
supabase db push
psql "<your-connection-string>" -f seed/001_seed_data.sql

# 2. Secrets for the edge functions
supabase secrets set ANTHROPIC_API_KEY=<key> RESEND_API_KEY=<key>
# optional, for WhatsApp:
supabase secrets set TWILIO_ACCOUNT_SID=<sid> TWILIO_API_KEY=<key>

# 3. Deploy the functions
supabase functions deploy monitor-tenders
supabase functions deploy ai-eligibility
supabase functions deploy send-notification

# 4. Frontend
cd ../frontend
cp .env.example .env    # set NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
npm install
npm run dev             # http://localhost:3000
```

Trigger the pipeline manually:

```bash
curl -X POST https://<project>.supabase.co/functions/v1/monitor-tenders \
  -H "Authorization: Bearer <service-role-key>"
```

---

## Design decisions

- **Row-level security instead of API-side checks:** each user can only read their own profile, interactions and notifications, and the database enforces this even if a client query is wrong.
- **A notification queue table:** scoring and sending are decoupled, so a failed email doesn't lose the match and can be retried.
- **An LLM for eligibility:** tender criteria are free text (turnover limits, past experience, certifications), which is hard to parse with rules but easy to compare against a profile with Claude.

---

## Roadmap

- [x] Schema with RLS, auth and profiles
- [x] AI eligibility scoring and notification pipeline
- [x] Landing, sign-up and login pages
- [ ] Live scrapers for CPPP and GeM (Playwright)
- [ ] Scheduled daily runs
- [ ] Parsing tender PDFs to extract eligibility criteria
- [ ] User dashboard (saved, applied and won tenders)
- [ ] Payments (Razorpay) and subscription tiers
