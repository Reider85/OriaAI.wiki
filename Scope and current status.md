## Scope and current status

OriaAI is an environment-configured Python platform combining a FastAPI agent service, a Streamlit UI, a PostgreSQL-backed retrieval layer, optional vector search and rerankers, and Redis/PostgreSQL checkpointing. This guide describes what the code in this repository actually does today. Where a capability is a preview, an optional integration, or not implemented, it is marked explicitly.

| Capability | Current implementation | Notes |
|---|---|---|
| Document ingestion | `POST /documents` accepts JSON text (`content`), `user_id`, `source_type`, optional `source_uri` and `metadata` | There are no built-in SharePoint/Confluence/Jira/file-system connectors and no PDF/DOCX parser in the service. An external ETL/connector must extract and normalize text first. |
| Full-text retrieval | PostgreSQL `tsvector` + GIN index, queried with `websearch_to_tsquery` and ranked with `ts_rank` | Called the BM25 leg in the code and UI. No separate BM25 index is maintained. |
| Vector retrieval | Chroma or pgvector through LangChain, with OpenAI/custom/ZAI or local SentenceTransformer embeddings | `VECTOR_STORE_KIND=none` by default; hybrid retrieval then degrades to the BM25 leg. |
| Hybrid fusion | Weighted Reciprocal Rank Fusion (RRF) over vector and BM25 result lists | Weights must be strictly between 0 and 1 and sum to 1.0. |
| Reranking | BGE cross-encoder (local, default), Cohere API, identity, or a fallback chain | BGE model is downloaded separately unless already present. Cohere is optional and requires `COHERE_API_KEY`. |
| Index-time enrichment | Facts extraction into `documents_facts`; semantic answer cache in Redis DB 2 | Both are implemented as Phase 3 features; see [Caches and cost control](Caches-and-cost-control) for wiring details and limitations. |
| Evaluation | JSONL datasets plus deterministic A/B runners for reranker, hybrid retrieval, semantic cache, router shadow mode and ReAct pilot | The RAG evaluators use a synthetic corpus and `MockRetrievalPipeline`, not the live PostgreSQL/vector index. |
| Agent tools | `rag_query`, `web_search`, `file_export`; MCP server preview exposing the same tools | `file_export` produces real `md`/`txt` artifacts; slow formats are placeholders in the current phase. |
| Privileged APIs | `/admin/cost-guard/*` use the `ADMIN_TOKEN` header | There is no general authentication/RBAC middleware on `/documents` or `/sessions/*` in this codebase. Run the service behind a trusted network or gateway. |

**Configuration source of truth.** Runtime defaults come from the Pydantic `Settings` model in [`src/llm_client/config.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/config.py), direct environment reads in RAG/UI/script modules, and Docker Compose overrides. Every variable is documented in [ENV.md](https://github.com/Reider85/OriaAI/blob/main/ENV.md).
