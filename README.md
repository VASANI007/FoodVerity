# FoodVerity

**Intelligent Food Knowledge, Safety & Global Recall Intelligence Platform**

India-first, globally connected food intelligence combining genuine public datasets, official regulatory records, DuckDB streaming analytics over 40+ GiB archives, hybrid retrieval (BM25 + dense vectors + RRF + reranking), grounded RAG, leak-free ML hazard classification, cross-country 3-tier product-recall matching, agentic orchestration, FastAPI, and React + TypeScript.

> **Read-Only Archive Guarantee:** Original files under `data/` are never deleted, moved, or overwritten. All derived databases, Parquet cubes, search indices, evaluation artifacts, and optional live API downloads live strictly in `data_derived/`.

## Key Documentation

- [System Architecture](docs/architecture.md)
- [Verified Data Sources & Licensing](docs/data_sources.md)
- [Canonical Data Dictionary](docs/data_dictionary.md)
- [Limitations & Scientific Guardrails](docs/limitations.md)

## Quick Start (Local Zero-Service Mode — Works Without Docker)

### 1. Environment Configuration
```powershell
Copy-Item .env.example .env
# Edit .env as needed (never commit .env!).
# Default LLM_PROVIDER=gemini with automatic Groq fallback and deterministic extractive safety net.
# SMTP reporting reads SMTP_USER and SMTP_APP_PASSWORD strictly from .env.
```

### 2. Backend Setup & Pipelines
```powershell
python -m venv --system-site-packages .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt

cd backend
..\.venv\Scripts\python.exe scripts\init_manifest.py
..\.venv\Scripts\python.exe scripts\run_ingestion.py --wave 2a
..\.venv\Scripts\python.exe scripts\run_ingestion.py --wave 2c
..\.venv\Scripts\python.exe scripts\run_ingestion.py --wave 2b
..\.venv\Scripts\python.exe scripts\run_ingestion.py --wave off
..\.venv\Scripts\python.exe scripts\run_ingestion.py --wave efsa
..\.venv\Scripts\python.exe scripts\build_search_and_eval.py
..\.venv\Scripts\python.exe scripts\train_models.py
..\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

### 3. Frontend Setup (React + Vite + TypeScript + Tailwind + Recharts)
```powershell
cd frontend
npm install
npm run dev
# Open http://localhost:5173
```

### 4. Production Docker Stack (PostgreSQL + Elasticsearch)
```bash
docker compose up --build
```

## Testing
```powershell
cd backend
..\.venv\Scripts\python.exe -m pytest
```

## Originality & Licensing Notice

Architectural ideas (corpus-first bottom-up roadmap, versioned search aliases, clean separation of deterministic services from agent orchestration, evaluation-driven retrieval selection) were conceptually inspired by FoodMind AI. Because the local reference copy (`foodmind.ai-main/`) carries no `LICENSE` file, **zero source code was copied** — FoodVerity is implemented independently.

Dataset attributions: Open Food Facts (**ODbL v1.0**), UK FSA (**OGL v3.0**), Indian Packaged Foods (**CC BY 4.0**), USDA FoodData Central (**CC0 1.0**), US FDA / CDC NORS (US Public Domain), WHO FBD, FAOSTAT (**CC BY 4.0**), Codex Alimentarius, EFSA, EU SANTE Pesticides, FSSAI/FIRA/MCA/APEDA/MoFPI (Government of India Public Records), PubMed/MeSH (NLM).

## Strict Scientific Guardrails

- No record in connected sources ≠ proof a product is safe or has never been recalled.
- Recall counts ≠ direct national food safety rankings.
- EU MRL limits ≠ Indian FSSAI legal limits.
- EFSA selective sampling (`ST20A`) ≠ objective random sampling (`ST10A`).
- Brand-level similarity ≠ confirmed batch-level Indian recall.
- AI hazard predictions are assistive analytics (`< 0.60` confidence marked `"Uncertain – manual review required."`), never official regulatory findings.
