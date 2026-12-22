## Preparing and loading a corporate corpus

### 1. Build the connector/ETL outside OriaAI

OriaAI is the retrieval and agent layer, not a document-management connector. A typical ingestion service should:

1. Connect to each corporate source (for example SharePoint/OneDrive, Confluence, Jira, network file shares, CRM/ERP exports) using the organization's approved API or crawl method.
2. Extract plain text and normalize encoding. For PDFs/Office files, convert to text and preserve page/section metadata yourself.
3. Apply access-control and PII policy before sending content to the service. The configured Presidio PII detector is a detection/metadata component, not a redaction or access-control gateway.
4. Emit one logical document per retrievable unit with stable metadata:
   - `source_uri`: stable canonical URI or business key (used for citations and idempotent sync);
   - `metadata.title`: human-readable title (weighted by full-text search);
   - `metadata.page` (and any section/department/classification fields): preserved in the document JSONB and used in response formatting;
   - `source_type`: e.g. `confluence`, `sharepoint`, `pdf`, `jira`, `api`.
5. Keep a mapping from source URI/version to OriaAI `document_id` so updates and deletions target the right row.

Recommended text sizes: the generated `tsvector` indexes the full `content`; the optional vector leg splits around 1000 characters with 200-character overlap; facts extraction reads at most 5000 characters. Very large documents can be indexed as one row, but splitting by page/section often improves citations and reranking.

### 2. Choose the tenant/collection key

`user_id` is required on ingestion and is inserted into the `users` table. The schema column is UUID, so supply a UUID string (for example a stable UUID derived from your tenant/workspace key, not an arbitrary label). `RagPipeline.retrieve(..., user_id=...)` and `BM25Retriever` support scoping BM25 results when a non-empty, non-`anonymous` user ID is passed. **In the current agent path, `rag_query` and the `rag_retriever` node call the pipeline without forwarding the session `user_id`, so agent queries search across all documents.** Only direct callers that pass `user_id` get BM25 scoping today.

**Current tenancy caveat:** this is not full multi-tenant isolation. `content_hash` is globally unique, vector retrieval has no `user_id` metadata filter, the agent does not forward `user_id` into retrieval, and the API does not authenticate callers. Use one trusted collection per deployment or keep tenant-specific data in separate deployments/databases until RBAC and vector filtering are added.

### 3. Load documents asynchronously

`POST /documents` accepts JSON, not multipart file uploads. Example:

```bash
curl -sS -X POST http://127.0.0.1:8000/documents \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "8f14e45f-ea9f-4b2f-b6c6-0d5a3f6f2c11",
    "source_type": "confluence",
    "source_uri": "confluence://ENG/PAGE/12345",
    "metadata": {
      "title": "Incident response runbook",
      "page": 4,
      "department": "SRE",
      "updated_at": "2026-12-01T10:00:00Z"
    },
    "content": "Full normalized text of the page..."
  }'
```

Typical response:

```json
{
  "document_id": "0d0e4b1e-7d7e-4c55-8f1f-2d5a1d9e6b10",
  "status": "indexed",
  "bm25_indexed": true,
  "vector_indexed": false
}
```

- `vector_indexed` is `null` when no vector store is configured, `true` when chunks were written, and `false` when the configured vector leg failed. A failed vector leg returns `status: "partial"` while the BM25 row remains available.
- Writes are upserted by SHA-256 `content_hash`. Two identical texts submitted for different users collide on that global unique key; avoid posting duplicate content across tenants. The response's newly generated `document_id` is not a reliable lookup for a conflicting content hash; store IDs from your own source map or query the database.
- There is no bulk endpoint. For initial loads, use a bounded concurrent client with retries and rate limiting; keep requests below the service/DB timeout budgets.

### 4. Update and delete on source changes

Update content and metadata for an existing row:

```bash
curl -sS -X PUT http://127.0.0.1:8000/documents/0d0e4b1e-7d7e-4c55-8f1f-2d5a1d9e6b10 \
  -H "Content-Type: application/json" \
  -d '{
    "source_type": "confluence",
    "source_uri": "confluence://ENG/PAGE/12345",
    "metadata": {"title": "Incident response runbook", "page": 4},
    "content": "Updated normalized text..."
  }'
```

`PUT` updates the PostgreSQL content/hash/metadata (which regenerates `search_vector`), removes old facts, attempts best-effort vector cleanup/re-indexing, and returns `status: "updated"`. It does not change `user_id` or the document ID.

Delete a removed source document:

```bash
curl -sS -X DELETE http://127.0.0.1:8000/documents/0d0e4b1e-7d7e-4c55-8f1f-2d5a1d9e6b10
```

`DELETE` invalidates semantic-cache entries that reference the document, deletes the PostgreSQL row (cascading facts), and returns `{"status":"deleted","document_id":"..."}`. In the current implementation, vector-store cleanup on delete is only a best-effort/placeholder log rather than a guaranteed chunk deletion. If you use Chroma or pgvector, reconcile stale vector chunks after deletes or rebuild the collection during sync jobs.

### 5. Verify the index

```bash
# Health
curl http://127.0.0.1:8000/health

# PostgreSQL row and generated tsvector presence
docker compose exec postgres psql -U postgres -d llm_client -c \
  "SELECT id, user_id, source_type, source_uri, metadata->>'title' AS title,
          length(content) AS chars, search_vector IS NOT NULL AS has_vector
   FROM documents ORDER BY created_at DESC LIMIT 10;"

# Facts count when extraction is enabled
docker compose exec postgres psql -U postgres -d llm_client -c \
  "SELECT document_id, count(*) FROM documents_facts GROUP BY document_id LIMIT 10;"
```

Then run a test query through the UI or API and inspect the returned `source_uris`, `title`, `page`, `content_preview` and scores.

### Full-text language and scoping notes

- The generated `search_vector` expression in migrations 007/008 is hardcoded to the PostgreSQL `english` configuration, while the query side exposes `PG_TEXT_SEARCH_CONFIG`. For Russian or another language, create a matching generated column/index migration and ensure the retriever uses the same configuration; changing only the environment variable is not sufficient in the current revision.
- At the `RagPipeline`/`BM25Retriever` level, BM25 scopes by `user_id` only when a non-empty, non-`anonymous` value is passed; passing no user identifier searches across all documents. The current agent tool/node does not forward the session `user_id`, so agent retrieval is global. Vector search has no metadata filter, so a vector-enabled deployment should be treated as single-collection unless you add forwarding and filtering.
- `metadata.title` affects full-text ranking (weight B) and is returned in citations when present; `source_uri` is the fallback title.
