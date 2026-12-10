COMPETITOR NOTES (2026-06-19, updated with recon 2026-06-19):

--- SKLYPOINFO.LT ---
Pricing:
- Per-report model (no subscription found). Referral program: friend gets 15% off, referrer gets a free report.
- Exact prices blocked (403 on bots) — estimated €20–30/report from market benchmarks.
- Free lead-gen tool: land tax calculator at /land-tax-calculator.

Free tier (no purchase):
- Interactive parcel map, basic boundary
- Land tax calculator
- Blog content
- PWA with GPS navigation to physically stand on the plot and see boundaries in the field (unique feature)

Paid report data layers (confirmed from Google index):
- Plot formation basis (legal/historical basis of parcel creation)
- Municipal master plan position (urbanization, rezoning potential, permitted use)
- Special land use conditions / SŽNS (all restrictions: heritage, Natura 2000, utility corridors, water bodies)
- 3D terrain / elevation map
- Electricity connection info (ESO proximity, estimated connection cost)
- Gas connection info (Amber Grid proximity, estimated connection cost)
- Soil type + official productivity score (naumo balas)
- Historical aerial / orthophoto maps (multi-year layers)
- GSM / 5G mobile coverage
- Average market land value estimate
- Land tax amount (žemės mokestis)
- Territorial planning documents (detalieji planai, restrictions)
- Easements (servitutai)

NOT confirmed for sklypoinfo.lt (may be absent): melioration/drainage, forest cadastre, flood risk, market transaction comparables, noise data.

UX flow:
- Enter address, cadastral number, OR paste aruodas.lt/domoplius.lt listing URL directly (smart friction reducer)
- Map shows parcel boundary free
- "Report in 30 seconds" marketing claim
- No dedicated /login or /register page indexed → likely guest checkout

Trust signals / weaknesses:
- No sample/demo report publicly visible → buyers purchase blind (HIGH friction)
- No UAB name, company code, or address visible in public content → trust gap for Lithuanian buyers
- No reviews or Trustpilot profile found → zero social proof
- Homepage title is "SklypoInfo" only (no keyword) → weak SEO title tag
- Only 1 blog article indexed → thin content marketing
- Prices not listed publicly → creates friction AND makes it harder to compete on price
- English URL slugs (/pricing, /search, /contact) mixed with Lithuanian content → minor SEO inconsistency

Strengths:
- "Report in 30 seconds" speed positioning
- Listing URL input (paste aruodas.lt/domoplius.lt URL directly)
- PWA + GPS navigation to physical plot
- "100+ official sources, 24M+ records" credibility claim
- Free land tax calculator (SEO lead-gen)
- Referral program
- Historical orthofotos (multi-year aerial)
- 3D terrain, electricity/gas connection costs, SŽNS — data we don't yet have
- Analysis: Option 2 (paywall, undercut competitor) is stronger — market validated, faster to revenue, richer free preview is the acquisition hook. Option 1 (free) only viable as B2B API play or deferred pivot once traffic exists.
- Extra revenue stream: B2B — sell data to brokers, developers, notaries via PDF reports or API access. Keep this in mind when designing: auth, API keys, rate limiting, and report generation must be architected to support both B2C (per-report paywall) and B2B (bulk/API) from the start.

DECISION (2026-06-19): Option 2 — paywall + B2B data sales.

IMPLEMENTATION PLAN:

Phase 1 — Auth + payments (prerequisite for everything)
  - Auth: AWS Cognito (email/password + Google/Facebook social via federated identity providers). auth.ts already stubs configureAmplify() — this was the original intent. Use Amplify v6 SDK on the frontend.
  - Do NOT store credits/Stripe ID/API keys in Cognito custom attributes — keep those in PostgreSQL users table keyed by Cognito sub (user UUID). Cognito is auth-only.
  - DB: add users, credits, api_keys, usage_log tables to migrate.ts
  - Payments: Stripe (supports local LT methods via Stripe + Paysera fallback)
  - Credit model: B2C buys credits (1/2/5), 1 credit = 1 full report. Undercut SklypoInfo: ~€10–12/report vs their €20–30
  - Gate strategy: keep basic parcel card free (address, area, purpose, polygon) — gate full data layers + PDF

Phase 2 — PDF report generation
  - NOT Puppeteer — it produces poor PDFs (bad page breaks, web CSS fights print layout, heavy Chrome process)
  - Use @react-pdf/renderer: runs natively in Node.js (no browser), write React components that render to real PDF primitives via renderToBuffer(). Decoupled from web UI — report has its own purpose-designed layout.
  - Report service orchestrates data calls (reusing existing API route logic), assembles a data object, renders PDF
  - Credit deducted on generation; PDF stored temporarily in S3 (presigned URL, 24h TTL)
  - Report covers all current data layers + any new paid sources

Phase 3 — B2B API
  - API key management endpoint (generate/revoke keys per user)
  - express-rate-limit per key with configurable quotas
  - Usage dashboard (credits consumed, calls/day)
  - Bulk pricing tier: monthly subscription (e.g. 100 reports/mo for €500), higher margin

Phase 4 — Premium data sources (unlocks B2B premium tier)
  - Registrų centras commercial API: full ownership history, liens/mortgages, exact transaction prices — this is what notaries/brokers actually need and cannot get elsewhere freely. Highest value add.
  - Market comps: RC transaction registry or Aruodas.lt/Restate.lt data feed — enables "lyginamoji apžvalga" (the last item SklypoInfo shows)
  - Historical aerial: geoportal.lt WMS ortho layers (free, just need to expose in UI/PDF)
  - ESO/Amber Grid utility access: electricity/gas connection status — requires commercial agreement with ESO

PAID DATA SOURCES — worth it?
  Yes, selectively and only for B2B tier where margins support the cost:
  - RC commercial API is the most valuable — notaries literally cannot work without lien/ownership data.
    Makes the product a workflow tool, not just a lookup tool. Justifies a €X00/mo B2B contract.
  - Market transaction data (comps) differentiates from competitor and enables the hardest-to-replicate feature.
  - Don't pay for what geoportal.lt WMS already gives for free (aerial, terrain, melioration layers).
  - Keep B2C tier on free data sources only to preserve margin at €10–12/report price point.

ARCHITECTURE CONSTRAINTS TO KEEP IN MIND:
  - Auth must thread through apiFetch (already stubbed in auth.ts — just needs real tokens)
  - API must validate credits before calling expensive upstream sources (not after)
  - Report generation is CPU-heavy (@react-pdf/renderer) — run as a separate worker, not in the main API process
  - B2B API keys need a separate auth path that bypasses the credit check (metered differently)
