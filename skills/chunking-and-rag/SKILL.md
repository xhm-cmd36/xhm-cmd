---
name: chunking-and-rag
description: Design document chunking, embedding, indexing, retrieval, and reranking pipelines for RAG systems. Use when building semantic search or grounded Q&A over private corpora.
---

# Chunking and RAG

## Workflow
1. Analyze document structure (headings, tables, code, transcripts) and choose structure-aware chunking before fixed-size slicing.
2. Set chunk size and overlap based on retrieval granularity and query type; attach rich metadata (source, section, timestamp, ACL).
3. Combine dense vector search with lexical/BM25 hybrid retrieval and optional reranking.
4. Enforce citation grounding: instruct generation to answer only from retrieved passages and cite chunk IDs.
5. Evaluate with a golden Q&A set measuring Recall@k, MRR/NDCG, faithfulness, and answer relevance.

## Checklist
- Deduplicate near-identical chunks and strip boilerplate headers/footers.
- Filter by tenant/permission metadata at retrieval time, never post-generation.
