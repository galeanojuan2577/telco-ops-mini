# TelcoOps-Mini — AGENTS.md

Two independent subprojects in one repo. Know which one you're working on.

## Subprojects & entrypoints

| Target | Command | Port |
|---|---|---|
| Desktop GUI (FreeSimpleGUI) | `python -m src.main` | — |
| Web API (FastAPI + uvicorn) | `python -m uvicorn src.api.main:app --host 0.0.0.0 --port 8000` | 8000 |
| Web GUI (React 19 + Vite) | `cd web-gui && npm run dev` | 5173 |
| All services (Docker) | `docker compose up` | — |

The web GUI at `web-gui/` is a separate project: React 19, TypeScript 6, Vite 8, Tailwind 3, react-force-graph-2d, framer-motion, lucide-react, axios. Hardcoded API base to `http://localhost:8000` at `web-gui/src/AppNuevo.tsx:7`.

## Python project conventions

- Import path is `src.xxx` — package is installed editable via `pip install -e ".[dev]"`
- Formatter: `black` (line-length 88); linter: `ruff` (select E,F,W,I). Run: `black src/ && ruff check src/`
- Type hints required on all public functions. Docstrings: Google style.
- Code in English, commit messages in Spanish.

## Persistence (ZODB — not SQL)

- All data stored as ZODB `Persistent` objects in `data/Data.fs`
- Every operation goes through `src/db.py` — never call ZODB directly elsewhere
- `with_retry(fn)` opens a fresh connection inside each retry and passes `conn` to `fn`
- ZODB lock file `data/Data.fs.lock` must be cleaned on unclean shutdown (handled by `start.sh`)
- Test in-memory: use the `memory_db` fixture from `tests/conftest.py` (MappingStorage)

## Concurrency model (hard constraints)

- **GUI main thread** (`FreeSimpleGUI`) never does blocking I/O
- All slow operations go to worker threads, results via `queue.Queue` through `src/bridge.py`
- Monitor uses **asyncio** (`src/monitor.py`)
- Backups use **APScheduler** thread (`src/backup.py`)
- LLM calls use **threading** (`src/llm.py`) — never call Ollama from anywhere else
- LLM streaming uses `threading.Event` for cancellation; responses carry `request_id` — GUI must discard stale chunks

## Hard rules (from CLAUDE.md)

1. Only `src/llm.py` talks to Ollama, and only `client_window.py` calls `llm.py`
2. Only `src/db.py` touches ZODB — all layers route through it
3. Model is `qwen2.5:0.5b` — keep in sync across `llm.py`, `docker-compose.yml`, `.env.example`
4. `import FreeSimpleGUI as sg` — NOT `PySimpleGUI` (the commercial fork requires a license)
5. Ticket load balancing counts open tickets from `root["tickets"]`, never from `User.active_tickets`

## Testing

```bash
pytest -v tests/              # all tests (in-memory ZODB, no external deps)
pytest tests/test_file.py::test_name -v   # single test
```

All tests use `memory_db` fixture — no network, containers, or files needed. Conftest patches `src.db._db` with fresh `MappingStorage` per test.

## API quirks

- FastAPI app lives at `src/api/main.py`, NOT a separate `api/` package
- CORS wide-open (`allow_origins=["*"]`) — for development only
- `GET /inventory/topology` returns nodes+edges (ZODB query, not the NetworkX topology module)
- `GET /topology/graph` returns NetworkX-based graph data (`src/topology.py`)
- Mock device server on port 18001 (simple HTTP 200 responder)

## Operational notes

- `./start.sh` — kills stale port 18001, cleans ZODB locks, optionally starts Ollama, then `python -m src.main`
- `./start.sh --fresh` — same + deletes entire database
- `python scripts/export_state.py` — packages code + data + backups into ZIP for transport
- Backups go to `backups/telco_backup_*.tar.gz`, max 10 kept (pruning in `src/backup.py`)
- Devices defined in `inventory.yaml` — each has `host`, `port`, `owner_client`, `uplink_id`, `services`, `links`
- `.env` is gitignored; copy from `.env.example`. Never commit secrets.

## Directory layout (key paths)

```
src/
├── main.py              # Desktop GUI entrypoint
├── api/main.py          # FastAPI web API entrypoint
├── db.py                # ZODB connection (single gate)
├── llm.py               # Ollama client (single gate)
├── topology.py          # NetworkX graph operations
├── gui/                 # FreeSimpleGUI windows
tests/
├── conftest.py          # memory_db fixture
web-gui/                 # Independent React project
├── src/AppNuevo.tsx     # Main web app component
inventory.yaml           # Device/link definitions
```

## Existing instruction files

- `CLAUDE.md` — comprehensive architecture, rules, and conventions (maintained by architect agent)
- `memory.md` — detailed decision log (DA-001 through DA-017), bug history, session logs
- `README.md` — user-facing docs, demo scenarios, full env table
