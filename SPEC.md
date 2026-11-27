# SlabScope: Mobile-First Graded Card Research (Build Spec)

> **For Claude Code:** This is the full spec for a portfolio project. Build it in the phases in §12, in order. At the end of each phase, run the checks listed for it and stop for my review before starting the next one. Ask me before you run any command that touches my VPS or my shared Postgres server (SSH, deploys, migrations against production), and before any load test against a public URL. **Never run `terraform apply` or `terraform destroy`**: the AWS Terraform is reference code only (§9.2). Never commit secrets. When an external API's details in this spec disagree with its current official docs, follow the docs and tell me what changed. Use the vocabulary in `GLOSSARY.md`; record hard-to-reverse decisions in `docs/adr/`.

---

## 1. Purpose and context

This is an **unofficial concept project** I'm building to show a trading card marketplace (Alt, alt.xyz) what I'd bring as an engineer who can cover several roles at once: ledger, full stack, data and infrastructure. The lead story is **correctness with money and data**: the ledger and the backtested valuation come first, then the full-stack card page, with infrastructure as supporting evidence. It's a working, deployed research page for graded trading cards that:

1. Is **built for phones first** and fast on a mid-range phone.
2. Is **readable by search engines and AI assistants**: rendered on the server, with structured data, a sitemap and `llms.txt`.
3. Is backed by a **real data pipeline** and a **transparent valuation model** with confidence ranges.
4. Runs on **production-style infrastructure**: containers deployed on my own VPS behind Caddy, using my shared, Ansible-managed Postgres server, with CI/CD, monitoring and a load test. It also includes **complete AWS Terraform** as reference code showing how it would run on AWS.
5. Has an **About page** that explains the work, introduces me, and links to my site, Crimson Cow Labs, and my other projects.
6. Records the money side of consignment in an **append-only, double-entry, hash-chained ledger** (§16), shown in plain English in the submission flow.

Scope is deliberately narrow: **one player (Victor Wembanyama), 30–50 cards, multiple grades each.** Depth beats breadth.

### Hard rules
- **No impersonation.** Do not use Alt's name, logo, colors, fonts or copy anywhere in the product UI. The product name is **SlabScope** (a placeholder I may change). Every page footer says: *"Unofficial concept project by [MY NAME]. Not affiliated with or endorsed by Alt or any marketplace."* Alt's name may appear only in the README, the pitch materials, and the single optional sentence on the About page described in §8.6.
- **Legitimate data only.** No scraping of sites whose terms forbid it. Use official APIs within their terms, CSV files I provide, or a clearly labeled synthetic seed. Keep the source of every row (`source` column).
- **No eBay APIs.** The eBay API License Agreement bars using eBay content to suggest or model prices (§9.5) (ADR 0003).
- **Real and Demo Data never mix in one Valuation.** If a Graded Item has any real Sales, its Valuation uses only those; synthetic Sales value only items with no real data (ADR 0004).
- **Images:** show the generated placeholder slab graphic (an SVG with the card name, grader and grade) everywhere, until I have written permission from an image source. Cert images fetched from PSA may be stored but not displayed.
- **Estimates aren't offers.** Never label a computed value as a price someone will pay. The UI says "Estimated value" and always shows the range and confidence.

---

## 2. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Frontend | **Next.js 15 (App Router), TypeScript, Tailwind CSS** | Rendered on the server (SSR, with incremental static regeneration (ISR) where noted). Minimal client JS. |
| Charts | **SVG rendered on the server** (hand-rolled or `d3-shape`/`d3-scale` only) | No heavy client charting library on the card page. |
| API | **Python 3.12, FastAPI, SQLAlchemy 2.x, Alembic, Pydantic v2** | Package manager: `uv`. |
| Pipeline | Python, same repo, sharing the API's models | CLI entry points via `typer`. |
| Database | **PostgreSQL 16** | |
| Local dev | **Docker Compose** + `Makefile` (includes a local Postgres container for dev and tests) | |
| Production | **Docker Compose on my VPS**, behind my existing **Caddy**, connected to my existing **shared PostgreSQL** server (managed by my Ansible) | See §9.1. |
| Reference IaC | **Terraform** for AWS: complete and validated, **never applied** | See §9.2. |
| Images | **GitHub Container Registry (GHCR)**, tagged with the git SHA | |
| CI/CD | **GitHub Actions**: build and push images, then deploy over SSH to the VPS | See §9.4. |
| Tests | `pytest`, `hypothesis`, `testcontainers`; `vitest`; **Playwright** (mobile viewports); **Lighthouse CI**; **k6** | |
| Lint/format | `ruff`, `mypy --strict` (backend); `eslint`, `prettier`, `tsc --noEmit` (frontend) | |

---

## 3. Repository layout

```
slabscope/
├── README.md                  # Pitch-quality README (see §13)
├── SPEC.md                    # This file
├── GLOSSARY.md                # Domain vocabulary
├── AGENTS.md                  # Agent instructions
├── Makefile                   # dev, test, lint, seed, pipeline, loadtest, lighthouse
├── docker-compose.yml         # local dev: postgres, api, web
├── .github/workflows/
│   ├── ci.yml                 # lint + test + build on every PR
│   └── deploy.yml             # on main: build + push to GHCR, SSH deploy to VPS, smoke test
├── deploy/                    # production on my VPS (§9.1)
│   ├── compose.prod.yml       # api, web, scheduler, migrate; no Postgres container
│   ├── Caddyfile.snippet      # site block I paste into my existing Caddy config
│   ├── deploy.sh              # pull, migrate, up, health check, smoke test, roll back
│   ├── crontab                # supercronic schedule for the pipeline
│   ├── POSTGRES.md            # what my Ansible must provision on the shared server
│   └── .env.prod.example
├── content/                   # About page content I write (§8.6)
│   ├── about.md
│   ├── projects.yaml
│   └── results.json           # generated by make targets, read at build
├── docs/adr/                  # short architecture decision records (ADRs), 0001-*.md
├── docs/agents/               # config for the engineering skills
├── backend/
│   ├── pyproject.toml
│   ├── alembic/               # migrations
│   ├── slabscope/
│   │   ├── config.py          # pydantic-settings; all config from env
│   │   ├── db.py
│   │   ├── models.py          # SQLAlchemy models (§4)
│   │   ├── schemas.py         # Pydantic response models
│   │   ├── api/               # FastAPI routers (§6)
│   │   ├── valuation/         # model (§5), pure functions, no DB access inside core math
│   │   ├── ledger/            # double-entry, hash-chained journal (§16)
│   │   ├── pipeline/
│   │   │   ├── sources/       # one module per source, common interface (§7)
│   │   │   ├── normalize.py   # title parsing, grade normalization, dedupe
│   │   │   ├── jobs.py        # ingest, revalue, snapshot_pop
│   │   │   └── cli.py
│   │   └── observability.py   # JSON logging, request IDs, metrics helpers
│   └── tests/
├── web/
│   ├── package.json
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx                     # Player hub
│   │   ├── cards/[slug]/page.tsx        # Card research page (the centerpiece)
│   │   ├── submit/                      # Phase 7 concept: mobile submission flow
│   │   ├── lab/csr/cards/[slug]/        # client-rendered twin for crawl-check (§8.4), noindex
│   │   ├── lab/ledger/                  # ledger walkthroughs and chain status (§16), noindex
│   │   ├── ledger/checkpoints/          # public daily Checkpoints (§16)
│   │   ├── about/page.tsx               # About the work, me, and Crimson Cow Labs (§8.6)
│   │   ├── sitemap.ts
│   │   ├── robots.ts
│   │   └── llms.txt/route.ts
│   ├── components/
│   ├── lib/api.ts                       # typed client generated from OpenAPI
│   └── tests/                           # Playwright + vitest
├── infra/aws/                 # REFERENCE ONLY: never applied (§9.2)
│   ├── bootstrap/             # remote state bucket + lock table, GitHub OIDC role
│   ├── modules/               # network, database, service, pipeline, cdn, monitoring
│   └── envs/reference/        # wires the modules together; validates, never applied
├── loadtest/
│   └── auction_burst.js       # k6 script (§10)
└── data/
    ├── seed/                  # synthetic seed CSVs, clearly labeled
    └── imports/               # CSVs I add by hand (gitignored except README)
```

---

## 4. Data model (Postgres)

All money is stored as **integer cents (USD)**. All timestamps are `timestamptz` in UTC. Every table has `created_at` and `updated_at`.

**players**: `id`, `slug` (unique), `name`, `sport`, `team`, `bio_short`.

**cards**: the printed card, independent of grade.
`id`, `slug` (unique, e.g. `2023-prizm-victor-wembanyama-136-silver`), `player_id` FK, `year`, `manufacturer`, `set_name`, `card_number`, `parallel` (nullable), `serial_numbered_to` (nullable int), `is_rookie` bool, `image_url` (nullable), `image_source` (nullable).

**graded_items**: a card at a specific Grade.
`id`, `card_id` FK, `grader` enum (`PSA`,`BGS`,`SGC`,`CGC`), `grade` numeric(3,1), `designation` (nullable; e.g. `black_label`, `pristine`, `gold_label`, `perfect`), `grade_label` (e.g. "GEM MT 10"), unique `(card_id, grader, grade, designation)` with nulls not distinct (ADR 0001).

**grade_ladder** (config, seeded): each grader's Grades in order, lowest to highest, including designations. Used for anchoring (§5.2).

**cert_checks**: cache of PSA cert lookups (`cert_number` unique, `grader`, `response` jsonb, `matched_graded_item_id` nullable, `checked_at`), so the ~100 calls/day limit is never hit twice for the same cert.

**sales**: one completed sale.
`id`, `graded_item_id` FK, `source` (e.g. `csv:<filename>`, `synthetic`), `venue` (where it sold: `ebay`, `goldin`, `heritage`, `fanatics`, `psa_apr`, …; nullable for synthetic), `is_real` (generated: `source <> 'synthetic'`), `source_sale_id`, `price_cents`, `sold_at`, `sale_type` enum (`auction`,`fixed`,`best_offer`,`unknown`), `url` (nullable), `cert_number` (nullable), `raw` jsonb, `is_outlier` bool default false, `excluded_reason` (nullable).
Unique `(source, source_sale_id)` so re-ingesting never duplicates rows.

**population_snapshots**: `id`, `graded_item_id` FK, `population`, `population_higher`, `captured_at`, `source`.

**valuations**: append-only history.
`id`, `graded_item_id` FK, `computed_at`, `value_cents`, `low_cents`, `high_cents`, `confidence` enum (`high`,`medium`,`low`,`none`), `n_comps`, `method` enum (`direct`,`anchored`,`insufficient`), `data_kind` enum (`real`,`demo`), `model_version`, `inputs` jsonb (IDs of the sales used and their weights, so every value can be explained).

**pipeline_runs**: `id`, `job`, `source`, `started_at`, `finished_at`, `status`, `rows_in`, `rows_upserted`, `rows_rejected`, `error` (nullable), `meta` jsonb.

Ledger tables are in §16.

Indexes: `sales(graded_item_id, sold_at desc)`, `valuations(graded_item_id, computed_at desc)`, trigram index on `cards.slug` and a generated search column for search.

---

## 5. Valuation model (v1)

It lives in `backend/slabscope/valuation/` as **pure functions** over lists of sales, so it's fully unit-testable with no database. `model_version = "v1"`.

### 5.1 Direct method (enough comps)
For one graded item, at a reference time `t`:

0. **Data kind:** if the item has any real Sales, use only real Sales and set `data_kind = real`; otherwise use synthetic Sales and set `data_kind = demo` (ADR 0004).
1. **Window:** sales in the last 180 days. If there are fewer than 3, extend to 365 days.
2. **Outlier removal:** compute the median and the median absolute deviation (MAD) of `log(price)`. Flag sales where `|log(p) - median| > 3 × 1.4826 × MAD` as `is_outlier` (when MAD = 0, skip this step). Excluded sales are kept in the database with a reason.
3. **Weights:** time decay `w = 0.5 ^ (age_days / half_life)`, with `half_life = 30` days. Multiply by `0.9` for `best_offer` (the reported price is less reliable).
4. **Value:** the weighted median of the remaining prices.
5. **Range:** the weighted 20th and 80th percentiles. If `n < 5`, widen the range by 15% on each side.
6. **Confidence:**
   - `high`: n ≥ 8 within 90 days, and the (p80 − p20)/value spread is ≤ 0.25
   - `medium`: n ≥ 4, or spread ≤ 0.5
   - `low`: anything else with n ≥ 1
7. `method = direct` when n ≥ 3 after filtering.

### 5.2 Anchored method (few comps)
When the item has fewer than 3 usable sales:

1. Find the **Anchor** (ADR 0002):
   - First, walk the same grader's **Grade Ladder** to the nearest Grade of the same card with a `direct` valuation. When two neighbors are equally near, **prefer the lower one** (a BGS 9.5 anchors on BGS 9 before BGS 10).
   - Only if that fails, cross graders, and only through a pair that has a measured Grade Ratio or an entry in the default table. There's no numeric distance between graders. Default cross-grader pairings pair down (BGS 9.5 ↔ PSA 9, not PSA 10).
2. Estimate a **Grade Ratio** `r(target / anchor)` for that specific pair of Grades, from the median of that ratio across all cards in the dataset that have direct values at both. If fewer than 3 cards qualify, fall back to the default ratio table kept in config and documented in the README. The Grade Ratio scales the value to the target Grade; the lower-neighbor preference only picks the Anchor.
3. `value = anchor_value × r`. Range = the anchor's range × r, widened by 30%. `confidence = low`. `method = anchored`.
4. If no anchor exists, `method = insufficient`, `confidence = none`, and the value fields are null. The UI shows "Not enough sales to estimate".

### 5.3 Explainability
Each valuation stores in `inputs` the IDs of the sales it used, their weights, the IDs it excluded and why, and for anchored values, the anchor item, the Grade pair and the ratio (e.g. "anchored on BGS 9, lower neighbor preferred"). The card page has a **"How we got this number"** panel that shows this in plain English.

### 5.4 Tests (required)
- Unit tests for each step using fixed inputs.
- Property tests (`hypothesis`): `low ≤ value ≤ high`; value stays within [min, max] of the comps used; scaling every price by k scales the value by k; adding one extreme outlier changes the value by less than 5% when n ≥ 8.
- A backtest script, `make backtest`: for each sale in the last 60 days, value the item using only earlier sales, then report the median absolute percentage error and how often the actual price landed inside the range. Report **real-data results separately**; only those are published. Also report the **Method Mix**: the share of Graded Items valued Direct, Anchored and Insufficient, split by data kind. Print tables; `results.json` and the README include them.

---

## 6. API (FastAPI)

Base path `/api/v1`. JSON. OpenAPI at `/api/v1/openapi.json`. Every response carries an `X-Request-ID`. Responses send `Cache-Control` headers suited to the CDN (§9).

| Method | Path | Returns |
|---|---|---|
| GET | `/health` | `{status, db, last_pipeline_run}` (checks the database) |
| GET | `/players/{slug}` | Player + cards summary (latest value per graded item, 30-day change) |
| GET | `/cards?q=&player=&sort=&limit=&cursor=` | Search/list cards, with cursor pagination |
| GET | `/cards/{slug}` | Card detail, every graded item with its latest valuation and population |
| GET | `/items/{id}/sales?limit=&cursor=` | Recent sales, outliers flagged |
| GET | `/items/{id}/valuations?days=` | Valuation history for the chart |
| GET | `/items/{id}/valuations/latest/explain` | The explainability payload (§5.3) |
| POST | `/ledger/transactions` | Record a Transaction (requires an `Idempotency-Key` header; internal only) (§16) |
| GET | `/ledger/accounts/{id}` | Account with its Balance and Entries |
| GET | `/ledger/checkpoints` | Published Checkpoints |
| GET | `/ledger/verify` | Chain verification status (internal only) |
| POST | `/ledger/scenarios/{name}` | Run an illustrative scenario and return its Entries in plain English (used by `/submit` and `/lab/ledger`) |

Requirements:
- Pydantic response models; prices returned both as `*_cents` integers and as preformatted strings.
- No N+1 queries: card detail is at most 3 queries. Add a test that counts queries.
- Errors use one consistent envelope: `{error: {code, message, request_id}}`.
- Rate limiting is not required. CORS is limited to the web origin.

Generate the TypeScript client for `web/lib/api.ts` from the OpenAPI schema (`openapi-typescript`), with a `make gen-client` target.

---

## 7. Data pipeline

### 7.1 Source interface
```python
class SalesSource(Protocol):
    name: str
    def fetch(self, since: datetime, items: list[GradedItemRef]) -> Iterable[RawSale]: ...
```

Implement these sources:

1. **`synthetic`**: generates realistic sales for the seed card list: log-normal prices around a base value for each grade, a slow trend and noise, more sales for common cards and fewer for serial-numbered ones, plus a few injected outliers. Fixed random seed so the data is reproducible. **Everything it produces is labeled synthetic in the UI** with a small "Demo data" badge. This makes the whole project work with no API keys.
2. **`csv`**: imports **real** sales I collect by hand (from public sold results viewed in a browser: eBay sold listings, PSA auction prices, Goldin, Heritage, Fanatics) from CSV files in `data/imports/` with columns: `card_slug, grader, grade, designation, price_usd, sold_at, sale_type, venue, url, cert_number, source_sale_id`. Bad rows are rejected with reasons and logged in `pipeline_runs`. I'll start with ~10 headline Graded Items with 8+ comps each and add more over time.
3. **`psa`** (a real API, not a price feed): PSA's Public API (OAuth2 password grant with my PSA login; token in `PSA_API_TOKEN`). Endpoints: `cert/GetByCertNumber` (with population), `cert/GetImagesByCertNumber`, `pop/GetPSASpecPopulation/{specID}`. It has **no sale prices**. Uses:
   - **Cert verification:** every CSV row with a PSA cert number is checked: the cert's card and grade must match the row, or the row is rejected with a reason.
   - **Population** snapshots.
   - Rate limit reportedly ~100 calls/day: cache every lookup in `cert_checks`, never look up the same cert twice, and back off on 429. **Check PSA's current docs before writing this.**
4. **`gemrate`** (optional, only if I get a key): GemRate's cert and population API across PSA, BGS, SGC and CGC (`GEMRATE_API_KEY`).

There is **no eBay source** (ADR 0003).

### 7.2 Normalization
- Parse listing titles to graded items with a rules-based parser (year, set, number, parallel, grader, grade), covered by a table-driven test of 40+ real-world-style title strings including tricky ones ("PSA 10 GEM MINT", "BGS 9.5", "SGC 10 PRISTINE", "/99", "RC").
- Items that don't match go to a `unmatched` log with the reason, never silently dropped.
- Grade normalization includes Designations ("BGS 10 BLACK LABEL", "SGC 10 GOLD LABEL", "CGC PERFECT 10" are distinct from their Pristine counterparts).
- Dedupe by `(source, source_sale_id)`, and across venues by `(cert_number, sold_at::date, price_cents)` when there's a cert number: the same slab recorded from two venues on the same day is one Sale.

### 7.3 Jobs (CLI: `python -m slabscope.pipeline.cli <job>`)
- `seed`: loads players and cards from `data/seed/cards.csv`, then runs the synthetic source.
- `ingest --source <name> [--since]`: idempotent upsert; records a `pipeline_runs` row.
- `revalue [--item <id>]`: recomputes valuations for items with new sales since the last run (or all items with `--all`).
- `snapshot-pop`: population snapshots from the PSA source.
- `run-all`: ingest every configured source, then revalue. This is what the scheduler runs.

Every job is **safe to re-run**, logs in structured JSON, and returns a non-zero exit code on failure. When it runs in AWS, failure triggers an alarm (§9).

### 7.4 Seed card list
Create `data/seed/cards.csv` with ~40 cards of **Victor Wembanyama** (2023-24 Prizm and similar). Include base rookies, popular parallels, a few serial-numbered cards, and a few low-population cards, so the confidence levels and the anchored method all show up in the demo. Each card gets PSA 10, PSA 9, and BGS 9.5 where they're plausible.

---

## 8. Frontend (Next.js)

### 8.1 Pages
1. **`/` Player hub**: player header, a short bio, a grid of cards sorted by estimated value, and filters (grader, grade, parallel) built with plain links and query params that work without JS. ISR, `revalidate = 300`.
2. **`/cards/[slug]` Card research page (the centerpiece)**, laid out top to bottom for a phone:
   - Card image or placeholder slab SVG, title, set and number, and badges (RC, /99).
   - **Grade switcher**: a segmented control of the available grades. It's a link to `?grade=psa-10`, so it works without JS, and the selected grade is part of the canonical URL.
   - **Estimated value block**: the value, the range shown as a bar, a confidence chip (High/Medium/Low/Not enough data), the number of comps, and the last updated time.
   - **Price history chart**: an SVG rendered on the server with sales as dots, the valuation line, and the range band. Switches between 90 days, 1 year and all, as links. Accessible: `<title>`, `<desc>` and a hidden data table alternative.
   - **Recent sales list**: date, price, type and source, with outliers struck through and marked "excluded" with the reason on tap.
   - **Population**: the count at this grade and the count higher.
   - **"How we got this number"**: an expandable `<details>` panel showing the explainability payload in plain English.
   - **Other grades** table: each grade's value and confidence, linked.
   - ISR, `revalidate = 300`, with an on-demand revalidation webhook that the pipeline calls after `revalue`.
3. **`/submit` (Phase 7 concept)**: see §8.5.
4. **`/lab/csr/cards/[slug]`**: the client-rendered twin of the card page (§8.4). `noindex`, left out of the sitemap.
5. **`/lab/ledger`** and **`/ledger/checkpoints`**: see §16.
6. **`/about`**: see §8.6. Linked from the header ("About") and from every footer ("Built by [OWNER_NAME] · Crimson Cow Labs").
7. **Not-found and error pages** that are useful on mobile and include search.

### 8.2 Mobile-first requirements
- Design at **360×740** first, then scale up to tablet and desktop. Test at 320px wide with no horizontal scroll.
- Tap targets ≥ 44×44 px. Body text ≥ 16px. Sufficient contrast (WCAG AA).
- Use system fonts or a single self-hosted variable font with `font-display: swap`.
- The key information (value, range, confidence) appears **above the fold on a 360×740 screen.**
- Respect `prefers-reduced-motion` and `prefers-color-scheme` (support dark mode).
- Every interactive element works with JS disabled. JS only adds enhancements.

### 8.3 Performance budgets (enforced in CI by Lighthouse CI)
- Lighthouse mobile: **Performance ≥ 95, Accessibility = 100, Best Practices ≥ 95, SEO = 100**
- LCP < 2.0 s, CLS < 0.05, INP < 200 ms (throttled mobile in Lighthouse)
- Client JS on the card page ≤ **80 KB gzipped**
- Images: `next/image`, explicit sizes, AVIF/WebP, lazy loading below the fold

### 8.4 Visibility to search engines and AI assistants
- Full content is in the server-rendered HTML. Add a test that fetches each page **with JS disabled** and asserts the value, range and recent sales are present.
- Per-page `<title>`, meta description, canonical URL, Open Graph and Twitter tags, and a generated OG image (value + grade).
- **JSON-LD:** `Product` (name, brand = manufacturer, image, identifiers) and `BreadcrumbList`. **Don't** mark estimated values as `Offer`s. Put the estimate in a visible, plain-language summary sentence at the top of the page, for example: *"A PSA 10 2023 Prizm Victor Wembanyama #136 Silver is estimated at $X (range $Y–$Z, medium confidence) based on N comps in the last 180 days."*
- `sitemap.xml` (every card and grade URL with `lastmod`, plus `/about`), `robots.txt`, and **`/llms.txt`** describing the site, the data sources, the valuation method and the main URLs.
- A script, `make crawl-check URL=...`, that fetches each page **five ways**: no JS (plain HTTP), and with the Googlebot, GPTBot, ClaudeBot and PerplexityBot user agents. For each fetch it reports time to first byte, whether the plain-language value summary is present, whether JSON-LD is present, and the visible word count. It writes a table to `results.json`.
  - The **public comparison** is against the neutral client-rendered twin at `/lab/csr/cards/[slug]`: same data and components, fetched in the browser after load. Lighthouse runs on both. The headline: **the same HTML for every reader, on the first byte**, with no user-agent sniffing and no separate rendering path for bots.
  - Any comparison against a specific company's site stays out of the repo; I'll run it privately.

### 8.5 Concept: mobile seller submission flow (Phase 6)
A **frontend-only prototype** (no real submissions) of a "send your cards to be vaulted and sold" flow, optimized for completion on a phone:
1. Add cards by cert number (looked up from our data or the PSA source) or by search
2. Review the list, with an estimated value for each card
3. Choose an option (sell at auction / list at fixed price / vault only / take a Cash Advance against auction proceeds), with the fee math computed by the ledger's scenarios (§16) using illustrative rates
4. Shipping details, then a confirmation screen that shows **"What happens to your money"** in plain English, generated from the scenario's actual Journal Entries

Requirements: one task per screen, a progress indicator, state saved to `localStorage` so a closed tab resumes where it was, numeric keyboard for cert input (`inputmode="numeric"`), and an **analytics event for every step** (`step_viewed`, `step_completed`, `step_abandoned`) sent to a stub endpoint that logs to the API. Add a `/submit/funnel` dev page that shows step-by-step drop-off from those events. The page states clearly that it's a concept and nothing is submitted.

### 8.6 About page (`/about`)
A mobile-first, server-rendered page that works as a case study of this project and an introduction to me. Same performance and accessibility budgets as §8.3.

**Content rules:** all personal text comes from files I write: `content/about.md` (front matter + Markdown) and `content/projects.yaml`. Create both with clearly marked `TODO` placeholders. **Never invent facts about me, my experience or my projects.** If a field is empty, hide that part of the page instead of showing filler.

**Sections, top to bottom:**
1. **The project**: two or three short paragraphs on what SlabScope is and why I built it. Then four cards mapping the work to roles, in this order: *Ledger* (append-only double-entry journal, idempotency, hash chain and Checkpoints, links to `/lab/ledger`), *Data engineering* (real sources, cert verification, normalization, idempotent pipeline, valuation backtest), *Full stack* (the mobile pages, API, submission flow, crawlability), *Infrastructure* (containers, Caddy, shared Postgres with least-privilege roles, CI/CD with rollback, monitoring, and the AWS reference Terraform).
2. **How it's built**: the architecture diagram, **pre-rendered to SVG at build time** with `@mermaid-js/mermaid-cli` (no Mermaid JS shipped to the browser); a short stack list; and one line linking to `SPEC.md` and the ADRs in `docs/adr/`. ADRs 0001–0005 already exist; add the rest as each decision is made during the build: Next.js SSR/ISR, server-rendered SVG charts, the valuation approach, VPS + Caddy over managed cloud, shared Postgres with split roles, AWS Terraform as reference.
3. **Results**: real numbers read at build time from `content/results.json`: Lighthouse mobile scores, real-data backtest error, range coverage and Method Mix, the crawl-check table, ledger property-test counts and the latest chain verification, and load test p95 and error rate. `make lighthouse`, `make backtest` and `make loadtest` each write their part of that file. Anything not yet measured shows "Not measured yet", never a made-up number.
4. **About me**: name, optional self-hosted photo, short bio, the roles I'm interested in (ledger and payments, full stack, data engineering, infrastructure), and links: email (`mailto:`), GitHub, LinkedIn, and my site.
5. **More from Crimson Cow Labs**: a card for each project in `content/projects.yaml` (`title`, `summary`, `tags`, `url`, optional `repo`, optional `image`), plus a prominent link to my Crimson Cow Labs site (`CRIMSONCOWLABS_URL`).

**Optional target sentence:** if `PITCH_TARGET` is set (e.g. `Alt`), the page includes one factual sentence in the project section: *"I built this as a concept to show the kind of work I'd like to do at {PITCH_TARGET}."* Text only, no logos or brand styling. When it isn't set, the sentence is omitted, so the page works for any company.

**Search and AI visibility:** a `ProfilePage` with `Person` JSON-LD (`name`, `url`, `jobTitle` if given, `sameAs` = Crimson Cow Labs, GitHub, LinkedIn). Its own title, description and OG image. Included in `sitemap.xml` and summarized in `llms.txt`.

**Tests:** Playwright checks the page at 360px with no horizontal scroll, all links valid, and empty `TODO` fields hidden; a unit test validates `projects.yaml` against a schema.

---

## 9. Deployment and infrastructure

### 9.1 Production: my VPS (the real deployment)
**Already on the VPS; don't install or reconfigure:** Docker with the Compose plugin, Caddy (reverse proxy with automatic HTTPS), and a shared PostgreSQL server managed by my Ansible. Claude Code produces the files below; I review them, and nothing is run on the server without my go-ahead.

- **`deploy/compose.prod.yml`**: services `api`, `web`, `scheduler`, and `migrate` (a one-off service under a Compose profile). Images come from GHCR, pinned by `IMAGE_TAG` (the git SHA). **No Postgres container in production.** Every service has `restart: unless-stopped`, a healthcheck, memory limits (api 384M, web 384M, scheduler 256M), log rotation (`json-file`, 10 MB × 3), a non-root user, and a read-only root filesystem where practical.
- **Networking:** by default, services join an existing external Docker network (name from `CADDY_NETWORK`, default `caddy`) so Caddy reaches them by service name, and **no ports are published** on the public interface. If my Caddy runs on the host instead of in Docker, publish ports on `127.0.0.1` only. Ask me which setup I have.
- **`deploy/Caddyfile.snippet`**: one site block for the domain: `/api/*` → `api:8000`, everything else → `web:3000`; `encode zstd gzip`; security headers (HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and a Content-Security-Policy that fits the app); JSON access logs; and a block on public access to `/api/v1/internal/*`, `/api/v1/metrics`, `POST /api/v1/ledger/transactions` and `/api/v1/ledger/verify`. I paste it into my own Caddy config. Don't edit Caddy on the server.
- **Scheduler:** the `scheduler` service runs `run-all` every 6 hours with **supercronic** (`deploy/crontab`), then calls the web revalidation webhook over the internal Docker network. If `HEARTBEAT_URL` is set, it pings it on success and `HEARTBEAT_URL/fail` on failure (works with Healthchecks.io or a self-hosted equivalent).
- **Shared Postgres:** Claude Code **does not create databases, roles or extensions** on that server. Write `deploy/POSTGRES.md` listing exactly what my Ansible needs to provision, with an example vars snippet in the style of the `community.postgresql` modules that I'll adapt:
  - database `slabscope`, with the `pg_trgm` extension
  - role `slabscope_owner`: owns the schema; used **only** by the `migrate` service
  - role `slabscope_app`: `CONNECT`, `USAGE` on the schema, `SELECT/INSERT/UPDATE/DELETE` on tables, `USAGE` on sequences, and default privileges so new tables get the same grants, **except the ledger's journal tables, where it gets only `SELECT` and `INSERT`** (§16). The migration that creates those tables revokes the rest explicitly.
  - a `pg_hba` entry for the VPS's Docker network, and the expected `sslmode`
  - Because the server is shared, the app is a polite neighbor: a small connection pool (`pool_size=5`, `max_overflow=2`), `statement_timeout=5s` set per connection, and `application_name` set to `slabscope-api` or `slabscope-pipeline` so it's easy to spot in `pg_stat_activity`.
- **`deploy/deploy.sh`** (safe to re-run): log in to GHCR, pull images for `IMAGE_TAG`, run `migrate` with the owner role's URL, `up -d`, wait for healthchecks, run the smoke test, and on failure **roll back** to the tag in `.last_good_tag`. On success, write the new tag there.
- **Secrets:** production config lives only on the VPS in an env file (path from `ENV_FILE`, default `/opt/slabscope/.env.prod`, `chmod 600`). The repo has `deploy/.env.prod.example` only.
- **Backups:** handled by my existing Postgres and Ansible setup. Mention this in the README; don't add backup jobs.

### 9.2 AWS reference infrastructure (Terraform, never applied)
Keep `infra/aws/` as complete, production-shaped Terraform that shows how this same system would run on AWS. It must pass `terraform fmt -check`, `terraform validate` (with `-backend=false`), and `tflint`, but **nothing in this repo ever runs `apply`**. Include a README in `infra/aws/` with a table mapping the VPS setup to its AWS equivalent (Caddy → ALB + CloudFront, supercronic → EventBridge Scheduler, shared Postgres → RDS, heartbeat → CloudWatch alarms) and a rough monthly cost estimate (≈ $45–70/month).

Resources, in `us-west-2`:
- **bootstrap/**: an S3 bucket for Terraform state (versioned, encrypted), a DynamoDB lock table, and a GitHub OIDC provider plus a deploy role scoped to this repo's `main` branch.
- **network**: a VPC with 2 public and 2 private subnets. **No NAT gateway** (to save cost): containers run in public subnets with security groups that only allow traffic from the load balancer; the database sits in private subnets.
- **database**: RDS Postgres 16, `db.t4g.micro`, 20 GB gp3, encrypted, 7-day backups, no public access. Credentials kept in Secrets Manager.
- **service**: ECR repositories for `api` and `web`. One ECS Fargate cluster. Two services (`api`, `web`), each 0.25 vCPU / 0.5 GB, with 1 task by default and target-tracking autoscaling up to 4. One ALB with path routing (`/api/*` → api, everything else → web). Health checks on `/api/v1/health` and `/`.
- **cdn**: CloudFront in front of the ALB. Cache card and player pages per the `Cache-Control` headers (s-maxage 300, stale-while-revalidate 3600); never cache `/api/v1/health`, `/api/v1/ledger/*` or `/submit/*` analytics. HTTPS with an ACM certificate. Custom domain is optional (variable).
- **pipeline**: an EventBridge Scheduler rule running `run-all` **every 6 hours** as a one-off ECS task using the api image. Then it calls the web revalidation webhook.
- **monitoring**: CloudWatch log groups (30-day retention), JSON logs. Alarms, sent to an SNS topic with email subscription (variable): ALB 5xx rate > 2% for 5 minutes, api p95 latency > 500 ms, failed pipeline task, RDS CPU > 80%, and **no successful pipeline run in 13 hours**. Plus one CloudWatch dashboard.

Requirements for the reference code: modules have typed variables and outputs; every resource is tagged `project=slabscope`; secrets come only from Secrets Manager or SSM Parameter Store; no `make` target or workflow runs `apply` or `destroy`.

### 9.3 Monitoring on the VPS
- `/api/v1/health` (public) and `/api/v1/metrics` (Prometheus format: request count and latency histogram by route, last successful pipeline run timestamp, rows ingested), with metrics blocked from public access in Caddy.
- The pipeline heartbeat (§9.1) is the alert for a missed or failed run.
- JSON logs to stdout with Docker log rotation; Caddy's JSON access logs.
- The README suggests an external uptime check on `/api/v1/health` (e.g. Uptime Kuma or Healthchecks.io).

### 9.4 CI/CD
- **`ci.yml`** (every PR): backend lint + type check + tests (Postgres as a service container); frontend lint + type check + unit tests + build; Playwright on mobile viewports (iPhone SE, Pixel 7) against Docker Compose; Lighthouse CI with the budgets in §8.3; `hadolint` on Dockerfiles; `docker compose -f deploy/compose.prod.yml config` to validate the production file; `terraform fmt -check`, `validate -backend=false` and `tflint` on `infra/aws/`; and a container vulnerability scan (`trivy`) that fails on critical issues.
- **`deploy.yml`** (push to `main`, using a GitHub `production` environment): build images for the VPS's CPU architecture (ask me; default `linux/amd64`), push them to GHCR tagged with the git SHA, SSH to the VPS as a dedicated non-root deploy user (key and host fingerprint from GitHub secrets, host key verified, never `StrictHostKeyChecking=no`), and run `deploy.sh` with that `IMAGE_TAG`. Then smoke-test the public URL from the runner: health endpoint, and one card page fetched without JS that must contain the value summary.

---

## 10. Load test (k6)

`loadtest/auction_burst.js` simulates the traffic spike when a big auction ends:
- Ramp from 10 to **200 virtual users** over 60 seconds, hold for 3 minutes, then ramp down. Make the peak configurable (`PEAK_VUS`), since the right number depends on my VPS size.
- 70% card page requests (spread across the seed cards, weighted toward the 5 most valuable), 20% API card detail requests, 10% player hub.
- **Targets:** p95 < 400 ms through Caddy, error rate < 0.5%, no 5xx. Card pages should be served from the Next.js ISR cache, so the load test should barely touch the shared Postgres server; check that by comparing `pg_stat_activity` for `slabscope-*` connections before and during the test.
- `make loadtest TARGET=<url>` runs it, records `docker stats` for the app containers during the run, writes a summary to `loadtest/results/`, and updates `content/results.json`.
- Ask me before running it against the public site, because the VPS and Postgres server are shared with my other projects.

---

## 11. Observability and quality

- Structured JSON logs everywhere, carrying `request_id`, `route`, `status`, `duration_ms`; pipeline logs carry `run_id`.
- API metrics: request count and latency by route, exposed on the Prometheus endpoint in §9.3.
- Test coverage: ≥ 85% on `valuation/`, `ledger/` and `pipeline/normalize.py`; overall backend ≥ 75%.
- Pre-commit hooks: ruff, prettier, terraform fmt, and a secret scanner (`gitleaks`).

---

## 12. Build phases and acceptance criteria

Build in order. At the end of each phase: all checks pass, update the README, commit with a clear message, then **stop for my review.**

**Phase 1: Foundation and local stack**
- Repo layout, Docker Compose (Postgres + api + web), Makefile, pre-commit, CI skeleton.
- Models + first Alembic migration (including `designation` and `grade_ladder`), `/health` endpoint, Next.js app shell with the footer disclaimer.
- ✅ `make dev` brings everything up; `make test` and `make lint` pass; CI is green.

**Phase 2: Data and pipeline**
- Seed card list, synthetic source, CSV source (real hand-collected Sales), PSA source with cert verification and the `cert_checks` cache, normalization with title-parser tests (including Designations), cross-venue dedupe by cert, `pipeline_runs` tracking, CLI jobs.
- ✅ `make seed` loads ~40 cards with realistic sales; re-running `ingest` creates zero duplicates; bad CSV rows and cert mismatches are rejected with reasons; a cert is never looked up twice.

**Phase 3: Valuation**
- Direct and anchored methods (Grade Ladder, lower-neighbor preference, Grade-pair ratios), real/demo separation, explainability payload, `revalue` job, property tests, backtest with Method Mix.
- ✅ Every seed graded item has a valuation or an `insufficient` status; no valuation mixes real and synthetic Sales; all property tests pass; `make backtest` prints real-data error, coverage and Method Mix tables.

**Phase 4: API and the card research page**
- All valuation endpoints in §6, generated TS client, the player hub and card research page in §8.1–8.4, the client-rendered twin at `/lab/csr/`, a crawlability test with JS disabled, Playwright mobile tests.
- ✅ Lighthouse budgets in §8.3 pass locally; pages work with JS disabled; no horizontal scroll at 320px; `make crawl-check` shows the full value summary in raw HTML for all five fetch modes and records the comparison against the twin.

**Phase 5: Ledger**
- Everything in §16: journal schema and grants, append-only trigger, hash chain, idempotent recording, Reversals, Balances, the five scenarios, `ledger verify`, Checkpoints, the ledger endpoints in §6, and `/lab/ledger` + `/ledger/checkpoints`.
- ✅ Property tests pass (every Transaction sums to zero; replayed Balances equal computed Balances; the same Idempotency Key records once); `UPDATE`/`DELETE` on journal tables fails as the app role and outside migrations as the owner; `ledger verify` detects a deliberately altered Entry and names it; every scenario renders in plain English.

**Phase 6: VPS deployment, monitoring and load test**
- Production Dockerfiles, `compose.prod.yml`, Caddy snippet, `POSTGRES.md`, `deploy.sh` with rollback, scheduler (including the daily Checkpoint), metrics endpoint, heartbeat, deploy workflow, k6 script.
- Before deploying, stop and give me: the `POSTGRES.md` checklist for my Ansible, the Caddy snippet, and the list of GitHub secrets to add.
- ✅ (After I've provisioned the database and approved the deploy) the site is live on my domain over HTTPS; the scheduler runs and pages update; a deliberately broken deploy rolls back automatically; the smoke test passes; the load test meets the targets in §10.

**Phase 7: About page, concept submission flow and polish**
- The `/about` page (§8.6) with `content/` placeholders; the `/submit` flow backed by the ledger scenarios, with step analytics and the funnel page; GemRate source (if I have a key); dark mode polish; OG images.
- ✅ The About page renders with my real content and hides empty fields; results show real numbers or "Not measured yet"; the submit flow completes on an iPhone SE viewport in Playwright and shows "What happens to your money"; resuming after reload works; the funnel page shows drop-off from test events.

**Phase 8: AWS reference Terraform**
- Everything in §9.2, plus the `infra/aws/` README with the VPS-to-AWS mapping table and cost estimate.
- ✅ `fmt`, `validate` and `tflint` pass in CI; no workflow or make target can apply it.

**Phase 9: Pitch materials**
- Final README (§13). Help me plan a 2-minute demo video script.

---

## 13. README (pitch quality)

The README is part of the pitch. It leads with correctness in money and data. Structure:
1. **One-paragraph summary** of what this is and why I built it, with a link to the live demo
2. **Screenshots**: phone-sized card page, light and dark, the "How we got this number" panel, and the "What happens to your money" screen
3. **The ledger**: double-entry, append-only (enforced in the database), idempotent, hash-chained with published Checkpoints; the five scenarios including the Cash Advance Shortfall; property-test results
4. **The valuation model** in plain English, with the real-data backtest results and Method Mix
5. **Architecture diagram** (Mermaid): sources → pipeline → shared Postgres → API → Next.js → Caddy, with the scheduler, heartbeat and ledger
6. **Performance and crawlability**: Lighthouse scores and the `crawl-check` table against the client-rendered twin ("same HTML for every reader, on the first byte")
7. **Load test results**, including container resource use during the test
8. **Infrastructure**: the VPS deployment (Caddy, least-privilege Postgres roles, rollback), and the AWS reference Terraform with its mapping table and cost estimate
9. **What I'd do next with real data** at a company like Alt (better Grade Ratios, image-based condition signals, auction-end forecasting, listing-to-sale conversion, reconciling the ledger against payment-processor reports)
10. **About me**: two lines and links to the `/about` page and Crimson Cow Labs
11. **Data sources and disclaimers**: real vs. Demo Data, why there's no eBay integration (ADR 0003), and not affiliated with any marketplace
12. **Running it locally** in three commands

---

## 14. Configuration (env vars)

Document local values in `.env.example` and production values in `deploy/.env.prod.example`; never commit real values.

```
# App
DATABASE_URL=postgresql+psycopg://slabscope:slabscope@localhost:5432/slabscope   # prod: slabscope_app role
MIGRATE_DATABASE_URL=                                                            # prod only: slabscope_owner role
DB_SSLMODE=prefer                                                                # prod: match my server (e.g. require)
WEB_ORIGIN=http://localhost:3000
API_BASE_URL=http://localhost:8000/api/v1
REVALIDATE_SECRET=change-me
LOG_LEVEL=INFO

# Data sources (optional)
PSA_API_TOKEN=                      # from PSA's OAuth2 password grant with my PSA login
GEMRATE_API_KEY=                    # only if GemRate grants a key

# Ledger (illustrative rates, not any marketplace's real fees; basis points)
LEDGER_BUYERS_PREMIUM_BPS=2000
LEDGER_SELLER_BONUS_BPS=500
LEDGER_FIXED_PRICE_FEE_BPS=1000
LEDGER_CASH_ADVANCE_BPS=6000        # share of Estimated Value
LEDGER_VAULT_OUTTAKE_FEE_BPS=200

# About page and footer
OWNER_NAME="Your Name"
CRIMSONCOWLABS_URL=https://...      # my site
PITCH_TARGET=                       # optional, e.g. "Alt" (see §8.6)

# Deployment (prod only)
IMAGE_TAG=
CADDY_NETWORK=caddy
ENV_FILE=/opt/slabscope/.env.prod
HEARTBEAT_URL=
```

GitHub secrets for `deploy.yml`: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `GHCR_READ_TOKEN` (if the images are private), `PUBLIC_URL`.

---

## 15. Open decisions (ask me when you reach them)

1. Whether my PSA API token works, and whether GemRate granted a key (Phase 2/7).
2. The domain or subdomain for the site (e.g. a subdomain of my Crimson Cow Labs domain), and my Crimson Cow Labs URL (Phase 6).
3. Whether my Caddy runs in Docker (shared network name?) or on the host (Phase 6).
4. My VPS's CPU architecture (amd64 or arm64), the deploy user, and the app directory path (Phase 6).
5. My shared Postgres server's host, port, SSL mode, and whether it's reached over a private network (Phase 6).
6. Final product name, if not SlabScope (any time before Phase 9).

---

## 16. Ledger

It lives in `backend/slabscope/ledger/`, in the same database, in its own `ledger` schema. All amounts are integer cents. Use the terms in `GLOSSARY.md` (Journal, Transaction, Entry, Account, Balance, Reversal, Idempotency Key, Checkpoint).

### 16.1 Tables
- **ledger.accounts**: `id`, `code` (unique, e.g. `seller:<id>:payable`, `platform:fee_revenue`, `platform:advance_receivable`, `buyer:<id>:receivable`, `clearing:cash`), `kind` enum (`asset`, `liability`, `revenue`, `expense`, `equity`), `name`.
- **ledger.transactions**: `id`, `seq` (bigint, unique, gap-free), `idempotency_key` (unique), `kind` (e.g. `auction_settlement`, `cash_advance`, `reversal`), `reverses_id` (nullable FK), `occurred_at`, `memo`, `meta` jsonb, `prev_hash`, `hash`.
- **ledger.entries**: `id`, `transaction_id` FK, `account_id` FK, `amount_cents` (signed: debit positive, credit negative), `memo`.
- **ledger.checkpoints**: `id`, `seq`, `hash`, `entry_count`, `created_at`.

### 16.2 Invariants (ADR 0005)
- **Balanced:** a Transaction's Entries sum to zero. Enforced in code and by a deferred constraint trigger in Postgres.
- **Append-only:** the app role gets only `SELECT` and `INSERT` on `ledger.*`. A trigger rejects `UPDATE` and `DELETE` from any role unless a migration explicitly sets a session flag. Corrections are Reversals: a new Transaction that negates every Entry of the original and references it in `reverses_id`. A Transaction can be reversed once.
- **Idempotent:** recording with an Idempotency Key that already exists returns the original Transaction if the payload matches, and fails with a conflict if it doesn't.
- **Hash-chained:** `hash = sha256(prev_hash || canonical_json(transaction + entries))`. A single-writer lock (a Postgres advisory lock) serializes appends, so `seq` and the chain stay linear. That's the stated scaling limit.
- **Balances** are computed from Entries (a view, or a cache that can be rebuilt and is checked against the view in tests), never stored as editable values.

### 16.3 Scenarios (illustrative rates from §14)
1. **Auction sale:** Hammer Price, Buyer's Premium paid by the buyer, Seller Bonus paid to the seller, payout to the seller.
2. **Cash Advance:** a share of the item's Estimated Value paid upfront, recovered from auction proceeds at settlement. Includes the **Shortfall** case, where proceeds fall below the advance and the seller owes the difference.
3. **Fixed-price sale** with a seller fee.
4. **Unpaid buyer:** the auction settlement is reversed and the item is relisted.
5. **Vault outtake fee.**

Each scenario has a plain-English renderer that turns its Entries into sentences ("You receive $X. $Y repays your cash advance."). `/submit` and `/lab/ledger` both use it.

### 16.4 Verification and Checkpoints
- `python -m slabscope.ledger.cli verify` recomputes the chain from the beginning and reports the first Transaction whose hash doesn't match. Exit code is non-zero on failure.
- The scheduler writes a Checkpoint daily. `/ledger/checkpoints` lists them publicly, so an outsider who saved one can later detect rewritten history.
- Anchoring Checkpoints on a public chain (e.g. OpenTimestamps) is out of scope unless I ask for it.

### 16.5 Tests (required)
- Property tests (`hypothesis`): every generated Transaction sums to zero; replaying the Journal from scratch gives the same Balances; recording twice with one Idempotency Key records once; a Reversal brings every affected Balance back to its prior value.
- Database tests (`testcontainers`): `UPDATE`/`DELETE` fail as the app role and as the owner outside migrations; concurrent appends keep `seq` gap-free and the chain valid.
- Tamper test: alter one Entry directly in the database (with the migration flag set), and `verify` names that Transaction.
- Scenario tests: each scenario's Entries and its plain-English rendering, including the Shortfall.
