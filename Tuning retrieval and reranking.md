## Tuning retrieval and reranking

### Retrieval parameters

| Variable | Default | Effect | Practical guidance |
|---|---|---|---|
| `RAG_RETRIEVAL_STRATEGY` | `hybrid` | Selects `vector`, `bm25`, or `hybrid` | Start with `hybrid` when a vector store is healthy; use `bm25` for SKUs, error codes, contract clauses, exact names; use `vector` only for semantic exploration. |
| `RAG_BM25_WEIGHT` / `RAG_VECTOR_WEIGHT` | `0.5` / `0.5` | RRF weights in hybrid mode | Must both be > 0, < 1, and sum to 1.0 (strict validation). Raise BM25 weight for exact identifiers; raise vector weight for paraphrased questions. |
| `RAG_HYBRID_TOP_K` | `50` | Candidates kept after fusion before reranking | Keep well above `RERANKER_TOP_K` so the reranker has choices. |
| `VECTOR_TOP_K` | `20` | Vector candidates (and current default per-leg count in hybrid) | 10-50 is typical; larger values increase latency and context work. |
| `VECTOR_FETCH_K` | `40` | MMR candidate pool | Must exceed `VECTOR_TOP_K` for MMR to have room to diversify. |
| `VECTOR_SEARCH_TYPE` | `mmr` | `mmr` or `similarity` | MMR reduces near-duplicate chunks; similarity is simpler/faster. Any value other than `mmr` is treated as similarity. |
| `VECTOR_LAMBDA_MULT` | `0.5` | MMR relevance/diversity trade-off | Higher favors relevance; lower favors diversity. |
| `VECTOR_SCORE_THRESHOLD` | `0.0` | Declared minimum score threshold | Currently not applied by the retriever factory in this revision; rely on reranking/top-k thresholds instead. |
| `BM25_TOP_K` | `20` | Per-leg candidate count for BM25 | Current `HybridRetriever` defaults both legs to `VECTOR_TOP_K` when no explicit per-leg value is passed; verify wiring before relying on a different BM25 value. |
| `RERANKER_TOP_K` | `5` | Final chunks returned to the agent | 3-8 is typical for context cost; UI `top_k` overrides per request. |
| `PG_TEXT_SEARCH_CONFIG` | `english` | Query-side PostgreSQL text search config | See language caveat above; generated tsvector remains English in current migrations. |
| `PG_FUZZY_MATCHING_ENABLED` | `false` | Enables `pg_trgm` fuzzy matching | Settings exists; current retriever construction defaults fuzzy off, so wire it explicitly before relying on it. |

### Reranker parameters

| Variable | Default | Effect |
|---|---|---|
| `RERANKER_ENABLED` | `true` | Disables reranking when false; still truncates to `RERANKER_TOP_K`. |
| `RERANKER_NAME` | `bge` | Reranker used by `RagPipeline`: `bge`, `cohere`, `identity` (plus registered names). If `cohere` is selected without `COHERE_API_KEY`, config falls back to `bge`. |
| `RERANKER_FALLBACK_CHAIN` | empty | Comma-separated ordered chain (max 3), e.g. `cohere,bge,identity`. When empty, the single `RERANKER_NAME` reranker is used. |
| `RERANKER_DEFAULT` | `bge` in `.env.example`; code fallback `identity` | Default for registry consumers (`get_default_reranker`); the pipeline itself reads `RERANKER_NAME`. |
| `RERANKER_MODEL_NAME` | `BAAI/bge-reranker-base` | HuggingFace model ID for BGE (278M parameters, roughly 600 MB on disk). |
| `RERANKER_MODEL_DIR` | `./models/bge-reranker-base` | Local model directory; if it exists, BGE loads from it, otherwise from the model ID (downloading if allowed). Compose uses `/app/models/bge-reranker-base`. |
| `RERANKER_DEVICE` | `cpu` | `cpu` or `cuda`. |
| `RERANKER_MAX_LENGTH` | `512` | Max sequence length passed to the cross-encoder and used to truncate document text. |
| `RERANKER_BATCH_SIZE` | `8` | Cross-encoder batch size (increase for GPU). |
| `COHERE_API_KEY` | empty | Required for Cohere reranker; absence triggers fallback to BGE. |
| `COHERE_RERANK_MODEL` | `rerank-multilingual-v3.0` | Cohere rerank model. |
| `COHERE_TIMEOUT_SECONDS` | `10` | Cohere timeout; values are parsed as integer seconds. |
| `COHERE_MONTHLY_BUDGET` | `50` | Documented budget placeholder; not enforced by the Cohere adapter in this revision. |

Download BGE once (the start script does this if missing and reranking is enabled):

```bash
.\.venv\Scripts\python.exe scripts\download_bge_reranker.py
```

Reranking trade-offs: BGE runs locally on CPU/GPU and adds model inference time; Cohere adds network latency and per-call cost but avoids local model memory. Identity/disabled reranking returns fusion order and is useful as an A/B baseline.

### Choosing a configuration

| Need | Suggested starting point |
|---|---|
| Fast keyword lookup over policies/contracts | `RAG_RETRIEVAL_STRATEGY=hybrid`, BM25 weight 0.6-0.7, BGE rerank, `RERANKER_TOP_K=5`, `RERANKER_ENABLED=true` |
| Semantic questions over documentation | hybrid 0.4-0.5 BM25 weight, vector store + embeddings, reranker enabled |
| SKU/error-code/ticket-ID lookup | BM25-only or hybrid with high BM25 weight; optionally enable `PG_FUZZY_MATCHING_ENABLED` after wiring |
| Lowest latency / no model download | `RERANKER_ENABLED=false`, Chroma+tiny/fast embedding or BM25-only; watch recall in A/B test |
| Strict source freshness | disable semantic cache or keep TTL small; run updates/deletes promptly; reconcile vector chunks |
