## Current limitations and extension points

The following are known boundaries of this revision, documented so that expectations match the implementation:

1. **No built-in enterprise connectors or file parsing.** Ingestion is text JSON; build connectors/parsers outside OriaAI and call the API.
2. **Tenancy/auth are incomplete.** `user_id` is a UUID owner key used by BM25; there is no API auth or vector metadata filter. Add gateway auth/RBAC and per-tenant filtering before multi-tenant production use.
3. **Language configuration is partial.** `PG_TEXT_SEARCH_CONFIG` affects query-side settings in code paths that use it, but migrations hardcode English `tsvector` generation; fuzzy matching is not wired into the current retriever factory.
4. **Vector deletion is best-effort.** `DELETE /documents/{id}` reliably removes the PostgreSQL row/facts/cache references, but vector chunk cleanup is not guaranteed; reconcile or rebuild vector indexes on sync.
5. **Facts are stored but not wired into default retrieval.** `documents_facts` is indexed for future/custom retrieval; the default `RagPipeline` does not consume it when constructing context.
6. **Semantic cache uses OpenAI embeddings and requires document identifiers.** Config and Redis storage exist, but current RAG chunk outputs may not provide the IDs the cache expects; verify before relying on it.
7. **Evaluation harness is synthetic.** Live-corpus evaluation requires the extension described above.
8. **Ollama is a pilot, not a complete provider.** ReAct/hybrid tool-calling adapters and the pilot script exist; full Ollama integration is roadmapped.
9. **Slow export formats and MCP websocket transport are preview/placeholders.**
10. **Inline citations contain previews.** `RagPipeline` returns 200-character previews; for long-form grounded answers considered adding a full-text context stage or adjusting the output contract.
