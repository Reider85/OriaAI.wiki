## Configuring OriaAI for corporate RAG

### Minimal setup sequence

```bash
cp .env.example .env
# edit .env (see profiles below; set at minimum LLM credentials)
docker compose up -d
curl http://127.0.0.1:8000/health
```

The compose agent service runs `alembic upgrade head` before starting, so the documents/facts schema (chain 004 -> 009) is applied automatically. To apply migrations manually on a host:

```bash
.\.venv\Scripts\python.exe -m alembic upgrade head
```

### Profile A — BM25-only, smallest footprint

Use this to validate ingestion and keyword search before adding embeddings.

```dotenv
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini

RAG_RETRIEVAL_STRATEGY=hybrid
VECTOR_STORE_KIND=none
EMBEDDING_PROVIDER=none
RERANKER_ENABLED=false
FACTS_EXTRACTION_ENABLED=false
SEMANTIC_CACHE_ENABLED=false
TOOLS_ENABLED=rag_query,file_export
```

With `VECTOR_STORE_KIND=none`, hybrid retrieval runs BM25-only. `TOOLS_ENABLED` omits `web_search`, so `TAVILY_API_KEY` is not required. Disabling BGE reranking avoids the ~600 MB model download; enabling it improves ordering when the model is present.

### Profile B — Hybrid retrieval with Chroma

Best for a single-node local/staging deployment.

```dotenv
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini

VECTOR_STORE_KIND=chroma
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
CHROMA_PERSIST_DIR=./chroma_db

RAG_RETRIEVAL_STRATEGY=hybrid
RAG_BM25_WEIGHT=0.5
RAG_VECTOR_WEIGHT=0.5
RAG_HYBRID_TOP_K=50
RERANKER_ENABLED=true
RERANKER_NAME=bge
RERANKER_TOP_K=5
FACTS_EXTRACTION_ENABLED=false
SEMANTIC_CACHE_ENABLED=false
TOOLS_ENABLED=rag_query,file_export
```

Install the vector extra on the host (`pip install -e ".[dev,vector]"` or `pip install -e ".[vector]"`); inside Docker the service has its own environment and `/app/chroma_db` volume mount from `./chroma_db`.

### Profile C — Fully local embeddings plus hybrid retrieval

```dotenv
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...        # still required for OpenAI chat when this provider is selected

VECTOR_STORE_KIND=chroma
EMBEDDING_PROVIDER=local
LOCAL_EMBEDDING_MODEL=BAAI/bge-m3
LOCAL_EMBEDDING_MODEL_DIR=./models/bge-m3
LOCAL_EMBEDDING_DEVICE=cpu
LOCAL_EMBEDDING_BATCH_SIZE=32
CHROMA_PERSIST_DIR=./chroma_db
```

Download the local embedding model once:

```bash
.\.venv\Scripts\python.exe scripts\download_embedding_model.py
# roughly 2.2 GB
```

Cloud embedding providers (`openai`, `custom-openai`, `zai`) fall back to the local model when their credentials are missing. Use `EMBEDDING_PROVIDER=none` to disable embeddings explicitly. Note that semantic cache and facts extraction use OpenAI embeddings/LLM clients directly, so they are not suitable for an offline-only deployment without adjusting the code.

### Profile D — pgvector in PostgreSQL

```dotenv
VECTOR_STORE_KIND=pgvector
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5434/llm_client
```

The pgvector path uses the same database and collection name (`documents`). Its LangChain adapter (`langchain-postgres` or `langchain-community`) is optional and may need to be installed; if unavailable, the factory logs a warning and disables the store (hybrid then degrades to BM25). Keep embeddings and vector storage configured with the same provider and dimension over the lifetime of an index; changing models requires re-indexing.

### Profile E — Staging/production checklist

- Set `ENVIRONMENT=prod`; validation then requires `FORENSIC_STREAM_ENABLED=true` and `ADMIN_TOKEN`.
- Use `KMS_PROVIDER=vault` with a scoped `VAULT_TOKEN` instead of the dev root token.
- Configure a real S3-compatible endpoint and credentials; MinIO is mandatory in dev, replace with managed S3 in production.
- Use `PG_TEXT_SEARCH_CONFIG` matching the corpus language where supported, and review [database language notes](Preparing-and-loading-a-corporate-corpus#full-text-language-and-scoping-notes).
- Set `TAVILY_API_KEY` if `web_search` remains in `TOOLS_ENABLED`; otherwise remove it from the tool list.
- Decide explicitly whether `SEMANTIC_CACHE_ENABLED` and `FACTS_EXTRACTION_ENABLED` should run, because they require OpenAI access in the current implementation.
- Put the agent service behind authentication/authorization and TLS; the ingestion and session endpoints do not ship with application auth.
- Run the evaluation and smoke checks in [Evaluation and A/B experiments](Evaluation-and-A-B-experiments) against a representative corpus before switching traffic.

**Docker Compose note.** Compose overrides several variables for the `agent-service` container: `AGENT_SERVICE_PORT`, Redis URLs (in-network `redis:6379`), `DATABASE_URL` (`postgres:5432`), `S3_ENDPOINT=http://minio:9000`, `ENVIRONMENT=dev`, `FORENSIC_STREAM_ENABLED=false`, `KMS_PROVIDER=local`, `PII_DETECTOR_ENABLED=false`, model directories under `/app/models`, and `CHROMA_PERSIST_DIR=/app/chroma_db`. Editing those values in `.env` will not change the dev container behavior; host-side Streamlit/scripts still read `.env`. For production-like local testing, adjust `docker-compose.yml` or run the service outside Compose.
