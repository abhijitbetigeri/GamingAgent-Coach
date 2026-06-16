# ReplaySense — Architecture Overview

## System Overview

ReplaySense is a local-first, self-evolving AI coach for competitive Dota 2. Every component runs on a single Dell Pro Max with GB10 (NVIDIA Grace Blackwell, 128 GB unified memory). No cloud services, no external APIs, no telemetry.

---

## Hardware Platform

**Dell Pro Max with GB10 (NVIDIA Grace Blackwell)**
- 128 GB unified memory (CPU + GPU share the same pool)
- First consumer-class platform to fit Nemotron 120B in memory
- NVFP4 precision supported natively by Blackwell tensor cores
- Always-on enterprise cooling — suitable for persistent coaching loops

---

## Data Flow

```
┌──────────────────┐
│   Dota 2 Client  │
│  (Game running)  │
└────────┬─────────┘
         │ GSI push (HTTP POST)
         ▼
┌──────────────────┐
│  gsi_server.py   │  Flask receiver on :53000
│  (live_loop.py)  │  Phase detection, event trigger
└────────┬─────────┘
         │
         ▼
┌──────────────────────────────────┐
│           agent.py               │
│  ┌─────────────┐  ┌───────────┐  │
│  │  RAG lookup │  │ Episodic  │  │
│  │  (rag.py)   │  │ Memory    │  │
│  │  ChromaDB   │  │ memory.py │  │
│  └─────────────┘  └───────────┘  │
└────────┬─────────────────────────┘
         │ OpenAI-compatible API call
         ▼
┌──────────────────┐        ┌──────────────────┐
│  Hermes Agent    │   or   │  Ollama           │
│  :8642/v1        │        │  :11434/api/chat  │
│  (via NemoClaw)  │        │  (fallback)       │
└────────┬─────────┘        └────────┬──────────┘
         │                           │
         └──────────┬────────────────┘
                    ▼
         ┌──────────────────┐
         │  Nemotron 120B   │  Primary
         │  nemotron-mini   │  Fallback
         │  gemma4          │  Fallback
         └──────────┬───────┘
                    │
                    ▼
         ┌──────────────────┐
         │  Streamlit app   │  :8501
         │  (app.py)        │
         │  Tab A: coaching │
         │  Tab B: live     │
         │  Sidebar: audit  │
         └──────────────────┘
         
All paths monitored by OpenShell sandbox (openshell_sandbox.py)
Audit trail → audit_log.jsonl
```

---

## Component Reference

### `agent.py` — Coaching Engine
- Auto-detects endpoint type from `REPLAYSENSE_MODEL_URL`
- Supports Hermes/OpenAI-compatible (`:8642/v1`) and Ollama (`:11434/api/chat`)
- Builds 6-section structured coaching prompt
- Folds episodic memory context into every prompt
- OpenShell: verifies endpoint is local + logs every model call

### `app.py` — Streamlit Dashboard
- Tab A: Upload match JSON → coaching output
- Tab B: Live game feed (real GSI or cached timeline)
- Sidebar: OpenShell status panel (calls, violations, local ✅)
- Bottom: Auto-refreshing audit event table

### `live_loop.py` — Live Game Layer
- Polls GSI server at configurable interval
- Builds cached timeline from `demo_match.json` for offline demo
- Triggers coaching on phase boundaries (0-3 / 3-6 / 6-10 min)
- OpenShell: logs every GSI poll

### `rag.py` — Semantic Retrieval
- ChromaDB vector store, indexed from `corpus/` on first run
- nomic-embed-text via Ollama for local embeddings
- Top-K retrieval with matchup coverage guarantee
- OpenShell: verifies embedding endpoint + logs every call

### `memory.py` — Episodic Memory
- Stores each session as `episodic_memory/<match_id>.json`
- `build_memory_context()` summarizes last N sessions for prompt injection
- Tracks: last-hits@10, early deaths, GPM, recurring mistake themes
- OpenShell: logs every memory write

### `openshell_sandbox.py` — Sandbox Module
- `POLICY` dict: allowed networks, allowed write paths
- `write_policy()` → `openshell_policy.json`
- `verify_local_endpoint()` → raises `ValueError` on non-local URL
- `log_*()` functions → append to `audit_log.jsonl`
- `get_audit_events()` / `get_audit_summary()` → Streamlit dashboard feed
- All functions degrade gracefully if OpenShell not installed

### `gsi/gsi_server.py` — GSI Receiver
- Flask server on `:53000`
- Stores latest game state in memory
- `/latest` endpoint returns current state as JSON
- Gracefully handles missing or malformed GSI payloads

### `launch.sh` — One-Command Launcher
- Writes OpenShell policy
- Starts GSI server in background
- Launches Streamlit inside OpenShell sandbox

---

## Models

| Model | Params | Backend | URL | Use |
|---|---|---|---|---|
| Nemotron 3 Super 120B-A12B-NVFP4 | 120B (12B active) | Hermes/NIM | :8642/v1 | Primary |
| nemotron-mini | 4B | Ollama | :11434/api/chat | Fast fallback |
| gemma4 | ~9B | Ollama | :11434/api/chat | Alt fallback |
| nomic-embed-text | — | Ollama | :11434/api/embeddings | Embeddings |

---

## Corpus

21 Markdown strategy documents in `corpus/`:

- `general/` — Morphling overview, abilities, attribute split mechanics
- `laning_0_3min/` — Opening lane, pull patterns, rune contests
- `laning_3_6min/` — Trade windows, kill setup, power spikes
- `laning_6_10min/` — Lane → mid-game transition, tower timing
- `matchups/` — vs. Shadow Fiend, Invoker, Lina, Storm Spirit, Doom, Viper, etc.
- `items/` — Core build order, situational items, timing windows

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `REPLAYSENSE_MODEL_URL` | `http://localhost:8642/v1` | LLM endpoint |
| `REPLAYSENSE_MODEL_NAME` | `hermes` | Model identifier |
| `REPLAYSENSE_API_KEY` | `""` | Bearer token for Hermes |
| `REPLAYSENSE_TIMEOUT` | `180` | Per-request timeout (s) |
| `REPLAYSENSE_GSI_URL` | `http://localhost:53000/latest` | GSI server URL |

---

## Key Design Decisions

**Why raw `requests` and not an OpenAI SDK?**
SDK adds a cloud dependency by default and pulls in auth flows we don't need. Raw `requests` keeps the code explicit and auditable — every endpoint is a string we can inspect.

**Why degrade gracefully everywhere?**
During development on a Mac, OpenShell isn't installed and Hermes isn't running. Wrapping every import in `try/except` and every integration in a null-check meant we could develop and test the full pipeline without the full stack running. This also means the demo never crashes due to a missing optional component.

**Why structured 6-section output?**
Unstructured LLM coaching output is hard to parse in a dashboard and hard for players to act on. Forcing structure (via system prompt) makes the coaching scannable, comparable across sessions, and parseable for the memory layer.

**Why episodic memory as flat JSON?**
No DB dependency. Files survive across restarts, are human-readable, easy to back up, and work offline. The coaching is already doing semantic reasoning via the LLM — we don't need a vector store for memory retrieval, just a short summary string.
