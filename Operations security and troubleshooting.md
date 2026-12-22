## Operations, security and troubleshooting

### Health, ports and logs

| Service | Default endpoint | Notes |
|---|---|---|
| Agent service | `http://127.0.0.1:8000` (`/health`, `/metrics`) | Host port `AGENT_SERVICE_HOST_PORT`; container port `AGENT_SERVICE_PORT` |
| Streamlit UI | `http://127.0.0.1:8501` | `APP_PORT`/start-script `-Port`; UI logs under `scripts/.runtime/` |
| PostgreSQL 16 + pgvector | `localhost:5434` | In-container `postgres:5432`; database `llm_client` |
| Redis 7 | `localhost:6380` | DB 0 pub/sub, DB 1 checkpoint WAL, DB 2 semantic cache; in-container `redis:6379` |
| MinIO | API `localhost:9000`, console `localhost:9001` | Buckets `llm-client-files` (30-day lifecycle), `llm-client-forensic` (90-day lifecycle) |
| Vault | `http://localhost:8200` | Dev token `root`; transit key for forensic encryption |
| Prometheus / Grafana / ideality exporter | `localhost:9090` / `3000` / `9101` | Ports configurable |

Useful diagnostics:

```bash
# Agent logs
docker compose logs -f agent-service

# Prometheus metrics exposed by the service
curl -s http://127.0.0.1:8000/metrics | findstr /C:"llm_client_reranker" /C:"llm_client_rag" /C:"llm_client_checkpoint"

# Infrastructure status
docker compose ps
curl http://127.0.0.1:8000/health
docker compose exec redis redis-cli ping
docker compose exec postgres psql -U postgres -d llm_client -c "\dt"
```

Metrics relevant to RAG: `llm_client_reranker_latency_ms`, `llm_client_reranker_input_count`, `llm_client_reranker_output_count`, `llm_client_reranker_error_count`, `llm_client_reranker_fallback_count` (labels `primary`, `active`), and `llm_client_rag_fusion_latency_ms` / input/output/overlap gauges. Checkpoint and LLM usage metrics are also exposed via `/metrics`.

### Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `rag_query` always returns empty chunks | No documents for the `user_id`/collection; BM25 query config mismatch; no vector store for `vector` strategy; PostgreSQL unavailable. Check `documents` rows, `user_id` UUID, `/health`, and service logs. |
| Hybrid runs only keyword search | `VECTOR_STORE_KIND=none` or vector store/embedding import failed; logs contain "degrading to BM25-only" or "vector store disabled". Install the vector extra and verify embeddings. |
| Reranker adds latency or logs fallbacks | BGE model missing/unreadable (`RERANKER_MODEL_DIR`/download), incompatible device (`cuda` unavailable), Cohere key/timeout errors. Run the model download script; check `llm_client_reranker_fallback_count`. |
| Reranker silently has no effect | `RERANKER_ENABLED=false`, `RERANKER_TOP_K` larger than candidate list, or all rerankers fail and identity fallback is used; inspect scores/logs. |
| Semantic cache never hits | Cache disabled, missing OpenAI key/embeddings, chunks lack document IDs, embeddings changed, or similarity below threshold. Run `probe_semantic_cache.py`; lower threshold carefully and validate stale behavior. |
| Documents ingested but stale results after update/delete | Update/delete vector chunk cleanup is best-effort/placeholder; in vector-enabled setups re-index/reconcile the collection. Also ensure `content_hash`-deduplicated content is not shared across tenants. |
| Russian/other-language queries miss documents | Generated `tsvector` and migration indexes are English; query config alone does not rebuild them. Add a language-specific generated column/index migration and verify query-side configuration. |
| Duplicate content returns a different document ID | Global unique `content_hash` upserts conflict; maintain your own `source_uri -> document_id` map or query the DB instead of trusting the returned new ID on conflict. |
| `web_search` startup fails | `web_search` is in `TOOLS_ENABLED` but `TAVILY_API_KEY` is empty (validation fails fast); either set the key or remove the tool. |
| Service fails at startup in prod | `ENVIRONMENT=prod` requires `FORENSIC_STREAM_ENABLED=true` and `ADMIN_TOKEN`; see [validation rules](https://github.com/Reider85/OriaAI/blob/main/ENV.md#validation-rules). |
| Chat returns placeholder response with `LLM_PROVIDER=ollama` | Ollama is not fully wired into `LLMProviderFactory` in this revision; use OpenAI/custom/ZAI/Anthropic for the service, or the ReAct pilot for local experiments. |

### Security and governance checklist

- Treat `/documents`, `/sessions/*`, `/artifacts/*`, and the MCP preview as internal APIs: there is no built-in user authentication or per-document authorization in this codebase. Put an authenticating reverse proxy/API gateway in front and restrict network exposure.
- Use true UUID tenant keys and separate deployments if strict tenant isolation is required; current BM25 user filtering does not equal RBAC, and vector retrieval is unfiltered.
- Keep `.env` and provider keys out of source control; use a secrets manager in production. Never log API keys; the operational writer masks/limits fields, but review custom integrations.
- In production, leave `FORENSIC_STREAM_ENABLED=true`, use `KMS_PROVIDER=vault` with a scoped token, and verify S3 access-log ingestion/allowlist/alerting (`ACCESS_LOG_INGEST_ENABLED`, `S3_ACCESS_LOG_ALLOWLIST`, `SECURITY_ALERT_WEBHOOK_URL`).
- Back up PostgreSQL, MinIO buckets and Redis persistence according to your retention policy; `scripts/stop.ps1`/`docker compose down` preserve volumes, while `docker compose down -v` destroys them.
- Validate data-retention and privacy rules before sending corporate content to cloud LLM/embedding/Tavily providers; for offline deployments use local embeddings and avoid cache/facts features that call OpenAI directly until adapted.
