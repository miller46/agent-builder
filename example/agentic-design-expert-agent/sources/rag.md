# 14 - Retrieval Augmented Generation (RAG)

RAG grounds LLM responses in real, up-to-date data by retrieving relevant documents and injecting them into the prompt before generation. Bridges the gap between static training data and live information.

## Basic Pipeline

1. **Indexing:** Document -> Chunk into segments -> Encode chunks as vectors -> Store in vector DB
2. **Retrieval:** User query -> Encode query -> Search vector DB for top-K similar chunks -> Inject into prompt
3. **Generation:** LLM answers using the retrieved context

## Chunking Strategies

**Fixed-size (e.g., 512 tokens, 10-20% overlap):** Simplest. Fast, deterministic, no extra models. Ignores semantic boundaries. Surprisingly, a 2026 benchmark found fixed 512-token chunks performed nearly as well as recursive splitting and outperformed both semantic and proposition-based chunking — smaller fragments dilute accuracy and waste retrieval focus.

**Recursive character splitting:** Tries separators in hierarchy (double newline -> newline -> sentence -> space) until chunks fit target size. LangChain's default. Good balance of simplicity and quality. **Where most teams should start.**

**Semantic chunking:** Uses embedding model to group sentences by cosine similarity. Chunks are semantically coherent but expensive and slow. Produces variable-length chunks that can be very small. Use when documents have no reliable structural markers (transcripts, freeform text).

**Document-aware/structural:** Splits on document structure (markdown headers, HTML tags, PDF sections). Preserves author's intended organization. Requires format-specific parsers.

**Core tradeoff:** Every strategy trades context preservation against retrieval precision. Smaller chunks = more precise matching, less context. Larger chunks = more context, more noise.

## Retrieval Methods

- **Semantic search:** Vector similarity (cosine, dot product) — finds conceptually related content
- **BM25 keyword search:** Term frequency-based — finds exact keyword matches
- **Knowledge graphs:** Structured entity relationships — finds connected information
- **Agentic retrieval:** LLM decides what to search for, evaluates results, searches again — most capable, most expensive

## Hybrid Search (Semantic + Keyword)

Now considered the production standard for enterprise RAG. Semantic search alone misses exact keyword matches ("NATO", "CVE-2025-53773"). Keyword search alone misses paraphrases ("heart attack" won't find "myocardial infarction"). Hybrid captures both.

Combination: `H = (1 - alpha) * keyword_score + alpha * vector_score` or Reciprocal Rank Fusion (RRF). Databases with native hybrid support: Weaviate, Pinecone, Elasticsearch, Meilisearch.

## Reranking

A second-stage relevance scoring step after initial retrieval. Retrieve 50-100 candidates with hybrid search (fast, broad), then a cross-encoder scores each (query, document) pair jointly and reorders by relevance. Return top 5-10 to the LLM.

Cross-encoders process query and document together as a single input — much more accurate than bi-encoders (which encode independently) but too slow for first-stage retrieval over millions of documents.

**Impact:** Cross-encoder reranking improves RAG accuracy by 33-40% for only ~120ms additional latency.

Leading models: Cohere Rerank 4 Pro, Pinecone Rerank, open-source `cross-encoder/ms-marco-MiniLM-L-12-v2`.

## Advanced Patterns

**HyDE (Hypothetical Document Embeddings):** LLM generates a hypothetical answer to the query, that answer is embedded and used for search instead of the original query. Bridges the semantic gap between terse queries and detailed documents. Adds one LLM call of latency.

**Query expansion:** Generate multiple reformulations (synonyms, related terms, different phrasings), retrieve for each, merge results. Boosts recall without sacrificing precision when paired with reranking.

**Multi-hop retrieval:** Break complex questions into sub-questions, retrieve for each, use retrieved context to formulate follow-up queries, synthesize across all retrieved information. Necessary for questions requiring information from multiple documents.

**Contextual RAG (Anthropic):** Prepend a short context summary to each chunk before embedding (e.g., "This chunk is from a 2024 SEC filing by Acme Corp discussing Q3 revenue"). Helps embedding model and retriever understand chunks in context.

## Concrete Failure Examples

**Extraction errors:** Asked who was the 15th First Lady, agentic RAG incorrectly identified Mary Todd Lincoln (actually the 16th). Led to wrong final answer.

**Context window overflow:** A chemistry question caused accumulated context across retrieval iterations to hit 208,600 tokens, exceeding the 200,000 limit.

**Inexhaustive retrieval:** Asked "How many people walked on the moon by end of 1969?", answered "2" (missed Apollo 12). Failed to exhaustively search for all relevant missions.

**Distractor documents:** Semantically similar but factually irrelevant chunks get retrieved and mislead the LLM.

**Missing conditional context:** A compliance clause that only applies "if transaction exceeds 10M euros" gets retrieved without its condition — dangerous in regulated industries.

## Effectiveness by Approach

| Approach | Multi-Hop Accuracy |
|----------|-------------------|
| Naive RAG | ~40% |
| Agentic RAG | ~60% |
| Plan-based execution | ~100% |
