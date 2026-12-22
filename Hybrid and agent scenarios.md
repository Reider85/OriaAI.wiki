## Hybrid and agent scenarios

### Shared agent mechanics

- **Tools:** `rag_query` (corporate retrieval), `web_search` (Tavily; requires `TAVILY_API_KEY`), and `file_export` (writes markdown/text to S3/MinIO, slow formats are placeholders). The default tool set is all three; control it with `TOOLS_ENABLED` and per-request `settings.tools_enabled`.
- **Tool calling modes:** `native` (provider function calling), `react` (prompt-emulated tool calling for models without native support), and `hybrid` (native with ReAct fallback when parsing fails). The `ToolCallingAdapter` chooses by provider/model capability matrix unless `settings.tool_calling_mode` is supplied; `REACT_PROMPT_VARIANT` selects `v1_strict`, `v2_tolerant`, or `v3_cot`.
- **Cancellation:** each chat registers a token and subscribes to Redis DB 0; `POST /sessions/{id}/cancel` or the UI Stop button publishes a cancel event. The graph checks cancellation before each node and cancels in-flight LLM/tool calls; partial answers are emitted/persisted where available. Closing the browser tab sends a best-effort beacon cancel.
- **Runaway protection:** state-delta cycle detection (`CYCLE_DETECTION_ENABLED`, threshold `CYCLE_DETECTION_THRESHOLD` default 0.95), `max_iterations` (10 in the chat service), and hard LLM/tool invoke timeouts (`LLM_INVOKE_TIMEOUT_SECONDS`; see wiring note in [ENV.md](https://github.com/Reider85/OriaAI/blob/main/ENV.md#current-wiring-notes)).
- **Durability:** sessions are checkpointed with the selected `CHECKPOINT_BACKEND` (`redis_postgres` default composite; Redis DB 1 WAL + PostgreSQL snapshot, with recovery on restart). `DELETE /sessions/{id}/context` clears a thread. Clearing context is the right action when starting a new topic in the same session ID.
- **Privacy/audit:** PII detection scores user messages and stores only entity types/spans in metadata (`PII_METADATA_ENABLED`); operational logs are masked, and the encrypted forensic stream is enabled by `FORENSIC_STREAM_ENABLED` (with Vault transit in production). Compose dev overrides PII detector to off and KMS to local for fast local startup.

### Scenario 1 — Grounded policy Q&A with citations

**User goal:** "What does our incident response runbook say about Sev-1 escalation?"  
**Flow:** planner calls `rag_query` (or the `rag_first` trigger path) with a query and `top_k=5`; hybrid retrieval fuses BM25 + vector, reranks with BGE; response cites `title`/`source_uri` and pages.  
**Configuration:** Profile B/C; `TOOLS_ENABLED=rag_query`; `RERANKER_ENABLED=true`; `RERANKER_TOP_K=5`; load the runbook with `metadata.title` and `metadata.page`.  
**What to inspect:** SSE retrieved-docs event, tool-call preview (`chunk_count`, `top_score`), citations in the UI, low scores on out-of-corpus questions.  
**Limitations:** chunks expose 200-character previews to the tool response; for long policy answers ensure the source text is chunked/metadata-rich or add a full-content tool/context stage.

### Scenario 2 — Exact identifier lookup (SKU, error code, ticket, clause)

**User goal:** "What changed for SKU AX-4410-B since Q3?" or "Find error E-1042 in the gateway logs docs."  
**Flow:** lexical match is critical; run BM25-only or hybrid with higher `RAG_BM25_WEIGHT` (e.g. 0.65), optionally fuzzy matching after wiring. Reranker can still help order exact hits.  
**Configuration:** `RAG_RETRIEVAL_STRATEGY=bm25` or hybrid with weights 0.65/0.35; `RERANKER_NAME=bge`; consider `TOOLS_ENABLED=rag_query` to avoid web results diluting the answer.  
**What to inspect:** `source_uri` and `title` for exact hit presence; compare recall on an `exact_term` golden set.  
**Limitations:** generated `tsvector` is English unless you add language-specific migrations; `PG_FUZZY_MATCHING_ENABLED` is not wired into the current retriever factory.

### Scenario 3 — Combined internal + external research

**User goal:** "Summarize our internal security policy and compare it with the latest public NIST guidance."  
**Flow:** enable both `rag_query` and `web_search`; the planner chooses tools, may call them in sequence, and combines tool messages in a final answer. `rag_query` stays private to your corpus; `web_search` calls Tavily.  
**Configuration:** `TOOLS_ENABLED=web_search,rag_query` (and optionally `file_export`); `TAVILY_API_KEY`; `TAVILY_SEARCH_DEPTH=basic` for speed or `advanced` for depth; set `TAVILY_TIMEOUT_SECONDS` and `TAVILY_SNIPPET_MAX_CHARS` to bound cost/context.  
**What to inspect:** SSE tool-call events for each tool, snippet counts, and citations; verify `TAVILY_API_KEY` is present or startup validation rejects the tools list.  
**Limitations:** web results are public third-party content; apply your own data-loss policy before sending sensitive prompts to any external LLM or search provider.

### Scenario 4 — Multi-turn investigation with context reset

**User goal:** Ask follow-ups over several messages about a contract, then start a different contract in the same UI session.  
**Flow:** use a stable session ID; the LangGraph checkpointer stores conversation state so follow-ups preserve context. When switching topics, call `DELETE /sessions/{session_id}/context` (or the UI Clear context action), which deletes the checkpoint thread and clears the in-memory session.  
**Configuration:** checkpointer backend and TTL (`CHECKPOINT_BACKEND`, `REDIS_CHECKPOINT_TTL_SECONDS`); `CYCLE_DETECTION_ENABLED=true`; moderate `max_iterations` via service defaults.  
**What to inspect:** checkpoint persistence across service restart (composite recovery), no stale context after reset, and cache invalidation after document updates.

### Scenario 5 — Long-running analysis with user cancellation

**User goal:** A multi-step tool/LLM run takes too long; the user presses Stop or closes the tab.  
**Flow:** UI calls `POST /sessions/{id}/cancel` (or sends a `sendBeacon` on unload) → Redis DB 0 publish → subscriber sets the token → graph raises `GraphCancelled` before/within the next node and emits a cancelled SSE event with partial answer if present.  
**Configuration:** Redis reachable on `REDIS_URL`; `REDIS_URL` is DB 0 only (do not mix with DB 1/2); optional LLM timeout `LLM_INVOKE_TIMEOUT_SECONDS`.  
**What to inspect:** cancellation logged in operational and forensic streams, session state cleanup, and partial answer handling in the UI.

### Scenario 6 — Prevent runaway loops and duplicated retrieval

**User goal:** Ensure agents do not loop forever or re-run identical `rag_query` retrieval calls.  
**Flow:** `IterationMonitor` compares consecutive state deltas; similarity above `CYCLE_DETECTION_THRESHOLD` flags `cycle_detected`; the graph also enforces `max_iterations=10`. The route guard skips the heuristic `rag_retriever` if a `rag_query` tool call already returned chunks for the same normalized query.  
**Configuration:** `CYCLE_DETECTION_ENABLED=true`, `CYCLE_DETECTION_THRESHOLD=0.95` (lower flags loops earlier, higher tolerates more variation); keep `RAG` tools in the request subset unless intentionally disabling retrieval.  
**What to inspect:** cycle-detected logs/SSE events and token usage per session.

### Scenario 7 — Export analysis as an artifact

**User goal:** "Write the comparison as a markdown report I can download."  
**Flow:** enable `file_export`; the model calls the tool with content and format; `md`/`txt` writes an artifact to S3/MinIO and returns `artifact_id`, URL path `/artifacts/{artifact_id}`; the UI renders a download button.  
**Configuration:** `TOOLS_ENABLED` includes `file_export`; S3/MinIO reachable (`S3_*`, bucket lifecycle rules); artifact download uses `S3_BUCKET`.  
**Limitations:** `pdf`, `docx`, `odt`, `xls`, `xlsx` are placeholder slow paths in this revision (they return a generating status and a `.txt` placeholder artifact); only `md`/`txt` are production-ready exports. Artifact retention follows the bucket lifecycle (30 days in the dev setup).

### Scenario 8 — Local/private model with ReAct tool calling

**User goal:** Run with a model that lacks native function calling (for example an Ollama model) while still allowing tools.  
**Flow:** `LLM_PROVIDER=ollama` is validated as an allowed value, but `LLMProviderFactory` currently raises `NotImplementedError` for Ollama in Phase 1/2 and the service falls back to a placeholder response in the simple path; the repository's supported route for local models is the `scripts/pilot_ollama_react.py` pilot and the `ToolCallingAdapter` in `react`/`hybrid` mode.  
**Configuration:** install `llm-client[ollama]`, run Ollama, choose `tool_calling_mode="react"` in request settings and a `REACT_PROMPT_VARIANT` (`v1_strict`, `v2_tolerant`, `v3_cot`). For native-capable providers use `native` or `hybrid` (native first, ReAct fallback on parse failure).  
**What to inspect:** ReAct parse failures, tool execution success rate (pilot target >= 80%), and latency.  
**Limitations:** full Ollama provider integration is a roadmap item; do not set `LLM_PROVIDER=ollama` in a production Compose deployment expecting real completions in this revision.

### Scenario 9 — Cost-aware routing and budget guard

**User goal:** Keep monthly LLM spend under control while preserving quality for high-value requests.  
**Flow:** with `LLM_ROUTER_ENABLED=true` and rollout percent > 0, `LLMRouter` picks provider/model from policy, cost table, capability matrix, budget guard and circuit breaker; shadow mode logs what it would choose without changing the actual provider.  
**Configuration:** `LLM_MONTHLY_BUDGET_USD`, `LLM_ROUTER_DEFAULT_POLICY`, `LLM_ROUTER_TRAFFIC_SPLIT`, `LLM_ROUTER_TRAFFIC_PERCENT`, `LLM_ROUTER_COST_GUARD_THRESHOLD`, `LLM_CIRCUIT_BREAKER_ERROR_THRESHOLD`, `LLM_ROUTER_SHADOW_MODE`, optional `MODEL_COSTS_CONFIG_PATH` / `MODEL_CAPABILITIES_CONFIG_PATH` YAML overrides. Use `GET /admin/cost-guard/status` with `admin_token` to inspect spend; `POST /admin/cost-guard/reset` resets it.  
**What to inspect:** `router_shadow_comparison` operational events, `llm_client_*` cost/budget metrics, circuit-breaker state, and provider error rates.  
**Limitations:** custom cost/capability YAML files are only loaded if the path exists; missing paths fall back to built-in defaults. `CUSTOM-OPENAI`/`ZAI` capability entries should be kept aligned with the model names you route to.

### Scenario 10 — External agents via MCP preview

**User goal:** Let another agent call OriaAI's retrieval/export tools over the Model Context Protocol.  
**Flow:** set `MCP_SERVER_ENABLED=true` (`MCP_SERVER_TRANSPORT=sse` supported; `websocket` is validated but not a full production transport yet). The service mounts `/mcp/tools`, `/mcp/tools/{name}`, and `/mcp/health`, exposing `rag_query`, `file_export`, `web_search`.  
**Configuration:** `MCP_SERVER_ENABLED=true`, allowed transport, tool credentials, and trusted network placement. The UI MCP checkbox is display-only; the actual toggle is the env variable.  
**Limitations:** preview feature; no OAuth/signed manifests in this revision; do not expose it publicly without a gateway and authentication.
