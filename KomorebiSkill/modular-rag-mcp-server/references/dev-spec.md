# Modular RAG MCP Server — DEV_SPEC Architecture Reference

This document summarizes key architectural decisions from the project's DEV_SPEC.md. For full details, see the [original DEV_SPEC.md](https://github.com/jerry-ai-dev/MODULAR-RAG-MCP-SERVER/blob/main/DEV_SPEC.md) in the repository.

## Design Philosophy

- **Pluggable Architecture**: Every core component has a Base class + Factory. Switching backends = edit `settings.yaml`, zero code changes.
- **Observable**: Every pipeline stage records structured trace data.
- **Config-Driven**: No hardcoded values — all provider choices, model names, and thresholds come from `config/settings.yaml`.

## Storage Architecture (SQLite for Lightweight Persistence)

| Module | Database File | Purpose |
|--------|--------------|---------|
| File Integrity | `data/db/ingestion_history.db` | SHA256 hash tracking, incremental ingestion |
| Image Index | `data/db/image_index.db` | image_id → file path mapping |
| BM25 Metadata | `data/db/bm25/` (future) | Inverted index and IDF stats |

ChromaDB stores: dense vectors + sparse vectors + chunk text + metadata.

## Ingestion Pipeline (Stage-by-Stage)

```
Source File
    │
    ├─ [File Integrity Check] ── SHA256 hash ── Query ingestion_history.db
    │                                    │
    │                                    ├─ Hash exists + status=success → SKIP (zero-cost)
    │                                    └─ New/modified → continue
    │
    ├─ [Load] ── PDF Loader (MarkItDown) → canonical Markdown Document
    │           └─ Output: {text: markdown, metadata: {source_path, doc_type, page, title, images}}
    │
    ├─ [Split] ── LangChain RecursiveCharacterTextSplitter → List[Chunk]
    │           └─ Each chunk: {text, chunk_index, start_offset, end_offset, metadata}
    │
    ├─ [Transform] ── Chain of: ChunkRefiner → MetadataEnricher → ImageCaptioner
    │                ├─ Refine: merge broken paragraphs, remove noise
    │                ├─ Enrich: generate Title/Summary/Tags via LLM
    │                └─ Caption: Vision LLM generates image descriptions
    │
    ├─ [Embed] ── Parallel: Dense Embedding (OpenAI/BGE) + Sparse BM25 Encoding
    │            └─ Batch processing with content-hash deduplication
    │
    └─ [Upsert] ── Atomic write to: ChromaDB + BM25 Index + ImageStorage
                  └─ Idempotent via chunk_id = hash(source_path + chunk_index + content_hash)
```

## Query Pipeline (Stage-by-Stage)

```
User Query
    │
    ├─ [Query Processing] ── Keyword Extraction → Query Expansion (synonyms)
    │                       ├─ Sparse route: expanded keywords
    │                       └─ Dense route: original query (single encoding)
    │
    ├─ [Dense Retrieval] ── Compute query embedding → ChromaDB cosine similarity
    │                      └─ Return Top-N candidates + scores
    │
    ├─ [Sparse Retrieval] ── BM25 algorithm on inverted index
    │                      └─ Return Top-N candidates + BM25 scores
    │
    ├─ [Fusion] ── RRF (k=60): Score = 1/(k+Rank_Dense) + 1/(k+Rank_Sparse)
    │             └─ Unified ranked list of candidates
    │
    ├─ [Rerank] ── (optional, configurable)
    │             ├─ None: return RRF Top-K directly
    │             ├─ Cross-Encoder: score [query, chunk] pairs → re-rank
    │             └─ LLM Rerank: prompt LLM to rank candidates
    │             └─ Fallback: if rerank fails, return RRF Top-K
    │
    └─ [Response] ── ResponseBuilder with citations + optional image content
```

## MCP Server Design

### Protocol
- JSON-RPC 2.0 over **Stdio transport** (stdin/stdout)
- `stdout` = valid MCP messages only (no logs/debug output)
- `stderr` = structured logs

### Tool Definitions

| Tool | Input | Output |
|------|-------|--------|
| `query_knowledge_hub` | `query: str`, `top_k?: int`, `collection?: str` | Structured results with citations |
| `list_collections` | (none) | Collection names, descriptions, doc counts |
| `get_document_summary` | `doc_id: str` | Title, summary, creation time, tags |

### Citation Format

```json
{
  "answer": "...",
  "citations": [
    {"id": 1, "source": "xxx.pdf", "page": 5, "text": "原文片段...", "score": 0.92}
  ]
}
```

Images returned as Base64-encoded `{type: "image", data: "...", mimeType: "image/png"}`.

## Configuration Schema (`settings.yaml`)

```yaml
llm:
  provider: azure        # azure | openai | ollama | deepseek
  model: gpt-4o

embedding:
  provider: openai
  model: text-embedding-3-small

vector_store:
  backend: chroma       # chroma | qdrant | pinecone

retrieval:
  sparse_backend: bm25  # bm25 | elasticsearch
  fusion_algorithm: rrf
  rerank_backend: none   # none | cross_encoder | llm

vision_llm:
  enabled: true
  provider: openai
  model: gpt-4o

evaluation:
  backends: [ragas, custom_metrics]

dashboard:
  enabled: true
  port: 8501
  traces_dir: ./logs
```

## Factory Registration Pattern

```python
# src/libs/llm/llm_factory.py
def get_llm():
    settings = load_settings()
    if settings.llm.provider == "azure":
        return AzureLLM(settings.llm)
    elif settings.llm.provider == "openai":
        return OpenAILLM(settings.llm)
    elif settings.llm.provider == "deepseek":
        return DeepSeekLLM(settings.llm)
    elif settings.llm.provider == "ollama":
        return OllamaLLM(settings.llm)
```

## Document Lifecycle Management

`DocumentManager` coordinates cross-storage deletes:
1. ChromaDB: `delete_by_metadata(source=...)`
2. BM25 Indexer: `remove_document(source=...)`
3. ImageStorage: delete image files
4. FileIntegrity: `remove_record(hash=...)`

## Observability: Trace Data Model

### Query Trace
```json
{
  "trace_id": "uuid",
  "trace_type": "query",
  "timestamp": "ISO8601",
  "user_query": "...",
  "collection": "...",
  "stages": {
    "query_processing": {"method": "...", "keywords": [...], "latency_ms": 12},
    "dense_retrieval": {"top_k": [...], "scores": [...], "latency_ms": 45},
    "sparse_retrieval": {"top_k": [...], "scores": [...], "latency_ms": 23},
    "fusion": {"algorithm": "rrf", "k": 60, "latency_ms": 5},
    "rerank": {"backend": "cross_encoder", "top_k": [...], "latency_ms": 120}
  },
  "total_latency_ms": 205
}
```

### Ingestion Trace
```json
{
  "trace_id": "uuid",
  "trace_type": "ingestion",
  "timestamp": "ISO8601",
  "source_path": "...",
  "collection": "...",
  "stages": {
    "load": {"method": "markitdown", "images_found": 3, "latency_ms": 234},
    "split": {"method": "recursive_splitter", "chunks": 47, "avg_length": 512, "latency_ms": 56},
    "transform": {"refined": 47, "enriched": 47, "captioned": 3, "latency_ms": 1200},
    "embed": {"dense_ms": 890, "sparse_ms": 120, "batch_count": 2, "latency_ms": 1010},
    "upsert": {"method": "chroma", "count": 47, "latency_ms": 234}
  },
  "total_latency_ms": 2790,
  "total_chunks": 47,
  "total_images": 3
}
```

## Streamlit Dashboard Pages

| Page | Purpose |
|------|---------|
| System Overview | Component config, data stats |
| Data Browser | Browse indexed documents, chunks, images |
| Ingestion Management | Trigger ingestion, view/delete documents |
| Ingestion Trace | Per-ingestion stage breakdown |
| Query Trace | Per-query stage breakdown |
| Evaluation Panel | Run evaluation, view metrics |

## Provider Support Matrix

| Provider | LLM | Embedding | Vision | Local |
|---------|-----|-----------|--------|-------|
| OpenAI | ✅ | ✅ | ✅ | ❌ |
| Azure OpenAI | ✅ | ✅ | ✅ | ❌ |
| DeepSeek | ✅ | ❌ (use OpenAI) | ❌ | ❌ |
| Ollama | ✅ | ✅ | ✅ (llava) | ✅ |
| Qwen | ✅ | ✅ | ✅ | ❌ |
| Gemini | ✅ | ✅ | ✅ | ❌ |
