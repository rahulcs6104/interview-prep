# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

Planning and implementation repo for **NegotiateIQ** — a salary negotiation coach web app. "NegotiateIQ" is a working title, not confirmed.

- `prd.md` — Full product requirements document. Source of truth for all product decisions.
- `features.md` — Levelled feature checklist (L0–L7) ordered by dependency. Always check this before starting implementation to understand what must exist first.

## Planned Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript 5.x |
| Styling | Tailwind CSS v4 + shadcn/ui |
| Animations | Framer Motion |
| AI | OpenAI API — GPT-4.1 (extraction, benchmarks), GPT-5 (battle plan, simulator), GPT-4.1-mini (cheap tasks) |
| PDF Parsing | `pdf-parse` + Tesseract.js (OCR fallback) |
| Database | PostgreSQL 16 via Supabase + Drizzle ORM |
| Cache | Redis via Upstash |
| Auth | Clerk |
| Streaming | Vercel AI SDK (SSE) |
| Payments | Stripe |
| Email | Resend + React Email |
| Analytics | PostHog |
| Background Jobs | Inngest |
| Monitoring | Sentry |
| Hosting | Vercel |

## Key Architectural Decisions

**No raw PDF storage.** PDFs are processed server-side, text extracted, then the file is discarded immediately. Only structured JSON is persisted in PostgreSQL. Never write code that stores the raw PDF.

**AI models generate scripts only — never salary figures.** All compensation numbers must come from structured data sources (BLS, H1B, Levels.fyi). GPT models synthesize scripts and explanations using those numbers, never invent them.

**Benchmark display uses ranges, not point estimates.** Show "$128K–$146K" (P50–P75 band), never "$137K" as a single authoritative figure.

**H1B data fallback.** If H1B certified record count for a (role, location) pair is below 30, skip H1B entirely and fall back to BLS only. Never surface thin data as authoritative.

**Desktop-first design.** Primary design surface is 1280px+ desktop. Mobile responsive is required but mobile-first is not the approach.

**Paywall enforced at API level.** Never rely on UI-only gates. Free vs Pro restrictions must be checked server-side on every relevant route.

## Planned Project Structure

```
app/
  (auth)/          # sign-in, sign-up (Clerk)
  (app)/           # protected routes — dashboard, offers/[offerId]/*
  (marketing)/     # homepage, pricing, how-it-works
  api/             # route handlers
components/
  offer/           # UploadDropzone, OfferSummaryCard
  benchmark/       # CompensationGauge, SalaryBreakdownCard, MarketInsightCallout
  battle-plan/     # BattlePlanDocument, ScriptBlock
  simulator/       # ConversationFeed, CoachPanel, ScoreCard
  dashboard/       # ActiveOfferCard, OutcomeLogger
lib/
  ai/              # extraction.ts (GPT-4.1), battle-plan.ts (GPT-5), simulator.ts (GPT-5)
  benchmark/       # aggregator.ts, bls.ts, h1b.ts, normalize.ts
  pdf/             # parser.ts, ocr.ts
  db/              # schema.ts, index.ts, queries/
jobs/              # Inngest: refresh-bls-data.ts, refresh-h1b-data.ts, scrape-levels.ts
types/             # offer.ts, benchmark.ts, simulator.ts
```

## Monetization Tiers (v1)

- **Free:** extraction + benchmark P25/P50 visible (P75/P90 blurred), situation assessment only, 5 simulator exchanges
- **Pro ($15/mo):** full benchmarks, all 9 battle plan scripts, unlimited simulator, PDF export
- No annual plan and no one-time pack in v1

## Simulator Notes

- v1 is **text-only** (no voice)
- Recruiter setup requires 2 fields before any session: recruiter name + tone (Friendly / Professional / Tough)
- SSE endpoint streams `{type: 'token'}` for recruiter responses and `{type: 'coach_note'}` after each exchange
- Exchange limit enforced server-side: 5 (free) / unlimited (pro)
