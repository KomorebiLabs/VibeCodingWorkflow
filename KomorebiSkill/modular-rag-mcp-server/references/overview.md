# Modular RAG MCP Server — Project Overview

## What It Is

A modular, pluggable, observable RAG (Retrieval-Augmented Generation) framework that exposes tools via MCP (Model Context Protocol). The project chains together Hybrid Search + Rerank, multimodal Image Captioning, Ragas evaluation, and MCP tool exposure into a complete, production-ready engineering project — designed as both a working system and a learning resource for RAG/LLM engineer interviews.

## Core Design Philosophy

1. **Spec-Driven Development**: The entire project was built by AI following a `DEV_SPEC.md` document. No hand-written code was required — AI generated all code from the spec.
2. **Skill-Driven Workflow**: AI agents used Skills (`auto-coder`, `qa-tester`, `setup`, `package`) to complete 68 sub-tasks autonomously.
3. **Pluggable Architecture**: Every core component (LLM, Embedding, Reranker, VectorStore, Evaluator) is abstracted behind a factory — switch backends via config, zero code changes.
4. **Full Observability**: Every step in both Ingestion and Query pipelines is traced and visible in a Streamlit Dashboard.

## Three Branches

| Branch | Description | Ideal For |
|--------|-------------|-----------|
| `main` | Clean, complete code (single commit) | Quick start, interview prep, extending |
| `dev` | Same as main + full commit history | Tracing how the project was built step-by-step |
| `clean-start` | Skeleton only (Skills + DEV_SPEC, no code) | Building from scratch using Skills |

## Project Structure

```
MODULAR-RAG-MCP-Server/
├── .claude/skills/          # Built-in skills (clean-start branch)
├── .github/skills/          # Built-in skills (main branch)
├── config/
│   └── settings.yaml        # Provider config (LLM/Embedding/Reranker/etc.)
├── src/
│   ├── core/                # Core types, settings, query engine, trace
│   ├── ingestion/           # Pipeline, chunking, transform, storage
│   ├── libs/                # LLM, Embedding, Reranker, Loader, Splitter, Evaluator
│   ├── mcp_server/          # MCP protocol handler, tools
│   └── observability/       # Dashboard, logging
├── scripts/
│   ├── ingest.py            # CLI: ingest documents
│   ├── query.py             # CLI: query the knowledge hub
│   ├── evaluate.py          # CLI: run evaluation
│   └── start_dashboard.py  # Launch Streamlit dashboard
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── DEV_SPEC.md              # Developer specification (source of truth)
├── main.py                  # MCP server entry point
└── pyproject.toml          # Project config
```

## Five Built-in Skills

| Skill | Trigger | What It Does |
|-------|---------|-------------|
| `auto-coder` | `auto code` / `自动开发` | Sync spec → find task → code → test → commit |
| `qa-tester` | `run QA` / `QA测试` | Full QA: CLI/Dashboard/MCP tests, auto-fix up to 3 rounds |
| `setup` | `setup` / `初始化` | Interactive wizard: provider → API keys → deps → launch |
| `package` | `package` | Clean packaging and distribution |
| `resume-writer` | `写简历` / `resume` | Generate tailored resume bullet points |

## Technical Highlights

### RAG Pipeline Architecture

**Ingestion (File → Vector Store)**:
```
PDF Loader (MarkItDown)
  → Markdown Canonical Format
  → RecursiveCharacterTextSplitter (LangChain)
  → Chunk Refiner + Metadata Enricher + Image Captioner (Vision LLM)
  → Dense Embedding (OpenAI/BGE) + Sparse BM25 Encoding
  → ChromaDB (vectors) + BM25 Index + Image Storage
```

**Query (Question → Answer)**:
```
Query Preprocessor (keyword extraction, expansion)
  → Dense Retriever (vector search) + Sparse Retriever (BM25)
  → RRF Fusion (k=60)
  → Reranker (None / Cross-Encoder / LLM)
  → Response Builder with Citations
```

### Multi-Modal Processing

- **Image-to-Text Strategy**: Extract images from PDF → Vision LLM (GPT-4o, Azure Vision, Qwen-VL, etc.) generates caption → Caption stitched into chunk text
- **Benefit**: Reuse pure-text RAG pipeline. "Search by text, retrieve images" without CLIP or multi-modal vectors
- **Image Storage**: Local filesystem at `data/images/{collection}/`, indexed in SQLite

### MCP Server

- **Protocol**: Model Context Protocol (JSON-RPC 2.0)
- **Transport**: Stdio (stdin/stdout) — no network, privacy-safe
- **Tools**: `query_knowledge_hub`, `list_collections`, `get_document_summary`
- **Integration**: Works with GitHub Copilot, Claude Desktop, Cursor, Claude Code

### Observability

- **Trace System**: Records every stage of Ingestion and Query pipelines as structured JSON logs
- **Dashboard**: Streamlit 6-page app — System Overview / Data Browser / Ingestion Management / Ingestion Trace / Query Trace / Evaluation Panel
- **Dynamic Rendering**: Dashboard auto-adapts to whatever components are configured in `settings.yaml`

### Evaluation

- **Framework**: Ragas + Custom Evaluator (composite pattern)
- **Metrics**: Faithfulness, Context Relevancy, Answer Relevancy, etc.
- **Golden Test Set**: `tests/fixtures/golden_test_set.json` for regression testing
- **Three-Layer Testing**: Unit / Integration / E2E (1200+ test cases)
