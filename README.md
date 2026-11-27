# Mini-RAG — Production-Style Retrieval-Augmented Generation API

A modular, asynchronous Retrieval-Augmented Generation (RAG) backend built with **FastAPI** and **Python**, supporting PDF/text ingestion, pluggable LLM & embedding providers (OpenAI, Cohere, or local Ollama), vector search (Qdrant / PostgreSQL `pgvector`), background task processing, observability, and retrieval evaluation.

## Key Features

- **Document Ingestion & Chunking:** Async upload and parsing for `.pdf` (PyMuPDF) and `.txt` files with configurable file size and chunk limits.
- **Pluggable LLM & Embedding Providers:** Switch between **OpenAI**, **Cohere**, and local **Ollama** models (e.g. `llama3.1:8b` + `nomic-embed-text`) via environment variables.
- **Vector & Relational Storage:** Supports **Qdrant** and **PostgreSQL (`pgvector`, SQLAlchemy, Alembic)** alongside **MongoDB (`motor`)**.
- **Background Job Queue:** Offloads ingestion and indexing tasks with **Celery**, **Redis**, and **Flower** monitoring.
- **Observability:** Built-in **Prometheus** metrics (`prometheus-client`, `starlette-exporter`) and health checks (`fastapi-health`).
- **Retrieval Evaluation:** Includes an evaluation suite (`src/eval/`) to benchmark retrieval quality.

## Retrieval Evaluation

![RAG Retrieval Evaluation Score](RAG%20Retrieval%20Evaluation%20Score%20Test.png)

## Tech Stack

- **API & Async:** FastAPI, Uvicorn, Pydantic Settings, aiofiles
- **AI / RAG:** LangChain, OpenAI SDK, Cohere SDK, Ollama (OpenAI-compatible API), PyMuPDF, NLTK
- **Databases:** Qdrant, PostgreSQL (`pgvector`, SQLAlchemy, Alembic, asyncpg), MongoDB (`motor`)
- **Queue & Monitoring:** Celery, Redis, Flower, Prometheus

## Project Structure

```text
src/
├── main.py            # FastAPI entry point
├── routes/            # API route handlers
├── controllers/       # Business logic & RAG orchestration
├── models/            # Database & Pydantic schemas
├── stores/            # LLM & Vector DB provider abstractions
├── helpers/           # Config & utility helpers
├── eval/              # Retrieval evaluation scripts
└── assets/            # Uploaded document storage
```

## Quick Start

```bash
git clone https://github.com/devMohamedA1i/Mini-RAG-Project.git
cd Mini-RAG-Project/src

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env with your LLM provider (OpenAI / Cohere / Ollama) and DB settings

uvicorn main:app --reload
```
