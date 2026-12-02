# CareLoop

**Hospital care-plan coordination prototype** (*SYNAPSE 1.0 · PS-14 · Team Gita Yoddhas*).

> **Collect → Connect → Detect → Correct → Remind → Escalate**

CareLoop gives care coordinators a unified, patient-centered timeline across clinic encounters, lab orders, procedures, and medications. It detects scheduling collisions and redundant duplicate lab orders in real time, proposes a de-conflicted corrective plan, and records every staff approval in an append-only audit trail.

> *Operational coordination support only — not intended for clinical diagnosis or medical decision-making.*

---

## Features

- **Unified Patient Roster (`Patients`)**: Displays all **14 baseline patients** (2 deterministic demo patients + 12 curated Synthea EHR patients, 487 total clinical events) ranked by live scheduling risk score.
- **Multi-Lane Clinical Timeline (`Timeline`)**: Separates events into `encounter`, `lab_order`, `procedure`, and `medication` lanes, highlighting overlapping collisions and duplicate lab orders (`Definite` vs `Possible`).
- **Rule-Based Detection Engine (`engine/`)**:
  - **Schedule Conflicts**: Flags non-cancelled overlapping intervals (`a.start_time < b.end_time` and `b.start_time < a.end_time`) with `high` severity and `Definite` confidence.
  - **Duplicate Lab Orders**: Flags matching `test_type` orders within 72 hours with no result (`Definite` / `med`), or within 7 days / with an existing result (`Possible` / `low`).
  - **Risk Score**: Computes `min(1.0, (2 * missed + 1.5 * overdue + 3 * conflicts + 1 * duplicates) / 10)`.
- **Corrected Plan (`Corrected Plan`)**: Before-vs-after diff proposing automatic slot rescheduling (`find_next_slot`) and duplicate order cancellation, with one-click staff acceptance.
- **Anomaly Injection Sandbox (`Inject Test`)**: Interactive simulator to inject conflicts or duplicate lab orders and inspect sub-second detection latency.
- **Append-Only Audit Trail (`Audit Log`)**: Records prior state, new state, actor ID, timestamps, and staff notes for every resolution.
- **Offline-First**: Runs completely locally on SQLite (`careloop.db`), FastAPI, and React/Vite (plus an optional standalone Mock Mode toggle in the UI header).

---

## Architecture & Project Structure

```text
careloop/
├── api/                  # FastAPI backend & contract models (port 8000)
│   ├── main.py           # REST endpoints (/patients, /alerts, /inject, /reset, /audit, /health)
│   ├── adapters.py       # Adapter routing between team data/engine code & standalone fallback
│   ├── fallback.py       # Self-contained SQLite fallback data layer & rules
│   ├── models.py         # Pydantic request/response schemas (API_CONTRACT.md v1.3)
│   ├── timeutil.py       # UTC ISO-8601 parsing & formatting
│   ├── requirements.txt  # Minimal API-only Python dependencies
│   ├── run_api.bat       # Windows API launcher
│   └── run_api.sh        # Linux/macOS API launcher
├── data/                 # SQLite persistence & Synthea dataset loaders
│   ├── db.py             # SQLite connection & schema initialization (careloop.db)
│   ├── store.py          # Patient, event, alert, and audit CRUD + risk score queries
│   ├── seed.py           # Baseline seed (2 demo patients + 12 Synthea subset patients)
│   ├── synthea_demo.json # Curated 12-patient / 480-event Synthea subset
│   ├── synthea_subset.py # Loader for synthea_demo.json into careloop.db
│   ├── synthea_loader.py # Full Synthea CSV ingestion script (data/raw/*.csv -> synthea.db)
│   └── test_names.py     # LOINC lab test name normalizer
├── engine/               # Pure rule-based detection & plan correction engine
│   ├── config.py         # Thresholds (72h, 7d, 14d) and risk weights
│   ├── rules.py          # Pure conflict, duplicate, missing-step, slot-finder & risk rules
│   └── service.py        # Service bindings connecting rules to data.store
├── frontend/             # React + TypeScript + Vite + Tailwind CSS dashboard (port 5173)
│   └── src/
│       ├── api.js        # REST client + optional in-memory mock simulator
│       ├── pages/        # PatientsPage, TimelinePage, AlertsPage, CorrectedPlanPage, InjectTestPage, AuditLogPage
│       ├── components/   # Header, Sidebar, OfflineBanner, Footer, skeletons, toasts
│       └── utils/        # Frontend overlap/duplicate helpers & unit tests
├── tests/                # Pytest test suite, stress tests, and metrics script
├── API_CONTRACT.md       # Authoritative API v1.3 schema & detection rules specification
├── DEMO.md               # Live demo script & architecture Q&A
├── requirements.txt      # Full Python dependencies (API + data + tests)
└── run.bat               # Windows one-click launcher for backend + frontend
```

---

## Prerequisites

- **Python** 3.10+
- **Node.js** 18+

---

## Quick Start

### 1. Start the Backend (FastAPI)

```bash
pip install -r requirements.txt
uvicorn api.main:app --reload --port 8000
```

> On first startup, CareLoop automatically initializes `careloop.db` with the 2 baseline demo patients (`p-101`, `p-102`) and the 12 Synthea subset patients (`p-s01`–`p-s12`).

Alternatively, use the helper scripts:
- **Windows:** `api\run_api.bat`
- **macOS/Linux:** `bash api/run_api.sh`

### 2. Start the Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

*(On Windows, you can also run `run.bat` from the repo root after installing dependencies to launch both servers in separate terminals.)*

---

## API Endpoints

Full request/response examples are documented in [API_CONTRACT.md](API_CONTRACT.md).

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health check |
| `GET` | `/patients` | List all patients ranked by `risk_score` descending |
| `GET` | `/patients/{id}/timeline` | Get chronological clinical events for a patient |
| `GET` | `/alerts` | List alerts (optional `?patient_id=` and `?status=pending\|resolved\|dismissed`) |
| `GET` | `/patients/{id}/corrected-plan` | Get proposed schedule & duplicate-cancellation adjustments |
| `POST` | `/inject` | Inject a synthetic `conflict` or `duplicate` event and trigger detection |
| `POST` | `/alerts/{id}/accept` | Accept a proposed fix, update timeline, resolve alert, and log audit entry |
| `GET` | `/audit` | Retrieve append-only audit log (newest first, optional `?patient_id=`) |
| `POST` | `/reset` | Restore clean baseline dataset (`14` patients, `0` alerts, reset ID counters) |

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `USE_TEAM_CODE` | `1` | Set to `0` to force standalone `api/fallback.py` instead of `data/` & `engine/` |
| `CARELOOP_SYNTHEA` | `1` | Set to `0` to seed only the 2 original demo patients (`p-101`, `p-102`) |
| `CARELOOP_ENGINE` | *(unset)* | Set to `fallback` (with `USE_TEAM_CODE=0`) to use fallback detection rules |
| `CARELOOP_DB` | `careloop.db` | SQLite path used by `api/fallback.py` |
| `VITE_API_URL` | `http://localhost:8000` | Override backend base URL in the frontend |

---

## Running Tests

### Backend Tests (`pytest`)

```bash
python -m pytest -v
```

`tests/test_stress.py` automatically connects to an existing server on `http://127.0.0.1:8000` or spawns a temporary `uvicorn` instance for the test run.

To run the live metrics benchmark while the backend is running:

```bash
python tests/metrics.py
```

### Frontend Type-Check, Tests & Build

```bash
cd frontend
npm run lint
npm test
npm run build
```

---

## Team

**Team Gita Yoddhas** — SYNAPSE 1.0 (PS-14)
- **Rohit Kumar Singh (`data/`)**: Data loading, SQLite schema, CRUD store, demo seed & Synthea ingestion
- **Samir Kumar Shaw (`engine/`)**: Conflict, duplicate & missing-step detection rules, slot finder & risk scoring
- **Sanchayan Saha (`api/`, `frontend/`)**: FastAPI backend & React staff coordination dashboard
- **Monomoy Dikhshit (`tests/`)**: End-to-end API tests, stress harness & accuracy metrics
