## Evaluation and A/B experiments

### What is measured

`RAGEvaluator` in [`src/llm_client/rag/eval/evaluator.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/eval/evaluator.py) evaluates a JSONL dataset of queries with known relevant document IDs:

- **Recall@5** — a query is a hit if any of the top-5 retrieved IDs is in `relevant_doc_ids`; the reported metric is the fraction of hit queries. It is binary per query, not fractional recall across all relevant IDs.
- **Per-category recall@5 and average latency** — grouped by the dataset's `category` field (for example `exact_term`, `semantic`).
- **A/B criteria** in `RAGEvaluator.ab_test()`: overall recall@5 improvement >= threshold (default 15%), semantic-category improvement >= threshold (default 15%), and treatment-minus-baseline latency overhead < threshold (default 100 ms). The hybrid script intentionally applies a regression gate instead: 0% minimum improvement and a 10,000 ms latency budget.

**Important limitation:** the repository's A/B runners use a deterministic synthetic corpus (100 short documents) and `MockRetrievalPipeline` to compare retrieval strategies and rerankers. They validate the evaluation harness and relative behavior, but they do not issue queries against your live `documents` table or your ingested corporate corpus. Results are not a substitute for a live-corpus evaluation.

### Dataset format

Datasets live under [`datasets/rag_eval/`](https://github.com/Reider85/OriaAI/tree/main/datasets/rag_eval). One JSON object per line:

```json
{"query": "Redis connection configuration", "relevant_doc_ids": ["doc_1"], "category": "exact_term", "subtype": "error_code"}
{"query": "How do I configure a connection pool", "relevant_doc_ids": ["doc_4", "doc_15"], "category": "semantic"}
```

Required fields: `query` (non-empty string), `relevant_doc_ids` (non-empty list of non-empty strings), `category` (non-empty string). Optional fields such as `subtype` are used by scripts for breakdowns. Dataset loading/reporting is in [`evaluator.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/eval/evaluator.py); the reference corpus is in [`corpus.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/eval/corpus.py) and [`mock_pipeline.py`](https://github.com/Reider85/OriaAI/blob/main/src/llm_client/rag/eval/mock_pipeline.py).

### Running the existing evaluations

```bash
# Reranker vs no reranker (synthetic corpus; writes reports/ab_test_reranker_*.json)
.\.venv\Scripts\python.exe scripts\ab_test_reranker.py --queries 20 --output reports

# Hybrid vs vector-only exact-term recall (synthetic corpus)
.\.venv\Scripts\python.exe scripts\ab_test_hybrid_rag.py --queries 15 --output reports
.\.venv\Scripts\python.exe scripts\ab_test_hybrid_rag.py --quick --output reports

# Semantic-cache pilot metrics (requires Redis DB 2 and cache embeddings)
.\.venv\Scripts\python.exe scripts\ab_test_semantic_cache.py \
  --queries-file datasets/rag_eval/phase3_semantic_cache_eval.jsonl

# Router shadow-mode pilot (default 60 minutes; use --offline for a short smoke run)
.\.venv\Scripts\python.exe scripts\ab_test_router_shadow_mode.py \
  --offline --duration-minutes 0 --max-requests 5 --interval-seconds 0

# ReAct tool-calling pilot (requires a reachable Ollama endpoint/model)
.\.venv\Scripts\python.exe scripts\pilot_ollama_react.py \
  --ollama-url http://localhost:11434 --model llama3.1:8b --variant v2_tolerant
```

Reports are JSON files under `reports/` unless a different `--output` is supplied. The semantic-cache script prints its report and may exit before writing `--output`; capture stdout or inspect its exit code (`0` pass, `2` partial, `1` rollback required) in automation. The router shadow script emits `router_shadow_comparison` operational events and checks cost predictability (stdev <= 0.10), overrun rate <= 20%, and that decisions are logged.

Pilot thresholds are configurable: `PILOT_SEMANTIC_CACHE_HIT_RATE_THRESHOLD` (0.15), `PILOT_SEMANTIC_CACHE_STALE_RATE_THRESHOLD` (0.01), `PILOT_SEMANTIC_CACHE_HIT_LATENCY_MS` (100), `PILOT_SEMANTIC_CACHE_ROLLBACK_HIT_RATE` (0.10), `PILOT_SEMANTIC_CACHE_AVG_LLM_COST_USD` (0.001).

### Evaluating a real corporate corpus

To measure actual retrieval quality you need to add a live-corpus harness. A practical procedure:

1. **Build a golden set.** Sample 50-200 real questions and map each to the actual `documents.id` IDs (or source URIs) that answer it. Include a balanced set of exact identifiers/SKUs/error codes, policy/process questions, multi-document questions, and unanswerable questions. Keep a held-out split if you will tune weights.
2. **Export or query the live index.** Add an adapter around `RagPipeline`/`HybridRetriever` that runs the same strategy/reranker configuration as production and returns `id`/`source_uri` for each chunk. The current `RAGEvaluator` constructs `MockRetrievalPipeline` internally, so this requires a small code extension or a separate evaluation script; do not assume the mock numbers reflect production.
3. **Run baselines and treatments.** Compare at least: BM25-only, vector-only (if enabled), hybrid, hybrid + reranker, and weight variants. Record latency alongside recall, because reranking and vector calls add cost.
4. **Check the reranker and cache criteria before rollout.** Require recall improvement without unacceptable latency regression; a reranker that improves synthetic recall but exceeds the latency budget should stay disabled or be limited to high-value requests.
5. **Re-run after corpus/schema changes.** Document updates, embedding-model changes, new connectors, and `PG_TEXT_SEARCH_CONFIG` changes can invalidate comparisons.

`datasets/rag_eval/phase3_semantic_cache_eval.jsonl` is the cache pilot dataset. Its expected semantic duplicates are useful as a template for cache hit testing, but it is not a substitute for your own duplicate-question set.
