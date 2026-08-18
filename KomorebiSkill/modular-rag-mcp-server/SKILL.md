---
name: modular-rag-mcp-server
description: "Modular RAG MCP Server expert for the project at https://github.com/jerry-ai-dev/MODULAR-RAG-MCP-SERVER. Provides comprehensive knowledge about: (1) Full RAG pipeline architecture — Ingestion (PDF→Markdown→Chunk→Transform→Embed→Upsert) and Query (Hybrid Search + Rerank); (2) Pluggable architecture — LLM/Embedding/Reranker/VectorStore factories via config/settings.yaml; (3) MCP Server design — JSON-RPC, Stdio transport, tools (query_knowledge_hub, list_collections, get_document_summary); (4) Multi-stage retrieval — BM25 sparse + Dense vector + RRF fusion + Cross-Encoder/LLM rerank; (5) Multi-modal processing — Image-to-Text captioning with Vision LLM; (6) Observability — Trace system, Streamlit Dashboard, Ragas evaluation; (7) Project learning, interview prep, resume writing, and auto-coding workflows. Use when discussing RAG, MCP, Hybrid Search, Rerank, BM25, Embedding, VectorStore, ChromaDB, Azure OpenAI, DeepSeek, Ollama, Skill-driven development, Streamlit Dashboard, Dev Spec, or any aspect of this modular RAG project."
---

# Modular RAG MCP Server — Reference Skill

Comprehensive knowledge about the [Modular RAG MCP Server](https://github.com/jerry-ai-dev/MODULAR-RAG-MCP-SERVER) project.

## Quick Reference

### What This Project Is

A modular, pluggable, observable RAG (Retrieval-Augmented Generation) framework exposing tools via MCP (Model Context Protocol). It chains together Hybrid Search + Rerank, multimodal Image Captioning, Ragas evaluation, and MCP tool exposure into a complete, production-ready engineering project.

### Core Capability Overview

| Module | Capability |
|--------|------------|
| **Ingestion Pipeline** | PDF → Markdown → Chunk → Transform → Embedding → Upsert |
| **Hybrid Search** | Dense (vector) + Sparse (BM25) + RRF Fusion + Rerank |
| **MCP Server** | Standard MCP protocol tools: `query_knowledge_hub`, `list_collections`, `get_document_summary` |
| **Dashboard** | Streamlit 6-page management platform |
| **Evaluation** | Ragas + Custom evaluation system with golden test set |
| **Observability** | Full-chain white-box tracing for Ingestion and Query |
| **Skill-Driven** | auto-coder / qa-tester / package / setup / resume-writer skills |

### Key Tech Stack

- **Python** (100%)
- **ChromaDB** — vector store
- **BM25** — sparse retrieval
- **LangChain** — `RecursiveCharacterTextSplitter` for chunking
- **MCP SDK** (`mcp` package) — JSON-RPC over Stdio
- **Streamlit** — dashboard
- **Ragas** — evaluation framework
- **LLM Providers**: Azure OpenAI, OpenAI, DeepSeek, Ollama (pluggable via factory)

## Architecture Overview

### Two Main Pipelines

**Ingestion Pipeline** (file → stored vectors):
```
PDF Loader → Markdown Converter → Chunk Splitter → Transform (Refine/Enrich/Caption)
→ Dense Embedding + Sparse (BM25) Encoding → VectorStore + BM25 Index Upsert
```

**Query Pipeline** (question → answer):
```
Query Preprocessor → Dense Retriever (vector search) + Sparse Retriever (BM25)
→ RRF Fusion → Reranker (None/Cross-Encoder/LLM) → Response Builder
```

### Pluggable Architecture

Every core component is abstracted via a base class + factory pattern. Switch backends by editing `config/settings.yaml` — zero code changes needed.

```
config/settings.yaml
    │
    ├─→ LLM Factory ──→ Azure / OpenAI / DeepSeek / Ollama
    ├─→ Embedding Factory ──→ OpenAI / Azure / Ollama
    ├─→ Reranker Factory ──→ None / Cross-Encoder / LLM
    ├─→ VectorStore Factory ──→ Chroma (primary)
    └─→ Evaluator Factory ──→ Ragas / Custom
```

## Key Concepts

### Hybrid Search + RRF Fusion

1. **Dense Retrieval**: Compute query embedding → cosine similarity search in ChromaDB
2. **Sparse Retrieval**: BM25 keyword search on tokenized chunks
3. **RRF (Reciprocal Rank Fusion)**: `Score = 1/(k+Rank_Dense) + 1/(k+Rank_Sparse)`, typically k=60
4. **Rerank**: Take Top-M candidates → Cross-Encoder score `[query, chunk]` pairs OR LLM-judge ranking

### MCP Server Tools

| Tool | Purpose | Key Params |
|------|---------|-----------|
| `query_knowledge_hub` | Main retrieval entry | `query`, `top_k`, `collection` |
| `list_collections` | List available collections | — |
| `get_document_summary` | Get doc metadata/summary | `doc_id` |

MCP transport: **Stdio** (JSON-RPC over stdin/stdout). No network required.

### Multi-Modal Image Processing

- **Strategy**: Image-to-Text (Captioning)
- **Flow**: Extract images from PDF → Vision LLM (GPT-4o/Azure Vision) generates caption → Caption stitched into chunk text
- **Benefit**: Reuse pure-text RAG pipeline for "search by text, get image" results

### File Integrity Check (Deduplication)

- SHA256 hash of source file computed before processing
- Query `ingestion_history` table — if same hash with status `success`, skip all processing (zero-cost incremental update)
- Storage: SQLite at `data/db/ingestion_history.db`

## Three Branches

| Branch | Description | Use When |
|--------|-------------|---------|
| `main` | Clean, complete code (1 commit) | Quick start, interview, extending |
| `dev` | Same as main + full commit history | Want to trace development steps |
| `clean-start` | Skeleton only (Skills + DEV_SPEC, no code) | Want to build from scratch using Skills |

## Related Skills (in this project's own skills/)

This project includes built-in skills at `.github/skills/`:

| Skill | Purpose |
|-------|---------|
| `auto-coder` | Spec-driven auto-coding: read spec → find task → code → test → commit |
| `qa-tester` | Full QA: CLI/Dashboard/MCP testing, up to 3 auto-fix rounds |
| `setup` | Interactive wizard: provider selection → API keys → deps → config → launch |
| `package` | Clean packaging and distribution |
| `resume-writer` | Generate tailored resume bullet points from project |
| `interview-prep` | Mock interview with 3 directions, scoring, and reports |
| `project-learner` | 45 knowledge points across 10 domains via guided Q&A |
| `project-review` | Code review against DEV_SPEC |

## Detailed References

- **Project overview & goals**: See [references/overview.md](references/overview.md)
- **DEV_SPEC architecture**: See [references/dev-spec.md](references/dev-spec.md)
- **RAG knowledge & interview questions**: See [references/rag-knowledge.md](references/rag-knowledge.md)
