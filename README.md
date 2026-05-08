# AgentLog — Git for AI Agents

> Commit, diff, and rollback every AI coding agent session. Never lose track of what your agent did again.

---

## What Is AgentLog?

AgentLog is a version control layer for AI coding agents. It wraps Claude Code, Cursor, Aider, and any custom agent session to automatically capture:

- **Structured commits** — file diffs, tool calls, prompts, and outputs
- **Session timelines** — visual commit graph per agent run
- **Cross-session blame** — semantic search over all agent actions via pgvector
- **One-command rollback** — restore any prior agent checkpoint instantly

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, shadcn/ui |
| Backend API | Node.js, Hono (TypeScript), tRPC |
| Database | Supabase (PostgreSQL + pgvector) |
| Auth | Supabase Auth |
| File Storage | Supabase Storage (rollback snapshots) |
| CLI SDK | npm package (`@agentlog/sdk`) |
| Deployment | Vercel (frontend) + Railway or Fly.io (API) |

---

## Local Setup

### Prerequisites

- Node.js >= 18.x
- npm >= 9.x
- A [Supabase](https://supabase.com) project (free tier works)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/agentlog.git
cd agentlog
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

```bash
cp .env.example .env.local
```

Fill in all values in `.env.local` — see the **Environment Variables** table below.

### 4. Set Up the Database

In your Supabase project dashboard, open the **SQL Editor** and run:

```bash
# Copy schema.sql contents and paste into Supabase SQL Editor, then run
# OR use the Supabase CLI:
supabase db push --db-url "$DATABASE_URL"
```

See the **DB Setup** section below for details.

### 5. Run the Development Server

```bash
# Run Next.js frontend (port 3000) and Hono API (port 3001) concurrently
npm run dev
```

Frontend: http://localhost:3000  
API: http://localhost:3001

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ | Your Supabase project URL (public) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ | Supabase anon/public key (public) |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Supabase service role key — **never expose to client** |
| `DATABASE_URL` | ✅ | Full Postgres connection string (from Supabase → Settings → Database) |
| `DIRECT_URL` | ✅ | Direct (non-pooled) Postgres URL for migrations |
| `OPENAI_API_KEY` | ✅ | Used to generate pgvector embeddings for semantic search |
| `API_JWT_SECRET` | ✅ | Secret for signing AgentLog API tokens (min 32 chars) |
| `SUPABASE_STORAGE_BUCKET` | ✅ | Bucket name for rollback snapshot tarballs |
| `NEXT_PUBLIC_APP_URL` | ✅ | Public URL of the deployed frontend (e.g. `https://app.agentlog.dev`) |
| `API_BASE_URL` | ✅ | Public URL of the Hono API server |
| `WEBHOOK_SECRET` | ✅ | Shared secret for validating incoming webhook payloads |
| `STRIPE_SECRET_KEY` | ⚠️ optional | Stripe secret key for billing (Pro/Team upgrades) |
| `STRIPE_WEBHOOK_SECRET` | ⚠️ optional | Stripe webhook signing secret |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | ⚠️ optional | Stripe publishable key |
| `NODE_ENV` | ✅ | `development` or `production` |
| `LOG_LEVEL` | optional | `debug` \| `info` \| `warn` \| `error` (default: `info`) |

---

## DB Setup

AgentLog uses **Supabase PostgreSQL** with the **pgvector** extension for semantic search.

### Step 1 — Enable pgvector

In the Supabase SQL Editor run:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Or go to **Database → Extensions** in the Supabase dashboard and enable `vector`.

### Step 2 — Run Migrations

```sql
-- Paste the contents of schema.sql into the Supabase SQL Editor and execute.
```

Or via Supabase CLI:

```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
```

### Step 3 — Create Storage Bucket

In Supabase dashboard → **Storage**, create a new private bucket named `rollback-snapshots` (or whatever you set in `SUPABASE_STORAGE_BUCKET`).

### Step 4 — Seed Initial Data (optional)

```bash
npm run db:seed
```

---

## Deployment Guide

### Frontend — Vercel

1. Push your repo to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Set all `NEXT_PUBLIC_*` and server-side env vars in **Project → Settings → Environment Variables**.
4. Deploy. Vercel auto-detects Next.js 14.

### API Server — Railway

1. Create a new Railway project and connect your GitHub repo.
2. Set the start command to: `npm run start:api`
3. Add all non-`NEXT_PUBLIC_` env vars in Railway's variable panel.
4. Railway provisions a public URL — set this as `API_BASE_URL` in your Vercel project.

### Alternative API Deploy — Fly.io

```bash
fly launch --name agentlog-api
fly secrets set SUPABASE_SERVICE_ROLE_KEY=... DATABASE_URL=... # etc.
fly deploy
```

### CLI SDK Publish (npm)

```bash
cd packages/sdk
npm publish --access public
```

---

## Project Structure

```
agentlog/
├── apps/
│   ├── web/          # Next.js 14 frontend
│   └── api/          # Hono TypeScript API server
├── packages/
│   └── sdk/          # @agentlog/sdk CLI npm package
├── schema.sql        # Supabase PostgreSQL schema
├── .env.example
└── package.json
```

---

## License

MIT © AgentLog