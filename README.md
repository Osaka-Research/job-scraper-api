# Job Scraper API

**FastAPI microservice for multi-board job search with per-site NDJSON streaming, country-aware Indeed/LinkedIn scoping, and zero paid API keys.**

[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/job-scraper-api?style=flat-square)](https://github.com/Osaka-Research/job-scraper-api/stargazers)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](render.yaml)

```mermaid
flowchart LR
    Client["Client / Resume Builder"] -->|"POST /api/scrape-stream\nor /api/scrape"| API["FastAPI (main.py)"]
    API -->|"Semaphore (max 2)"| Pool["Thread Pool (scraper.py)"]
    Pool -->|"python-jobspy"| Boards["LinkedIn · Indeed · Glassdoor\nZipRecruiter · Google"]
    Boards -->|"Dedup by job_url\n& normalize schema"| Stream["NDJSON Stream / JSON"]
    Stream --> Client
    API -.->|"Best-effort log"| SQLite[("SQLite\nsearches.db")]
    SQLite -.->|"Optional .xlsx"| TG["Telegram Bot"]
```

[Quick Start](#quick-start) · [Why This Exists](#why-this-exists) · [Features](#features) · [How It Works](#how-it-works) · [API Reference](#api-reference) · [Configuration](#configuration)

---

## Why This Exists

Running `python-jobspy` directly in a web handler blocks on the slowest job board (LinkedIn or Glassdoor can take 30–60s+ while Indeed finishes in seconds), breaks `numpy==1.26.3` builds on modern Python environments, and leaks US results on non-US searches when `location` is left blank. This service wraps `python-jobspy` behind a concurrency-gated FastAPI server with incremental streaming, unified country fallback, and built-in SQLite/Excel export.

| Capability | Raw `python-jobspy` Script | Paid Job Aggregator APIs | `job-scraper-api` |
| --- | --- | --- | --- |
| **API keys / usage fees** | None | Required (per-request pricing) | **None ($0)** |
| **Incremental results** | Blocks until slowest site finishes | Single batch response | **Per-site NDJSON stream (`/api/scrape-stream`)** |
| **Empty location + country** | LinkedIn/Google default to US | Varies by provider | **Falls back `location` to selected country** |
| **Cross-site deduplication** | Manual DataFrame handling | Provider-dependent | **Automatic by `job_url` across sites** |
| **Concurrency & timeout guard** | None (risks rate limits/hangs) | Managed remotely | **`asyncio.Semaphore(2)` + hard per-request timeout** |
| **History & Excel export** | DIY | Dashboard only | **Built-in SQLite + `.xlsx` export + Telegram push** |

---

## Features

- **Per-site NDJSON streaming (`/api/scrape-stream`)**: Dispatches each requested board in its own thread-pool task and emits one JSON line per site as soon as it finishes, followed by a final `{"done": true, "count": ..., "sites": [...]}` summary line.
- **5 supported job boards**: Queries `linkedin`, `indeed`, `glassdoor`, `zip_recruiter`, and `google` (default: `linkedin,indeed,glassdoor`), returning per-site counts (`site_counts`) on `/api/scrape` so callers can distinguish zero results from skipped boards.
- **Country-aware search scoping**: Accepts `country_indeed` (e.g., `usa`, `india`, `uk`, `canada`, `australia`, `germany`, `singapore`, `uae`) and automatically falls back empty `location` inputs to the selected country label so LinkedIn and Google stay scoped accurately.
- **Normalized job schema & deduplication**: Strips HTML tags and excess whitespace, caps descriptions at 2,000 characters, deduplicates by `job_url` within and across streaming sites, and returns a consistent field set (`title`, `company`, `location`, `site`, `url`, `date_posted`, `salary_min`, `salary_max`, `salary_currency`, `interval`, `description`, `is_remote`, `job_type`).
- **Concurrency & timeout protection**: Caps concurrent scrapes at 2 via a global `asyncio.Semaphore` and enforces a configurable timeout (5–300s, default 90s), `hours_old` window (1–720h, default 168h), and per-site cap (`results_wanted`: 1–200, default 50).
- **Companion persistence & admin exports**: Logs searches and jobs to SQLite (`./searches.db`), exports multi-sheet `.xlsx` workbooks, optionally pushes per-search `.xlsx` reports to Telegram, and includes token-protected endpoints for resume drafts/submissions and job-click telemetry.

---

## Quick Start

### 1. Clone and install dependencies

> `python-jobspy` pins `numpy==1.26.3`, which often lacks wheels on modern Python and triggers a failing source build. Installing it with `--no-deps` alongside current dependencies avoids that issue (matching [`render.yaml`](render.yaml)).

```bash
git clone https://github.com/Osaka-Research/job-scraper-api.git
cd job-scraper-api
python -m venv .venv && source .venv/bin/activate
pip install --no-deps python-jobspy
pip install fastapi uvicorn pydantic openpyxl httpx pandas numpy beautifulsoup4 markdownify regex requests tls-client
```

### 2. Start the API server

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Interactive OpenAPI docs are available at `http://localhost:8000/docs`.

### 3. Verify with a health check and scrape request

```bash
curl -s http://localhost:8000/api/health
```

Expected response:

```json
{
  "ok": true,
  "version": "1.0.0",
  "sites_supported": ["glassdoor", "google", "indeed", "linkedin", "zip_recruiter"],
  "sites_default": ["linkedin", "indeed", "glassdoor"],
  "timeout_default_s": 90
}
```

Stream jobs per board as they arrive:

```bash
curl -N -X POST http://localhost:8000/api/scrape-stream \
  -H "Content-Type: application/json" \
  -d '{
    "search_term": "backend engineer",
    "location": "Remote",
    "sites": ["indeed", "linkedin"],
    "hours_old": 72,
    "results_wanted": 10,
    "country_indeed": "usa"
  }'
```

---

## How It Works

1. **Request validation**: [`main.py`](main.py) validates `ScrapeRequest` fields via Pydantic and records the active search start time in SQLite (`last_search_start`) so admin stats reflect in-flight scrapes immediately.
2. **Thread-pool execution**: [`scraper.py`](scraper.py) acquires a global `asyncio.Semaphore(2)` and runs synchronous `jobspy.scrape_jobs()` calls inside the default asyncio thread-pool executor—either combined (`POST /api/scrape`) or one future per site (`POST /api/scrape-stream` via `asyncio.FIRST_COMPLETED`).
3. **Normalization & deduplication**: Rows are cleaned of HTML/whitespace, normalized to a fixed dictionary shape, and deduplicated by `job_url` across boards.
4. **Best-effort logging & delivery**: Once results finish, [`admin.py`](admin.py) writes the search and jobs to SQLite and, if `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are set, sends a formatted `.xlsx` attachment via Telegram.

### Key Files

| File | Purpose |
| --- | --- |
| [`main.py`](main.py) | FastAPI app, CORS middleware, `/api/health`, `/api/scrape`, `/api/scrape-stream`, router registration |
| [`scraper.py`](scraper.py) | Semaphore-gated async wrapper around `python-jobspy`, streaming task orchestration, normalization, country fallback |
| [`admin.py`](admin.py) | SQLite search/job logging, multi-sheet `.xlsx` export, Telegram `sendDocument` delivery, admin stats |
| [`resumes.py`](resumes.py) | Talent-pool resume draft auto-save (`PUT /api/resumes/draft`), final submission (`POST /api/resumes`), `.xlsx` export |
| [`clicks.py`](clicks.py) | Job listing interaction logging (`open_title`, `open_link`, `generate_resume`) |
| [`render.yaml`](render.yaml) | Render free-tier web service blueprint with build workaround and `/api/health` check |
| [`static/index.html`](static/index.html) | Minimal root page linking to `/docs` |

---

## API Reference

### Job Scraping & Health

| Method & Path | Auth | Description |
| --- | --- | --- |
| `GET /` | Public | Minimal HTML landing page with link to `/docs` |
| `GET /api/health` | Public | Returns service status, version, supported sites, default sites, and default timeout |
| `POST /api/scrape` | Public | Scrapes requested sites and returns `{ok, jobs, count, sites, site_counts, search_term, location, hours_old, results_wanted}` |
| `POST /api/scrape-stream` | Public | Streams `application/x-ndjson`: one `{site, ok, jobs, count}` line per site, ending with `{done: true, count, sites}` |

#### `ScrapeRequest` Body Parameters

| Field | Type | Default | Constraints / Notes |
| --- | --- | --- | --- |
| `search_term` | `string` | Required | 1–200 chars, job title or keywords |
| `location` | `string` | `""` | Max 200 chars; falls back to `country_indeed` label if empty |
| `sites` | `string[] \| null` | `SCRAPE_DEFAULT_SITES` | Subset of `linkedin`, `indeed`, `glassdoor`, `zip_recruiter`, `google` |
| `hours_old` | `int \| null` | `SCRAPE_DEFAULT_HOURS_OLD` | `1` to `720` (30 days) |
| `results_wanted` | `int \| null` | `SCRAPE_MAX_PER_SITE` | `1` to `200` per site |
| `timeout_seconds` | `int \| null` | `SCRAPE_TIMEOUT_SECONDS` | `5` to `300` seconds |
| `country_indeed` | `string` | `"usa"` | Country name for Indeed/Glassdoor and empty-location fallback (e.g., `usa`, `india`, `uk`, `canada`, `australia`, `germany`, `singapore`, `uae`) |

### Companion Endpoints (Talent Pool & Admin)

Admin read/export/delete routes fail closed (HTTP `503` if `RESUME_ADMIN_TOKEN` is unset, `401` if invalid) and accept `?token=<RESUME_ADMIN_TOKEN>`.

| Method & Path | Auth | Description |
| --- | --- | --- |
| `PUT /api/resumes/draft` | Public | Auto-save in-progress resume keyed by `session_id` (`status=draft`) |
| `POST /api/resumes` | Public | Finalize talent-pool resume submission (`status=submitted`) |
| `POST /api/job-clicks` | Public | Log click action (`open_title`, `open_link`, or `generate_resume`) |
| `GET /api/admin/stats` | Admin `?token=` | Total logged searches/jobs, last completed/started search, Telegram status |
| `GET /api/admin/searches` | Admin `?token=` | List recent searches and jobs (`?limit=500`, max `2000`) |
| `GET /api/admin/export` | Admin `?token=` | Download full SQLite search & job history as `.xlsx` |
| `GET /api/resumes` | Admin `?token=` | List resume submissions (optional `?status=draft\|submitted`) |
| `GET /api/resumes/export` | Admin `?token=` | Export resumes as `.xlsx` (optional `?status=draft\|submitted`) |
| `DELETE /api/resumes/{resume_id}` | Admin `?token=` | Delete a resume record by ID |
| `GET /api/job-clicks` | Admin `?token=` | List recent click logs (`?limit=200`, max `1000`) |

---

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `SCRAPE_DEFAULT_SITES` | `linkedin,indeed,glassdoor` | Comma-separated default boards when `sites` is omitted |
| `SCRAPE_DEFAULT_HOURS_OLD` | `168` | Default posting age filter in hours (7 days) |
| `SCRAPE_MAX_PER_SITE` | `50` | Default per-site result cap |
| `SCRAPE_TIMEOUT_SECONDS` | `90` | Default scrape timeout in seconds |
| `SQLITE_PATH` | `./searches.db` | SQLite database path for searches, jobs, resumes, and clicks |
| `RESUME_ADMIN_TOKEN` | `""` | Shared secret for `?token=` admin endpoints (endpoints fail closed if unset) |
| `TELEGRAM_BOT_TOKEN` | `""` | Optional Telegram bot token to send per-search `.xlsx` reports |
| `TELEGRAM_CHAT_ID` | `""` | Target Telegram chat ID (delivery skipped unless both token and chat ID are set) |
| `LOG_LEVEL` | `INFO` | Python logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |

---

## Deployment

Deploy directly on [Render](https://render.com) using the included [`render.yaml`](render.yaml) blueprint (`plan: free`, health check on `/api/health`). Set `RESUME_ADMIN_TOKEN` in the Render dashboard (`sync: false`). Note that `./searches.db` is ephemeral on Render's free tier and resets on redeploy/restart unless backed by persistent storage.

---

If this project saved you time, consider giving it a star so others can discover it.
