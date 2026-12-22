# Succession screen: build spec

This is the build spec for Claude Code. Read the whole file before writing any code. Build one milestone at a time. At the end of each milestone, stop: summarise what was built, show how to run it, and wait for my go-ahead.

## 1. What we are building

Succession screen is a web app plus a weekly agent pipeline. It finds founder-led, profitable B2B businesses in eastern India (Kolkata first) and ranks them for an operator-led buyout firm. Each company gets two scores:

- **Fit**: does the business match the buy-box?
- **Readiness**: do public signals suggest the owner may consider a sale?

Sources are public credit rating rationales from Indian rating agencies, cross-checked against free public company pages. A person (the analyst) verifies top companies against MCA filings before anything is shared. The app is hosted on Vercel. A read-only share link shows the ranked pipeline.

### Core principles (do not break these)

1. **The model reads and explains. Code does the arithmetic and the scoring.** No score, ratio or ranking is computed by an LLM.
2. **Every extracted figure carries an exact quote from its source document and a link to it.** If there is no quote, the value is `null`, never a guess.
3. **Polite, legal fetching only.**
   - Fetch only from allowlisted domains.
   - Obey robots.txt.
   - Wait at least 3 seconds between requests to the same domain.
   - Send an identifying User-Agent.
   - Never log in, solve CAPTCHAs, use paid endpoints or bypass paywalls.
   - If a site refuses access, skip it and log it.
4. **Minimal personal data.** Store promoter and director names, roles and tenure only as filings and rating reports state them. Store nothing about health, family members, or social media.
5. **Unverified data is labelled as unverified** everywhere it appears in the UI.

## 2. Stack

| Layer | Choice |
| --- | --- |
| Web app | Next.js (App Router, TypeScript), Tailwind, deployed on Vercel |
| Database, file storage, auth | Supabase (Postgres, Storage bucket `documents`, email magic-link auth) |
| Agent pipeline | Python 3.12 in `/pipeline`, run weekly by GitHub Actions and on demand |
| LLM | Anthropic Claude API (Python SDK `anthropic`); model from env `ANTHROPIC_MODEL` |
| Web search | Tavily API (Python SDK `tavily-python`), using `include_domains`; behind an interface so it can be swapped |
| PDF text | `pypdf`, with `pdfplumber` as a fallback for tables |
| Tests | `pytest` for the pipeline, Playwright smoke test for the web app |

Check the current SDK docs for Anthropic, Tavily and Supabase before writing client code. Don't rely on remembered method signatures.

## 3. Repository layout

```
/
├── SPEC.md                  # this file
├── README.md                # setup + run instructions (write it)
├── .env.example             # every env var below, empty values
├── supabase/
│   └── migrations/001_init.sql
├── web/                     # Next.js app (Vercel root directory = web)
│   ├── app/
│   │   ├── page.tsx                 # pipeline (public, read-only)
│   │   ├── company/[id]/page.tsx    # company detail (public, read-only)
│   │   ├── review/page.tsx          # analyst only
│   │   ├── upload/page.tsx          # analyst only
│   │   ├── runs/page.tsx            # analyst only: runs + settings
│   │   └── api/
│   │       ├── upload/route.ts      # stores PDF, inserts job
│   │       └── companies/[id]/route.ts  # PATCH status, notes, overrides (analyst only)
│   └── lib/supabase.ts
├── pipeline/
│   ├── pyproject.toml
│   ├── config.yaml          # criteria, allowlists, weights
│   ├── succession/
│   │   ├── __init__.py
│   │   ├── run.py           # entry point: python -m succession.run [--jobs-only] [--limit N]
│   │   ├── db.py
│   │   ├── fetch.py         # polite fetcher: robots, rate limit, allowlist
│   │   ├── discovery.py
│   │   ├── documents.py
│   │   ├── extraction.py
│   │   ├── validation.py
│   │   ├── scoring.py       # pure functions, no I/O
│   │   ├── whynow.py
│   │   └── schemas.py       # pydantic models
│   └── tests/
│       ├── fixtures/        # sample rationale PDFs/text + expected JSON
│       ├── test_scoring.py
│       ├── test_fetch.py
│       └── eval_extraction.py
└── .github/workflows/pipeline.yml
```

## 4. Environment variables

```
# shared
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=        # pipeline + server routes only, never sent to the browser
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
ANALYST_EMAIL=                    # the only account allowed to sign in and edit

# pipeline
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-sonnet-5-5
TAVILY_API_KEY=
FETCH_USER_AGENT="SuccessionScreen/0.1 (research; contact: <ANALYST_EMAIL>)"
MAX_QUERIES_PER_RUN=40
MAX_DOCUMENTS_PER_RUN=60
```

Keep secrets in Vercel project settings and GitHub Actions secrets. Never commit them.

## 5. Configuration (`pipeline/config.yaml`)

```yaml
criteria:
  regions:
    kolkata: [Kolkata, Howrah]
    west_bengal: [Kolkata, Howrah, Durgapur, Asansol, Haldia, Kalyani, Siliguri]
  active_region: west_bengal
  revenue_cr: {min: 100, max: 300}
  ebitda_margin_min_pct: 10
  sectors:                       # keywords used in search + sector matching
    castings_forgings: [castings, foundry, forgings]
    engineering: [engineering, fabrication]
    pumps_valves: [pumps, valves, bearings]
    specialty_steel: [steel, alloys]
    auto_rail: [auto components, railway, wagon]
    chemicals: [chemicals, resins, pigments]
    packaging: [packaging, corrugated]
    electricals: [cables, transformers, switchgear]
    jute_textiles: [jute, yarn]
    b2b_services: [IT services, facility management, logistics]

allowlist:
  rating_agencies:
    - crisil.com
    - crisilratings.com
    - icra.in
    - careratings.com
    - careedge.in
    - indiaratings.co.in
    - acuite.in
    - infomerics.com
    - brickworkratings.com
  validation:                    # check each site's terms of use before enabling; set enabled: false if they forbid automated access
    - {domain: tofler.in, enabled: true}
    - {domain: zaubacorp.com, enabled: true}

fetch:
  min_seconds_between_requests_per_domain: 3
  timeout_seconds: 30
  max_pdf_mb: 15
```

## 6. Database (`supabase/migrations/001_init.sql`)

Create these tables, with `id uuid primary key default gen_random_uuid()` and `created_at timestamptz default now()` on each unless stated otherwise.

```sql
create type company_status as enum ('new','verified','rejected','duplicate');
create type job_status as enum ('queued','running','done','failed');

create table companies (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  name_normalised text not null,          -- lowercased, "private limited"/"pvt ltd"/"ltd" stripped, punctuation removed
  cin text unique,                         -- null until found
  city text,
  state text,
  sector_key text,                         -- key from config sectors, or null
  products text,
  status company_status not null default 'new',
  fit_score int,
  readiness_score int,
  priority int,
  readiness_band text,                     -- high | medium | low
  why_now text,
  flags text[] default '{}',               -- e.g. {'rating_D','issuer_not_cooperating','name_ambiguous','stale_data'}
  verified_at timestamptz,
  verified_by text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create unique index on companies (name_normalised) where cin is null;

create table documents (
  id uuid primary key default gen_random_uuid(),
  company_id uuid references companies(id) on delete set null,
  url text,
  source text not null,                    -- 'discovery' | 'upload'
  agency text,
  published_on date,
  text_hash text unique not null,          -- sha256 of extracted text; prevents re-processing
  storage_path text,
  text_excerpt text,                       -- first 2,000 chars for display
  fetched_at timestamptz default now()
);

create table facts (
  id uuid primary key default gen_random_uuid(),
  company_id uuid references companies(id) on delete cascade,
  document_id uuid references documents(id) on delete cascade,
  field text not null,                     -- see extraction schema
  value_num numeric,
  value_text text,
  unit text,                               -- 'INR_cr' | 'x' | 'pct' | 'year' | null
  period text,                             -- e.g. 'FY2026'
  quote text,
  confidence numeric,
  overridden_value text,                   -- analyst correction; original kept
  overridden_by text,
  created_at timestamptz default now()
);

create table signals (
  id uuid primary key default gen_random_uuid(),
  company_id uuid references companies(id) on delete cascade,
  kind text not null,                      -- 'fit' | 'readiness'
  signal text not null,                    -- key from scoring tables
  points int not null,
  max_points int not null,
  status text not null,                    -- 'met' | 'partial' | 'not_met' | 'unknown'
  evidence text,
  source_url text,
  created_at timestamptz default now()
);

create table notes (
  id uuid primary key default gen_random_uuid(),
  company_id uuid references companies(id) on delete cascade,
  author text,
  body text not null,
  created_at timestamptz default now()
);

create table runs (
  id uuid primary key default gen_random_uuid(),
  started_at timestamptz default now(),
  finished_at timestamptz,
  trigger text,                            -- 'schedule' | 'manual' | 'jobs'
  queries int default 0,
  found int default 0,
  parsed int default 0,
  skipped int default 0,
  failed int default 0,
  log jsonb default '[]'
);

create table jobs (
  id uuid primary key default gen_random_uuid(),
  storage_path text not null,
  status job_status not null default 'queued',
  error text,
  created_at timestamptz default now(),
  finished_at timestamptz
);
```

**Row Level Security**
- Enable RLS on all tables.
- Public (anon) role: `select` on `companies`, `facts`, `signals` and `documents` (only `id, url, agency, published_on`). No access to `notes`, `runs` or `jobs`.
- An authenticated user whose email equals `ANALYST_EMAIL` gets full access.
- The pipeline uses the service-role key.

## 7. Pipeline

`python -m succession.run` does the following, in order, and writes a `runs` row with counts and a log entry for every skip or failure.

### 7.1 Jobs first
Process every `queued` row in `jobs`:
1. Download the PDF from Storage.
2. Run it through documents → extraction → validation → scoring.
3. Mark the job `done`, or `failed` with the error.

`--jobs-only` stops after this step.

### 7.2 Discovery (`discovery.py`)
- Build queries from `config.yaml`: for each rating-agency domain and each active sector group, query `rationale <city terms> <sector keywords>`.
- Call Tavily with `include_domains=[domain]`.
- Stop at `MAX_QUERIES_PER_RUN`.
- Keep only result URLs on allowlisted domains.
- Drop any URL whose document hash already exists (check after fetching), or whose URL already exists in `documents`.
- Output a list of `{url, agency, title}`.

### 7.3 Fetching (`fetch.py`)
- One shared `PoliteFetcher` class: domain allowlist check, robots.txt check (cache per domain), per-domain rate limit, timeout, size cap, retries with backoff (at most 2).
- Never follow a redirect to a non-allowlisted domain.
- Return bytes plus content type, or a typed skip reason.

### 7.4 Documents (`documents.py`)
- Extract text from the PDF or HTML.
- Normalise whitespace and compute the `text_hash`. If the hash already exists, stop and record it as skipped.
- Upload the original file to Storage at `documents/<hash>.<ext>`.
- Try to parse the publication date and agency from the text.

### 7.5 Extraction (`extraction.py`)
Call Claude with the system prompt below and the document text. Use structured output or tool use so the response must match `ExtractionResult` (pydantic, in `schemas.py`). Retry once on a validation error. Then run the code checks listed after the prompt.

**Fields.** Each field is `{value, unit, period, quote, confidence}`. `value` and `quote` may both be null.

- `company_name`, `city`, `state`, `products`, `year_founded`
- `revenue_cr`: operating income / total operating income / revenue from operations, latest full year
- `revenue_cr_prev1`, `revenue_cr_prev2`: earlier years, if the table shows them
- `ebitda_cr`: OPBDIT / PBILDT / EBITDA, latest full year
- `pat_cr`
- `total_debt_cr`
- `gearing_x`: total debt / tangible net worth
- `interest_cover_x`
- `rating`: the full rating string, e.g. `[ICRA]BBB (Stable)`
- `rating_band`: one of `A_or_above`, `BBB`, `BB_or_below`, `D`, `not_cooperating`
- `issuer_not_cooperating`: bool
- `rating_withdrawn_on_request`: bool
- `promoter_names`: list, only as written
- `promoter_experience_years`: the largest stated figure
- `next_generation_involved`: `true` / `false` / `null`, only if the text says so explicitly
- `expansion_planned`: bool, with a quote describing the capex or expansion
- `customers_named`: list
- `key_weaknesses`: list of short phrases taken from the rationale

**System prompt:**

```
You extract facts from Indian credit rating rationales. Return only what the document states.
Rules:
- Every non-null value must have "quote": the exact words from the document that support it, copied verbatim (max 200 characters).
- If the document does not state a value, return null for both value and quote. Never infer, estimate or calculate.
- Convert amounts to INR crore. "Rs. 180.4 crore" -> 180.4. If the table is in lakh or million, convert and say so in "unit_note".
- Use the latest full financial year for single-year fields and put its label in "period" (e.g. FY2026). Ignore provisional or part-year figures unless no full year exists; then mark period with "(provisional)".
- Rating agencies use different labels: "operating income" and "total operating income" mean revenue; "OPBDIT", "PBILDT" and "EBITDA" mean EBITDA.
- next_generation_involved: true only if the text says a younger family member works in the business; false only if it says no successor is involved; otherwise null.
- confidence: 0 to 1, your certainty that the value matches the document.
```

**Code checks after extraction.** Each failed check adds a flag. None of them changes a value.
- Every non-null `quote` must appear in the source text (exact substring after whitespace normalisation). If not, set the value to null and add the flag `quote_not_found:<field>`.
- If EBITDA is greater than revenue, or the margin is above 60%, flag `implausible_margin`.
- If the period is more than 18 months older than today, flag `stale_data`.

### 7.6 Company matching
- Normalise the name and match it to existing companies by CIN first, then by `name_normalised`.
- If several companies match, or the city differs, create a new company and flag `name_ambiguous` for both. Never merge automatically.

### 7.7 Validation (`validation.py`)
- Only for validation domains with `enabled: true`.
- Search with `include_domains` for the company name plus city, then fetch the free public company page with `PoliteFetcher`.
- Use Claude with a short structured-output prompt (same quote rules) to read: CIN, company status, incorporation date, registered state, and directors with appointment dates if the page shows them.
- Store each item as a fact with `source_url`.
- If the incorporation year differs from `year_founded` by more than 2 years, flag `founding_mismatch`.
- Never overwrite an extracted figure.

### 7.8 Scoring (`scoring.py`, pure functions, fully unit-tested)
Inputs are the latest facts (analyst overrides win) and the config. Output is a list of signal rows plus totals. Each signal returns a status: `met`, `partial`, `not_met` or `unknown`. A missing input gives `unknown` and 0 points. Never treat missing as `not_met`.

**Fit (max 100)**

| Signal key | Max | Rule |
| --- | --- | --- |
| `revenue_in_range` | 25 | 25 if min ≤ revenue ≤ max; 12 if 0.75×min ≤ revenue ≤ 1.33×max; else 0 |
| `ebitda_margin` | 25 | margin = ebitda / revenue × 100. 25 if ≥ min; 12 if ≥ min − 2; else 0 |
| `gearing` | 10 | 10 if ≤ 1.0; 5 if ≤ 1.5; else 0 |
| `interest_cover` | 10 | 10 if ≥ 3; 5 if ≥ 2; else 0 |
| `business_age` | 10 | 10 if founded ≤ 1995; 5 if ≤ 2005; else 0 |
| `sector_match` | 15 | 15 if products or name match any configured sector keyword (case-insensitive); else 0 |
| `rating_band` | 5 | BBB 5, A_or_above 4, BB_or_below 2, else 0 |

**Readiness (positive signals add up to 100; clamp the total to 0–100)**

| Signal key | Points | Rule |
| --- | --- | --- |
| `no_new_directors_10y` | 20 | Director list known and no appointment in the last 10 years |
| `business_30y` | 15 | Founded ≥ 30 years ago (current year − year_founded ≥ 30) |
| `promoter_35y_experience` | 15 | promoter_experience_years ≥ 35 |
| `concentrated_ownership` | 10 | Only from an analyst override or a stated fact; otherwise unknown |
| `flat_revenue` | 10 | Revenue CAGR over the available years < 5% (needs at least 2 years) |
| `no_expansion` | 10 | expansion_planned is false |
| `management_change_3y` | 10 | New CEO/CFO or a family director exit in the last 3 years, from director data |
| `rating_withdrawn` | 10 | rating_withdrawn_on_request is true |
| `next_gen_joined_5y` | −25 | next_generation_involved is true, or a director with the promoter surname appointed in the last 5 years |
| `large_expansion` | −15 | expansion_planned is true and the quote mentions capex ≥ 25% of revenue, or a new plant |

**Totals and bands**
- `priority = round((fit + readiness) / 2)`.
- If the rating band is `D` or `not_cooperating`, cap fit, readiness and priority at 25, and add a flag.
- `readiness_band`: high if ≥ 60, medium if 35–59, low if below 35.

### 7.9 Why-now line (`whynow.py`)
- Give Claude only the signals with status `met` (plus their evidence) and ask for a single sentence of at most 25 words saying why this owner might be open to a conversation now.
- It may use only the evidence given, with no speculation about health, family or personal life.
- If fewer than 2 readiness signals are met, store `null`; don't generate a line.

### 7.10 Scheduling (`.github/workflows/pipeline.yml`)
- A cron trigger every Monday at 03:30 UTC, plus `workflow_dispatch` with an input `jobs_only` (boolean).
- Install, then run `python -m succession.run` with secrets from the environment.
- Also run the jobs-only mode every 30 minutes, so uploads get processed. A Vercel API route may also trigger `workflow_dispatch` through the GitHub API after an upload. Implement this with a fine-grained token stored as `GITHUB_DISPATCH_TOKEN`.

## 8. Web app

Design: clean and functional. White background, black text, one accent colour (yellow `#FFE600`), used only for the priority score of the top-ranked companies. The font is Hanken Grotesk. It must work at 360 px wide.

**Pipeline `/`** (public)
- Table columns: priority, company (name + city), what it makes, revenue (₹ Cr, with period), EBITDA margin, fit, readiness band, why-now, status badge (Verified / Unverified).
- Filters: sector, region, readiness band, verified only. Sort by priority by default.
- CSV export of the filtered rows.
- Rejected and duplicate companies are hidden from the public view.
- Footer on every public page: "Figures come from public credit rating rationales and company pages. Unverified unless marked Verified. Not investment advice."

**Company `/company/[id]`** (public)
- Header: name, city, status, priority, fit and readiness.
- Key figures, each with its period, the quote in a tooltip or expandable row, and a link to the source document.
- Fit and readiness breakdown: one row per signal showing points out of the maximum, status (`unknown` in grey), and evidence.
- Flags in plain words.
- Notes are not shown publicly.

**Review `/review`** (analyst)
- A queue of companies with status `new`, sorted by priority.
- Actions: Verify, Reject (reason required), Mark duplicate (pick the other company), edit any fact (stored as an override, with the original kept visible), add a note.
- Any change triggers a rescore. Do this through a Postgres function, or call a small scoring endpoint. Port the scoring to TypeScript only if both implementations share the same test cases in `tests/fixtures/scoring_cases.json`.

**Upload `/upload`** (analyst)
- Drag in one or more PDFs, each up to 15 MB.
- Each file is stored and gets a `jobs` row; the page shows each job's status.

**Runs `/runs`** (analyst)
- The last 20 runs, with their counts and expandable logs.
- A read-only view of `config.yaml`.

**Auth**
- Supabase magic link.
- Only `ANALYST_EMAIL` can sign in. Anyone else gets "This tool is read-only."

## 9. Milestones and acceptance criteria

Stop after each milestone and wait for my go-ahead.

**M1: Extraction core (weeks 1–2)**
- Repo scaffolded with the layout above, `.env.example` and `README.md`.
- Supabase migration applied. `scoring.py` and `extraction.py` work on a local PDF: `python -m succession.extract_file path/to/rationale.pdf` prints the JSON and the scores.
- `tests/test_scoring.py` covers every rule boundary, including unknown inputs and the D-rating cap. All tests pass.
- `tests/eval_extraction.py` runs over `tests/fixtures/` (I will add about 20 real rationale PDFs with hand-written expected JSON). It reports accuracy per field.
- **Gate:** revenue and EBITDA within 2% of the expected value for at least 95% of the fixtures, and zero quotes not found in the source text.

**M2: Automated sourcing (weeks 3–4)**
- Fetcher, discovery, documents, validation, company matching and the database writes are done. `python -m succession.run --limit 10` completes end to end and writes a `runs` row.
- The GitHub Actions workflow runs on manual dispatch.
- `test_fetch.py` checks that the allowlist, robots.txt handling and rate limiting work, using mocked HTTP.
- **Gate:** 30 or more companies scored, each with a source link for every figure.

**M3: Review and share (weeks 5–6)**
- All five screens built and deployed to Vercel. RLS verified: an anonymous user cannot read `notes`, `runs` or `jobs`, or write anything.
- The upload → job → scored company flow works end to end.
- A Playwright smoke test loads `/` and one company page.
- **Gate:** I have verified the top 10–15 companies against MCA filings, and the public view shows them as Verified.

## 10. Coding conventions
- Python: typed throughout; `ruff` and `black`; pydantic for all LLM input and output; no global state except configuration. Log in JSON lines.
- TypeScript: strict mode; server components by default; the service-role key only in server code.
- Keep every LLM prompt in a constant at the top of its module, so it is easy to review.
- Never let a failure on one document stop the run. Log it, count it, and continue.
- Don't add libraries beyond the stack above without asking.
