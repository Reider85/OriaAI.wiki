<div align="center">

# OriaAI Wiki

**Production-grade AI agents you can actually trust — cancellable, auditable, and grounded in your documents.**

LangGraph agent orchestration · Hybrid RAG (BM25 + vector + rerankers) · PII-aware dual-stream logging · Multi-provider LLMs · Full local stack in one command

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Reider85/OriaAI/blob/main/LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Tests: 194 passing](https://img.shields.io/badge/tests-194%20passing-brightgreen.svg)](https://github.com/Reider85/OriaAI/blob/main/docs/README.md#testing)
[![Latest Release](https://img.shields.io/github/v/release/Reider85/OriaAI?include_prereleases&sort=semver)](https://github.com/Reider85/OriaAI/releases)
[![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-336791.svg?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Infra: Redis | MinIO | Vault](https://img.shields.io/badge/infra-Redis%20%7C%20MinIO%20%7C%20Vault-red.svg)](https://github.com/Reider85/OriaAI/blob/main/docs/README.md#what-is-running-after-start)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://docs.astral.sh/ruff/)
[![Type check: mypy](https://img.shields.io/badge/types-mypy-2.7.0+-blue.svg)](http://mypy-lang.org/)

[Website](https://reider85.github.io/OriaAI/) · [Quick start](https://github.com/Reider85/OriaAI/blob/main/README.md#quick-start) · [Full documentation](https://github.com/Reider85/OriaAI/blob/main/docs/README.md) · [Environment variables](https://github.com/Reider85/OriaAI/blob/main/ENV.md) · [Contributing](https://github.com/Reider85/OriaAI/blob/main/CONTRIBUTING.md)

</div>

---

> Practical guide for running OriaAI as a search and question-answering layer over corporate documents, configuring retrieval quality, evaluating changes, and designing agent workflows.

**Repository documentation:** [Root README](https://github.com/Reider85/OriaAI/blob/main/README.md) · [Full documentation](https://github.com/Reider85/OriaAI/blob/main/docs/README.md) · [Every environment variable](https://github.com/Reider85/OriaAI/blob/main/ENV.md) · [`.env.example`](https://github.com/Reider85/OriaAI/blob/main/.env.example)

## Wiki pages

| Page | What it covers |
|---|---|
| [Scope and current status](Scope-and-current-status) | Capabilities table, current implementation status, configuration source of truth |
| [How the RAG pipeline works](How-the-RAG-pipeline-works) | End-to-end flow, ingestion and indexing, retrieval stages, degradation behavior |
| [Configuring OriaAI for corporate RAG](Configuring-OriaAI-for-corporate-RAG) | Minimal setup sequence and configuration profiles A–E |
| [Preparing and loading a corporate corpus](Preparing-and-loading-a-corporate-corpus) | Connector/ETL steps, tenant keys, async loading, update/delete, index verification, language notes |
| [Searching the corpus through UI and API](Searching-the-corpus-through-UI-and-API) | Streamlit settings, HTTP API reference, RAG chat example, how the agent decides to retrieve |
| [Tuning retrieval and reranking](Tuning-retrieval-and-reranking) | Retrieval and reranker parameters, model download, configuration recipes |
| [Caches and cost control](Caches-and-cost-control) | Semantic answer cache, facts extraction, cost-aware LLM router |
| [Evaluation and A/B experiments](Evaluation-and-A-B-experiments) | Metrics, dataset format, existing evaluation scripts, evaluating a live corporate corpus |
| [Hybrid and agent scenarios](Hybrid-and-agent-scenarios) | Shared agent mechanics and ten end-to-end scenarios |
| [Operations, security and troubleshooting](Operations-security-and-troubleshooting) | Health, ports and logs, troubleshooting table, security and governance checklist |
| [Current limitations and extension points](Current-limitations-and-extension-points) | Known boundaries of this revision and where to extend |

## Related repository files

- [`ENV.md`](https://github.com/Reider85/OriaAI/blob/main/ENV.md) — every environment variable, default, validation rule, and wiring note
- [`.env.example`](https://github.com/Reider85/OriaAI/blob/main/.env.example) — annotated template
- [`src/llm_client/rag/`](https://github.com/Reider85/OriaAI/tree/main/src/llm_client/rag) — pipeline, config, retrieval, rerankers, evaluation
- [`src/llm_client/agent/`](https://github.com/Reider85/OriaAI/tree/main/src/llm_client/agent) — graph, tools, service endpoints, router, tool-calling adapter
- [`src/llm_client/ui/`](https://github.com/Reider85/OriaAI/tree/main/src/llm_client/ui) — Streamlit UI, settings panel, auto-cancel
- [`scripts/`](https://github.com/Reider85/OriaAI/tree/main/scripts) — A/B tests, probes, model downloads, start/stop helpers
- [`migrations/`](https://github.com/Reider85/OriaAI/tree/main/migrations) — PostgreSQL schema chain (documents, tsvector, facts)
- [`docs/`](https://github.com/Reider85/OriaAI/tree/main/docs) — architecture decision records and full project documentation
