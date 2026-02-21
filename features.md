# NegotiateIQ — Feature Implementation List
**Ordered by dependency level. Features at a lower level must be fully working before the levels above them can be built.**

---

## Level 0 — Foundation (no dependencies)
Everything else is blocked until these are done.

- [ ] **0.1 Project scaffolding** — Next.js 15 + TypeScript + Tailwind v4 + shadcn/ui init, folder structure per PRD
- [ ] **0.2 PostgreSQL + Drizzle ORM** — Supabase project, Drizzle schema for all tables, initial migration
- [ ] **0.3 Auth (Clerk)** — Sign-up / sign-in pages, middleware protecting `/app/**` routes, user synced to DB
- [ ] **0.4 Redis cache (Upstash)** — Client setup, wrapper utility with TTL helpers
- [ ] **0.5 App shell + layouts** — Marketing layout (public) and app layout (sidebar nav, protected)
- [ ] **0.6 Error monitoring (Sentry)** — Sentry init, error boundary on app layout
- [ ] **0.7 Analytics (PostHog)** — PostHog init, pageview tracking on all routes

---

## Level 1 — Raw Data Ingestion (needs: 0.2)
Benchmark engine cannot run without this data in the database.

- [ ] **1.1 BLS OEWS data loader** — Script to fetch BLS OEWS 2024 CSV → parse → bulk insert into `bls_wage_data`
- [ ] **1.2 H1B data loader** — Script to download DOL public disclosure CSVs (2022–2024) → parse → bulk insert into `h1b_salary_data` with pg_trgm indices
- [ ] **1.3 Inngest job: BLS weekly refresh** — Scheduled Inngest job that re-runs the BLS loader weekly
- [ ] **1.4 Inngest job: H1B quarterly refresh** — Scheduled Inngest job for quarterly H1B data update

---

## Level 2 — PDF Parsing + Offer Extraction (needs: 0.2, 0.3)
Users can't do anything without first getting their offer extracted.

- [ ] **2.1 PDF text extraction** — `pdf-parse` wrapper in `lib/pdf/parser.ts`; Tesseract.js OCR fallback in `lib/pdf/ocr.ts` for scanned PDFs; raw PDF discarded immediately after text extraction
- [ ] **2.2 `POST /api/offers/parse`** — Multipart/form-data route: accept PDF or plain text → extract text → call GPT-4.1 → validate with Zod → store extracted JSON in `offers` table
- [ ] **2.3 GPT-4.1 extraction prompt** — Structured prompt in `lib/ai/extraction.ts` + Zod schema for all offer fields; returns value + citation sentence per field
- [ ] **2.4 Upload page (`/offers/new`)** — `UploadDropzone` component (drag-and-drop + file picker), progress states, error handling (password-protected PDF, oversized file, all-null extraction)
- [ ] **2.5 Offer confirmation UI** — `OfferSummaryCard`: one-click confirm — "We found $115K base at Meridian Health Tech, Senior SWE, Austin TX. Does this look right?" → Yes / Edit
- [ ] **2.6 Offer correction flow** — Edit mode: inline correction form per field → `PATCH /api/offers/[id]` → logs `user_corrections`, merges into `verified_data`

---

## Level 3 — Benchmark Engine (needs: 1.1, 1.2, 2.2)
Needs real data in DB and a verified offer to benchmark against.

- [ ] **3.1 Role title normalization** — `lib/benchmark/normalize.ts`: 200-title lookup table + GPT-4.1-mini for ambiguous cases → maps raw titles to canonical taxonomy + SOC code
- [ ] **3.2 H1B query with fuzzy match** — `lib/benchmark/h1b.ts`: pg_trgm fuzzy search on employer name + job title; H1B fallback to BLS-only when record count < 30
- [ ] **3.3 BLS OEWS query** — `lib/benchmark/bls.ts`: query by SOC code + MSA area code, return P25/P50/P75/P90
- [ ] **3.4 Benchmark aggregator** — `lib/benchmark/aggregator.ts`: weighted multi-source aggregation (H1B 0.5 / Levels.fyi 0.3 / BLS 0.2, dynamic when sources skipped); outputs ranges (e.g., "$128K–$146K"), never point estimates
- [ ] **3.5 `GET /api/offers/[id]/benchmark`** — Run aggregator for offer's role + location → cache result in Redis (1h TTL) → return percentile placement + negotiation gap
- [ ] **3.6 Benchmark report UI** — `CompensationGauge` (animated needle, Framer Motion spring), `SalaryBreakdownCard` (tabs: Base/Bonus/Equity/TC, source badges), `MarketInsightCallout` (range-based insight copy)
- [ ] **3.7 Benchmark paywall gate** — Free users: P25/P50 visible, P75/P90 blurred with upgrade CTA. Enforced at API level, not just UI.

---

## Level 4 — Battle Plan Generator (needs: 2.6, 3.5)
Needs a verified offer + benchmark data to generate personalized scripts.

- [ ] **4.1 Chat-style intake form** — 5 questions asked one at a time as AI coach chat bubbles; user responds in text box; stores responses in `battle_plans.intake_responses`
- [ ] **4.2 GPT-5 battle plan generation** — `lib/ai/battle-plan.ts`: prompt using verified offer + benchmark ranges + intake responses → GPT-5 → 9 sections streamed section-by-section via Vercel AI SDK
- [ ] **4.3 `POST /api/offers/[id]/battle-plan`** — Trigger generation, enforce paywall (1 free / unlimited pro), stream response
- [ ] **4.4 Battle plan UI** — `BattlePlanDocument`: sections stream in live as GPT-5 generates; stagger-animate on completion; `ScriptBlock` in JetBrains Mono with one-click copy
- [ ] **4.5 PDF export** — `html2pdf.js` export of full battle plan; Pro only
- [ ] **4.6 "Practice This" CTA** — Each script block has a "Practice This in Simulator" button that pre-selects that scenario in the simulator

---

## Level 5 — Counteroffer Simulator (needs: 4.2, 4.3)
Needs a generated battle plan to know which scenarios to simulate.

- [ ] **5.1 Recruiter setup UI** — 2-field form before starting any session: recruiter name + tone selector (Friendly / Professional / Tough)
- [ ] **5.2 Session creation (`POST /api/simulator/sessions`)** — Create `simulator_sessions` row, generate recruiter persona from battle plan + setup fields, send opening recruiter message
- [ ] **5.3 GPT-5 recruiter persona prompt** — `lib/ai/simulator.ts`: persona includes name, tone, offer details, internal budget ceiling, standard playbook; stays in character
- [ ] **5.4 SSE streaming endpoint (`GET /api/simulator/stream`)** — GPT-5 streaming via Vercel AI SDK; emits `{type: 'token'}` for recruiter response and `{type: 'coach_note'}` after each exchange
- [ ] **5.5 `ConversationFeed` + `MessageInput`** — Recruiter bubbles (left, gray), user bubbles (right, blue), streaming typing indicator, `useSimulator` hook for SSE client
- [ ] **5.6 Coach panel** — Fixed sidebar (desktop) / bottom drawer (mobile): last coach note, script reference from battle plan, running score
- [ ] **5.7 Conversation persistence + resume** — Full message history stored in `simulator_sessions.messages`; session resumable on page return
- [ ] **5.8 Exchange limit enforcement** — Free: 5 exchanges then paywall modal. Pro: unlimited. Enforced server-side.
- [ ] **5.9 ScoreCard** — End-of-session animated count-up across 5 dimensions: Confidence, Specificity, Professional Tone, Use of Data, Outcome

---

## Level 6 — Monetization + Paywall (needs: 3.7, 4.3, 5.8)
All paywall gates need to be in place before this is meaningful.

- [ ] **6.1 Stripe setup** — Stripe product + price for Pro ($15/mo), webhook endpoint `/api/webhooks/stripe`, update `users.subscription_tier` on successful payment
- [ ] **6.2 Checkout flow** — Upgrade CTA at each paywall gate → Stripe Checkout → redirect back to the feature that triggered it
- [ ] **6.3 `/pricing` page** — Tier comparison table (Free vs Pro), FAQ, CTA
- [ ] **6.4 Subscription management** — Cancel/reactivate via Stripe Customer Portal, reflected in app immediately

---

## Level 7 — Dashboard + Polish (needs: everything above)
Connecting and wrapping the whole product.

- [ ] **7.1 Dashboard page** — `ActiveOfferCard` (status badge, quick actions), `StatsBar` (sessions, scenarios, prep time), `NegotiationTimeline`
- [ ] **7.2 Outcome logger** — After negotiation: user logs final salary, increase amount, one-sentence reflection → feeds anonymized platform stats
- [ ] **7.3 Transactional emails (Resend)** — Welcome email, "Your battle plan is ready", simulator session reminder; React Email templates
- [ ] **7.4 Conversion funnel events** — PostHog custom events at: upload, extraction confirmed, benchmark viewed, plan generated, simulator started, upgrade clicked, subscription activated
- [ ] **7.5 Homepage (marketing)** — Hero with outcome stats ("87% of employers expect you to negotiate..."), three social proof blocks (testimonials, aggregate stats, data source logos), feature overview, CTA
- [ ] **7.6 Levels.fyi scraping (optional enrichment)** — Inngest nightly job to scrape Levels.fyi → insert into `levelsfi_salary_data`; benchmark aggregator uses it if available, gracefully skips if scraper breaks
- [ ] **7.7 Shareable battle plan link** — 7-day expiry read-only URL with NegotiateIQ watermark; Pro only
- [ ] **7.8 Mobile responsive audit** — Full pass on 375px viewport for all pages; simulator CoachPanel as bottom sheet
- [ ] **7.9 Accessibility audit** — WCAG 2.1 AA pass: contrast ratios, `aria-live` on streaming text, focus states, copy button `aria-label`s
- [ ] **7.10 Core Web Vitals** — LCP < 2.5s on `/offers/new`, CLS < 0.1 across all pages

---

## Dependency Map (quick reference)

```
0.x (Foundation)
  └── 1.x (Data ingestion)          ← needs 0.2
  └── 2.x (Extraction)              ← needs 0.2, 0.3
        └── 3.x (Benchmarks)        ← needs 1.1, 1.2, 2.2
              └── 4.x (Battle plan) ← needs 2.6, 3.5
                    └── 5.x (Simulator)      ← needs 4.2, 4.3
                          └── 6.x (Monetization)  ← needs 3.7, 4.3, 5.8
                                └── 7.x (Dashboard + polish) ← needs everything
```
