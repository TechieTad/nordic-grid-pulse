# Nordic Grid Pulse

Hourly-ingested Finnish electricity data — from [Fingrid's Open Data API](https://data.fingrid.fi/en/) into PostgreSQL, onto a live Next.js dashboard, with the pipeline's own health exposed as a first-class page.

**Live:** https://nordic-grid-pulse.vercel.app
**Pipeline status:** https://nordic-grid-pulse.vercel.app/status
**Architecture:** [`docs/architecture.md`](docs/architecture.md)
**Schema:** [`docs/schema.sql`](docs/schema.sql)

---

## What this is

A full-stack data-engineering project, built end to end by one person: API ingestion → validation and join → PostgreSQL upsert → server-rendered dashboard → public deployment, with automated scheduling and self-reporting health.

The part worth looking at is not the charts. It's that the pipeline records what every run did, the status page reports the truth even when the truth is bad, and the write key never leaves the server.

## Architecture

```
Fingrid Open Data API                    GitHub Actions (cron, hourly)
datasets 124 / 74 / 75 / 248                     │
        │                                        ▼
        └──────────────► pipeline/fetch_fingrid.py
                         ├─ paginated fetch (1000 rows/page, ~2.5 s between calls)
                         ├─ pipeline/transform.py — validate, inner-join, derive
                         └─ web/src/data/energy.json (runtime handoff, gitignored)
                                        │
                                        ▼
                         pipeline/load_supabase.py
                         ├─ upsert into energy_records (on_conflict: timestamp)
                         └─ insert one receipt into pipeline_runs
                                        │
                                        ▼
                         Supabase (PostgreSQL)
                         energy_records · pipeline_runs
                         RLS enabled, public read-only
                                        │ publishable key
                                        ▼
                         Next.js App Router (web/) ──► Vercel
                         /       dashboard
                         /status health & data quality
```

Full detail, including the transform rules and the security model, is in [`docs/architecture.md`](docs/architecture.md).

## Data

Four 15-minute series, inner-joined on timestamp. A timestamp is kept only if **all four** datasets published it.

| Column | Fingrid dataset | Unit | Notes |
|---|---|---|---|
| `consumption_mw` | 124 | MW | Electricity consumption in Finland |
| `production_mw` | 74 | MW | Electricity production in Finland |
| `wind_mw` | 75 | MW | Wind power production |
| `solar_mw` | 248 | MW | **Forecast**, not a measurement |

`solar_mw` is Fingrid's solar *forecast* (dataset 248, 72-hour horizon, updated every 15 minutes). It shares an axis with three measurements and is not distinguished in the UI beyond this note — a known limitation, not an oversight in the data model. Fingrid reports these series in MWh/h over a 15-minute interval, which is numerically average power in MW; no conversion is applied.

Each run re-fetches a 24-hour window and upserts on `timestamp`, so overlapping runs are idempotent. Any gap shorter than 24 hours heals itself on the next successful run; the inner join typically drops 1–6 of the day's 96 slots.

## Stack

- **Ingestion** — Python 3.12, `requests`, `pandas`, `python-dotenv`
- **Database** — Supabase (PostgreSQL), row-level security, publishable/secret key split
- **Web** — Next.js App Router, React Server Components, TypeScript, Tailwind, Recharts
- **Automation** — GitHub Actions, cron `:15` and `:45` hourly (UTC)
- **Hosting** — Vercel (root directory `web/`)

## Data quality and health signalling

`/status` computes health from the age of the newest reading, and separately reports the outcome of the last pipeline run.

| State | Threshold | Meaning |
|---|---|---|
| **Healthy** | ≤ 90 min | Newest reading is current enough to trust |
| **Delayed** | ≤ 240 min | A run is late or was skipped |
| **Stale** | > 240 min | Ingestion has probably stopped |

Why 90 rather than 15: Fingrid publishes 15-minute series roughly 26 minutes behind real time, and GitHub's scheduler delivers cron runs with variable latency. 90 minutes is one run plus publication lag plus slack; a real failure still surfaces inside four hours.

The "Last pipeline run" card reads `pipeline_runs` directly: status (`success` / `partial` / `error`), fetched, written and dropped counts, and duration. `partial` means the run succeeded but some rows were dropped by the four-way join.

## Known limitations

Documented deliberately — a limitation with a monitoring path is engineering, a silent one is a bug.

- **GitHub's scheduler is best-effort.** Cron runs can be delayed, coalesced or skipped under load. The two slots an hour and the 24-hour self-healing window are the mitigation; `/status` is the authoritative signal, not the schedule. Scheduled workflows also only run on the default branch, and are disabled after 60 days of repository inactivity.
- **A fetch-step failure writes no receipt.** Receipts are written by the load step, so a failure before it leaves a gap in `pipeline_runs` — visible as amber/red on `/status` rather than as an error row.
- **History is not continuous.** Data begins 21 Oct 2026 with a gap to late November, from project development rather than data loss. Any range view should be checked against `/status` before being read as a trend.
- **`solar_mw` cannot be validated from Open Data.** Fingrid publishes no 15-minute realised solar generation series: both solar datasets in the catalogue (247, 248) are forecasts, and the only measurement-shaped alternative is a monthly, several-day-late small-scale aggregate that Fingrid itself warns is not comparable with its other reports. The forecast is therefore displayed but not scored.
- **No modelling.** This project ingests, validates and displays. It does not forecast, detect anomalies, or evaluate predicted versus realised values.

## Repository layout

```
nordic-grid-pulse/
├── .github/workflows/ingest.yml # hourly automation, manual dispatch
├── docs/
│   ├── architecture.md          # data flow, security model, design notes
│   └── schema.sql               # authoritative database schema
├── pipeline/
│   ├── fetch_fingrid.py         # paginated fetch, 4 datasets, 24h window
│   ├── transform.py             # validation, inner join, derivation
│   ├── load_supabase.py         # upsert + pipeline_runs receipt
│   ├── tests/                   # test modules for fetch and transform
│   └── requirements.txt
├── web/                         # Next.js app — Vercel root directory
│   ├── src/app/page.tsx         # / dashboard
│   ├── src/app/status/page.tsx  # /status health & data quality
│   ├── src/components/          # dashboard components
│   └── src/lib/supabase.ts      # single DB access helper
└── data/                        # runtime artifacts (gitignored)
```

## Database

Definitions live in [`docs/schema.sql`](docs/schema.sql). Two tables, both with RLS enabled and a public **read-only** policy:

- **`energy_records`** — `timestamp` (primary key, the upsert key), `consumption_mw`, `production_mw`, `wind_mw`, `solar_mw`, `created_at`, plus three derived columns computed in `transform.py`: `renewable_mw` (wind + solar), `renewable_percentage` (renewables as a share of production), `balance_mw` (production − consumption)
- **`pipeline_runs`** — `started_at`, `finished_at`, `status` (`check in ('success','partial','error')`), `fetched_count`, `written_count`, `dropped_count`, `error_message`

## Security model

| Key | Used by | Stored in |
|---|---|---|
| `sb_publishable_...` | Web app only | `web/.env.local`, Vercel env |
| `sb_secret_...` | Python pipeline only | `pipeline/.env`, GitHub Actions secret |
| `FINGRID_API_KEY` | `fetch_fingrid.py` | `pipeline/.env`, GitHub Actions secret |

The secret key bypasses row-level security and is never present in the web app, the browser bundle, or git. `.env*` is gitignored; only empty `.env.example` templates are committed. Fork pull requests do not receive repository secrets.

## Run locally

```powershell
# pipeline
cd pipeline
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python fetch_fingrid.py
python load_supabase.py

# web (separate terminal)
cd web
npm install
npm run dev      # http://localhost:3000
npm run lint
npm run build
```

Environment files: copy `.env.example` to `.env` (pipeline) and `.env.local` (web) and fill in the keys from the security table above.

## Deployment

- **Vercel** — project root directory `web/`; env vars `SUPABASE_URL` and `SUPABASE_ANON_KEY` (publishable). Every push to `main` redeploys.
- **GitHub Actions** — secrets `FINGRID_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY` (secret). Trigger manually from **Actions → Ingest Fingrid data → Run workflow**.
