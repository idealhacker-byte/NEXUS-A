# NEXUS-AI
Distributed AI-Powered Research Intelligence Platform
NEXUS AI is a scalable, local-first Retrieval-Augmented Generation (RAG) backend designed for asynchronous research paper ingestion, semantic vector search, and cited question answering. Built with a decoupled producer-consumer architecture to keep API latency low under concurrent load.

Client (REST / Swagger / Locust
│
▼
┌───────────────────┐       ┌───────────────────┐
│   FastAPI (API)   │──────▶│    PostgreSQL     │  (Document metadata & job state)
└─────────┬─────────┘       └───────────────────┘
│ Enqueue Job
▼
┌───────────────────┐
│       Redis       │  (Message broker & result backend)
└─────────┬─────────┘
│ Consume Job
▼
┌───────────────────┐       ┌───────────────────┐       ┌───────────────────┐
│   Celery Worker   │──────▶│      Qdrant       │       │      Ollama       │
│  (Parse + Embed)  │       │  (Vector Search)  │       │ (Local Inference) │
└───────────────────┘       └───────────────────┘       └───────────────────┘
