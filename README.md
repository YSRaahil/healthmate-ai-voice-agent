<div align="center">

# 🩺 HealthMate — AI Voice Health Agent

**Ask a health question out loud. Get a reasoned, grounded answer in seconds.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![AssemblyAI](https://img.shields.io/badge/AssemblyAI-00ADEF?style=for-the-badge)](https://assemblyai.com)
[![ChromaDB](https://img.shields.io/badge/ChromaDB_Cloud-326CE5?style=for-the-badge)](https://trychroma.com)
[![Gemini](https://img.shields.io/badge/Gemini_1.5_Flash-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://deepmind.google/technologies/gemini)
[![LiveKit](https://img.shields.io/badge/LiveKit-FF6B35?style=for-the-badge)](https://livekit.io)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Render](https://img.shields.io/badge/Deployed_on_Render-000000?style=for-the-badge&logo=render&logoColor=white)](https://render.com)

**[🔴 Live Demo](https://healthmate-ai-voice-agent-frontend.vercel.app/)** &nbsp;|&nbsp; **[📹 Demo Video](https://www.loom.com/share/a4025d13319b4b4d86f178c582fdf69c)** &nbsp;|&nbsp; **[🖥 Frontend Repo](https://github.com/YSRaahil/healthmate-ai-voice-agent)**

</div>

---

## What is HealthMate?

HealthMate is an AI-powered voice agent that answers health-related questions in real time — without hallucinating. Instead of letting a language model answer from memory, HealthMate retrieves relevant context from a curated medical knowledge base first, then generates a grounded, clinically-reasoned response.

**The pipeline in one sentence:** Your voice → AssemblyAI transcription → ChromaDB vector retrieval → Gemini reasoning → HTML-formatted answer with transparent thinking.

> ⚠️ HealthMate is a health information tool, not a diagnostic system. It never provides diagnoses and always refers users to professionals for clinical decisions.

---

## Architecture

```
User Voice Input
      │
      ▼
 LiveKit (WebRTC)          ← Real-time audio streaming, ~300ms latency
      │
      ▼
 AssemblyAI STT            ← Speech-to-text with medical vocabulary,
      │                       VAD tuned: end_of_turn_confidence=0.7
      ▼
 FastAPI /api/query        ← Async backend orchestration
      │
      ├──► ChromaDB Cloud  ← Semantic vector search over "DevHealthInfo"
      │         │              collection (top-3 chunks retrieved)
      │         ▼
      │    Retrieved Context
      │
      ▼
 Gemini 1.5 Flash          ← RAG-grounded generation with structured
      │                       clinical reasoning prompt
      ▼
 QueryResponse             ← { query, thinking, answer } — HTML-formatted,
                              parsed into separate thinking/answer sections
```

---

## Key Features

- **Voice-first** — speak naturally, no typing required
- **RAG-grounded** — every answer is anchored to retrieved medical content, not model memory
- **Transparent reasoning** — responses include a `thinking` section showing clinical reasoning steps before the final answer
- **Ethical safeguards** — never diagnoses, always escalates emergencies, refers to professionals
- **Full-stack** — React + Tailwind frontend, FastAPI backend, ChromaDB Cloud vector store, deployed on Vercel + Render

---

## Project Structure

```
healthmate-ai-voice-agent-backend/
├── main.py                 # FastAPI app — /api/query and /transcribe endpoints
├── voice_agent.py          # LiveKit agent setup with AssemblyAI STT
├── upload_to_chromadb.py   # Script to embed and index medical documents
├── voiceagents.html        # Standalone HTML test interface
├── requirements.txt        # Python dependencies
├── Procfile                # Render deployment config
└── .env                    # API keys (not committed)
```

---

## API Endpoints

### `POST /api/query`
Core RAG endpoint. Takes a health query, retrieves context from ChromaDB, and returns a Gemini-generated response with separate thinking and answer sections.

**Request:**
```json
{
  "query": "What are the symptoms of iron deficiency anaemia?",
  "n_results": 3
}
```

**Response:**
```json
{
  "query": "What are the symptoms of iron deficiency anaemia?",
  "thinking": "<p>The user is asking about...</p>",
  "answer": "<ul><li>Fatigue and weakness</li><li>Pale skin...</li></ul>"
}
```

Both `thinking` and `answer` are returned as HTML fragments, formatted by Gemini using structured tags (`<p>`, `<ul>`, `<b>`, `<i>`).

---

### `POST /transcribe`
Fallback transcription endpoint. Accepts an uploaded audio file, uploads it to AssemblyAI, polls for completion, and returns the transcript text.

**Request:** `multipart/form-data` with `audio` file field

**Response:**
```json
{ "text": "What should I take for a headache?" }
```

---

### `GET /`
Health check — returns `{ "message": "Hello from HealthMate AI Backend!" }`

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Voice streaming | LiveKit (WebRTC) | ~300ms latency, real-time audio |
| Speech-to-text | AssemblyAI Universal Streaming | Medical vocabulary, tunable VAD |
| LLM | Gemini 1.5 Flash | Fast, structured HTML output, strong reasoning |
| Vector DB | ChromaDB Cloud | Managed cloud-native, semantic search |
| Backend | FastAPI (async) | Non-blocking I/O across 3 external APIs |
| Frontend | React + Tailwind | Clean, responsive UI |
| Backend hosting | Render | Auto-deploy from GitHub |
| Frontend hosting | Vercel | Edge CDN, instant deploy |

---

## Local Setup

### Prerequisites
- Python 3.11+
- A ChromaDB Cloud account with a `DevHealth` database and `DevHealthInfo` collection already indexed
- API keys for: AssemblyAI, Gemini, ChromaDB Cloud, LiveKit

### 1. Clone and install

```bash
git clone https://github.com/YSRaahil/healthmate-ai-voice-agent.git
cd healthmate-ai-voice-agent/BackendRAG

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 2. Configure environment

Create a `.env` file in the backend root:

```env
GEMINI_API_KEY=your_gemini_api_key
ASSEMBLYAI_API_KEY=your_assemblyai_api_key
CHROMA_CLOUD_API_KEY=your_chromadb_cloud_api_key
CHROMA_CLOUD_TENANT=your_chromadb_tenant_id
```

### 3. Index your medical documents

Before running the API, populate ChromaDB with your knowledge base:

```bash
python upload_to_chromadb.py
```

This embeds and uploads documents to the `DevHealthInfo` collection in your `DevHealth` ChromaDB database.

### 4. Run the backend

```bash
uvicorn main:app --reload --port 8000
```

API is now running at `http://localhost:8000`. Test with:

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What causes high blood pressure?"}'
```

### 5. Run the frontend

```bash
cd ../FrontendRAG
npm install
npm run dev
```

Frontend runs at `http://localhost:5173` and connects to the FastAPI backend.

---

## How the RAG Pipeline Works

**Step 1 — Retrieval:** The user's transcribed query is sent to ChromaDB Cloud, which performs a semantic vector search and returns the top-3 most relevant document chunks from the medical knowledge base.

**Step 2 — Prompt construction:** The retrieved chunks are assembled into a structured prompt sent to Gemini. The prompt instructs the model to:
- Answer only from the provided context
- Return output as valid HTML (not Markdown)
- Separate reasoning (`Thinking:`) from the final answer (`Answer:`)
- Use `<p>`, `<ul>/<li>`, `<b>`, `<i>` tags appropriately — not force everything into a list

**Step 3 — Response parsing:** The backend splits the Gemini output on `"Answer:"` and returns both the thinking and answer sections independently, allowing the frontend to render them in separate UI components.

---

## Design Decisions & Tradeoffs

**Why RAG over direct LLM prompting?**
Health is a high-stakes domain. Letting a model answer from parametric memory risks confident hallucination on medical facts. RAG grounds every answer in indexed content and makes the source of information traceable.

**Why ChromaDB Cloud over self-hosted?**
Self-hosting ChromaDB requires managing a persistent volume and a separate service. ChromaDB Cloud removes that operational burden — the vector store scales independently of the FastAPI backend with zero infra overhead.

**Why Gemini 1.5 Flash over GPT-4?**
Flash offers a strong balance of reasoning quality and inference speed at lower cost per query. For a voice agent where latency matters, 1.5 Flash's fast response time is preferable to a slower, marginally more accurate model.

**Why poll-based AssemblyAI transcription as a fallback?**
The LiveKit pipeline handles real-time streaming. The `/transcribe` endpoint uses AssemblyAI's REST API as a fallback for clients that can't establish a WebRTC connection — trading latency for broader compatibility.

**CORS configuration:**
Currently set to `allow_origins=["*"]` for development. Before any production deployment, this must be restricted to the frontend domain only.

---

## Deployment

**Backend — Render:**
The `Procfile` defines the start command:
```
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```
Set environment variables in Render's dashboard. Render auto-deploys on push to `main`.

**Frontend — Vercel:**
Connect the frontend repo to Vercel. Set `VITE_BACKEND_URL` to your Render backend URL as an environment variable. Vercel auto-deploys on push.

---

## Roadmap

- [ ] Streaming responses — token-by-token output instead of waiting for the full answer
- [ ] Conversation memory — stateful sessions for follow-up questions
- [ ] Source citation in UI — show which document chunk each answer came from
- [ ] Multilingual support — AssemblyAI Hindi/regional language transcription
- [ ] Rate limiting — per-IP request throttling for production safety
- [ ] Restricted CORS — lock down `allow_origins` to frontend domain only

---

## Built By

**Syed Mohammad Rahil** — Backend architecture, RAG pipeline, FastAPI API design, ChromaDB integration, deployment
[GitHub](https://github.com/YSRaahil) · [LinkedIn](https://linkedin.com/in/syed-mohammad-rahil)

*Built as part of a full-stack AI voice agent project combining real-time voice, semantic retrieval, and grounded LLM generation.*

---

<div align="center">
<sub>⚠️ HealthMate provides health information only. It is not a substitute for professional medical advice, diagnosis, or treatment.</sub>
</div>
