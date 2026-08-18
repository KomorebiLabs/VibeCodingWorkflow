# Modular RAG MCP Server — RAG Knowledge & Interview Guide

## Core RAG Concepts

### What is RAG?

Retrieval-Augmented Generation (RAG) combines a retriever (finds relevant documents) with a generator LLM (produces the answer). The key insight: LLMs have a knowledge cutoff and hallucinate; RAG grounds answers in real documents.

### Why RAG over Fine-tuning?

| | Fine-tuning | RAG |
|-|-----------|-----|
| **Fresh data** | Requires retraining | Always uses latest documents |
| **Transparency** | Knowledge baked into weights | Citations show sources |
| **Cost** | Expensive retraining | Cheap to update documents |
| **Hallucination** | Still possible | Grounded in retrieved docs |
| **Latency** | Fast (single call) | Slower (retrieval + generation) |

### RAG Evaluation Metrics (Ragas)

| Metric | What It Measures |
|--------|----------------|
| **Faithfulness** | Does the answer stay faithful to the retrieved context? |
| **Answer Relevancy** | Is the answer relevant to the query? |
| **Context Precision** | Are the top-ranked retrieved chunks actually relevant? |
| **Context Recall** | Did we retrieve enough relevant context? |
| **Answer Correctness** | Does the answer match ground truth? |

## Hybrid Search Explained

### The Problem

- **Dense retrieval** (embeddings): Great at semantic similarity ("how to treat X") but misses exact keyword matches ("XYZ-123 medication")
- **Sparse retrieval** (BM25): Great at exact keyword matches but misses semantic synonyms ("treating X" ≠ "therapy for X")

### The Solution: Hybrid Search

Run both searches in parallel, then fuse the results.

### BM25 (Sparse Retrieval)

BM25 = Best Matching 25, a probabilistic ranking function:
```
Score = IDF(t) × (tf(t,d) × (k+1)) / (tf(t,d) + k × (1 - b + b × |d|/avgdl))
```
Where:
- `tf(t,d)` = term frequency of term `t` in document `d`
- `IDF(t)` = inverse document frequency (rarer terms score higher)
- `k` ≈ 1.2–2.0 (term frequency saturation)
- `b` ≈ 0.75 (document length normalization)

### Dense Embeddings

- Text → high-dimensional vector via embedding model (e.g., `text-embedding-3-small`, 1536 dimensions)
- Cosine similarity: `cos(θ) = (A·B) / (||A|| × ||B||)`
- Top-K retrieval: find K vectors closest to query vector

### RRF (Reciprocal Rank Fusion)

Used to combine ranked results from multiple retrieval methods:

```python
def rrf_fusion(results_list, k=60):
    scores = defaultdict(float)
    for results in results_list:
        for rank, doc_id in enumerate(results, 1):
            scores[doc_id] += 1 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)
```

- `k` is a smoothing parameter (typically 60)
- Higher `k` = more equal weight across methods
- Lower `k` = top-ranked results dominate

## Reranking

### Why Rerank?

Rough retrieval (Hybrid Search) optimizes for recall — gets many candidates. Reranking optimizes for precision — picks the best among candidates.

### Cross-Encoder Reranker

- Input: `[query, document]` pair
- Output: relevance score (e.g., 0.0–1.0)
- Process: Pass both through a transformer model jointly (unlike bi-encoder which encodes separately)
- Trade-off: More accurate but slower — only run on Top-M (e.g., M=10–30)

Common models: `cross-encoder/ms-marco-MiniLM-L-6-v2`, `BAAI/bge-reranker-base`

### LLM-as-Reranker

- Prompt the LLM to score or rank candidate documents
- More flexible but more expensive and potentially inconsistent
- Requires strict output format (e.g., JSON ranked list)

## Chunking Strategies

| Strategy | How It Works | Pros | Cons |
|----------|-------------|------|------|
| **Fixed-size** | Split by character/Token count | Simple, fast | May break semantic units |
| **Recursive** | Split by hierarchy: paragraph → sentence → char | Respects boundaries | Complex to tune |
| **Semantic** | Split at embedding similarity drops | Maximally coherent | Slower |
| **Structural** | Split by Markdown/HTML headings | Preserves document structure | Depends on formatting |

This project uses **LangChain RecursiveCharacterTextSplitter** on Markdown output from PDF parsing.

## Chunk Size Considerations

- Too small: lose context, can't answer complex questions
- Too large: noise from irrelevant content, may exceed LLM context
- Typical range: 256–1024 tokens
- This project: configurable via `settings.yaml`

## Multi-Modal RAG

### Approaches

1. **Image-to-Text (Captioning)**: Extract images → Vision LLM generates caption → embed caption alongside text (this project uses this approach)
2. **Multi-Modal Embedding**: Use CLIP to embed images directly into the same vector space
3. **Multi-Modal Generation**: Use multi-modal LLM to generate answer with both text and image context

### Vision LLM Options

| Provider | Model | Best For |
|----------|-------|---------|
| OpenAI | GPT-4o, GPT-4o-mini | Best quality, GPT-4o recommended |
| Azure OpenAI | GPT-4o | Enterprise, compliance |
| Ollama | llava, bakllava, moondream | Local, free |
| Qwen | qwen-vl-max | Chinese documents |
| Gemini | gemini-2.0-flash | Cost-effective |

## MCP (Model Context Protocol)

### What is MCP?

MCP = Model Context Protocol. A standard protocol for AI assistants to use external tools and resources.

### How It Works

```
AI Assistant (MCP Host)
    │
    │  JSON-RPC 2.0
    ▼
MCP Server (our server)
    │
    │  calls tools
    ▼
Knowledge Base (files, DBs, APIs)
```

### MCP Transport

This project uses **Stdio transport**:
- Server runs as a subprocess
- Communication via stdin/stdout (JSON-RPC messages)
- No network required — privacy-safe for local files

### MCP Tools in This Project

| Tool | Description |
|------|-------------|
| `query_knowledge_hub` | Main retrieval — returns cited answer |
| `list_collections` | List available document collections |
| `get_document_summary` | Get document metadata and summary |

## Pluggable Architecture Pattern

### The Factory Pattern

```python
# settings.yaml
llm:
  provider: azure
  model: gpt-4o

# factory.py
def get_llm():
    settings = load_settings()
    if settings.llm.provider == "azure":
        return AzureLLM(...)
    elif settings.llm.provider == "openai":
        return OpenAILLM(...)
    elif settings.llm.provider == "deepseek":
        return DeepSeekLLM(...)
```

### Why This Matters

1. **A/B Testing**: Switch providers without code changes
2. **Cost Optimization**: Switch between cheap/fast models
3. **Privacy**: Use local Ollama for sensitive data
4. **Resilience**: Fall back to another provider if one is down

## Common Interview Questions

### Q: Why hybrid search over pure vector search?

A: Pure vector search excels at semantic similarity but struggles with exact keyword matches (proper nouns, IDs, technical terms). BM25 handles exact matches well. Hybrid search combines both for better recall.

### Q: Why RRF over score-based fusion?

A: RRF uses only ranks, not raw scores. Different retrieval methods (BM25 vs. dense) have incompatible score ranges. RRF normalizes by rank, making fusion more robust.

### Q: Why not rerank all results?

A: Cross-Encoder is expensive (joint encoding of query+doc). Reranking 1000 results would be too slow. The pattern is: coarse recall (many candidates, fast) → rerank (few candidates, accurate).

### Q: How does file deduplication work?

A: SHA256 hash of the source file is computed before processing. We check `ingestion_history` table — if the same hash exists with status `success`, we skip processing entirely (zero-cost incremental update).

### Q: What happens when you update a document?

A: The new file hash differs from the stored hash. The new document is fully reprocessed. The old chunks are removed via `delete_by_metadata(source_path=...)` from Chroma, and new chunks are upserted. Idempotent — multiple runs produce the same result.
