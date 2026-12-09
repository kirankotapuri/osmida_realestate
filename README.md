# OSMIDA Real Estate Dashboard

- **Live Dashboard:** [https://realestate.osmida.com/](https://realestate.osmida.com/)
- **Live Site:** [https://home.osmida.com/](https://home.osmida.com/)

A multi-tenant real estate lead management, WhatsApp automation, and analytics platform built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS 4**, **Supabase**, and **n8n**.

## Key Features

- **Role-Based Dashboards**: Separate client and admin portals (`/dashboard`, `/dashboard/admin`) with protected routes, team management, and client onboarding APIs.
- **Lead & Visit Management**: Track leads (`/dashboard/leads`, `/dashboard/leads/[id]`), schedule property visits (`/dashboard/visits`), and automate visit reminders (`/api/cron/visit-reminders`).
- **WhatsApp Automation**: Webhook ingestion and outbound messaging (`/api/whatsapp/webhook`, `/api/whatsapp/send-message`) backed by n8n workflow orchestration (`n8n_workflows/`).
- **AI Lead Coach**: Automated lead coaching endpoint (`/api/ai/lead-coach`) for actionable follow-up insights.
- **Analytics & Visualizations**: Interactive metric cards and charts powered by Recharts and Framer Motion.
- **Enterprise Supabase Schema & RLS**: Row-Level Security policies, billing, property upgrades, and showcase seed scripts in `supabase/`.
- **Production Deployment Ready**: Includes `nginx.conf` and `ecosystem.config.js` (PM2) for self-hosted deployments.

## Architecture

```mermaid
flowchart LR
    WA["WhatsApp Webhook"] --> N8N["n8n Workflows"]
    N8N --> API["Next.js App Router APIs"]
    User["Client / Admin Browser"] --> UI["Next.js 16 + React 19 UI"]
    UI --> API
    API --> SB["Supabase (Auth, Postgres, RLS)"]
```

## Tech Stack

- **Framework**: Next.js 16.2, React 19.2, TypeScript 5
- **Styling & Animation**: Tailwind CSS 4, Framer Motion, Lucide React
- **Charts**: Recharts
- **Backend & Auth**: Supabase (`@supabase/supabase-js`, `@supabase/ssr`, `@supabase/auth-ui-react`)
- **Automation**: n8n (`1_message_processor.json`, `2_error_handler.json`, `3_whatsapp_router.json`)
- **Deployment**: Nginx (`nginx.conf`), PM2 (`ecosystem.config.js`)

## Project Structure

```text
├── src/
│   ├── app/
│   │   ├── admin/             # Admin login
│   │   ├── api/               # REST endpoints (admin, ai, client, cron, whatsapp)
│   │   ├── dashboard/         # Main dashboard, leads, visits, settings, admin views
│   │   ├── login/             # Client authentication
│   │   └── middleware.ts      # Route protection & session handling
│   ├── components/            # Reusable UI, charts, sidebar, lead table, metric cards
│   ├── context/               # React context providers
│   ├── lib/                   # Shared utilities & Supabase helpers
│   └── types/                 # TypeScript definitions
├── supabase/                  # SQL schemas, RLS policies, and seed scripts
├── n8n_workflows/             # Exported n8n automation workflows
├── nginx.conf                 # Reverse proxy configuration
└── ecosystem.config.js        # PM2 process configuration
```

## Getting Started

### 1. Prerequisites

- Node.js 20+
- A Supabase project (with the SQL scripts in `supabase/` applied)

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in your Supabase credentials:

```bash
cp .env.example .env.local
```

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase service role key (keep secret) |

### 4. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

- `npm run dev` — Start the development server
- `npm run build` — Create a production build
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint
