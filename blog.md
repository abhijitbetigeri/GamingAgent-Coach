# How Team Morph Built a Self-Evolving AI Coach That Never Phones Home

*Built at the Dell × NVIDIA "Local AI on GB10 Grace Blackwell" Hackathon — June 2026*  
*By Franco & Abhijit — Team Morph*

---

🎬 **[Watch the Live Demo on YouTube](https://www.youtube.com/watch?v=rm7_CjpMPzA)**  
💻 **[GitHub Repo](https://github.com/francolinx/morphling-coach-nvidia)**  
📊 **[Pitch Deck](https://docs.google.com/presentation/d/1xJVXCLqSx41y1Yr7Zh32k_3xrvwVjTMl/edit)**

---

## Gaming Is Brutally Competitive. Coaching Tools Are Broken.

Dota 2 is one of the most complex competitive games ever made. With 120+ heroes, patch-level meta shifts every few weeks, and matches that reward split-second decisions accumulated over 40 minutes, the skill ceiling is enormous. Players who want to improve need specific, data-driven coaching — not "last-hit more" from a YouTube video, but real-time, match-specific analysis that actually knows what they did wrong at the 7-minute mark.

AI can do that. The problem is every tool that claims to do it ships your data to a server you don't control:

- **Cloud = Data Leak.** Your replays, strategies, and micro-patterns are sent to third-party servers. Esports teams — whose entire competitive edge lives in their strategies and scrim footage — simply can't accept that.
- **High Latency.** Cloud round-trips add 2–8 seconds. Real-time coaching during a live match requires sub-second response. That's not a cloud problem you can optimize your way out of.
- **Pay-Per-Query.** API costs make always-on coaching financially unviable for individual players and small teams.

We are **Team Morph** — Franco and Abhijit — and we built **ReplaySense** to fix all three problems at once. The coach stays on the box. All of it.

---

## What Is ReplaySense?

ReplaySense is a local-first, self-evolving AI coach for competitive gaming — starting with Dota 2. It runs entirely on a **Dell Pro Max with GB10 (NVIDIA Grace Blackwell, 128 GB unified memory)** — the first consumer-class machine that can fit a 120-billion-parameter model in memory without a single cloud call.

Here's what "local-first" actually means in practice:

- **Dota 2 pushes live game state** to the box via its built-in Game State Integration (GSI) API at `localhost:53000` — real telemetry, every few seconds, including player stats, hero state, gold, last hits, deaths, and game clock
- **A Hermes agent** retrieves relevant strategy from a 21-document Morphling knowledge base using ChromaDB semantic search
- **Nemotron 3 Super 120B** generates structured, numbered coaching across multiple sections — lane review, death analysis, item timing, team fight execution, draft counter-play, and practice goals
- **Every match is remembered** in a local JSON episodic memory store so the next coaching session is smarter than the last
- **OpenShell** (NVIDIA Agent Toolkit) sandboxes the entire inference pipeline and blocks any attempt to call a non-local endpoint

Zero data leaves the machine. Zero cloud API calls. Zero latency from a round-trip to a data center.

---

## Seeing It Work: A Real Match

The best way to understand ReplaySense is to see what it actually produces. During our demo we ran a real Dota 2 match as **Morphling mid** on patch 7.41b. The result was a loss — **KDA 3/6/3, GPM 480 / XPM 520, 31 last hits at 10 minutes**. Not a great game. Exactly the kind of game where coaching matters most.

The GSI server was pulling live structured JSON directly off the GB10 box — real matchId, real player slot, real gold figures:

```json
{
  "game_state": "DOTA_GAMERULES_STATE_POST_GAME",
  "matchId": "BB52479265",
  "player": {
    "activity": "playing",
    "deaths": 1,
    "gold": 978,
    "gpm": 177,
    "last_hits": 3,
    "xpm": 79
  }
}
```

ReplaySense turned that raw data into coaching you can actually act on:

**Lane Phase Review** — *"You finished the lane with 31 last hits at 10:00 against a Viper — that is roughly 20 CS short of the 50+ benchmark a Morphling mid wants by the 10-minute mark on patch 7.41b. The split between 17 CS at 5:00 and 31 at 10:00 tells the story: the early window was passable, but you bled tempo in the 5–10 minute stretch, almost certainly because of the two deaths inside the laning phase."*

**Death Analysis** — Three deaths, each analysed with the specific mistake and what to do differently:
- *Death 1 at 3:33, killed by Viper (209 HP before):* overextended with no escape available, Waveform already on cooldown
- *Death 2 at 7:00, killed by Pudge in the enemy jungle:* solo warding in enemy territory with no vision of Pudge
- *Death 3 at 18:40, Roshan pit, no BKB:* engaging Roshan with no Black King Bar against a lineup with multiple disable chains

**Item Timing** — *"The single most impactful miss is Manta Style — it never came online. For Morphling, Manta is not a luxury item; it is the spike that converts you from a fragile farmer into a fight-relevant core."*

**Team Fight Execution** — *"The 16:20 fight (lost, your line 0/1/1) is the clearest example of the pattern: you engaged before Manta. Morphling's entire teamfight identity is built on the Manta + Ethereal Blade / Morph tempo."*

This is the level of specificity that makes ReplaySense different from a chatbot. The model isn't guessing — it's grounded in the actual match data, the actual death timestamps, and the actual item timings from the GSI feed.

---

## The NVIDIA Stack That Makes It Possible

We used four pieces of the NVIDIA local AI stack. Here's what each one actually does in the project:

### 1. Nemotron 3 Super 120B-A12B-NVFP4

This is the model at the center of everything. At 120B total parameters with a Mixture-of-Experts architecture (only 12B active per token), it fits in 128 GB of unified memory and produces first-token latency under one second on GB10.

The NVFP4 precision format is purpose-built for Blackwell. It's not a quantized version of a bigger model — it's a format that takes full advantage of the hardware's tensor cores while keeping reasoning quality high enough for nuanced coaching.

For context: a consumer GPU tops out around 24–80 GB VRAM, limiting you to 7–13B parameter models. GB10 runs the 120B model that would otherwise require a multi-GPU server cluster.

### 2. NemoClaw (`nemohermes`)

One command on a fresh GB10 box. NemoClaw bootstraps NIM containers, Hermes, OpenShell, and all dependencies in a single shot. For a hackathon — or for an esports team IT department — repeatable setup across any Dell Pro Max box is a serious operational advantage.

### 3. Hermes Agent (NousResearch)

Hermes is a self-improving agent framework with a skills-and-memory loop. In ReplaySense, Hermes wraps Nemotron 120B and exposes an OpenAI-compatible API on `:8642`. Our `agent.py` auto-detects the endpoint type from the URL and falls back to Ollama on `:11434` if Hermes isn't running — so the demo never fails even during development.

### 4. OpenShell (NVIDIA Agent Toolkit)

OpenShell is the piece most people underestimate. It's a sandbox and audit layer for AI inference — it enforces network policies, scopes filesystem access, and produces an append-only JSONL audit log of every inference event.

In our live demo, you could open the **OpenShell Live Audit Log** tab in the Streamlit dashboard and watch every GSI poll hit `http://localhost:53000/latest` in real time — timestamps, status, nothing going anywhere else:

```
03:02:24  GSI poll · http://localhost:53000/latest · ✅ Ok
02:03:46  GSI poll · http://localhost:53000/latest · ✅ Ok
02:03:43  GSI poll · http://localhost:53000/latest · ✅ Ok
```

Model calls: **4**. Violations blocked: **0**. All local: **✅**

You can *prove* the data never left. That's not a checkbox — it's a live, verifiable claim.

---

## The 8 OpenShell Integration Points

We didn't bolt OpenShell on as an afterthought. It's woven into every component:

| File | Integration |
|---|---|
| `agent.py` | `verify_local_endpoint()` + `log_model_call()` before every LLM call |
| `rag.py` | `verify_local_endpoint()` + `log_embed_call()` for every embedding |
| `live_loop.py` | `log_gsi_poll()` on every GSI fetch |
| `memory.py` | `log_memory_write()` on every session store |
| `app.py` | Live OpenShell status panel + auto-refreshing audit dashboard |
| `launch.sh` | All processes launched inside the sandbox |
| `openshell_policy.json` | Network + filesystem policy (git-ignored) |
| `audit_log.jsonl` | Append-only JSONL audit trail of all events |

Every integration degrades gracefully — if OpenShell isn't installed, the code catches the import error and inference continues. The audit is additive, never a hard dependency. This was important for development on Mac where OpenShell wasn't installed.

---

## The Self-Evolving Loop

The coaching doesn't just answer questions — it gets better every match. Here's the actual loop:

```
1. Match Played
   Dota 2 GSI streams live game state to ReplaySense at :53000

2. AI Coach Analysis  
   Hermes agent retrieves relevant corpus chunks, blends episodic 
   memory, calls Nemotron 120B locally
        
3. Coaching Output
   Structured coaching across all sections: lane review, deaths, 
   items, team fight execution, draft counter-intel, practice goals

4. Memory Persisted
   Session stored to episodic_memory/<match_id>.json
   → next match gets personalized context automatically
```

The result: coaching that evolves with the player — not a static tutorial.

If you made the same positioning error in your last three games, the fourth coaching session will say exactly that — *"Same overextending pattern as your last two games"* — because the prior sessions are in context.

---

## The Architecture in Code

The full stack is 8 Python files and a launch script, running live on the GB10 box (`dell@promaxgb10-be5e`):

```
morphling-coach-nvidia/
├── agent.py              # Core coaching engine — LLM calls, RAG, memory
├── app.py                # Streamlit dashboard at :8501
│                         #   Tab A: Live Game coaching feed
│                         #   Tab B: Match Review + Analyze Match
├── live_loop.py          # GSI polling + cached timeline for demo
├── memory.py             # Episodic per-match memory (self-evolving layer)
├── rag.py                # ChromaDB + nomic-embed-text semantic retrieval
├── openshell_sandbox.py  # Full OpenShell integration module
├── gsi/gsi_server.py     # Dota 2 GSI receiver (Flask on :53000)
├── launch.sh             # One-command launch inside OpenShell sandbox
├── corpus/               # 21 Morphling strategy docs
└── data/demo_match.json  # Demo match for offline testing
```

Switch models with two env vars — no code changes:

```bash
# Primary: Nemotron 120B via Hermes
export REPLAYSENSE_MODEL_URL="http://localhost:8642/v1"
export REPLAYSENSE_MODEL_NAME="hermes"

# Fallback: nemotron-mini via Ollama (4B, instant)
export REPLAYSENSE_MODEL_URL="http://localhost:11434/api/chat"
export REPLAYSENSE_MODEL_NAME="nemotron-mini"
```

---

## The GB10 Moat

| | Cloud API | Consumer GPU | GB10 + ReplaySense |
|---|---|---|---|
| Model size | Capped by billing | 7–13B (VRAM limit) | **120B (128GB unified)** |
| Latency | 2–8 sec | 1–4 sec | **< 1 sec TTFT** |
| Data privacy | ❌ Leaves device | ✅ Local | **✅ OpenShell enforced** |
| Cost at scale | $$$ per query | One-time GPU | One-time GB10 |
| Always-on | ❌ Metered | ⚠️ Thermal throttle | **✅ Enterprise cooling** |
| Model quality | GPT-4 class | Llama 70B class | **Nemotron 120B class** |

GB10 is the only platform where a 120B model fits in memory, stays completely private, and runs always-on at game-server speeds. That's not marketing — it's a hardware reality that opens up use cases that were simply impossible before.

---

## Esports AI Is a $5B+ Opportunity

We built this for Dota 2, but the architecture applies anywhere real-time AI coaching or analysis needs to stay private:

**Esports Organizations** — Tier-1 teams (Team Liquid, Evil Geniuses) need confidential strategy analysis. On-prem GB10 deployment means zero opponent data exposure. Annual license model.

**Game Publishers (Valve / Riot)** — Built-in AI coaching as a platform feature. Real-time guidance increases player skill progression → retention → lifetime value. No cloud cost per-user query at scale. Platform SDK model.

**Broadcast & Talent Scouting** — Auto-generate live match commentary and player performance scouting reports from game state data, in real time, on-device. Media SaaS model.

**Gaming Academies** — 100s of students per GB10 unit. Local inference costs approach $0 vs. $0.05–0.30 per API call at cloud rates. Volume license model.

---

## What We Learned

**OpenShell is a competitive differentiator, not infrastructure.** Most teams treat it as optional audit tooling. We made it a first-class part of the demo — you can *watch* that every call stayed local, with timestamps, in a live dashboard. That changes the conversation from "trust us" to "see for yourself."

**Episodic memory changes the product category.** Without it, ReplaySense is a sophisticated Q&A tool. With it, it's a coach that tracks your development over time and calls out your patterns. The difference between "what should I do in this situation" and "you keep making this mistake across three games now" is the entire value proposition.

**The fallback stack matters more than you think.** During development, the 120B model was downloading (it's 120GB). Having nemotron-mini via Ollama as a transparent fallback meant we could develop and test the full coaching pipeline continuously. Same code, same prompt structure, smaller model. Same architecture, different weight file.

**GB10 is a paradigm shift, not a spec bump.** We kept saying "120B fits in memory" like it was a benchmark number. Midway through the hackathon we realized it's actually a product unlock — the entire category of "AI that knows your private data, reasons at GPT-4 quality, and never shares it" becomes viable at local hardware cost. That's new.

---

## Try It Yourself

```bash
git clone https://github.com/francolinx/morphling-coach-nvidia
cd morphling-coach-nvidia
pip install -r requirements.txt

# Pull a model via Ollama
ollama pull nemotron-mini   # quick start

export REPLAYSENSE_MODEL_URL="http://localhost:11434/api/chat"
export REPLAYSENSE_MODEL_NAME="nemotron-mini"

./launch.sh
# Open http://localhost:8501
```

---

## The Line That Sums It Up

> *Cloud coaches see your strategy. We don't.*

**120B params · 0 cloud calls · <1s first token · ∞ matches remembered**

---

*Team Morph — Franco & Abhijit*  
*Dell × NVIDIA "Local AI on Dell Pro Max with GB10" Hackathon, June 2026*  
*Stack: Nemotron 120B · NemoClaw · Hermes · OpenShell · ChromaDB · Streamlit · Dota 2 GSI*

🎬 [Demo Video](https://www.youtube.com/watch?v=rm7_CjpMPzA) · 💻 [GitHub](https://github.com/francolinx/morphling-coach-nvidia) · 📊 [Pitch Deck](https://docs.google.com/presentation/d/1xJVXCLqSx41y1Yr7Zh32k_3xrvwVjTMl/edit)
