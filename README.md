# ReplaySense — Dell × NVIDIA Hackathon

> *Cloud coaches see your strategy. We don't.*

Local-first, self-evolving AI coach for competitive Dota 2 — powered by **Nemotron 120B** on **NVIDIA GB10 Grace Blackwell**. Zero cloud calls. Zero latency. Complete data privacy.

Built at the **Dell × NVIDIA "Local AI on Dell Pro Max with GB10"** Hackathon, June 2026.

---

## 📦 Project Materials

| Resource | Link |
|---|---|
| 🎮 **Main Repo (code)** | [github.com/francolinx/morphling-coach-nvidia](https://github.com/francolinx/morphling-coach-nvidia) |
| 📊 **Pitch Deck** | [Google Slides](https://docs.google.com/presentation/d/1xJVXCLqSx41y1Yr7Zh32k_3xrvwVjTMl/edit) |
| 📝 **Blog Post** | [blog.md](./blog.md) |
| 🏗️ **Architecture Doc** | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| 🔒 **OpenShell Integration** | [openshell.md](./openshell.md) |

---

## 🧠 What Is ReplaySense?

ReplaySense analyzes your Dota 2 matches using a 120B-parameter AI model running **entirely on your local machine**. It reads live game state via Dota 2's built-in GSI API, retrieves relevant strategy from a local knowledge base, and produces structured coaching across six sections — lane review, deaths, item timing, draft counter-play, practice goals, and a running memory note.

Every match is stored in episodic memory, so the coaching improves with each session.

---

## ⚡ NVIDIA Stack

| Component | Role |
|---|---|
| **Nemotron 3 Super 120B-A12B-NVFP4** | Primary model — fits in 128GB GB10 unified memory |
| **NemoClaw** (`nemohermes`) | One-command stack installer for GB10 |
| **Hermes** (NousResearch) | Self-improving agent with skills + memory loop |
| **OpenShell** (NVIDIA Agent Toolkit) | Sandbox + audit layer — blocks non-local endpoints |
| **GB10 Grace Blackwell** | 128GB unified memory — only platform that fits 120B locally |

---

## 🏗️ Architecture

```
Dota 2 GSI  →  live_loop.py  →  agent.py (Hermes)  →  Nemotron 120B  →  Streamlit
                                     ↑                        ↑
                              ChromaDB RAG            OpenShell Audit
                              Episodic Memory
```

---

## 🔒 OpenShell Integration Summary

OpenShell is integrated at 8 points across the codebase:

- **`agent.py`** — verifies endpoint is local + logs every model call
- **`rag.py`** — verifies endpoint + logs every embedding call
- **`live_loop.py`** — logs every GSI poll (ok/fail)
- **`memory.py`** — logs every episodic memory write
- **`app.py`** — live OpenShell status panel + auto-refreshing audit dashboard in Streamlit
- **`launch.sh`** — all processes launched inside the OpenShell sandbox
- **`openshell_policy.json`** — network + filesystem policy
- **`audit_log.jsonl`** — append-only JSONL audit trail of all events

All integrations degrade gracefully — if OpenShell isn't running, inference continues uninterrupted.

---

## 🚀 Quick Start (GB10)

```bash
git clone https://github.com/francolinx/morphling-coach-nvidia
cd morphling-coach-nvidia
pip install -r requirements.txt

# Model via Ollama (quick start)
ollama pull nemotron-mini

export REPLAYSENSE_MODEL_URL="http://localhost:11434/api/chat"
export REPLAYSENSE_MODEL_NAME="nemotron-mini"

./launch.sh
# → http://localhost:8501
```

---

## 💼 Enterprise Use Cases

- **Esports organizations** — on-prem coaching with zero strategy exposure
- **Game publishers** — built-in coaching SDK that increases player retention
- **Broadcast & scouting** — real-time AI commentary from live game state
- **Gaming academies** — near-zero per-session cost vs. cloud APIs

---

## 👥 Team

- **Franco Lin** — [@francolinx](https://github.com/francolinx)
- **Abhijit Betigeri** — [@abhijitbetigeri29](https://github.com/abhijitbetigeri29)

---

*Stack: Nemotron 120B · NemoClaw · Hermes · OpenShell · ChromaDB · Streamlit · Dota 2 GSI*
