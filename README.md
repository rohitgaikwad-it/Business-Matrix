# Business Matrix – AI-Powered Business Research & Excel Automation System

## 1. Project Introduction

**Business Matrix Automation** is a Python-based AI research, Excel automation, and MySQL management platform designed to build and maintain a structured database of up to **200,000 business ideas** for India (prioritizing **India → Maharashtra → Pune → Nashik → Mumbai → other suitable Indian locations**).

Instead of researching 20+ business parameters manually, you enter only **3 columns** in Excel:

1. `Sr.No`
2. `Category`
3. `Subcategory`

The system monitors your workbook, performs web-grounded AI research via **Google Gemini** or **OpenAI**, validates structured JSON responses, records source verification details, fills the remaining **20 columns** in the same Excel workbook (without overwriting verified data), and persists records into **MySQL** (`business_matrix`).

---

## 2. Project Objectives

- Eliminate manual desk research for ~200,000 business ideas while preserving your exact 23-column Excel template (`Business Ideas.xlsx`).
- Ground policies, bank loans, subsidies, and regulatory licensing in verifiable Indian government and banking portals rather than unverified claims.
- Separate research-based INR financial estimates from officially verified government schemes.
- Persist every researched idea, source URL, audit log, and processing checkpoint in **MySQL**.
- Provide both a **Streamlit Dashboard** (10 modules) and **CLI modes** (`--watch`, `--run-batch`, `--init-db`).

---

## 3. Feature Implementation Status

| Feature Area | Status | Notes from Actual Codebase |
|---|---|---|
| Exact 23-column Excel reading & validation | **Implemented** | `excel/excel_reader.py` streams rows via `openpyxl` (`read_only=True`) and preserves exact header names (`financial assistance`, `Area `, `location`). |
| Backup-first atomic Excel updating | **Implemented** | `excel/excel_updater.py` creates backups in `backup/`, checks `~$` locks, preserves non-empty cells, enforces `Yes`/`No`, and maintains `Research Sources`. |
| Watchdog automatic & manual row monitoring | **Implemented** | `excel/excel_monitor.py` uses `watchdog` with debouncing and SHA-256 fingerprint deduplication. |
| Google Gemini & OpenAI research engine | **Implemented** | `research/ai_research.py` integrates `google-genai` and `openai` with rate limiting (`RateLimiter`). |
| Live web search & source verification | **Implemented** | `research/web_research.py` (Tavily/Serper/DuckDuckGo HTML) and `research/source_verification.py` (`Verified`, `Partially Verified`, `Pending Verification`). |
| JSON & domain validation | **Implemented** | `validation/json_validator.py` (Pydantic v2) and `validation/data_validator.py` (INR estimate prefixing & regulated-sector checks). |
| MySQL 5-table schema & repository | **Implemented** | `database/schema.sql`, `database/models.py`, and `database/connection.py` (with pure-Python `PyMySQL` fallback if Windows Application Control blocks SQLAlchemy's `_collections_cy` DLL). |
| Chunked batch processing (25/50/100), retries & checkpoints | **Implemented** | `automation/batch_processor.py`, `retry_manager.py`, `task_manager.py` with Pause/Resume/Stop controls. |
| 10-section Streamlit dashboard & CLI | **Implemented** | `dashboard/dashboard.py` & `app.py`. |
| Live MySQL & live AI API execution on this PC | **Partially Implemented** | Code is complete; `.env` still needs your `GEMINI_API_KEY` / `OPENAI_API_KEY` and `MYSQL_PASSWORD`, and `init_db.ps1` must be run once. |
| 200,000-row production load testing | **Partially Implemented** | Streaming & batching architecture is implemented; verified with unit/integration tests and SQLite mock runs, not yet load-tested on 200k live rows. |
| Windows Service auto-start / distributed multi-machine workers | **Not Yet Implemented** | Runs as a local Streamlit app or CLI process; Windows Service wrapper and Celery/Redis queue are not implemented. |

---

## 4. Main Features

- **3-Column Input Workflow:** Add only `Sr.No`, `Category`, and `Subcategory` to trigger automatic research for the remaining 20 columns.
- **Strict Data Protection:** Creates timestamped backups in `backup/` before every write, detects Excel `~$` file locks, and never overwrites already-populated cells by default.
- **Source Verification Sheet:** Automatically appends source URLs, portal names, research dates, and verification statuses to the `Research Sources` worksheet.
- **Dual AI Providers:** Switch between **Google Gemini** (`gemini-2.5-flash`) and **OpenAI** (`gpt-4o-mini`) from the dashboard, `.env`, or CLI.
- **200k-Ready Batch Engine:** Processes records in configurable batches (`25`, `50`, `100`), handles rate limits and exponential-backoff retries, and supports Pause, Resume, and Stop.
- **10-Section Streamlit Control Center:** Dashboard KPIs, Excel Upload, Excel Monitoring, AI Research, Business Ideas Database, Research Sources, Processing History, Failed Records, API Settings, and Excel Export.

---

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Dashboard UI | Streamlit, Plotly |
| Excel & Data Processing | Pandas, OpenPyXL, Watchdog |
| AI Providers | Google Gemini API (`google-genai`), OpenAI API (`openai`) |
| Web Grounding | Requests, BeautifulSoup4, `lxml` (Tavily / Serper / DuckDuckGo HTML) |
| Validation & Config | Pydantic v2, `python-dotenv` |
| Database | MySQL 8.x, PyMySQL, SQLAlchemy (with PyMySQL DBAPI fallback) |
| Testing | `unittest` (standard library) / `pytest` |

---

## 6. System Architecture

```
+-------------------------------------------------------------------+
|                     User Enters 3 Columns in Excel                |
|                  (Sr.No | Category | Subcategory)                 |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|   excel/excel_monitor.py (Watchdog) + excel/excel_reader.py       |
|   - Detects saved workbook changes & empty research columns       |
|   - Deduplicates via SHA-256 (Category + Subcategory)             |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|   automation/batch_processor.py + retry_manager.py                |
|   - Chunks pending rows (25 / 50 / 100) with Pause/Resume/Stop    |
+---------------------------------+---------------------------------+
                                  |
          +-----------------------+-----------------------+
          v                                               v
+-------------------------------+       +---------------------------+
| research/web_research.py      | ----> | research/ai_research.py   |
| (Gov/Bank/Portal Snippets)    |       | (Gemini / OpenAI JSON)    |
+-------------------------------+       +-------------+-------------+
                                                      |
                                                      v
+-------------------------------------------------------------------+
|   validation/json_validator.py + data_validator.py                |
|   + research/source_verification.py                               |
|   - Enforces 20-key JSON, Yes/No binaries, INR estimate labels    |
+---------------------------------+---------------------------------+
                                  |
          +-----------------------+-----------------------+
          v                                               v
+-------------------------------+       +---------------------------+
| excel/excel_updater.py        |       | database/connection.py    |
| - Backup -> Fill 20 cols      |       | - Save to MySQL 5 tables  |
| - Append Research Sources     |       | - Checkpoint & Audit Logs |
+-------------------------------+       +-------------+-------------+
                                                      |
                                                      v
                                        +---------------------------+
                                        | dashboard/dashboard.py    |
                                        | (10-Module Streamlit UI)  |
                                        +---------------------------+
```

---

## 7. Project Folder Structure

```text
business_matrix_automation/
├── app.py                          # Unified Streamlit + CLI entrypoint
├── .env                            # Local credentials (DO NOT commit)
├── .env.example                    # Safe environment variable template
├── requirements.txt                # Python dependencies
├── setup_project.ps1               # Windows PowerShell setup script
├── init_db.ps1                     # Helper script to initialize MySQL schema
├── start_dashboard.ps1             # Helper script to launch Streamlit UI
├── start_watch.ps1                 # Helper script for headless Watchdog mode
├── run_tests.ps1                   # Helper script to run unit/integration tests
├── README.md                       # Project overview & architecture
├── SETUP_MANUAL.md                 # Complete Windows installation guide
├── DATABASE_SETUP.md               # MySQL 8.x & schema setup guide
├── API_CONFIGURATION.md            # Gemini, OpenAI & web search API guide
├── EXCEL_AUTOMATION_GUIDE.md       # Excel format, monitoring & export guide
├── EXECUTION_GUIDE.md              # Daily operation, batch & logging guide
├── TROUBLESHOOTING.md              # Error diagnosis & Windows fixes
├── config/
│   ├── __init__.py
│   └── settings.py                 # Env loading, paths, column contracts, logging
├── database/
│   ├── __init__.py
│   ├── connection.py               # DatabaseManager (SQLAlchemy + PyMySQL fallback)
│   ├── models.py                   # SQLAlchemy ORM models
│   └── schema.sql                  # MySQL 8.0 DDL for 5 tables
├── excel/
│   ├── __init__.py
│   ├── excel_reader.py             # Streaming Excel reader & pending detector
│   ├── excel_updater.py            # Backup-first updater & Research Sources writer
│   └── excel_monitor.py            # Watchdog file monitor
├── research/
│   ├── __init__.py
│   ├── ai_research.py              # Gemini & OpenAI research orchestrator
│   ├── web_research.py             # Tavily / Serper / DuckDuckGo web collector
│   └── source_verification.py      # URL classification & source record builder
├── validation/
│   ├── __init__.py
│   ├── json_validator.py           # Pydantic v2 20-field JSON validator
│   └── data_validator.py           # INR & regulated-industry domain validator
├── automation/
│   ├── __init__.py
│   ├── batch_processor.py          # Chunked batch engine & local checkpoint store
│   ├── retry_manager.py            # Exponential backoff + jitter retry logic
│   └── task_manager.py             # Background thread & monitor coordinator
├── dashboard/
│   ├── __init__.py
│   └── dashboard.py                # 10-section Streamlit dashboard
├── input/
│   └── business_ideas.xlsx         # Working sample copy of Business Ideas.xlsx
├── output/                         # Exported completed_business_ideas.xlsx
├── backup/                         # Automatic pre-update Excel backups
├── logs/                           # Rotating logs & checkpoint.json
└── tests/
    ├── __init__.py
    ├── test_excel_pipeline.py
    ├── test_validation_and_sources.py
    └── test_batch_and_database.py
```

---

## 8. Application Overview & Quick Start

1. Read **[SETUP_MANUAL.md](SETUP_MANUAL.md)** for complete Windows installation.
2. Configure MySQL via **[DATABASE_SETUP.md](DATABASE_SETUP.md)**.
3. Add your Gemini/OpenAI keys via **[API_CONFIGURATION.md](API_CONFIGURATION.md)**.
4. Operate the dashboard and Excel workflow using **[EXECUTION_GUIDE.md](EXECUTION_GUIDE.md)** and **[EXCEL_AUTOMATION_GUIDE.md](EXCEL_AUTOMATION_GUIDE.md)**.
5. If an error occurs, consult **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)**.

---

## 9. Outside India Business Ideas Section (International Automation)

Alongside the untouched **Indian Business Ideas** pipeline, Business Matrix now includes an independent **Outside India Business Ideas** section sharing the same AI provider, MySQL database (`business_matrix`), and Streamlit/REST UI architecture.

### Key Capabilities
- **Target Countries:** `USA`, `UK`, `Germany`, `Japan`, `China`, `South Korea`, `Singapore`, `Australia`, `Canada`, `UAE`, `France`, and `Other` (multi-country selection).
- **AI Discovery & India Adaptation Analysis:** Discovers foreign business models and evaluates `Investment Required in India`, `Indian Market Potential`, `Indian Competitors`, `India Adaptation Possibility`, `Required Changes for India`, and `Suitable Indian Locations`. Financial figures are explicitly tagged as `Estimated (Research-Based)` and ungrounded URLs are never presented as verified.
- **Automatic Sector / Category / Subcategory System:** `taxonomy/category_manager.py` resolves or creates normalized records in `economic_sectors`, `business_categories`, and `business_subcategories` with fuzzy deduplication and links existing Indian categories without altering Indian data.
- **Separate 25-Column Excel Export:** `excel/international_excel.py` generates `output/outside_india_business_ideas.xlsx` with exact columns `Sr.No` through `Research Date` plus a `Country & Sector Summary` sheet.
- **MySQL Tables:** `economic_sectors`, `business_categories`, `business_subcategories`, `international_business_ideas`, `international_research_logs`, and `international_automation_runs` (DDL in `database/international_schema.sql` and `database/migrations/001_add_outside_india_tables.sql`).
- **8-Page Streamlit UI + Live REST API & SSE Portal:**
  - Streamlit sidebar switcher (`Indian Business Ideas` vs `Outside India Business Ideas`) with pages for International Dashboard, Countries, Economic Sectors, Categories, Subcategories, Business Ideas, India Market Opportunities, and Research History, plus Start/Pause/Resume/Stop/Generate/Export controls.
  - REST API & SSE portal (`api/international_api.py`) exposing `/api/international/kpis`, `/ideas`, `/countries`, `/sectors`, `/categories`, `/subcategories`, `/opportunities`, `/history`, `/automation/start|pause|resume|stop|status`, `/export`, and `/events`.

### Outside India CLI Commands
```powershell
# Initialize Outside India MySQL tables & sync shared taxonomy
python app.py --init-international-db

# Run live international AI research + export Excel
python app.py --run-international --countries USA Germany Japan --count 3 --export-international

# Start REST API & dynamic auto-updating Web Portal
python app.py --api --host 127.0.0.1 --port 8000

# Run full Windows setup & tests
.\setup.ps1
```

---

## 10. Integrated Business Matrix Website & Live MySQL AI Platform

Business Matrix connects **AI Business Research Automation**, **MySQL (`business_matrix`)**, and the **Business Matrix Website** (`PowerBI_Dashboard/index.html` + `live_matrix.js`) into a single live-synced platform without replacing any existing tables or Excel pipelines.

### Integrated Architecture

```text
AI Discovery (research/india_idea_generator.py + automation/india_discovery_processor.py)
   ├─► Web Grounding + Gemini / OpenAI Structured JSON (25 Fields, Maharashtra Focus)
   ├─► Validation + Anti-Hallucination + Configurable Approval (Approved / Pending / Rejected)
   ├─► Automatic Taxonomy & Duplicate Prevention (taxonomy/category_manager.py)
   ▼
MySQL Database (`business_matrix` via database/integrated_db.py)
   ├─► economic_sectors ──► business_categories ──► business_subcategories ──► business_ideas
   ├─► ai_research_logs (audit trail)
   └─► website_sync_logs (live website sync snapshots)
   ▼
Starlette REST API & SSE Broadcaster (`api/integrated_api.py` + `api/international_api.py`)
   ├─► Serves Business Matrix Website (`/` -> `PowerBI_Dashboard/index.html`, `/live_matrix.js`)
   ├─► REST APIs (`/api/dashboard/statistics`, `/api/sectors`, `/api/categories`, `/api/subcategories`, `/api/business-ideas`, `/api/ai/generate`, `/api/sync-logs`, `/api/database/backup`)
   └─► Server-Sent Events (`/api/events`) -> Auto-refreshes Website KPIs, Dropdowns & Explorer Tables
```

### Windows PowerShell Setup & Run Commands

```powershell
cd "C:\Users\gaikw\Desktop\Excel Automation\business_matrix_automation"

# 1. Initialize & migrate integrated MySQL tables (safe & idempotent; preserves all existing rows)
python app.py --init-integrated-db

# 2. (Optional) Run CLI AI Discovery to generate new categories, subcategories & India business ideas
python app.py --discover-ideas --categories "Green Technology" "Drone Services" --count 3

# 3. (Optional) Create a timestamped JSON database backup in backup/db_backups/
python app.py --backup-db

# 4. Start the Integrated Business Matrix API & Dynamic Website Server
python app.py --api --host 127.0.0.1 --port 8000
# Open http://127.0.0.1:8000 in your browser and click "🤖 Live MySQL & AI Hub"

# 5. Run the complete unit & integration test suite
.\run_tests.ps1
```

### Key Integrated API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Serves the Business Matrix Website (`index.html`) |
| `GET` | `/api/dashboard/statistics` | Live MySQL counts, recent ideas, AI updates, sync logs |
| `GET` | `/api/sectors` | All `economic_sectors` with category & idea counts |
| `GET` / `POST` | `/api/categories` | List categories with descriptions/subcategories or create new category |
| `GET` / `POST` | `/api/subcategories` | List subcategories with parent category/sector or create subcategory |
| `GET` / `POST` | `/api/business-ideas` | Filter/search all 25-field ideas or insert validated manual idea |
| `GET` / `PUT` | `/api/business-ideas/{id}` | Fetch full 25-field dossier or update an existing record |
| `POST` | `/api/business-ideas/{id}/approval` | Approve or reject a Pending record |
| `POST` | `/api/ai/generate` | Start AI automation (`categories`, `sector`, `count`, `provider`, `auto_approve_verified`) |
| `GET` / `POST` | `/api/ai/status`, `/pause`, `/resume`, `/stop`, `/logs` | Monitor & control live AI automation |
| `GET` | `/api/sync-logs` | Inspect `website_sync_logs` |
| `POST` / `GET` | `/api/database/backup`, `/api/database/backups` | Create & list MySQL JSON snapshots |
| `GET` | `/api/events` | Real-time SSE stream triggering automatic website updates |

---

## 11. Two-Section Excel Automation & Independent Dashboards

Section 1 (**Indian Business Ideas**) and Section 2 (**Outside India Business Ideas**) operate independently across Excel/CSV processing, MySQL storage, and the web dashboard (`PowerBI_Dashboard/index.html`):

- **MySQL Storage:**
  - `indian_business_ideas` (MySQL VIEW backed by `business_ideas` with `source_state`, `source_city`, `business_type`, `government_schemes`, `source_url`, `research_date` — zero row duplication of existing 20,007 records).
  - `international_business_ideas` (dedicated Outside India table).
  - `excel_upload_logs` (tracks Indian & International upload counts and failed row details).
- **Independent Upload, Validation & Export Services (`excel/two_section_uploader.py`):**
  - `POST /api/india/validate`, `POST /api/india/upload`, `GET /api/india/ideas`, `GET /api/india/statistics`, `GET /api/india/categories`, `GET /api/india/subcategories`, `GET /api/india/locations`, `GET /api/india/export`
  - `POST /api/international/validate`, `POST /api/international/upload`, `GET /api/international/ideas`, `GET /api/international/statistics`, `GET /api/international/categories`, `GET /api/international/subcategories`, `GET /api/international/countries`, `GET /api/international/export`
  - `GET /api/uploads/history`, `GET /api/database/status`
- **Web Portal & Streamlit Control Center:**
  - Website (`PowerBI_Dashboard/index.html` + mirrored in `Excel Automation/web Page/`) includes **Indian Domestic Business Ideas**, **Outside India Business Ideas**, **India vs Global Matrix**, **GDP Sector Dashboard**, and **Excel Automation & Sync** (upload, validate, progress bar, successful/failed records, upload history, DB & sync status).



