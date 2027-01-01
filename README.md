# DocuMind AI — Document RAG Engine

Document analysis built on a retrieval-augmented generation (RAG) pipeline: upload
documents, ask questions in natural language, and get answers grounded in the
retrieved passages with citations back to the source.

[Live demo](https://documind-document-analyzer.vercel.app)

![DocuMind AI landing page](docs/demo-landing.png)

## What is in this repository

| Part | Stack | What it does |
|---|---|---|
| `documind-frontend/` | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), React Router, TanStack Query, Zustand, Recharts, pdf.js | Marketing pages (landing, products, pricing, resources), authentication screens, dashboard, document upload and viewer, chat with citations, profile and organisation settings |
| `documind-backend/` | Python, FastAPI, Pydantic v2, Beanie (MongoDB ODM), JWT authentication, rate limiting, security headers, structured JSON logging | REST API under `/api/v1`: auth, projects, documents, collections, tags, query, organisations, cloud storage connectors, activity, audit, metrics, tasks and health |
| RAG services | ChromaDB; sentence-transformers, OpenAI, Gemini and Cohere embeddings; OpenAI, Gemini, Claude, Hugging Face and Ollama LLMs | Ingestion and loaders, chunking, embeddings, vector store, retrieval and generation under `documind-backend/app/services/` |
| Infrastructure | Docker Compose, Nginx, Redis 7, MongoDB 7, MinIO, GitHub Actions | Local multi-service stack, CI and deploy workflow definitions |

## How the pipeline works

1. **Ingest** — `app/services/document_ingestion.py` and `app/services/document_loaders/` read PDF, DOCX, PPTX, XLSX, images, text and Markdown files.
2. **Chunk** — `app/services/chunking/` splits extracted text according to the configured strategy.
3. **Embed** — `app/services/embeddings/` turns chunks into vectors using local sentence-transformers or a hosted API (OpenAI, Gemini, Cohere).
4. **Store** — `app/services/vector_store/` keeps the vectors in ChromaDB.
5. **Retrieve and generate** — `app/services/retrieval/` selects the passages relevant to a question and `app/services/llm/` generates an answer from them.

Tests for chunking, loaders, embeddings, vector store, retrieval and the full
generation pipeline live in `documind-backend/tests/`.

## Quick start with Docker Compose

Prerequisites: Docker Desktop and at least one provider credential (OpenAI or
Gemini), or a local model through Ollama or sentence-transformers.

```bash
git clone https://github.com/t-simwa/documind-document-analyzer.git
cd documind-document-analyzer
```

Create a `.env` file next to `docker-compose.yml` (Compose substitutes these
values into the service definitions):

```env
SECRET_KEY=replace-with-a-long-random-string
EMBEDDING_PROVIDER=openai
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
```

Then start the stack, including the optional local database and storage services:

```bash
docker compose --profile local-db --profile local-storage up --build
```

- Frontend: http://localhost:5173
- API: http://localhost:8000 — Swagger UI at http://localhost:8000/docs

Leave out `--profile local-db` to use an external MongoDB through `DATABASE_URL`
(for example MongoDB Atlas), and `--profile local-storage` to use another S3-compatible
store (`STORAGE_PROVIDER`, `STORAGE_ENDPOINT`, keys and bucket in `docker-compose.yml`).

### Run the services directly

```bash
# Backend
cd documind-backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend
cd documind-frontend
pnpm install                    # packageManager: pnpm@10.4.1
pnpm dev
```

The frontend reads `VITE_API_BASE_URL` (default `http://localhost:8000`) and
`VITE_ENV`; `documind-frontend/ENV_SETUP.md` lists the remaining options.

## Status and known limitations

- **The hosted demo serves the frontend.** The API base URL defaults to
  `http://localhost:8000`, so sign-in, upload and query flows need the backend
  running locally (or a deployment URL supplied as `VITE_API_BASE_URL` at build time).
- **Frontend integration is partial.** `docs/IMPLEMENTATION_STATUS.md`, written during the
  build, estimates that roughly 65% of frontend views are wired to real endpoints and
  the rest fall back to sample data.
- **Landing-page metrics are placeholders.** The figures on the landing page
  (documents processed, users, uptime, countries) are illustrative copy, not usage data.
- **Status documents disagree.** `documind-backend/README.md` was written early and still
  labels some service layers as "to be implemented"; the code under `app/services/` and the
  tests reflect the current state more closely than the percentages in older notes.
- **No `.env.example` files are committed.** Use the variables in this README and in
  `docker-compose.yml` as the reference.

## Documentation

- `documind-backend/README.md` — backend structure, endpoints and setup
- `documind-backend/SETUP_GUIDE.md` — embedding and vector-store providers
- `documind-frontend/ENV_SETUP.md` — frontend environment variables
- `docs/` — 24 feature verification and status notes written during the build
