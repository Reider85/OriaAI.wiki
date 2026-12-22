## Searching the corpus through UI and API

### Streamlit UI

Open `http://localhost:8501` (or the port supplied to `scripts/start.ps1`). In the sidebar Settings panel:

- enable **RAG query (documents)** (and optionally web search/file export);
- choose **Strategy**: `hybrid` (BM25 + vector), `vector`, or `bm25`;
- choose **top_k** (1-20; default 5 in the UI);
- choose **Reranker**: `bge`, `cohere`, or `none`;
- optionally choose the router policy and tool-calling mode.

The UI sends these as per-request `settings` to the agent service; they override environment defaults for that request. Keep `rag_query` enabled and ask a question referencing your corpus ("Find the incident response policy for Sev-1 outages and cite the page"). Tool-call previews and RAG citations show retrieved sources.

### HTTP API

The agent service is at `http://127.0.0.1:8000` by default.

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness/readiness |
| `POST /sessions/{session_id}/chat` | Start an agent run; body `{message, user_id?, settings?}`; returns `202` |
| `GET /sessions/{session_id}/stream` | SSE stream of tokens, tool events, retrieved documents, errors and completion |
| `POST /sessions/{session_id}/cancel` | Cancel a running session (Redis DB 0 pub/sub) |
| `DELETE /sessions/{session_id}/context` | Delete the session checkpoint/context |
| `POST /documents` | Ingest a document |
| `PUT /documents/{document_id}` | Update/re-index a document |
| `DELETE /documents/{document_id}` | Delete a document |
| `GET /artifacts/{artifact_id}` | Download an exported artifact |
| `GET /metrics` | Prometheus metrics |
| `POST /admin/cost-guard/reset`, `GET /admin/cost-guard/status` | Admin budget controls; require `admin_token` header |
| `/mcp/tools`, `/mcp/tools/{name}`, `/mcp/health` | MCP server preview when `MCP_SERVER_ENABLED=true` |

Example RAG chat request:

```bash
curl -sS -X POST http://127.0.0.1:8000/sessions/demo-session/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Find the incident response runbook and summarize escalation steps.",
    "user_id": "8f14e45f-ea9f-4b2f-b6c6-0d5a3f6f2c11",
    "settings": {
      "tools_enabled": ["rag_query"],
      "retrieval_strategy": "hybrid",
      "reranker": "bge",
      "top_k": 5
    }
  }'

curl -N http://127.0.0.1:8000/sessions/demo-session/stream
```

The SSE stream is the output channel; the POST returns immediately with `{"status":"ok","session_id":"demo-session"}`. A session ID is application-generated or caller-selected; reuse a stable ID for multi-turn conversation and reset with the context endpoint when you want a clean thread.

### How the agent decides to retrieve

- Tools are selected from `TOOLS_ENABLED` at startup, and a request can override the subset with `settings.tools_enabled` (an explicit empty list disables tools for that request).
- With tools bound, the planner LLM may call `rag_query` with a query argument and optional `top_k` (validated 1-20). The tool returns the chunks contract above.
- Independently, the graph has a lightweight `rag_first` heuristic: if the latest human message contains one of `найди`, `search`, `find`, `документ`, `look up`, `поиск`, and no `rag_query` tool call has already retrieved that same normalized query, it routes through a `rag_retriever` node. This is a keyword heuristic, not semantic intent classification; use a model with reliable tool calling for production flows and do not depend on trigger words alone.
- In a multi-turn run, the graph loops between planner and tool executor until a direct answer is produced, `max_iterations` (10) is reached, cycle detection fires, or cancellation/timeout occurs.
