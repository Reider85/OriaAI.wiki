## Caches and cost control

### Semantic answer cache (Redis DB 2)

Controlled by `SEMANTIC_CACHE_ENABLED`, `REDIS_SEMANTIC_CACHE_URL` (must not use DB 0 pub/sub or DB 1 checkpoint WAL), `SEMANTIC_CACHE_TTL_SECONDS` (default 86400), `SEMANTIC_CACHE_SIMILARITY_THRESHOLD` (default 0.92), `SEMANTIC_CACHE_MAX_ENTRIES` (default 10000), `SEMANTIC_CACHE_INVALIDATION_TIMEOUT_SECONDS` (default 60).

- Cache entries are query embeddings plus an answer and referenced document IDs; a cosine similarity at or above the threshold is a hit. Answers without referenced document IDs are not cached, because ungrounded model answers can change with context.
- Current implementation uses `OpenAIEmbeddings` with `FACTS_EMBEDDING_MODEL` when constructing the cache, so `OPENAI_API_KEY` must be available when the cache is enabled, even if another chat provider is configured. The cache also needs document identifiers in retrieved chunks; RAG output currently exposes `source_uri` and previews, so verify hit behavior with `scripts/probe_semantic_cache.py` before relying on it in production.
- `SEMANTIC_CACHE_MAX_ENTRIES` is a soft cap; eviction currently relies on Redis `allkeys-lru` rather than an active sorted-set trim. `SEMANTIC_CACHE_INVALIDATION_TIMEOUT_SECONDS` is the target budget; update/delete paths invoke invalidation synchronously before mutation, but the timeout field is not itself enforced by a separate timer.
- Semantic cache is a cost optimization, not a source of truth. Prefer disabling it while validating corpus freshness or when answers must always include fresh citations.

Useful check:

```bash
.\.venv\Scripts\python.exe scripts\probe_semantic_cache.py
```

### Facts extraction (Tier-1, PostgreSQL)

Controlled by `FACTS_EXTRACTION_ENABLED`, `FACTS_EXTRACTOR_MODEL` (`gpt-4o-mini`, `gpt-4o`, or `gpt-3.5-turbo`), `FACTS_EXTRACTION_MAX_FACTS_PER_DOC` (default 10), `FACTS_EMBEDDING_MODEL` (`text-embedding-3-small` or `text-embedding-3-large`), and `FACTS_EMBEDDING_DIMENSION` (1536 or 3072).

- Facts are extracted at index time with an OpenAI chat model and OpenAI embeddings, stored in `documents_facts`, and indexed with an HNSW vector index and a full-text index. Failures are non-fatal for ingestion.
- `FACTS_EXTRACTION_ENABLED` does not alter the default `RagPipeline` retrieval flow in this revision: the pipeline fuses BM25 and the configured vector store and does not automatically query `documents_facts` when building the final context. Treat facts as an enrichment dataset ready for a future retrieval stage or custom tool unless you add that integration.
- If you do not have OpenAI credentials or want to minimize indexing cost/latency, set `FACTS_EXTRACTION_ENABLED=false` and set `SEMANTIC_CACHE_ENABLED=false`.

### Cost-aware LLM router

The router is optional (`LLM_ROUTER_ENABLED=false` by default) and can send traffic to models by policy. Useful settings: `LLM_ROUTER_DEFAULT_POLICY` (`cost_priority`, `latency_priority`, `quality_priority`, `privacy_priority`), `LLM_ROUTER_TRAFFIC_PERCENT` (0-100 rollout percentage), `LLM_ROUTER_SHADOW_MODE` (log decisions without applying), `LLM_MONTHLY_BUDGET_USD`, `LLM_ROUTER_COST_GUARD_THRESHOLD` (ratio 0< x <=1; at 80% spend traffic switches to the cheapest model), `LLM_CIRCUIT_BREAKER_ERROR_THRESHOLD` (0< x <=1), and `LLM_ROUTER_TRAFFIC_SPLIT` (JSON map of provider:model to probabilities).

- Roll out safely: enable the router with `LLM_ROUTER_ENABLED=true`, set `LLM_ROUTER_TRAFFIC_PERCENT` small, keep `LLM_ROUTER_SHADOW_MODE=true` to compare decisions, and inspect logs/metrics before increasing traffic.
- `LLM_ROUTER_TRAFFIC_PERCENT=100` routes all traffic through the router; percentages between 1 and 99 are sampled per request.
- The admin budget endpoints use `ADMIN_TOKEN` in the `admin_token` request header and return 403 when missing/mismatched. Always set a strong token in production.
