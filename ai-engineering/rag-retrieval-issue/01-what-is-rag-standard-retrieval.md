---
publish_desk_active: true
author: "Ilakkuvaselvi Manoharan"
status: "published"
createdAt: "2026-06-25"
updatedAt: "2026-06-25"
publish_desk:
  title: "What Is RAG? Standard Retrieval-Augmented Generation Explained"
  slug: what-is-rag-standard-retrieval
  excerpt: "A beginner-friendly guide to standard RAG — how LLMs retrieve document chunks from vector databases, why it works, where it fails, and how Naive, Advanced, and Modular RAG evolved."
  category: ai-engineering
  tags:
    - rag
    - vector database
    - embeddings
    - retrieval
    - llm
    - naive rag
    - advanced rag
  premium: false
  magazines:
    - ai-engineering
  issue:
    id: rag-retrieval-issue
    number: 2
    part: 1
---

# What Is RAG?

> Standard retrieval connects an LLM to your documents through vector search.

**Retrieval-Augmented Generation (RAG)** combines two memories:

1. **Parametric memory** — what the LLM learned during training (frozen weights)
2. **Non-parametric memory** — an external knowledge base you control (documents, wikis, PDFs)

The term was coined by **Lewis et al. (NeurIPS 2020)**: retrieve relevant passages, then condition generation on them. The result is more factual, updatable, and traceable answers than prompting alone.

---

## The four-step pipeline

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  1. INDEX   │ →  │  2. RETRIEVE│ →  │ 3. AUGMENT  │ →  │ 4. GENERATE │
│  Chunk docs │    │  Embed query│    │ Stuff context│   │  LLM answer │
│  → vectors  │    │  → top-K    │    │  into prompt │    │  with cites │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Step 1 — Index

Your documents are split into **chunks** (typically 256–1024 tokens). Each chunk is converted to a **dense embedding vector** and stored in a vector database (Pinecone, Weaviate, pgvector, Chroma, etc.).

### Step 2 — Retrieve

When a user asks a question, the query is embedded with the same model. The system finds the **top-K nearest neighbors** by cosine similarity or dot product.

### Step 3 — Augment

Retrieved chunks are inserted into the LLM prompt:

```
Context: [chunk 1] [chunk 2] [chunk 3]
Question: {user query}
Answer based only on the context above:
```

### Step 4 — Generate

The LLM writes an answer grounded in the provided context. Good implementations also return **source citations** so users can verify claims.

---

## Three RAG paradigms (Gao et al. 2024 survey)

| Paradigm | What it adds | Typical use |
|---|---|---|
| **Naive RAG** | Index → retrieve → generate (linear pipeline) | Quick prototypes, FAQ bots |
| **Advanced RAG** | Query rewriting, hybrid search, reranking, chunk compression | Production Q&A with better recall |
| **Modular RAG** | Swappable modules: routing, scheduling, fusion, caching | Enterprise platforms, multi-source |

```
Naive RAG:     [Index] ──▶ [Retrieve] ──▶ [Generate]

Advanced RAG:  [Index] ──▶ [Pre-retrieval rewrite] ──▶ [Retrieve + rerank]
                              ──▶ [Post-retrieval compress] ──▶ [Generate]

Modular RAG:   [Router] ──▶ [Search module A | B | C] ──▶ [Fusion] ──▶ [Generate]
```

---

## Why RAG matters

| Problem with LLMs alone | How RAG helps |
|---|---|
| Hallucination | Answers constrained to retrieved evidence |
| Stale knowledge | Update the index, not the model |
| No provenance | Citations link answers to source chunks |
| Domain gaps | Inject proprietary docs at query time |

---

## Where standard RAG breaks

1. **Wrong chunk retrieved** → confident wrong answer (no self-check)
2. **Global questions** → "What are the main themes across 10,000 docs?" fails because top-K misses the forest for the trees
3. **Multi-hop reasoning** → answer requires connecting facts across distant chunks
4. **Relationship queries** → "How is entity A connected to entity B?" needs structure, not similarity

These gaps motivate **Graph RAG** (structure + global summaries) and **Agentic RAG** (planning + self-correction).

---

## Key research

| Paper | Contribution |
|---|---|
| Lewis et al. 2020 | Foundational RAG: parametric + non-parametric memory |
| Karpukhin et al. 2020 (DPR) | Dense passage retrieval for open-domain QA |
| Gao et al. 2024 | Survey: Naive → Advanced → Modular RAG |
| Zhao et al. 2024 | RAG for AI-generated content survey |

---

## When to use standard RAG

✅ Answer lives in your documents  
✅ Speed and cost matter (sub-second to few seconds)  
✅ Questions are specific and local ("What is our refund policy?")  
✅ You can tolerate occasional retrieval misses  

❌ Skip if you need corpus-wide synthesis, multi-hop reasoning, or guaranteed self-correction

→ **Next:** [Graph RAG Explained](./02-graph-rag-knowledge-graphs.md)

---

*Part 1 of 5 · [Issue cover](./00-issue-cover-rag-vs-graph-vs-agentic.md)*
