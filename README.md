# 360° Feedback Platform

A full 360-degree performance-feedback web app — **self, upward, downward, and peer** reviews — built around an admin-drawn relationship graph, anonymity guarantees enforced in the database, and an AI pipeline that turns raw feedback into structured summaries you can query in chat.

**▶ Live demo:** https://dateio-hackathon-fakeio.vercel.app

Built solo, end-to-end, for a Dateio internal hackathon — schema, RLS, auth, frontend, and the AI/RAG pipeline — using [Claude Code](https://claude.com/claude-code). All demo data is synthetic (the test roster lives on `@fakeio.eu`); no real employee data is exposed.

> ℹ️ This is a hackathon build — deliberately complete end-to-end rather than polished in every corner. Treat it as a working reference implementation, not a hardened production system.

---

## What it does

A 360° feedback cycle, modeled the way it actually runs inside a company:

1. **Directory** — employees are seeded from an HR roster (BambooHR-style export). Roles (`ceo` / `manager` / `ic`) are inferred from the reporting lines; admin rights are a separate, decoupled flag.
2. **Relationship graph** — for each cycle, an admin draws *who gives feedback to whom* on an interactive graph (`manages` / `peer` edges). This is intentionally separate from the formal org chart — real feedback relationships rarely match the boxes.
3. **Assignment generation** — opening a cycle freezes the graph into concrete assignments: each `manages` edge yields an **upward and a downward** review, each `peer` edge yields both directions, and everyone gets a **self**-review. CEO-to-CEO pairs are skipped, and arbitrary depth works (IC → manager → CEO).
4. **Forms** — per-cycle questions (5- and 10-point scales, free text, multiple choice) are targeted to specific form types, so an *upward* form and a *peer* form ask different things. Responses autosave.
5. **Anonymity** — feedback is only revealed once a minimum number of responses exists (configurable per cycle, default 3). The threshold is enforced by **Postgres anonymization views**, not application code.
6. **AI summaries & chat** — when a cycle is published, an **n8n** webhook kicks off a RAG pipeline: feedback is embedded (OpenAI), stored as vectors (`pgvector`), and summarized per person (Claude). Reviewers can then **chat** with the feedback — semantic search over the embeddings answers questions in natural language. Risk/escalation signals are emailed to admins.

---

## Why it's interesting (technically)

- **The database is the source of truth, not the app.** RLS is enabled on every table, anonymity is enforced in SQL views, and assignment generation is a Postgres function — so the same guarantees hold whether data is touched by the web app, n8n, or a direct query.
- **~28 sequential migrations** define the entire schema as code: enums, tables, FKs, RLS policies, anonymization views, RPCs, and the `pgvector` store.
- **Passwordless auth** via Supabase email OTP, gated by a `can_login()` RPC that checks the live employee directory plus an allow-list of domains — no hardcoded user list.
- **RAG over feedback** — `text-embedding-3-small` → `pgvector` → Claude Sonnet, with a chat UI for semantic Q&A across a cycle.
- **Schema-first integration** — AI fields and webhook hooks were designed in from day one, so the n8n + LLM layer switches on later with zero migrations.
- **Bilingual (EN / CZ)** UI and question content.

---

## Tech stack

| Layer | Choices |
|---|---|
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, React Flow (`@xyflow/react`) for the graph editor |
| **Backend** | Supabase — PostgreSQL 17, Row-Level Security, database functions / RPCs, `pgvector` |
| **Auth** | Supabase native email OTP (6-digit, passwordless) + a demo person-picker mode |
| **AI** | OpenAI (`text-embedding-3-small`) for embeddings, Anthropic Claude Sonnet for summaries (RAG) |
| **Automation** | n8n webhook triggers the summarization pipeline on cycle publish |
| **Email** | Resend (escalation alerts) + Supabase Auth (login codes) |
| **Hosting** | Vercel (web) + Supabase (data / auth) |

---

## How it's organized

```
apps/web/                 Next.js app (App Router)
  src/app/                routes: login, forms, matching, admin, admin/graph, results, report, chat
  src/components/         FeedbackForm, GraphEditor, MatchingReview, ValueMatrix, AdminPanel, …
  src/lib/                auth, Supabase clients (SSR), i18n, cycle logic
supabase/
  migrations/             ~28 ordered SQL migrations (schema, RLS, views, RPCs, pgvector)
  config.toml
scripts/                  SQL helpers + smoke / verify checks
DESIGN.md                 the build spec / source of truth
```

---

## Running it locally

Prereqs: Node 20+, the [Supabase CLI](https://supabase.com/docs/guides/cli), and a Supabase project (or the local stack).

```bash
# 1. configure
cp .env.example .env        # Supabase URL/keys + OpenAI / Anthropic keys

# 2. database
supabase link --project-ref <your-ref>
supabase db push            # applies all migrations

# 3. web app
cd apps/web
npm install
npm run dev                 # http://localhost:3000
```

See [`.env.example`](.env.example) for the full variable list (Supabase, OpenAI, Anthropic, Resend, n8n webhook) and the Supabase Auth settings the login flow expects (6-digit OTP). Architecture and data-model details live in [`DESIGN.md`](DESIGN.md).

---

## Notes

- Built in a hackathon timebox, solo and end-to-end, with Claude Code — `DESIGN.md` was the spec the build was driven from.
- Demo data is synthetic; the `@fakeio.eu` roster stands in for real employees.

---

Built by **Jan Mikeš** — [github.com/Miksh21](https://github.com/Miksh21) · [linkedin.com/in/jan-mikes21](https://www.linkedin.com/in/jan-mikes21)
