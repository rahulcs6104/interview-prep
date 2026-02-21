# Product Requirements Document
## NegotiateIQ — Salary Negotiation Coach
**Version:** 1.0 | **Date:** February 20, 2026 | **Status:** Draft

> **Note on product name:** "NegotiateIQ" is a working title — not confirmed. Use as placeholder throughout until a final name is decided.

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Product Strategy](#2-product-strategy)
3. [User Personas](#3-user-personas)
4. [Success Metrics](#4-success-metrics)
5. [Core Feature Specifications](#5-core-feature-specifications)
6. [Technical Architecture](#6-technical-architecture)
7. [User Flow](#7-user-flow)
8. [UX & Design Principles](#8-ux--design-principles)
9. [Monetization](#9-monetization)
10. [MVP Scope vs. Roadmap](#10-mvp-scope-vs-roadmap)
11. [Implementation Phases](#11-implementation-phases)
12. [Risk Register](#12-risk-register)

---

## 1. Executive Summary

NegotiateIQ transforms salary negotiation from a vague, anxiety-ridden guessing game into a data-driven, coached, and practiced experience. Users upload their actual offer letter, receive AI-extracted offer details, see real-time market benchmarks for their exact role/location/seniority, get word-for-word negotiation scripts tailored to their situation, then practice those scripts in a live AI roleplay simulator before the real call.

**Core differentiation:** Every competitor gives generic ranges and generic advice. NegotiateIQ generates scripts that reference the user's actual numbers, specific company, leverage points, and market gaps — something no career coach blog or salary calculator offers.

---

## 2. Product Strategy

### Vision
> "Every professional who receives a job offer deserves a world-class negotiation coach in their corner — one who has read their actual offer, knows the market cold, and has prepared them word-for-word for every possible recruiter response."

### Strategic Pillars

1. **Precision over Generality** — "$147,000 is the 67th percentile for a Senior Software Engineer at a Series C fintech in Austin, TX based on 412 verified data points" — not "$80K–$120K for engineers"
2. **Practice over Advice** — The counteroffer simulator forces users to actually say the words and handle pushback, not just read tips
3. **Speed to Value** — Upload-to-battle-plan in under 5 minutes
4. **Trust through Transparency** — Every salary figure cites its source; every script explains why that phrasing was chosen

### Competitive Gap

| Tool | Real Benchmarks | Personalized Scripts | Roleplay Simulator |
|---|---|---|---|
| Levels.fyi | Partial (TC-focused) | No | No |
| Glassdoor | Generic ranges | No | No |
| LinkedIn Salary | Generic ranges | No | No |
| ChatGPT (raw) | Hallucinated | Generic | No structure |
| **NegotiateIQ** | **Real-time, multi-source, cited** | **Word-for-word, offer-specific** | **Yes — realistic recruiter** |

---

## 3. User Personas

### Persona 1 — "The First-Timer": Priya, 25
- **Background:** SWE, 2 years experience, first job switch
- **Situation:** Offer from Series B startup at $115K, suspects she's low. Never negotiated.
- **Pain:** Terrified of saying the wrong thing, losing the offer, or seeming greedy
- **Value:** Sees she's at 38th percentile, gets a specific ask of $128K with exact language, practices twice in simulator

### Persona 2 — "The Data-Driven": Marcus, 34
- **Background:** Senior PM, 10 years experience, has competing offers
- **Situation:** Wants to use data as leverage, understand how to compare equity packages
- **Pain:** Too many variables, doesn't know how to frame a competing offer without burning bridges
- **Value:** Multi-offer scripts, equity comparison, total comp math

### Persona 3 — "The Senior Leader": Diana, 42
- **Background:** Director of Engineering, complex executive offer
- **Situation:** Offer has base + RSUs + sign-on + annual bonus + relocation — hard to evaluate holistically
- **Pain:** Doesn't know which levers are most negotiable at the executive level
- **Value:** Full TC breakdown, executive-tier benchmarks, scripts for RSU cliff timing and sign-on bridging

### Persona 4 — "The Returner": James, 38
- **Background:** Re-entering after a career gap (caregiving)
- **Situation:** Worried about being lowballed because of the gap, lacks confidence
- **Pain:** Feels he has no leverage; gap anxiety affects negotiation
- **Value:** Market-rate anchoring scripts that pivot away from history, confidence through simulator practice

---

## 4. Success Metrics

### Acquisition
- MAU: 5K (Month 3), 25K (Month 12)
- Homepage → Signup conversion: 22%+
- Signup → First Upload conversion: 65%+
- Organic/referral share: 40% of new users by Month 6

### Engagement
- Time from upload to Battle Plan displayed: < 90 seconds
- Simulator session completion rate (5+ exchanges): 70%+
- Battle Plan export/copy rate: 50%+
- Return visit within 7 days: 35%+

### Revenue
- Free-to-Pro conversion: 8% within 14 days
- MRR: $15K (Month 6), $60K (Month 12)
- Churn: < 6% monthly
- ARPU: $18/month blended

### Outcome (Long-Term Trust)
- Median self-reported comp increase: $12K+
- NPS: 55+

### Technical Health
- AI response latency (P95): < 4s for Battle Plan
- PDF extraction accuracy: > 95%
- Core Web Vitals: LCP < 2.5s, CLS < 0.1

---

## 5. Core Feature Specifications

### 5.1 Offer Letter Analyzer

**Input formats:**
- PDF file upload (up to 10MB) — parsed via `pdf-parse`, OCR fallback via Tesseract.js for scanned/image PDFs
- Plain text paste (up to 50K chars)

**AI extraction fields** (GPT-4.1, structured JSON output validated with Zod):

| Field | Type | Notes |
|---|---|---|
| `base_salary` | Number | Normalized to annual |
| `bonus_target` | Number + String | e.g., "15% of base" or "$20K fixed" |
| `signing_bonus` | Number | May be tenure-conditional |
| `equity_type` | Enum | RSU / ISO / NSO / Options / Phantom |
| `equity_value` | Number | Total grant value at current price |
| `equity_vesting_schedule` | String | e.g., "4-year, 1-year cliff, monthly thereafter" |
| `equity_cliff_months` | Number | Integer months |
| `job_title` | String | Exact as written |
| `company_name` | String | |
| `company_stage` | Enum | Derived: public / late-stage / series-b / early-stage |
| `office_location` | String | City, State |
| `remote_policy` | Enum | remote / hybrid / onsite |
| `start_date` | Date | |
| `pto_days` | Number | Annual, if specified |
| `pto_type` | Enum | accrued / unlimited / flexible |
| `retirement_plan` | String | 401k match details |
| `relocation` | Number | If offered |
| `raw_text_excerpt` | String | Citation sentence for each field (for trust) |

**Extraction pipeline:**
1. User uploads PDF → `POST /api/offers/parse` (multipart/form-data)
2. Server: `pdf-parse` extracts text → sanitize → send to GPT-4.1 with extraction prompt → **raw PDF discarded immediately after text extraction (never persisted)**
3. GPT-4.1 returns JSON → Zod validates → store extracted JSON in `offers` table in PostgreSQL
4. Client renders a one-click summary card: "We found $115K base at Meridian Health Tech, Senior SWE, Austin TX. Does this look right?" → **Yes** (confirm) / **Edit** (inline correction form)
5. User confirms or corrects fields → `PATCH /api/offers/[id]` → `user_corrections` logged
6. Fallback: if `pdf-parse` returns < 200 chars (scanned PDF) → Tesseract.js OCR (same discard-after-extraction policy)

**Extraction prompt pattern:**
```
You are a compensation analyst. Extract the following fields from this offer letter.
For each field, provide the value AND the exact sentence from the document where you found it.
If a field is not mentioned, set it to null — do not guess.
Return strictly valid JSON matching this schema: [Zod schema]

Offer letter:
[document text]
```

**Error states:**
- Password-protected PDF → clear message, offer text paste alternative
- PDF too large → reject with size guidance
- Low-confidence extraction → flag fields in yellow as "needs review"
- All fields null → fallback to manual entry form

---

### 5.2 Benchmark Engine

**Data sources (priority order):**

| Source | Data | Cost | Refresh Cadence |
|---|---|---|---|
| **H1B OFLC Public Disclosure** | Actual salaries filed by employer + title + city (2022–2024) | Free (quarterly CSVs) | Quarterly |
| **BLS OEWS API** | Nationwide median wages by SOC code + MSA | Free (API key) | Weekly cache |
| **Levels.fyi** | Total comp breakdowns for tech roles at named companies | Scraped (nightly cron) | Nightly |
| **GPT-4.1 synthesis** | Gap-filling for unlisted roles/locations | API cost | Per-request, clearly labeled "AI estimate" |

**Aggregation logic:**
1. Query all sources for (role, location, company stage)
2. Check H1B record count for this (role, location) — if below threshold (< 30 certified records), skip H1B and fall back to BLS only; never surface thin data as authoritative
3. Weight: H1B (0.5) > Levels.fyi (0.3) > BLS (0.2) — adjusted dynamically when sources are skipped
4. Calculate weighted P25/P50/P75/P90 distribution
5. **Display as ranges, not point estimates** — e.g., "$128K–$146K" (P50–P75 band), never "$137K" as a single figure
6. Place user's offer on the distribution (percentile ranking)
7. Calculate "negotiation gap" = user's offer vs. P75 band lower bound
8. Return full result with source citation for every range shown

**Role normalization:**
- Map raw titles → canonical taxonomy using a 200-title lookup table + GPT-4.1-mini for ambiguous cases
- Example: `"Software Development Engineer II"` → `"Software Engineer L4 (Mid-Senior)"`
- SOC code mapping for BLS queries

**UI components:**

- **`CompensationGauge`** — Animated horizontal gauge showing P25/P50/P75/P90 markers, user's offer as a colored needle (red = below P25, yellow = P25–P50, green = P50+, purple = above P90). Framer Motion spring animation on load.
- **`SalaryBreakdownCard`** — Tabs: Base / Bonus / Equity / Total Comp. Each tab shows the percentile distribution with source attribution badges.
- **`MarketInsightCallout`** — "Your offer is below the market range of $128K–$146K for Senior Engineers at Series B companies in Austin, TX." (ranges, not point estimates)

**Caching:** Redis (Upstash) — BLS: 7-day TTL, Levels.fyi: 24h TTL, per-query benchmark results: 1h TTL by query fingerprint hash.

---

### 5.3 Negotiation Battle Plan Generator

**Intake form (5 questions, chat-style UI — AI coach avatar asks one question at a time as a chat bubble; user responds in text box below):**
1. Years of relevant experience (slider: 0–25+)
2. Competing offers? (Yes/No; if Yes: how many, rough ranges)
3. Urgency to accept (scale: "Not at all" to "Must sign by tomorrow")
4. Top priorities (multi-select: Base / Equity / Sign-on / PTO / Remote / Title / Start date)
5. Anything else the coach should know (free text, 500 chars)

**AI model:** GPT-5 (highest reasoning quality for this critical output)

**Battle plan sections (9):**
1. **Situation Assessment** — 2–3 sentences: their specific leverage, their risks, one-sentence verdict
2. **Recommended Ask** — Specific dollar amounts for each negotiable element with justification
3. **Opening Email/Message** — Word-for-word draft (email or verbal)
4. **Phone Call Script** — Word-for-word, includes cues like "(pause here — let them respond)"
5. **Pushback Script A:** "The budget is firm"
6. **Pushback Script B:** "We can do $X, that's our best offer"
7. **Pushback Script C:** "Do you have a competing offer?"
8. **Closing Moves** — What to say when you receive the counter, how to accept gracefully
9. **Walk-Away Considerations** — When to walk, how to do it professionally (if relevant)

**Personalization requirement:** Every generated script must reference at minimum 4 of: the user's exact salary offer, company name, job title, market data gap ($ amount), competing offer details, years of experience, specific city/metro.

**Prompt engineering pattern:**
```
You are a senior compensation negotiator with 20 years of experience.

OFFER DETAILS: [structured JSON from verified_data]
BENCHMARK DATA:
  - User's offer: [X]th percentile for [Role] in [Location]
  - Market P50: $[X], P75: $[X], P90: $[X]
  - Source: [BLS/H1B/Levels.fyi]
  - Negotiation gap to P75: $[X]
USER CONTEXT: [intake responses]

Generate all 9 battle plan sections. Reference the user's actual numbers in every script.
Cite the market data within the script itself. Sound like a real human, not a robot.
Account for the user's urgency level in tone recommendations.
```

**UI:**
- Sections **stream in live** as GPT-5 generates them — section by section, not all-at-once (gives a live "coach writing your plan" feel)
- Sections stagger-animate in (100ms delay each, Framer Motion) once fully streamed
- Script blocks in JetBrains Mono with one-click copy button
- "Practice This in Simulator" CTA below each script block
- Export as PDF button (`html2pdf.js`)
- Share link (read-only URL, 7-day expiry, watermarked with NegotiateIQ CTA)
- Paywall: free users see Situation Assessment, scripts are blurred with upgrade CTA

---

### 5.4 Counteroffer Simulator

**Modes:**

**v1 is text-only** (no voice input or output in v1; voice simulator planned for v3).

**Recruiter setup (before starting any session):** Two-field quick setup — recruiter name + tone selector (Friendly / Professional / Tough). Takes under 10 seconds.

| Mode | Description | Availability |
|---|---|---|
| **Guided Practice** | Select a specific scenario; AI starts mid-conversation at that exact point; Coach Notes appear in side panel | MVP (free: 5 exchanges, pro: unlimited) |
| **Full Call Simulation** | Full call from intro small talk to closing; scored across 5 dimensions | v1.1 |
| **Adversarial Mode** | Aggressive recruiter tactics — time pressure, emotional manipulation, lowball counters | v2 |

**Recruiter persona prompt:**
```
You are [Name from recruiter setup], a Talent Acquisition Partner at [Company Name].
Tone: [Friendly / Professional / Tough — from recruiter setup]
The offer you have made: [offer details]
Your internal budget ceiling: [15–20% above initial offer — never reveal this]
Your standard playbook:
  - First pushback: "I hear you, but I want to be transparent we don't have a lot of flexibility."
  - On competing offers: "We really want you, but we can only compete on what we can verify."
  - Max concession without approval: 5% base + $5K sign-on
  - You will never go above P75 willingly
  - Closing move: "What would it take to get you to sign today?"
Respond ONLY as the recruiter. Do not break character. Keep responses 2–4 sentences.
```

**Real-time architecture:** Server-Sent Events (SSE)
- `GET /api/simulator/stream` — OpenAI (GPT-5) streaming API via Vercel AI SDK
- Recruiter tokens sent as `{ type: 'token', content: string }`
- Coach notes sent as `{ type: 'coach_note', content: string }` after main response
- Full conversation history stored per session in PostgreSQL
- Sessions are pausable and resumable (load existing messages on page return)
- Exchange limits: 5 (free) / unlimited (pro)
- SSE reconnection logic for dropped connections

**UI components:**
- **`ConversationFeed`** — Recruiter: left-aligned, gray bubble. User: right-aligned, blue bubble. Streaming typing indicator dots while recruiter "responds."
- **`CoachPanel`** — Fixed sidebar (desktop), bottom drawer (mobile): last Coach Note + running score + battle plan script reference for the active scenario + "Show suggested response" reveal button
- **`ScoreCard`** — End-of-session animated count-up across 5 dimensions: Confidence, Specificity, Professional Tone, Use of Data, Outcome

---

### 5.5 Dashboard & Progress Tracking

- **`ActiveOfferCard`** — Company name, role title, offer date, status badge ("Battle Plan Ready" / "In Negotiation" / "Outcome Logged"), quick actions: View Battle Plan, Continue Simulator, Update Outcome
- **`OutcomeLogger`** — After negotiation ends, user logs: final accepted salary, increase from initial, one-sentence reflection. Data contributes to anonymized platform statistics.
- **`StatsBar`** — "You've practiced X simulator sessions" / "Scripts ready for X pushback scenarios" / "X minutes invested"
- **`NegotiationTimeline`** — Chronological history of all offers analyzed + outcomes logged

---

## 6. Technical Architecture

### Tech Stack

| Layer | Technology | Justification |
|---|---|---|
| Framework | Next.js 15 (App Router) | RSCs for benchmark data fetching, API routes for backend, first-class Vercel deployment |
| Language | TypeScript 5.x | Type safety for the complex compensation data model, Zod integration |
| Styling | Tailwind CSS v4 + shadcn/ui | Rapid premium UI development, consistent component system |
| Animations | Framer Motion | Gauge needle, staggered reveals, message slide-ins, score count-up |
| AI | OpenAI API | GPT-4.1 (offer extraction, benchmark synthesis), GPT-5 (battle plan generation, simulator recruiter), GPT-4.1-mini (cheap/high-throughput tasks) |
| PDF Parsing | `pdf-parse` + Tesseract.js | Standard PDFs via pdf-parse; scanned/image PDFs via Tesseract OCR; raw PDF never persisted |
| Database | PostgreSQL 16 via Supabase | Managed Postgres, pg_trgm extension for H1B fuzzy matching |
| ORM | Drizzle ORM | Type-safe SQL, lightweight, better than Prisma for complex queries |
| Cache | Redis via Upstash | Serverless Redis for benchmark data caching and session caching |
| Auth | Clerk | Best DX for Next.js, handles OAuth + magic links + organizations (future B2B) |
| Streaming | Vercel AI SDK | Native SSE streaming support for OpenAI streaming API |
| Payments | Stripe | Subscriptions + one-time purchases |
| Email | Resend + React Email | Transactional emails (welcome, plan ready, session reminders) |
| Analytics | PostHog | Product analytics, feature flags, session recordings |
| Background Jobs | Inngest | Scheduled data refresh jobs (BLS weekly, H1B quarterly, Levels.fyi nightly) |
| Monitoring | Sentry | Error tracking + performance monitoring |
| Hosting | Vercel | First-class Next.js support, edge functions, built-in CI/CD |

### Project Structure

```
/
├── app/
│   ├── (auth)/
│   │   ├── sign-in/page.tsx
│   │   └── sign-up/page.tsx
│   ├── (app)/                              # Protected routes (Clerk middleware)
│   │   ├── layout.tsx                      # App shell with sidebar navigation
│   │   ├── dashboard/page.tsx
│   │   └── offers/
│   │       ├── new/page.tsx                # Upload page
│   │       └── [offerId]/
│   │           ├── page.tsx                # Extraction review
│   │           ├── benchmark/page.tsx      # Benchmark report
│   │           ├── battle-plan/page.tsx    # Battle plan
│   │           └── simulator/page.tsx      # Simulator
│   ├── api/
│   │   ├── offers/
│   │   │   ├── parse/route.ts              # PDF parsing + AI extraction
│   │   │   └── [offerId]/
│   │   │       ├── benchmark/route.ts
│   │   │       └── battle-plan/route.ts
│   │   ├── simulator/
│   │   │   ├── sessions/route.ts           # Create session + opening message
│   │   │   └── stream/route.ts             # SSE streaming endpoint
│   │   └── webhooks/
│   │       ├── clerk/route.ts
│   │       └── stripe/route.ts
│   └── (marketing)/                        # Public pages
│       ├── page.tsx                        # Homepage
│       ├── pricing/page.tsx
│       └── how-it-works/page.tsx
├── components/
│   ├── ui/                                 # shadcn/ui primitives
│   ├── offer/
│   │   ├── UploadDropzone.tsx
│   │   ├── ExtractionReviewCard.tsx
│   │   └── OfferSummaryCard.tsx
│   ├── benchmark/
│   │   ├── CompensationGauge.tsx
│   │   ├── SalaryBreakdownCard.tsx
│   │   ├── MarketInsightCallout.tsx
│   │   └── SourceAttributionBadge.tsx
│   ├── battle-plan/
│   │   ├── BattlePlanDocument.tsx
│   │   ├── ScriptBlock.tsx
│   │   └── SituationAssessment.tsx
│   ├── simulator/
│   │   ├── ConversationFeed.tsx
│   │   ├── ConversationBubble.tsx
│   │   ├── CoachPanel.tsx
│   │   ├── MessageInput.tsx
│   │   └── ScoreCard.tsx
│   └── dashboard/
│       ├── ActiveOfferCard.tsx
│       ├── OutcomeLogger.tsx
│       └── StatsBar.tsx
├── lib/
│   ├── ai/
│   │   ├── extraction.ts                   # GPT-4.1 extraction prompt + Zod schema
│   │   ├── battle-plan.ts                  # GPT-5 battle plan prompt + streaming generation
│   │   └── simulator.ts                    # GPT-5 recruiter persona + SSE streaming
│   ├── benchmark/
│   │   ├── aggregator.ts                   # Multi-source weighted aggregation ← key differentiator
│   │   ├── bls.ts                          # BLS API client
│   │   ├── h1b.ts                          # H1B DB queries with pg_trgm fuzzy match
│   │   └── normalize.ts                    # Role title normalization
│   ├── pdf/
│   │   ├── parser.ts                       # pdf-parse wrapper
│   │   └── ocr.ts                          # Tesseract fallback
│   └── db/
│       ├── schema.ts                       # Drizzle schema definitions
│       ├── index.ts                        # DB connection
│       └── queries/
│           ├── offers.ts
│           ├── benchmarks.ts
│           └── simulator.ts
├── jobs/                                   # Inngest background jobs
│   ├── refresh-bls-data.ts                 # Weekly
│   ├── refresh-h1b-data.ts                 # Quarterly
│   └── scrape-levels.ts                    # Nightly
└── types/
    ├── offer.ts
    ├── benchmark.ts
    └── simulator.ts
```

### Database Schema

```sql
-- Users (synced from Clerk)
CREATE TABLE users (
  id TEXT PRIMARY KEY,                     -- Clerk user ID
  email TEXT NOT NULL UNIQUE,
  subscription_tier TEXT DEFAULT 'free',   -- 'free' | 'pro' | 'enterprise'
  stripe_customer_id TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Offer letters
CREATE TABLE offers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
  raw_text TEXT,
  -- NOTE: raw PDF is never persisted. Processed server-side and discarded immediately.
  extraction_data JSONB,                   -- AI-extracted fields (GPT-4.1 output)
  user_corrections JSONB,                  -- User's manual corrections
  verified_data JSONB,                     -- Final merged data (used downstream)
  company_name TEXT,
  job_title TEXT,
  base_salary NUMERIC,
  status TEXT DEFAULT 'extracted',         -- 'extracted' | 'verified' | 'benchmarked' | 'plan_generated'
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Benchmark results
CREATE TABLE benchmark_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID REFERENCES offers(id) ON DELETE CASCADE,
  role_canonical TEXT,
  location_msa TEXT,
  company_stage TEXT,
  p25_base NUMERIC, p50_base NUMERIC, p75_base NUMERIC, p90_base NUMERIC,
  p25_total_comp NUMERIC, p50_total_comp NUMERIC, p75_total_comp NUMERIC, p90_total_comp NUMERIC,
  user_percentile_base NUMERIC,
  negotiation_gap NUMERIC,                 -- Difference between offer and P75
  sources JSONB,                           -- Array of source citations
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Battle plans
CREATE TABLE battle_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID REFERENCES offers(id) ON DELETE CASCADE,
  user_id TEXT REFERENCES users(id),
  intake_responses JSONB,
  plan_content JSONB,                      -- Structured sections
  raw_markdown TEXT,
  share_token TEXT UNIQUE,
  share_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Simulator sessions
CREATE TABLE simulator_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID REFERENCES offers(id) ON DELETE CASCADE,
  user_id TEXT REFERENCES users(id),
  battle_plan_id UUID REFERENCES battle_plans(id),
  mode TEXT NOT NULL,                      -- 'guided' | 'full_call' | 'adversarial'
  scenario TEXT,                           -- For guided mode: which pushback scenario
  status TEXT DEFAULT 'active',            -- 'active' | 'completed' | 'abandoned'
  recruiter_persona JSONB,
  messages JSONB DEFAULT '[]',             -- [{role, content, timestamp, coach_note}]
  score JSONB,                             -- Final scoring breakdown
  created_at TIMESTAMPTZ DEFAULT NOW(),
  completed_at TIMESTAMPTZ
);

-- Negotiation outcomes (user-logged)
CREATE TABLE negotiation_outcomes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID REFERENCES offers(id),
  user_id TEXT REFERENCES users(id),
  initial_base NUMERIC,
  final_accepted_base NUMERIC,
  initial_total_comp NUMERIC,
  final_total_comp NUMERIC,
  accepted BOOLEAN,
  reflection TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- BLS OEWS wage data (weekly refresh via Inngest job)
CREATE TABLE bls_wage_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  soc_code TEXT NOT NULL,
  occupation_title TEXT,
  area_code TEXT,
  area_name TEXT,
  annual_mean_wage NUMERIC,
  annual_median_wage NUMERIC,
  annual_pct_25 NUMERIC,
  annual_pct_75 NUMERIC,
  annual_pct_90 NUMERIC,
  reference_year INTEGER,
  fetched_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(soc_code, area_code, reference_year)
);

-- H1B DOL public disclosure data (quarterly refresh)
CREATE TABLE h1b_salary_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  employer_name TEXT,
  job_title TEXT,
  soc_code TEXT,
  wage_rate_of_pay_from NUMERIC,
  wage_rate_of_pay_to NUMERIC,
  wage_unit_of_pay TEXT,                   -- 'Year' | 'Month' | 'Hour'
  worksite_city TEXT,
  worksite_state TEXT,
  case_status TEXT,                        -- 'Certified' | 'Denied'
  decision_date DATE,
  fiscal_year INTEGER
);
-- Fuzzy matching indices for employer + title search
CREATE INDEX h1b_employer_trgm ON h1b_salary_data USING GIN (employer_name gin_trgm_ops);
CREATE INDEX h1b_title_trgm ON h1b_salary_data USING GIN (job_title gin_trgm_ops);
CREATE INDEX h1b_location ON h1b_salary_data (worksite_city, worksite_state);

-- Levels.fyi scraped data (nightly refresh)
CREATE TABLE levelsfi_salary_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company TEXT,
  title TEXT,
  level TEXT,
  total_compensation NUMERIC,
  base_salary NUMERIC,
  stock_per_year NUMERIC,
  bonus NUMERIC,
  location TEXT,
  years_experience INTEGER,
  scraped_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Key API Routes

| Method | Route | Purpose | Auth | Rate Limit |
|---|---|---|---|---|
| POST | `/api/offers/parse` | PDF/text upload → AI extraction | Required | 5/hr (free), 50/hr (pro) |
| GET | `/api/offers/[id]/benchmark` | Return benchmark report | Required (own) | Cached 1hr |
| POST | `/api/offers/[id]/battle-plan` | Generate battle plan | Required | 1 free, unlimited pro |
| POST | `/api/simulator/sessions` | Create session, get opening message | Required | — |
| GET | `/api/simulator/stream` | SSE: streaming recruiter responses | Session cookie | — |

---

## 7. User Flow

```
[Homepage]
  Social proof + demo video + "Upload Your Offer" CTA
  ↓
[Sign Up] — Clerk: magic link or Google OAuth (~45s)
  ↓
[Upload] /offers/new
  Drag-and-drop PDF or paste text → progress bar while extracting (~60s)
  ↓
[Extraction Review] /offers/[id]
  Summary card: "We found $115K base at Meridian Health Tech, Senior SWE, Austin TX. Does this look right?" → Yes / Edit (~30s, one click to confirm)
  ↓
[Benchmark Report] /offers/[id]/benchmark
  Animated gauge + percentile breakdown + source citations + insight callout
  [Paywall gate: free sees P25/P50 only; Pro sees full report]
  → "Generate My Battle Plan" CTA (~2 min reading)
  ↓
[Intake Questions] — chat-style: AI coach avatar asks one question at a time as chat bubbles (~60s)
  ↓
[Battle Plan] /offers/[id]/battle-plan
  9 sections, staggered reveal, copyable scripts, PDF export, "Practice This" CTAs (~5 min reading)
  [Paywall gate: free sees Situation Assessment; scripts locked for Pro]
  ↓
[Simulator] /offers/[id]/simulator
  Select scenario → live back-and-forth with AI recruiter → Coach Notes → Score (~10–15 min)
  [Free: 5 exchanges; Pro: unlimited, all modes]
  ↓
[Dashboard] — outcome logging, saved sessions, return any time
```

---

## 8. UX & Design Principles

### Color System

| Token | Dark Mode | Light Mode | Usage |
|---|---|---|---|
| `background` | `#0A0A0F` | `#FFFFFF` | Page background |
| `surface` | `#14141E` | `#F8F8FC` | Card backgrounds |
| `primary` | `#6366F1` | `#4F46E5` | CTAs, active states |
| `success` | `#34D399` | `#10B981` | Above-market indicators |
| `warning` | `#FBBF24` | `#F59E0B` | At-market indicators |
| `danger` | `#F87171` | `#EF4444` | Below-market indicators |
| `text-primary` | `#F9FAFB` | `#111827` | Headings |
| `text-muted` | `#9CA3AF` | `#6B7280` | Labels, subtext |

### Typography
- **Headings + Body:** Inter (700 + 400 weight), tight tracking on headings
- **Script blocks:** JetBrains Mono — gives a "professional document" feel, clearly delineates "what to say"
- **Financial figures:** Tabular nums enabled for proper alignment

### Animation Rules (Framer Motion)
- Page transitions: 200ms fade-up, ease-out
- Benchmark gauge needle: 800ms spring animation from 0 to user's percentile on first render
- Battle plan sections: stagger, 100ms delay between each section
- Simulator messages: user slides from right, recruiter slides from left
- Score card reveal: animated count-up per dimension
- **Hard rule: no animation > 400ms** — professional tool, not an entertainment app

### Trust Signals
- Every salary figure shows a source badge (e.g., `H1B Filings: Google, 2024`, `BLS OEWS 2024`)
- "How we calculate this" tooltip on all benchmark figures
- Methodology page at `/how-it-works` explaining data sources, weighting, AI usage
- Persistent notice: "Your offer PDF is processed server-side and discarded immediately — we only store the extracted data, never your document"
- Privacy policy explicitly notes: OpenAI API (with zero data retention option) does not train on user data
- Prominent disclaimer on battle plan: "This is informational only — not legal or professional advice"

### Platform Priority

**Desktop-first.** The primary design surface is a desktop browser (1280px+). All layouts, interactions, and component sizing decisions are made for desktop first, then adapted for mobile. This is a professional tool used during focused job search sessions — not a mobile-casual product.

**Mobile responsive** (not mobile-first): The product must work on mobile but is not optimized for it.

- Upload: text paste optimized for mobile; file picker (no drag-and-drop)
- Benchmark: single-column stacked layout, swipeable tab nav
- Battle plan: sticky copy buttons on scroll
- Simulator: full-screen conversation UI, Coach Panel as bottom sheet
- Dashboard: card grid collapses to single column

### Homepage Design

**Hero hook — lead with outcome stats, not feature lists:**
> "87% of employers expect you to negotiate. The average candidate leaves $15K on the table."

The hero section opens with this stat pair (large typographic treatment), followed by the primary CTA ("Upload Your Offer — It's Free").

**Social proof — three types, displayed in order:**
1. **User testimonials** with specific comp increase amounts (e.g., "I went from $115K to $137K at my first ask")
2. **Aggregate stats** — running counters, e.g., "10,847 offers analyzed" / "$94M in additional comp unlocked"
3. **Data source logos** — BLS, H1B / DOL, Levels.fyi displayed as trust badges ("Powered by real data")

No generic "Join thousands of users" copy. Every social proof element must be specific and quantified.

---

### Accessibility
- WCAG 2.1 AA minimum compliance
- All colors pass 4.5:1 contrast ratio
- Simulator uses `aria-live="polite"` for streaming text
- All interactive elements have visible focus states
- Copy buttons include descriptive `aria-label`

---

## 9. Monetization

### Pricing Tiers (v1)

> **v1 has a single subscription tier. No annual plan and no one-time pack in v1.** These may be introduced post-launch based on demand.

| Feature | Free (Starter) | Pro — $15/month |
|---|---|---|
| Offer uploads + extraction | Unlimited | Unlimited |
| Benchmark: P25/P50 (ranges) | ✅ | ✅ |
| Benchmark: P75/P90 + full sources | ❌ (blurred) | ✅ |
| Battle plan: Situation Assessment | ✅ | ✅ |
| Battle plan: All 9 scripts | ❌ (locked) | ✅ |
| PDF export + share link | ❌ | ✅ |
| Simulator: Guided Mode | 5 exchanges | Unlimited |
| Simulator: Full Call + Scoring | ❌ | ✅ (v1.1) |
| Saved sessions | 1 | Unlimited |

**Enterprise (v2) — $49/user/month**
- Team dashboard for HR professionals / recruiting coaches
- Bulk offer analysis + team comparisons
- Custom salary band integrations
- Dedicated support

### Revenue Projections (Conservative)

| Month | MAU | Pro Users | MRR |
|---|---|---|---|
| 3 | 5,000 | 400 | ~$7,600 |
| 6 | 15,000 | 1,350 | ~$25,650 |
| 12 | 40,000 | 4,800 | ~$91,200 |

### Growth Channels
- **SEO:** Long-tail content ("Software engineer salary negotiation script", "How to negotiate a Google offer")
- **Viral:** Share links — exported battle plans carry NegotiateIQ watermark + "Create yours free" CTA
- **Community:** Product Hunt, Hacker News, r/cscareerquestions, r/personalfinance
- **Content:** "We analyzed 10,000 offer letters — here's what we found" data journalism
- **Referral:** Give 1 month free, get 1 month free

---

## 10. MVP Scope vs. Roadmap

### v1.0 — MVP (10 weeks)
- ✅ Auth (Clerk)
- ✅ Offer letter upload (PDF + text paste) + AI extraction
- ✅ Extraction review + user correction flow
- ✅ Benchmark report (BLS + H1B data sources)
- ✅ Battle plan generation (all 9 sections, GPT-5, streamed section-by-section)
- ✅ Simulator: Guided Mode (5 exchanges free, unlimited pro)
- ✅ Dashboard + outcome logging
- ✅ Stripe: Free + Pro tier
- ✅ Mobile responsive + dark mode
- ✅ Resend email onboarding sequence
- ✅ PostHog analytics + conversion funnel

### v1.1 (4 weeks post-launch)
- Full Call Simulation mode
- Levels.fyi scraping integration
- Scanned PDF / image upload (OCR)
- Shareable battle plan links with watermark

### v2.0 (6 months)
- Adversarial simulator mode
- Competing offer comparison tool
- Enterprise team tier
- User-contributed salary data pipeline
- Chrome extension (salary context on any job posting)
- Geographic compensation heatmap

### v3.0 (12 months)
- Voice input for simulator (Whisper API)
- Mobile app (React Native, shared component logic)
- API access for HR platforms / ATS integrations
- Proprietary negotiation outcomes dataset (real moat)

---

## 11. Implementation Phases

### Phase 0: Foundation (Week 1–2)
**Goal:** Deployed shell with auth, DB, and CI/CD pipeline

- Next.js 15 + TypeScript + Tailwind v4 init
- Clerk auth + middleware for protected routes
- Drizzle ORM + Supabase PostgreSQL, run initial migrations
- Upstash Redis client setup
- Sentry + PostHog with basic page view tracking
- Marketing layout + app layout (sidebar navigation)
- Homepage (static, no data): hero, feature cards, social proof

**Deliverable:** App deployed on Vercel, sign up + sign in works, empty dashboard loads.

---

### Phase 1: Offer Extraction (Week 3–4)
**Goal:** Any standard offer letter PDF → structured, editable fields

- `UploadDropzone` (drag-and-drop + file picker)
- `POST /api/offers/parse` with multipart/form-data
- `pdf-parse` integration + Tesseract.js OCR fallback
- GPT-4.1 extraction prompt with Zod schema validation
- Process PDF in-memory → extract text → **discard PDF immediately** (never stored) → store extracted JSON in PostgreSQL
- `OfferSummaryCard` — one-click confirm UI ("We found $115K base at Meridian Health Tech, Senior SWE, Austin TX. Does this look right?" → Yes / Edit)
- User correction form + `PATCH /api/offers/[id]`
- Upload progress states + error handling
- Test against 20 real-world offer letter formats

**Deliverable:** User can upload any standard offer letter and see extracted, editable fields.

---

### Phase 2: Benchmark Engine (Week 5–6)
**Goal:** Real, cited salary benchmarks for the user's role and location

- Load BLS OEWS 2024 data → `bls_wage_data` table
- Load H1B DOL disclosure CSVs (2022–2024) → `h1b_salary_data` with pg_trgm indices
- SOC code mapping table (200 most common titles)
- `lib/benchmark/normalize.ts` — role title normalization
- `lib/benchmark/aggregator.ts` — weighted multi-source aggregation + percentile calculation
- `GET /api/offers/[id]/benchmark` route with Redis caching
- `CompensationGauge` + `SalaryBreakdownCard` + `MarketInsightCallout` components
- Inngest job for weekly BLS refresh
- Benchmark accuracy test: 10 known roles/locations vs. ground truth

**Deliverable:** User sees accurate, source-cited salary benchmarks after offer extraction.

---

### Phase 3: Battle Plan Generator (Week 7)
**Goal:** Word-for-word, personalized negotiation scripts

- 5-question intake form (conversational UI flow)
- Battle plan prompt in `lib/ai/battle-plan.ts` (GPT-5, streamed section-by-section)
- `POST /api/offers/[id]/battle-plan` route
- `BattlePlanDocument` + `ScriptBlock` + `SituationAssessment` components
- One-click copy on every script block
- PDF export via `html2pdf.js`
- Paywall logic at API level (not just UI)
- Battle plan loading skeleton states
- Internal eval: test plan quality across 5 persona types

**Deliverable:** User receives a complete personalized negotiation battle plan with copyable word-for-word scripts.

---

### Phase 4: Counteroffer Simulator (Week 8–9)
**Goal:** Live AI recruiter roleplay with real-time streaming

- Recruiter persona generation in `lib/ai/simulator.ts`
- `POST /api/simulator/sessions` — create session + generate opening message
- `GET /api/simulator/stream` — SSE endpoint with GPT-5 streaming (Vercel AI SDK)
- `ConversationFeed` + `ConversationBubble` + `MessageInput` components
- `CoachPanel` with coach notes + script reference
- `useSimulator` React hook for SSE client
- Conversation persistence + session resume
- Exchange limit enforcement (5 free / unlimited pro)
- SSE reconnection logic
- `ScoreCard` with animated dimension scoring
- Test across 5 real offer scenarios + persona types

**Deliverable:** User can practice a realistic negotiation back-and-forth with an AI recruiter, with real-time streaming and coaching.

---

### Phase 5: Polish & Launch (Week 10)
**Goal:** Production-ready, accepting paying customers

- Dashboard: `ActiveOfferCard`, `OutcomeLogger`, `StatsBar`
- Stripe Checkout + webhook handler + paywall enforcement at API level
- `/pricing` page with tier comparison table
- Resend transactional emails: welcome, "plan ready", session reminder
- PostHog custom events for conversion funnel tracking
- Full mobile responsive audit across all pages
- Dark mode with `next-themes`
- WCAG 2.1 AA accessibility audit + remediation
- Core Web Vitals optimization (LCP < 2.5s)
- Privacy policy + Terms of Service
- Staging environment QA on Vercel
- 20-user internal beta, collect feedback
- Product Hunt launch

**Deliverable:** Live production app, paying customers accepted.

---

## 12. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| PDF extraction fails on unusual offer letter formats | High | High | OCR fallback + manual entry option; log failed formats for iteration |
| BLS API downtime | Medium | Medium | Data pre-cached weekly; app falls back to cached data |
| Battle plan generation exceeds 10s | Medium | High | Stream plan section-by-section as each generates; Haiku for first draft, Opus for enhancement |
| Levels.fyi scraper breaks on layout change | High | Medium | Scraping is optional enrichment only; gracefully fall back to BLS + H1B |
| Offer letter data breach | Low | Critical | Raw PDF never stored — discarded immediately after text extraction. Only structured JSON is persisted. Never store SSNs or DOB. |
| AI generates hallucinated salary data | High | High | **AI models generate scripts only — never salary figures.** All numbers come from structured data sources (BLS, H1B, Levels.fyi). |
| User offer rescinded after negotiating | Low | High | Prominent disclaimer on battle plan: "Informational only — not legal or professional advice" |
| Low simulator engagement (users don't want to type) | Medium | Medium | Voice input (v2); pre-fill first 2 exchanges to lower the activation barrier |

---

## Appendix A: Benchmark Source Priority Matrix

| Scenario | Primary | Secondary | Tertiary |
|---|---|---|---|
| Named company, tech role, major city | H1B filings | Levels.fyi | BLS OEWS |
| Named company, non-tech role, major city | H1B filings | BLS OEWS | GPT-4.1 estimate (labeled "AI estimate") |
| Unknown company, tech role, major city | Levels.fyi (similar companies) | BLS OEWS | GPT-4.1 estimate (labeled "AI estimate") |
| Named company, any role, small city | H1B filings | BLS OEWS (nearest MSA) | GPT-4.1 estimate (labeled "AI estimate") |
| Unknown company, non-tech, small city | BLS OEWS | GPT-4.1 estimate (labeled "AI estimate") | — |

---

## Appendix B: Example Battle Plan Output

```
SITUATION ASSESSMENT
────────────────────────────────────────────────────────
You have an offer of $115,000 base from Meridian Health Tech, a Series B
company, for a Senior Software Engineer role in Austin, TX. Based on verified
market data, this places you at the 38th percentile — below the market range
of $128K–$146K (P50–P75). Your leverage: strong candidate, no stated urgency,
and a clear market data gap. This is a negotiable situation.

RECOMMENDED ASK
────────────────────────────────────────────────────────
Base salary: $133,000  (P70 — realistic for Series B without a competing offer)
Signing bonus: $10,000 (if base cannot reach $128K)

OPENING EMAIL SCRIPT
────────────────────────────────────────────────────────
Hi [Recruiter Name],

Thank you so much for the offer — I'm genuinely excited about the opportunity
at Meridian Health Tech and the problems the team is solving.

Before I can sign, I'd love to have a quick conversation about the compensation.
Based on market data for Senior Software Engineers in Austin with my experience
level, the current offer of $115,000 is below the market median. I've done my
research and I'd be looking at something closer to $133,000 to align with the
market and reflect the value I'd bring.

I'm confident we can find something that works for both sides. Are you available
for a 10-minute call this week?

Looking forward to it,
[Your Name]

HANDLING PUSHBACK — "The budget is firm"
────────────────────────────────────────────────────────
"I really appreciate you being upfront about that. I want to make this work,
so let me ask — if the base has a ceiling, is there flexibility on a signing
bonus to bridge the gap? I'm thinking $10,000 sign-on would help me get to
yes today. That's a one-time cost for the company, and it would go a long way."
────────────────────────────────────────────────────────
```
