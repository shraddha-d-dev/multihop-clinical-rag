![CI](https://github.com/shraddha-d-dev/multihop-clinical-rag/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.12-blue)
![License](https://img.shields.io/badge/license-MIT-green)

# ClinicalMind — MultiHop Clinical RAG

> Multi-hop agentic RAG over clinical trial data — with conflict detection, evidence chains, and production monitoring.

<!--**[Live Demo](https://clinicalmind-streamlit-483186754561.us-west1.run.app)**
(P.S. The demo can be slow to respond: it runs on Google Cloud Run and reads from a FUSE-mounted database.)-->

---

## What this is

ClinicalMind answers complex questions that span multiple clinical trials — questions that require retrieval, cross-study comparison, and conflict detection before a reliable answer can be synthesized.

A researcher asking *"Which Phase 3 trials for Type 2 Diabetes since 2020 showed HbA1c reduction greater than 1%, and how did dropout rates compare to SGLT2 trials?"* needs evidence pulled from multiple studies, compared, and reconciled — not a single-document lookup. Standard RAG fails here because it retrieves from one or two documents and generates an answer without awareness of what other trials exist or whether they agree.

ClinicalMind is built as a production system, not a notebook demo: a 4-node LangGraph agent, hybrid retrieval, per-query RAGAS evaluation scoring, a monitored FastAPI service, and a CI pipeline that tests on every push and builds a Docker image on merge to `main`.

## Why it matters

Clinical evidence is fragmented and often contradictory: the same drug can show benefit in one trial and no effect — or harm — in another, and those disagreements are exactly what a researcher needs to see. ClinicalMind surfaces that disagreement instead of smoothing it over: every answer carries source NCT IDs, a confidence score, and an explicit conflict flag when trials disagree.

## Example queries it handles

```
"Which Phase 3 GLP-1 trials since 2021 showed HbA1c reduction > 1%,
 and how did dropout rates compare across them?"

"Do trials for semaglutide show consistent cardiovascular outcomes,
 or do results conflict between trials with different baseline HbA1c?"

"Which sponsors run trials for both Type 2 Diabetes and Heart Failure
 using SGLT2 inhibitors, and do their safety profiles agree?"
```

## Results

Verified numbers from the code and the ingestion scripts in this repo (no evaluation scores are published in the repo — see [Evaluation](#evaluation)):

| | |
|---|---|
| **Trials fetched** | 16,803 completed studies from ClinicalTrials.gov |
| **Trials indexed** | 16,713 after de-duplication (loaded into SQLite) |
| **Registry size** | 500,000+ registered studies on ClinicalTrials.gov — the source this corpus is drawn from |
| **Condition areas** | 4 (see [Dataset](#dataset)) |
| **Agent** | 4-node LangGraph graph: decompose → retrieve → conflict detection → synthesize |
| **Retrieval** | Hybrid: NL-to-SQL over SQLite + dense vector search over FAISS |

## How it works

### Architecture

```
ClinicalTrials.gov API (500,000+ registered studies)
        │
        ▼
┌─────────────────────────────────────┐
│         Ingestion Pipeline          │
│  Structured fields  → SQLite        │
│  Protocol text       → FAISS        │
│  (512-char chunks, 64-char overlap) │
└─────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────┐
│              LangGraph Agent (4 nodes)               │
│                                                      │
│  [1] Query Decomposer                                │
│       Breaks complex queries into atomic sub-queries │
│       (Groq LLM, returns a JSON list of sub-queries) │
│                                                      │
│  [2] Retriever                                       │
│       For each sub-query: NL-to-SQL over SQLite      │
│       + FAISS dense vector search (k=3 per query)    │
│       SQL rows de-duplicated by NCT ID (top 20 kept) │
│       Vector chunks ranked by L2 score (top 12 kept) │
│                                                      │
│  [3] Conflict Detector                               │
│       Flags when trials report contradictory         │
│       outcomes: opposite results, >2x difference     │
│       in effect size, or benefit vs. harm/no effect  │
│                                                      │
│  [4] Citation Synthesizer                            │
│       Final answer + source NCT IDs + confidence     │
│       (every claim cited; conflicts stated explicitly)│
└──────────────────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────┐
│       Evaluation Layer             │
│  RAGAS: faithfulness, answer       │
│  relevancy (+ context recall when  │
│  ground truth is supplied) —       │
│  scored per query, logged to SQLite│
└────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│     FastAPI Inference Layer     │
│  POST /query, GET /health,      │
│  GET /metrics (Prometheus)      │
│  Streamlit demo UI              │
└─────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────┐
│   Monitoring + CI                 │
│  Prometheus metrics + Grafana     │
│  GitHub Actions: test on push/PR, │
│  Docker build + push on main      │
└───────────────────────────────────┘
```

### The API

`POST /query` takes `{"question": "...", "include_eval": true}` and returns a Pydantic-validated response with the answer, cited NCT IDs, a confidence score, conflict flag + details, optional RAGAS scores, and latency in ms. `GET /health` returns `{"status": "ok"}` and `GET /metrics` exposes Prometheus metrics (`api_requests_total`, `api_latency_seconds`, `api_conflicts_total`).

The Streamlit demo calls the same API and displays the answer with confidence, latency, a conflict warning, citations, and the faithfulness / answer-relevancy scores.

## What makes this different from basic RAG

| | Typical portfolio RAG project | ClinicalMind |
|---|---|---|
| Retrieval | Single vector search | Hybrid: NL-to-SQL (structured) + FAISS dense search |
| Reasoning | Single-pass | Multi-hop via 4-node LangGraph agent |
| Conflicts | Not handled | Dedicated node flags contradictory evidence |
| Evaluation | None | RAGAS scored per query and logged to SQLite |
| Deployment | Local notebook | Live on Cloud Run, Dockerized, CI-tested |
| Monitoring | None | Prometheus metrics + Grafana dashboard |

## Dataset

[ClinicalTrials.gov](https://clinicaltrials.gov) — a free, public REST API maintained by the U.S. National Library of Medicine, covering 500,000+ registered clinical studies. This project indexes **completed** trials across four condition areas, chosen to stress-test different parts of the agent:

- **Rheumatoid Arthritis** — a large, well-studied condition area for broad retrieval coverage
- **Non-Small Cell Lung Cancer** — biomarker-stratified outcomes, forces SQL + vector retrieval together
- **Type 2 Diabetes** — multiple competing drug classes (GLP-1, SGLT2, DPP-4), high contradiction density
- **Heart Failure** — HFrEF/HFpEF subtypes with genuinely different drug responses

Ingestion pulls protocol and results fields (title, conditions, phases, enrollment, dates, sponsor, summaries, interventions, outcomes, eligibility criteria, results) via the ClinicalTrials.gov API v2, keeps structured fields in SQLite, and indexes the protocol text in FAISS. `data/sample_data.json` contains a sample of the raw API response format.

## Repository layout

```
multihop-clinical-rag/
├── ingestion/                  # Pulls and normalizes ClinicalTrials.gov data
│   ├── fetch_trials.py         # API fetch for the 4 conditions → trial_data.json
│   ├── load_sqlite.py          # Structured fields → SQLite (trials table)
│   └── embed_and_index.py      # Protocol text → FAISS index (512/64 chunking)
├── agent/                      # LangGraph agent
│   ├── graph.py                # Graph wiring: decompose → retrieve →
│   │                           #   conflict_detector → synthesizer
│   ├── nodes/                  # query_decomposer, retriever,
│   │                           #   conflict_detector, synthesizer
│   └── tools/                  # sql_tool.py (NL-to-SQL), vector_tool.py (FAISS)
├── evaluation/
│   └── ragas_eval.py           # RAGAS scoring + eval_log table in SQLite
├── api/                        # FastAPI app (main.py), Pydantic schemas
├── streamlit/
│   ├── streamlit_app.py        # Demo UI (calls the API)
│   ├── requirements.txt
│   └── dockerfile
├── monitoring/
│   └── prometheus.yml          # Scrapes /metrics from the API
├── tests/
│   └── test_agent.py           # pytest suite (see Status & limitations)
├── data/
│   └── sample_data.json        # Sample raw ClinicalTrials.gov response
├── .github/workflows/ci.yml    # CI: pytest on push/PR; Docker build + push on main
├── dockerfile                  # API image (Python 3.12, uvicorn on :8080)
├── docker-compose.yml          # Local stack: api + Prometheus + Grafana
└── requirements.txt
```

## How to run

### Prerequisites

- Python 3.12 (CI tests on 3.11)
- A [Groq](https://groq.com) API key — the agent runs on Groq LLMs (see `LLM_MODEL`, e.g. `llama-3.3-70b-versatile`)
- A Hugging Face embeddings model, local path or model id (see `EMBEDDINGS_MODEL_PATH`, e.g. `models/bge-small-en-v1.5`)

### 1. Clone and install

```bash
git clone https://github.com/shraddha-d-dev/multihop-clinical-rag.git
cd multihop-clinical-rag
pip install -r requirements.txt
```

### 2. Set environment variables

Create a `.env` file in the repo root (see `.github/workflows/ci.yml` for the full list):

```bash
GROQ_API_KEY=<your-groq-key>
LLM_MODEL=llama-3.3-70b-versatile
EMBEDDINGS_MODEL_PATH=models/bge-small-en-v1.5
BASE_URL=https://clinicaltrials.gov/api/v2/studies
MAX_STUDIES=586000
JSON_FILE_PATH=data/trial_data.json
DB_PATH=data/trial_data.db
INDEX_PATH=data/faiss_index
LOG_DB_PATH=data/eval_data.db
```

### 3. Run ingestion (one-time)

```bash
python ingestion/fetch_trials.py      # fetch completed trials for the 4 conditions
python ingestion/load_sqlite.py       # structured fields → SQLite
python ingestion/embed_and_index.py   # protocol text → FAISS index
```

### 4. Run the full stack

```bash
docker-compose up --build
```

This starts the API on `:8080`, Prometheus on `:9090`, and Grafana on `:3000` (default admin password `admin` — change it for any shared deployment).

Or run services individually:

```bash
uvicorn api.main:app --reload --port 8080
streamlit run streamlit/streamlit_app.py   # talks to the API at $API_URL (default http://localhost:8080)
```

Test the API:

```bash
curl http://localhost:8080/health

curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What Phase 3 GLP-1 trials completed after 2020?"}'
```

### Tests

```bash
python -m pytest tests/ -v
```

## Evaluation

Every query can be scored with [RAGAS](https://github.com/explodinggradients/ragas) (`include_eval: true`, the default in `POST /query`):

- **Faithfulness** and **answer relevancy** are scored on every evaluated query.
- **Context recall** is scored only when a ground-truth answer is supplied.
- Scores, citation counts, and conflict flags are logged per query to the `eval_log` table in SQLite (`evaluation/ragas_eval.py` → `log_eval`), so quality can be tracked over time instead of judged from a single run.

No aggregate evaluation scores are published in this repo — see the code and `evaluation/ragas_eval.py` for the method.

## Tech stack

| Layer | Technology |
|---|---|
| Agent framework | LangGraph, LangChain |
| LLM | Groq (`LLM_MODEL`, e.g. Llama 3.3 70B) |
| Embeddings | Hugging Face (`EMBEDDINGS_MODEL_PATH`, e.g. bge-small-en-v1.5) |
| Retrieval | FAISS dense vector search + NL-to-SQL over SQLite |
| Structured data | SQLite |
| Evaluation | RAGAS (faithfulness, answer relevancy, context recall) |
| API | FastAPI, Pydantic, Uvicorn |
| Demo UI | Streamlit |
| Containerization | Docker, Docker Compose |
| Cloud | Google Cloud Run (demo), AWS ECR (CI image push) |
| Monitoring | Prometheus, Grafana |
| CI/CD | GitHub Actions |

## Deployment

The live demo runs on Google Cloud Run. CI (`.github/workflows/ci.yml`) runs `pytest` on every push and pull request; on pushes to `main` it also builds the Docker image and pushes it to AWS ECR (`us-west-1`).

## Status & limitations

- **Research demo, not medical advice.** Answers are synthesized from public trial records and must be verified against the cited NCT IDs before any clinical use.
- **Corpus scope:** the indexed corpus is the ~16.7K completed trials fetched for the four condition areas — not the full 500,000+ ClinicalTrials.gov registry.
- **Retrieval is sequential, not parallel:** the retriever runs SQL and vector search one after the other for each sub-query.
- **Test coverage is thin:** `tests/test_agent.py` has one end-to-end test (answer non-empty, citations a list, confidence in [0, 1]) and one placeholder test for conflict detection that is not yet implemented.
- **No `.env.example` is checked in** — environment variables are documented above and in `.github/workflows/ci.yml`.
- **No aggregate RAGAS scores are published** — evaluation is per-query and logged to SQLite; aggregate numbers would need to be computed from `eval_log`.

## More

This project is part of my portfolio — see [shraddha-d-dev.github.io](https://shraddha-d-dev.github.io/) for the full project list.

## License

MIT — see [LICENSE](LICENSE).
