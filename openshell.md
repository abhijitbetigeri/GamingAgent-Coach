# OpenShell Integration — ReplaySense

OpenShell (NVIDIA Agent Toolkit) is the sandbox and audit layer that enforces the "LOCAL ONLY · NO CLOUD" guarantee at runtime.

## What OpenShell Does

| Capability | Effect in ReplaySense |
|---|---|
| **Network policy** | Blocks any non-`localhost` endpoint — zero egress guaranteed |
| **Filesystem scope** | Write access limited to project directory |
| **Audit log** | Every inference event timestamped, append-only JSONL |
| **Endpoint verification** | Model calls rejected before dispatch if non-local |
| **Violation logging** | Egress attempts logged with reason + blocked |

## The 8 Integration Points

### 1. `agent.py` — Model Call Audit
```python
_sandbox.verify_local_endpoint(endpoint)   # raises ValueError if non-local
_sandbox.log_model_call(
    endpoint=endpoint,
    model=MODEL_NAME,
    prompt_chars=sum(len(m.get("content", "")) for m in messages),
)
```

### 2. `rag.py` — Embedding Audit
```python
_sandbox.verify_local_endpoint(embed_url)
_sandbox.log_embed_call(endpoint=embed_url, model="nomic-embed-text", text_chars=len(text))
```

### 3. `live_loop.py` — GSI Poll Audit
```python
_sandbox.log_gsi_poll(url, ok=True)   # or ok=False on connection error
```

### 4. `memory.py` — Memory Write Audit
```python
_sandbox.log_memory_write(match_id, str(path))
```

### 5. `app.py` — Live Dashboard
- **Sidebar panel**: Model calls count, violations blocked, "All local ✅"
- **Audit tab**: Auto-refreshes every 3 seconds, shows last 20 events

### 6. `launch.sh` — Sandbox Launch
```bash
python openshell_sandbox.py write-policy
python openshell_sandbox.py launch -- streamlit run app.py
```

### 7. `openshell_policy.json` — Policy Config
```json
{
  "network": { "allow": ["localhost", "127.0.0.1", "::1"], "deny": ["*"] },
  "filesystem": { "write": ["./"] }
}
```
Git-ignored — never committed.

### 8. `audit_log.jsonl` — Audit Trail
Example events:
```jsonl
{"event": "model_call", "endpoint": "http://localhost:8642/v1/chat/completions", "model": "hermes", "prompt_chars": 4821, "timestamp": 1718123456.789}
{"event": "embed_call", "endpoint": "http://localhost:11434/api/embeddings", "model": "nomic-embed-text", "text_chars": 312, "timestamp": 1718123457.001}
{"event": "gsi_poll", "url": "http://localhost:53000/latest", "ok": true, "timestamp": 1718123458.223}
{"event": "memory_write", "match_id": "demo_match_001", "path": "./episodic_memory/demo_match_001.json", "timestamp": 1718123460.445}
```

## Graceful Degradation

Every integration is wrapped in `try/except`:

```python
try:
    import openshell_sandbox as _sandbox
except Exception:
    _sandbox = None
```

If OpenShell is not installed (e.g., during Mac development), all inference continues normally — the audit is additive, never a hard dependency.

## Live Audit Dashboard

The Streamlit `app.py` includes a real-time audit panel at the bottom of the page that auto-refreshes every 3 seconds and displays:
- Total model calls
- Total violations blocked
- Local-only status indicator
- Last 20 audit events as a table

This is a demo-ready feature — judges can watch the audit log update in real time during a live match to verify zero cloud egress.
