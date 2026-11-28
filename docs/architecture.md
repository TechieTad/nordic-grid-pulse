# Architecture

How Nordic Grid Pulse moves data from Fingrid's Open Data API to a public dashboard, why each step is shaped the way it is, and where it fails.

Companion documents: [`schema.sql`](schema.sql) (authoritative database definition) and the repo root [`README.md`](../README.md) (purpose, stack, quick start).

---

## 1. System overview

```
┌──────────────────────┐
│ Fingrid Open Data API│  datasets 124, 74, 75, 248
└──────────┬───────────┘
           │ HTTPS + x-api-key, paginated 1000 rows/page
           ▼
┌──────────────────────────────────────────────┐
│ GitHub Actions — ubuntu-latest, hourly cron  │
│  1. fetch_fingrid.py   → data/fingrid_latest.json
│  2. transform.py       → web/src/data/energy.json
│  3. load_supabase.py   → upsert + run receipt │
└──────────┬───────────────────────────────────┘
           │ secret key (bypasses RLS)
           ▼
┌──────────────────────────────────────────────┐
│ Supabase (PostgreSQL)                        │
│  energy_records   — 15-minute rows           │
│  pipeline_runs    — one receipt per run      │
│  RLS: public SELECT only                     │
└──────────┬───────────────────────────────────┘
           │ publishable key (RLS-enforced)
           ▼
┌──────────────────────────────────────────────┐
│ Next.js App Router on Vercel                 │
│  /        dashboard                          │
│  /status  health, freshness, last run        │
└──────────────────────────────────────────────┘
```

There is no queue, no worker, no scheduler of our own. GitHub Actions is the runtime; Supabase is the only stateful component; Vercel serves read-only pages.

## 2. Components

| Path | Responsibility |
|---|---|
| `pipeline/fetch_fingrid.py` | Fetch four datasets over a rolling window, inner-join them, write raw JSON and run statistics |
| `pipeline/transform.py` | Validate, derive metrics, normalise timestamps and nulls, export the dashboard payload |
| `pipeline/load_supabase.py` | Upsert rows into `energy_records`, write one `pipeline_runs` receipt |
| `.github/workflows/ingest.yml` | Hourly cron plus manual dispatch; installs deps, runs the three steps |
| `web/src/app/page.tsx` | Dashboard route |
| `web/src/app/status/page.tsx` | Health and data-quality route |
| `web/src/lib/supabase.ts` | Single read-only DB access helper used by both routes |
| `docs/schema.sql` | Authoritative table, RLS and policy definitions |

## 3. Data acquisition

| Column | Dataset | Unit | Nature |
|---|---|---|---|
| `consumption_mw` | 124 | MWh/h per 15 min ≈ MW | Measurement |
| `production_mw` | 74 | MWh/h per 15 min ≈ MW | Measurement |
| `wind_mw` | 75 | MWh/h per 15 min ≈ MW | Measurement |
| `solar_mw` | 248 | MWh/h per 15 min ≈ MW | **Forecast**, 72 h horizon |

- **Window.** `HOURS_TO_FETCH = 24`, computing `start`/`end` from `datetime.now(timezone.utc)` truncated to the minute.
- **Pagination.** `pageSize=1000`, following `pagination.nextPage` until `null`.
- **Rate limit.** 2.5 s sleep between requests; Fingrid permits roughly one request every two seconds.
- **Join.** All four frames are merged with `how="inner"` on `timestamp`. A timestamp survives only if every dataset published it. This is the source of the normal 1–6 rows/day loss.
- **Ordering.** Solar (248) is one of the four joined series. Nothing is left-joined, so the row count never silently inflates.

## 4. Validation and transformation

`validate_records()` runs before any derivation and rejects the entire batch on:

1. Missing columns against `REQUIRED_COLUMNS`.
2. An empty frame.
3. Unparseable timestamps (`pd.to_datetime(..., utc=True, errors="coerce")`).
4. Duplicate timestamps.
5. Non-numeric values in any of the four numeric columns.
6. Negative values in any of the four numeric columns.

Failing loudly is deliberate: a partially valid batch upserted silently would corrupt the dashboard and the health signal at the same time.

`transform_records()` then produces:

| Column | Derivation |
|---|---|
| `renewable_mw` | `wind_mw + solar_mw` |
| `renewable_percentage` | `renewable_mw / production_mw * 100`, division by zero masked to NA, filled to `0`, rounded to 2 dp |
| `balance_mw` | `production_mw - consumption_mw` |

Rows are sorted by timestamp. Timestamps are serialised as ISO 8601 with a `Z` suffix so PostgreSQL's `timestamptz` parse is unambiguous. Derived columns are stored rather than computed at read time: it keeps the SQL query trivial and makes each stored row a complete, self-describing observation.

`export_records()` converts NaN/NA to JSON `null`. Python's `json` module would otherwise emit a bare `NaN` token, which is not valid JSON and which PostgREST rejects.

## 5. Storage

See [`schema.sql`](schema.sql) for the full definition.

- **`energy_records`** — `timestamp timestamptz primary key`; four source columns plus three derived columns, all `not null` in the current design; `created_at` defaulted to `now()`.
- **`pipeline_runs`** — `id` identity, `started_at`, `finished_at`, `status` constrained to `('success','partial','error')`, `fetched_count`, `written_count`, `dropped_count`, `error_message`.

**Idempotency.** The upsert uses `on_conflict=timestamp`, so re-running a window rewrites the same rows rather than duplicating them. This is what makes a delayed cron, a skipped slot, or a manual dispatch harmless.

**Run accounting.** `fetched_count = len(joined) + dropped`, where `dropped = max(len(series)) − len(joined)`. `written_count = len(transformed)`. A run writes `partial` when rows were dropped by the join, `success` when none were, and `error` with `error_message` when a step raises.

**Gap in the receipt model.** The receipt is written by the load step. A failure during fetch therefore produces no `pipeline_runs` row at all — the absence of a row is the signal, and it is only visible as staleness on `/status`.

## 6. Security model

| Key | Scope | Where it lives | RLS |
|---|---|---|---|
| `sb_publishable_...` | Web app, browser-visible | `web/.env.local`, Vercel env | Enforced; SELECT only |
| `sb_secret_...` | Pipeline only | `pipeline/.env`, Actions secret | Bypassed |
| `FINGRID_API_KEY` | `fetch_fingrid.py` only | `pipeline/.env`, Actions secret | n/a |

- The secret key never enters the client bundle, the repository, or a Vercel environment variable read by the browser.
- `.env*` is gitignored; only empty `.env.example` templates are committed.
- Both tables have RLS enabled and a public read policy. There is deliberately **no** write policy: anonymous users can read, and only the secret key can write.
- Repository is public; that exposes the workflow file, not the secret values. Fork pull requests do not receive repository secrets.

## 7. Frontend

Read-only by construction — no route handler, no server action, no mutation.

- **`/` dashboard** — reads recent rows through `src/lib/supabase.ts`, renders metric cards, a Recharts line chart, and a records table.
- **`/status`** — computes freshness and renders the last `pipeline_runs` row as a receipt.

**Health semantics** (constants in `web/src/app/status/page.tsx`):

| State | Condition | Interpretation |
|---|---|---|
| Healthy | data age ≤ 90 min | Newest reading is current enough to trust |
| Delayed | ≤ 240 min | A run is late or was skipped |
| Stale | > 240 min | Ingestion has probably stopped |

"Data age" is `now − newest timestamp`, not `now − last load`. Those differ by Fingrid's publication lag (~26 min for 15-minute series), which is why the threshold is not 15 minutes: a correct run already produces a reading that is ~26 minutes old at the moment it lands. 90 minutes covers one ingestion cycle plus publication lag plus scheduler jitter.

The threshold is a **detector, not a guarantee**. It cannot distinguish "Fingrid is slow" from "our schedule was dropped"; both produce amber. Only the receipt in `pipeline_runs` distinguishes them.

## 8. Automation

- Cron `"15 * * * *"` and `"45 * * * *"` (UTC), plus `workflow_dispatch`.
- Scheduled workflows run **only on the default branch**; cron expressions are UTC regardless of locale.
- `concurrency: ingest-fingrid` with `cancel-in-progress: false` queues an overlapping run rather than killing it mid-load.
- The scheduler is best-effort: delays, coalescing and skipped slots are expected behaviour. Two slots per hour plus the 24-hour self-healing window are the mitigation.
- GitHub disables scheduled workflows after 60 days of repository inactivity; re-enabling requires a commit or a manual dispatch.

## 9. Failure modes

| Symptom | Likely cause | Effect | Response |
|---|---|---|---|
| `/status` amber, receipts present | Late or skipped cron | Data age grows, last run still recent | Self-heals on the next run within 24 h |
| `/status` amber, no new receipt | Fetch failed, or scheduler dropped every slot | No `pipeline_runs` row written | Check Actions; dispatch manually |
| Red workflow, `PGRST204` | Column in payload missing from table | Load rejected | Apply migration, `notify pgrst, 'reload schema'` |
| `written_count` much lower than `fetched_count` | Gaps in one dataset's publication | `partial` receipt | Expected; the join is the filter |
| Charts empty, `/status` healthy | Frontend read failing while DB is fine | Dashboard blank | Check the Supabase helper and RLS policy |
| Permanent hole in history | Pipeline down longer than 24 h | Rows never fetched again | One-off run with a wider `HOURS_TO_FETCH` |

## 10. Known limitations

- **No modelling.** Ingestion, validation and display only. No forecast, no anomaly detection, no evaluation of predicted versus realised values.
- **`solar_mw` is a forecast** placed on the same axis as three measurements. Fingrid publishes no 15-minute realised solar generation series, so it cannot be scored; both solar datasets (247, 248) are forecasts, and the only measurement-shaped alternative is a monthly, lagged small-scale aggregate that Fingrid warns is not comparable with its other reports.
- **The inner join discards data.** A timestamp missing from any one of the four series is dropped entirely rather than stored with a null. This keeps the dashboard honest but loses otherwise usable rows.
- **`renewable_percentage` is relative to production, not consumption.** It is a generation-mix share, not a share of demand.
- **No history backfill.** The pipeline only ever sees the last 24 hours. Earlier data exists in `energy_records` only because earlier runs wrote it; the visible October-to-November gap is developmental, not a data loss event.
- **No alerting.** `/status` is pull-only. A stopped pipeline is silent until someone looks, unless GitHub's failure email is enabled.

## 11. Decisions and alternatives

- **Upsert on `timestamp` instead of append-only.** Makes reruns, retries and overlapping windows idempotent; costs the ability to keep multiple observations of the same interval.
- **Inner join instead of outer join.** Guarantees every stored row has all four values, so the chart never shows a partial picture. The trade-off is documented in §10 and counted in `dropped_count`.
- **Derived columns stored, not computed in SQL.** Simpler queries, one place to change the maths, and each row is self-contained.
- **Receipts in a table instead of logs.** Queryable from the frontend, which is what makes `/status` possible; the cost is the fetch-failure blind spot in §5.
- **Publishable key in the browser with RLS, instead of a server-side proxy.** Fewer moving parts and no extra compute; correctness depends entirely on the read-only policy.
- **GitHub Actions instead of a dedicated scheduler.** Free, zero infrastructure, already where the code lives; reliability is the documented trade-off.
