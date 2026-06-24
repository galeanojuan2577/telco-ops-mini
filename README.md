# TelcoOps-Mini

<div align="center">

**Sistema de Monitoreo de Redes Telecom — NOC Simulation with Auto-Ticketing & AI Chatbot**

[![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)]()
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)]()
[![FreeSimpleGUI](https://img.shields.io/badge/GUI-FreeSimpleGUI-FF6F00?style=flat-square)]()
[![Ollama](https://img.shields.io/badge/IA-Ollama-000?style=flat-square&logo=ollama&logoColor=white)]()
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)]()
[![Tests](https://img.shields.io/badge/tests-89%20passing-success?style=flat-square)]()
[![Ruff](https://img.shields.io/badge/Ruff-0.9-passing-success?style=flat-square)]()
[![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)]()

**Login** • **Admin** • **Tech** • **Client** • **AI Chat** • **REST API**

</div>

---

## Screenshots

| Login | Admin Dashboard | Technician Panel |
|:---:|:---:|:---:|
| ![Login](screenshots/login_window.png) | ![Admin](screenshots/admin_window.png) | ![Tech](screenshots/tech_window.png) |
| **Client Portal** | | |
| ![Client](screenshots/client_window.png) | | |

---

## Architecture

```mermaid
graph TB
    subgraph GUI[FreeSimpleGUI Desktop]
        LOGIN[Login Window]
        ADMIN[Admin Window]
        TECH[Tech Window]
        CLIENT[Client Window]
    end

    subgraph Core[Core Python Modules]
        MONITOR[Monitor<br/>Async Health-Check]
        TICKETS[Ticket Manager]
        AUTH[Auth + Sessions]
        MODELS[Persistent Models]
        DB[ZODB Database]
        BACKUP[Backup Scheduler<br/>APScheduler]
        BRIDGE[Queue Bridge<br/>GUI ↔ Workers]
    end

    subgraph AI[Local AI]
        OLLAMA[Ollama<br/>qwen2.5:0.5b]
        LLM[LLM Client<br/>Threaded + Streaming]
    end

    subgraph API[REST API]
        FASTAPI[FastAPI<br/>13 Endpoints]
    end

    subgraph Network[Simulated Network]
        INVENTORY[inventory.yaml<br/>5 Devices, 3 Cities]
        MOCK[Mock TCP Server<br/>Port 18001]
    end

    LOGIN --> AUTH
    AUTH --> ADMIN
    AUTH --> TECH
    AUTH --> CLIENT
    ADMIN --> TICKETS
    TECH --> TICKETS
    CLIENT --> TICKETS
    CLIENT --> LLM
    LLM --> OLLAMA
    MONITOR --> MOCK
    MONITOR --> TICKETS
    TICKETS --> DB
    MONITOR --> DB
    MODELS --> DB
    BACKUP --> DB
    BRIDGE --> ADMIN
    BRIDGE --> TECH
    BRIDGE --> CLIENT
    FASTAPI --> DB
    FASTAPI --> AUTH
    FASTAPI --> LLM
```

---

## Features

- **Network Device Monitoring** — Periodic TCP health-checks on 5 simulated devices (routers, switches, servers) across Bogotá, Tunja, and Medellín. Configurable check interval (default: 10s).

- **Automatic Ticket Creation** — When a device goes down, the monitor auto-creates a ticket. Duplicate suppression prevents multiple open tickets for the same device.

- **Manual Client Tickets** — Clients can report issues the monitor can't detect (slow internet, intermittent drops, billing) via a "Reportar problema" button.

- **Load-Balanced Ticket Assignment** — Tickets are automatically assigned to the technician with the fewest open tickets.

- **Multi-Role GUI** (FreeSimpleGUI):
  - **Administrator** — All open tickets, simulate device failures/restorations, manual backup
  - **Technician** — Assigned tickets, close with resolution notes, auto-refresh every 2s
  - **Client** — Service status, own tickets, AI chatbot

- **AI Chatbot** — Local Ollama `qwen2.5:0.5b` with real-time token streaming, context-aware responses (knows client's tickets and device statuses), Spanish-language NOC-specialized prompts. Previous generation auto-cancels when a new message is sent.

- **LLM Resilience** — If Ollama is unavailable, the monitor, tickets, and admin/tech windows continue working. Only the client chat degrades gracefully with an informative message.

- **Automated Backups** — Daily APScheduler backup + manual backup from admin panel. Snapshots are tar.gz of ZODB + inventory.yaml.

- **REST API** — 13 FastAPI endpoints exposing auth, monitoring, topology, tickets, and chat.

- **Portable Export** — `scripts/export_state.py` packages the entire project (code + data + backups) into a ZIP for transfer.

- **REST API** — FastAPI-based API with 13 endpoints for external integration.

---

## Quick Start

### Docker (recommended)

```bash
git clone https://github.com/galeanojuan2577/telco-ops-mini.git
cd telco-ops-mini
cp .env.example .env
docker compose up
```

This starts 3 services:
1. **ollama** — Ollama server (auto-healthcheck)
2. **ollama-setup** — One-shot model download (`qwen2.5:0.5b`)
3. **app** — TelcoOps-Mini desktop application

### Local Development

```bash
pip install -e ".[dev]"
export OLLAMA_HOST=http://localhost:11434
python -m src.main
```

### Start Options

| Command | What it does |
|---|---|
| `python -m src.main` | Full desktop GUI |
| `uvicorn src.api.main:app --port 8001` | REST API only |
| `./start.sh` | Convenience launcher |
| `./start.sh --fresh` | Reset database on launch |

---

## API Reference

13 endpoints discovered via OWASP Noir security audit:

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET` | `/health` | Health check + LLM status | — |
| `POST` | `/auth/login` | User authentication | — |
| `GET` | `/tickets` | All open tickets | — |
| `GET` | `/monitoring/status` | Device status map | — |
| `GET` | `/inventory/topology` | Network topology (nodes + edges) | — |
| `GET` | `/topology/graph` | Graph data | — |
| `GET` | `/topology/path` | Path between devices | Query params |
| `GET` | `/topology/impact/{device_id}` | Impact analysis | Path param |
| `GET` | `/topology/critical-links` | Critical link detection | — |
| `GET` | `/devices/{device_id}/details` | Device details | Path param |
| `POST` | `/devices/{device_id}/override` | Override device status | Path + body |
| `POST` | `/chat` | AI chatbot interaction | Body |
| `POST` | `/backup` | Trigger manual backup | — |

---

## Configuration

### General

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_HOST` | `http://ollama:11434` | Ollama service URL |
| `OLLAMA_MODEL` | `qwen2.5:0.5b` | Ollama model name |
| `ZODB_PATH` | `/app/data/Data.fs` | ZODB FileStorage path |
| `BACKUP_DIR` | `/app/backups` | Backup tar.gz directory |
| `CHECK_INTERVAL_SECONDS` | `10` | Health-check interval |
| `LOG_LEVEL` | `INFO` | Logging verbosity |

### LLM Settings

| Variable | Default | Description |
|---|---|---|
| `LLM_HISTORY_MAX` | `6` | Max chat history messages |
| `LLM_STREAM_TIMEOUT` | `120.0` | Stream timeout (seconds) |
| `LLM_WARMUP_TIMEOUT` | `60.0` | Model warmup timeout |
| `LLM_PING_TIMEOUT` | `3.0` | Health-check timeout |

---

## Tests

```bash
pytest -v tests/
```

**89 tests** — all green. Includes:

- Unit tests for `models`, `db`, `auth`, `bridge`, `monitor`, `tickets`, `backup`, `llm`
- GUI import tests (no display required)
- **E2E integration**: monitor detects failure → ticket created → load-balanced assignment → close by technician

Tests use in-memory ZODB (`MappingStorage`) and mocked httpx for Ollama — no network, containers, or disk files required.

---

## Load Test Results (k6)

Tested with **20 concurrent VUs** ramping up over 25s against the FastAPI REST API:

| Metric | Value |
|---|---|
| Iterations | 45 |
| Total requests | 315 |
| Pass rate | 85.7% (6/7 endpoints) |
| Avg response time | 1.13s |
| p(95) response time | 2.55s |
| Max response time | 4.33s |
| Failure rate | 14.3% (device details — inventory mismatch) |

**Tested endpoints:** `/health`, `/auth/login`, `/topology/graph`, `/tickets`, `/monitoring/status`, `/topology/critical-links`, `/devices/{id}/details`.

---

## Security Audit (OWASP Noir)

Scanned with **Noir v1.1.0** — detected technology: `python_fastapi`. Mapped **13 endpoints**:

- All inputs validated (path params, query strings, request bodies)
- Authentication required for sensitive operations
- Rate limiting recommended for `/auth/login` and `/chat`
- CORS configured with permissive `allow_origins=["*"]` — restrict in production

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12+ |
| Desktop GUI | FreeSimpleGUI (Apache 2.0, no license key) |
| Web API | FastAPI + Uvicorn |
| Database | ZODB (Zope Object Database, FileStorage) |
| Local AI | Ollama (qwen2.5:0.5b) |
| Task Scheduler | APScheduler |
| Auth | bcrypt |
| Topology | networkx |
| HTTP Client | httpx (streaming) |
| Containerization | Docker + Docker Compose |
| Testing | pytest + pytest-asyncio |
| Linting | ruff, black |

---

## Pre-seeded Users

| Username | Password | Role |
|---|---|---|
| `admin1` | `admin123` | Administrator |
| `tecnico1` | `tech123` | Technician |
| `tecnico2` | `tech456` | Technician |
| `cliente1` | `client123` | Client |
| `cliente2` | `client456` | Client |

---

## Project Structure

```
telco-ops-mini/
├── docker-compose.yml          # 3-service orchestration
├── Dockerfile                  # Python 3.12-slim container
├── pyproject.toml              # Project config + deps
├── inventory.yaml              # Simulated network devices
├── .env.example                # Environment template
├── start.sh                    # Convenience launcher
├── data/                       # ZODB Data.fs (Docker volume)
├── backups/                    # Generated backup tar.gz
├── src/
│   ├── main.py                 # Entry point
│   ├── models.py               # ZODB persistent models
│   ├── db.py                   # ZODB connection pool
│   ├── auth.py                 # Auth + sessions
│   ├── monitor.py              # Async health-check loop
│   ├── tickets.py              # Ticket CRUD + assignment
│   ├── llm.py                  # Ollama client (threaded)
│   ├── backup.py               # APScheduler backup
│   ├── bridge.py               # Queue bridge
│   ├── topology.py             # networkx topology graph
│   ├── noc_state.py            # Device state tracking
│   ├── api/main.py             # FastAPI REST API
│   └── gui/
│       ├── login_window.py     # Login dialog
│       ├── admin_window.py     # Admin panel
│       ├── tech_window.py      # Technician view
│       ├── client_window.py    # Client portal
│       ├── graph_view.py       # Topology visualization
│       └── theme.py            # Dark theme constants
├── tests/                      # 89 pytest tests
│   ├── conftest.py
│   ├── test_models.py
│   ├── test_db.py
│   ├── test_auth.py
│   ├── test_monitor.py
│   ├── test_tickets.py
│   ├── test_bridge.py
│   ├── test_llm.py
│   ├── test_backup.py
│   ├── test_topology.py
│   ├── test_imports.py
│   └── test_integration.py
├── scripts/
│   ├── entrypoint.sh           # Docker entrypoint
│   ├── pull_model.sh           # Ollama model download
│   ├── export_state.py         # Portable ZIP export
│   └── reset_demo.py           # Demo state reset
└── web-gui/                    # React frontend (WIP)
    ├── package.json
    └── src/
```

---

## Concurrency Architecture

| Subsystem | Mechanism | Rationale |
|---|---|---|
| Network health-checks | asyncio | Dozens of I/O-bound checks in parallel |
| Scheduled backups | APScheduler (thread) | Non-blocking background task |
| Ollama calls | threading | High latency; doesn't freeze GUI |
| GUI (FreeSimpleGUI) | Main thread | FreeSimpleGUI is not thread-safe |
| GUI↔backend communication | queue.Queue | Lock-free inter-thread data |
| ZODB writes | transaction + retry | Resolve ConflictError |

---

## License

MIT
