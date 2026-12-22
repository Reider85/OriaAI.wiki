## How the RAG pipeline works

### End-to-end flow

```
 External connector / ETL
 (SharePoint, Confluence, file share, CRM, ...)
          |
          | normalized text + metadata -> POST /documents
          v
 +----------------------+      +-------------------------------+
 | PostgreSQL documents |      | Optional vector store          |
 | - content            |      | - Chroma or pgvector          |
 | - metadata JSONB     |      | - 1000-char chunks, 200        |
 | - generated tsvector |      |   overlap                      |
 | - SHA-256 hash       |      +---------------+---------------+
 +----------+-----------+                      |
            |                                  |
            +----------+-----------------------+
                       |
          query -> +---v-------------------+
                   | HybridRetriever       |
                   | vector + BM25 in      |
                   | parallel (or one leg) |
                   +---+-------------------+
                       |
                       v
             weighted RRF fusion (top 50)
                       |
                       v
          reranker chain (default BGE, top 5)
                       |
                       v
     chunks: source_uri, title, page, preview, score
                       |
                       v
               rag_query tool / agent
```

### Ingestion and indexing

`POST /documents` is handled by the agent service in [`src/llm_client/agent/service.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/agent/service.py). The request is validated by `DocumentIngestRequest`:

| Field | Required | Meaning |
|---|---|---|
| `user_id` | yes | Collection/owner key. The database schema expects a UUID string and creates the matching `users` row during ingestion. |
| `content` | yes | Full text to index. Stored as one `documents` row and indexed by BM25. |
| `source_type` | no | Free-form source label, default `api`; also stored in vector chunk metadata. |
| `source_uri` | no | Canonical link or identifier of the source; returned with citations and stored in chunk metadata. |
| `metadata` | no | Arbitrary JSON object. `title` and `page` are read by retrieval/reranking output; `title` is also weighted in the generated `tsvector`. |

Indexing steps in [`src/llm_client/rag/indexing/hybrid_indexer.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/indexing/hybrid_indexer.py):

1. **BM25 / full-text leg.** The document is inserted into PostgreSQL (`documents` table). The `search_vector` column is `GENERATED ALWAYS AS STORED`; the current migration builds it from `content` (weight A) and `metadata->>'title'` (weight B). The unique `content_hash` (SHA-256 of `content`) makes insertion an upsert.
2. **Vector leg (optional).** When a vector store and embedding function are configured, text is split by the vector writer into ~1000-character chunks with ~200-character overlap and written to collection `documents`. Chunk metadata includes `document_id`, `user_id`, `chunk_index`, `source_uri` and `source_type`.
3. **Facts extraction (optional).** When enabled, an LLM extracts up to `FACTS_EXTRACTION_MAX_FACTS_PER_DOC` factual statements (document truncated to 5000 characters) and stores their embeddings in `documents_facts`. Failures are logged without failing ingestion.
4. The endpoint returns `{document_id, status, bm25_indexed, vector_indexed}`. `status` is `indexed` when no vector leg is configured and `partial` when a configured vector leg failed.

### Retrieval stages

The pipeline is implemented in [`src/llm_client/rag/pipeline.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/pipeline.py), with strategy settings in [`src/llm_client/rag/config.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/config.py).

1. **Vector leg.** `VECTOR_TOP_K` (default 20) candidates are fetched. `VECTOR_SEARCH_TYPE=mmr` (default) fetches `VECTOR_FETCH_K` (default 40) and diversifies with `VECTOR_LAMBDA_MULT` (default 0.5); `similarity` does a plain similarity search.
2. **BM25 leg.** PostgreSQL full-text query returns up to the retrieval limit, ordered by `ts_rank`. Optional fuzzy matching (`PG_FUZZY_MATCHING_ENABLED`) adds `pg_trgm` similarity when wired (see [current wiring notes](https://github.com/Reider85/OriaAI/blob/main/ENV.md#current-wiring-notes)).
3. **Fusion.** In `hybrid` mode both legs run concurrently and are combined by weighted RRF:

   `score(d) = vector_weight / (60 + rank_vector(d)) + bm25_weight / (60 + rank_bm25(d))`

   `RAG_HYBRID_TOP_K` (default 50) limits the fused list. RRF uses ranks, not raw BM25/vector scores.
4. **Reranking.** When `RERANKER_ENABLED=true`, the fused list is reranked down to `RERANKER_TOP_K` (default 5) using BGE by default. If `RERANKER_FALLBACK_CHAIN` is set, named rerankers are tried in order. A reranker that fails its health check or raises is skipped; if all fail, the first `top_k` fused documents are returned unchanged with neutral score `1.0`.
5. **Output contract.** `RagPipeline.retrieve()` returns:

   ```json
   {
     "chunks": [
       {
         "source_uri": "confluence://SPACE/PAGE/123",
         "title": "On-call policy",
         "page": 2,
         "content_preview": "First 200 characters of the retrieved text...",
         "score": 0.83
       }
     ],
     "chunk_count": 1,
     "top_score": 0.83,
     "source_uris": ["confluence://SPACE/PAGE/123"]
   }
   ```

   Chunks carry a 200-character preview, not the full text. `score` means the reranker score after reranking, the RRF score when reranking is skipped/fused ranking is kept, or `1.0` for identity fallback, so scores are only comparable within the same configuration.

**Degradation behavior**

- `RAG_RETRIEVAL_STRATEGY=hybrid` with no vector store but a working PostgreSQL pool degrades to BM25-only.
- `hybrid` with neither a vector store nor PostgreSQL returns an empty result.
- `vector` with no vector store returns an empty result.
- `bm25` requires PostgreSQL; without it retrieval returns an empty result.
- Missing/empty query text returns an empty result rather than an error.
