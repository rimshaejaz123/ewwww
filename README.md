# NetGuard AI — AI-Driven Network Fault Prediction & Autonomous Self-Healing Ecosystem with SOC Integration

**Developers:** Rimsha Ejaz (232045) & Eshal Fatima Tariq (232033)  
**Supervisor:** Dr. Adnan Aslam  
**Degree:** BS Software Engineering, Air University  
**Version:** `1.0.4`

NetGuard AI unifies **NOC** capacity monitoring/forecasting and **SOC** anomaly detection/containment in a single **IBM MAPE-K** (*Monitor–Analyze–Plan–Execute–Knowledge*) control center.

---

## 1. System Architecture & Tech Stack

- **Frontend (`frontend/`)**: Next.js 16 + React 19 + TypeScript + Tailwind CSS 4 + custom SVG charts (11 finalized Figma screens, `/api/*` rewrite proxy to FastAPI, authenticated `/ws/live` WebSocket stream).
- **Backend (`backend/`)**: Python 3.11 + FastAPI + Uvicorn + SQLAlchemy 2 + Alembic + PyJWT + bcrypt + `psutil` + `ping3` + safe Nmap XML parser + async AbuseIPDB v2 client.
- **Database (`database/`)**: PostgreSQL 16 via Docker Compose (`127.0.0.1:5432`).
- **AI / ML (`models/`)**:
  - **CPU LSTM (`TensorFlow 2.18 CPU`, `models/lstm/artifacts/`)**: Active `lstm-v1.0.0` (synthetic-trained cyclic baseline) with `trend-fallback-v1` fallback and thread-safe lazy loading. A safe real-data 1-minute bucket retraining pipeline lives in `models/lstm/training/train_cpu_real_lstm.py` (writes candidates to `models/lstm/cpu_real_artifacts/` and only promotes with `--promote` after passing data-volume and baseline-superiority gates).
  - **Memory LSTM (`models/lstm/memory_artifacts/`)**: Separate multi-segment real-data trainer (`models/lstm/training/train_memory_lstm.py`). Retained inactive (`"activated": false`) until sufficient contiguous real test evidence outperforms `trend-fallback-v1`.
  - **Isolation Forest (`scikit-learn 1.6`, `models/isolation_forest/artifacts/`)**: Active `iforest-v1.0.0` anomaly scoring (`0.65` threshold) & explainable evidence.
- **Safety Defaults**: `DEMO_MODE=false`, `DRY_RUN_MODE=true`, `HUMAN_APPROVAL_REQUIRED=true`, `DEFAULT_OPERATIONAL_MODE=manual_approval`. No real OS firewall or routing changes are executed.

---

## 2. Folder & Key File Guide

| Path | Responsibility |
| --- | --- |
| `frontend/components/netguard-app.tsx` | All 11 finalized Figma screens (Sign-in, Overview, Capacity Forecasts incl. Bandwidth, Security Events with AbuseIPDB status badges, Remediation Queue, Settings, Whitelist, Admin Users/Permissions/Config/Audit Log). |
| `frontend/lib/api.ts` | Typed REST client for all `/api/*` endpoints + JWT bearer injection + CSV download helper. |
| `frontend/lib/ws.ts` | Authenticated WebSocket client (`/ws/live?token=<jwt>`). |
| `frontend/components/charts/TelemetryChart.tsx` | Custom SVG chart supporting CPU/Memory/Latency/Bandwidth series, forecast overlay, 85% threshold line, and tooltips. |
| `backend/app/main.py` | FastAPI lifespan, DB startup check, background telemetry scheduler, ASGI dynamic blacklist middleware. |
| `backend/app/core/config.py` | Pydantic settings (DB pool tuning, external probe hosts, AbuseIPDB key/TTL, safety defaults, ML artifact dirs). |
| `backend/app/db/session.py` | SQLAlchemy 2 engine with PostgreSQL connection pooling (`DB_POOL_SIZE`, `DB_MAX_OVERFLOW`, `DB_POOL_RECYCLE_SEC`). |
| `backend/app/api/deps.py` | JWT verification, server-enforced RBAC (`require_permission`), and 60s-throttled `last_active_at` updates (NFR-05). |
| `backend/app/api/v1/dashboard.py` | Dashboard summary API with bounded telemetry query (`limit(240)`) and 3-second TTL in-memory cache (NFR-05). |
| `backend/app/api/v1/forecasts.py` | `GET /api/forecasts` returning 1-minute resampled history and genuine 8-step / 8-minute predictions for `cpu`, `memory`, `bandwidth`, `latency`, and `packet_loss`. |
| `backend/app/services/telemetry_service.py` | `psutil` CPU warm-up (`warmup_cpu_collector`), wrap-safe `throughput_mbps`, and bounded-threadpool external ICMP latency & packet-loss probing (`EXTERNAL_PROBE_HOSTS`). |
| `backend/app/services/forecast_service.py` | 1-minute bucket resampling with gap truncation (`max_gap_minutes=5`), CPU/Memory LSTM loaders, `bandwidth` mapping, and `trend-fallback-v1`. |
| `backend/app/services/threat_intel_service.py` | Async AbuseIPDB v2 client with TTL cache, HTTP 429 handling, and distinct `live` / `cached` / `rate_limited` / `private_ip` / `not_connected` / `error` statuses. |
| `backend/app/services/scheduler.py` | Lightweight single-loop background MAPE-K collector, warm-up call, and WebSocket broadcaster. |
| `models/lstm/training/train_cpu_real_lstm.py` | Safe real-data CPU LSTM retraining & promotion pipeline (1-min buckets, chronological per-segment splits, backup before promote). |
| `models/lstm/training/train_memory_lstm.py` | Multi-segment real-data Memory LSTM trainer with strict evidence & baseline gates. |

---

## 3. Prerequisites & Local Setup (Windows 10 / 11 PowerShell)

- **Docker Desktop** (PostgreSQL 16 via Docker Compose)
- **Python 3.11** (`py -3.11` with `backend/.venv`)
- **Node.js 20+** and **`pnpm`**

### Start PostgreSQL 16

```powershell
cd c:\Users\rimsh\OneDrive\Documents\NetGuard-AI
docker compose -f database\docker-compose.yml up -d
docker compose -f database\docker-compose.yml ps
```

### Start FastAPI Backend

```powershell
cd c:\Users\rimsh\OneDrive\Documents\NetGuard-AI\backend
# First time only: Copy-Item .env.example .env
.\.venv\Scripts\uvicorn.exe app.main:app --host 127.0.0.1 --port 8000
```

### Start Next.js Frontend

```powershell
cd c:\Users\rimsh\OneDrive\Documents\NetGuard-AI\frontend
# First time only: Copy-Item .env.example .env.local
pnpm start -H 127.0.0.1 -p 3000
```

Open **http://127.0.0.1:3000**.

---

## 4. Environment Configuration (`backend/.env.example`)

Key variables:
- `DATABASE_URL`, `DB_POOL_SIZE=10`, `DB_MAX_OVERFLOW=10`, `DB_POOL_RECYCLE_SEC=1800`
- `DEMO_MODE=false`, `DRY_RUN_MODE=true`, `HUMAN_APPROVAL_REQUIRED=true`
- `TELEMETRY_REFRESH_SEC=5`, `EXTERNAL_PROBE_HOSTS=1.1.1.1,8.8.8.8`, `EXTERNAL_PROBE_COUNT=3`, `EXTERNAL_PROBE_TIMEOUT_SEC=1.0`
- `ABUSEIPDB_API_KEY=` *(optional; keep empty if not configured)*, `ABUSEIPDB_TIMEOUT_SEC=4`, `ABUSEIPDB_CACHE_TTL_SEC=3600`

Never commit real `.env` files, JWT secrets, or API keys.

---

## 5. Seeded Development Accounts

Password for local development accounts: **`NetGuard!Demo2026`**

| Role | Email | Key Permissions |
| --- | --- | --- |
| **System Administrator** | `rimsha@netguard.local` | Full access (Users, Permissions, Policies, Whitelist, Audit Log, Approvals) |
| **NOC Analyst** | `eshal@netguard.local` | Overview, Capacity Forecasts, Load-balance approvals, **Security Events (view-only)**, no Audit Log |
| **SOC Analyst** | `ayesha@netguard.local` | Overview, Security Events, Containment approvals, **Capacity Forecasts (view-only)**, **Audit Log (view-only)** |

---

## 6. Safe ML Retraining Commands (Run Only After Collecting Data)

```powershell
cd c:\Users\rimsh\OneDrive\Documents\NetGuard-AI\backend

# Candidate real-data CPU LSTM (does NOT overwrite active model unless --promote AND all gates pass)
.\.venv\Scripts\python.exe ..\models\lstm\training\train_cpu_real_lstm.py

# Multi-segment real-data Memory LSTM (activates ONLY if gates & baseline superiority pass)
.\.venv\Scripts\python.exe ..\models\lstm\training\train_memory_lstm.py
```

---

## 7. Known Limitations & FYP-3 Future Work

- **CPU LSTM (`lstm-v1.0.0`)** remains synthetic-trained until 24–48+ hours (`>= 1,440` clean 1-min buckets) of non-saturated real telemetry are gathered and promoted.
- **Memory LSTM (`mem-lstm-v1.1.0`)** remains inactive (`trend-fallback-v1` active) pending longer contiguous real segments with `>= 20` 1-step and `>= 10` 8-min held-out points.
- **Latency / packet loss** use configurable external ICMP targets (`1.1.1.1,8.8.8.8`); if outbound ICMP is blocked or Windows denies raw sockets, values safely report `NULL` rather than fabricated zeros.
- **NFR-05 & AbuseIPDB live key**: Backend optimizations (pool tuning, 60s `last_active_at` throttle, bounded dashboard query, 3s TTL summary cache, AbuseIPDB TTL cache) have been implemented and require re-running performance/integration testing when desired.
- **Self-healing enforcement**: Load-balancing and firewall containment remain simulated / dry-run by default for safety.
