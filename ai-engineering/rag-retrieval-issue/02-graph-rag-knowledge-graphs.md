---
publish_desk_active: true
author: "Ilakkuvaselvi Manoharan"
status: "published"
createdAt: "2026-06-25"
updatedAt: "2026-06-25"
publish_desk:
  title: "Graph RAG Explained — Knowledge Graphs for Global Questions"
  slug: graph-rag-knowledge-graphs-explained
  excerpt: "How Microsoft GraphRAG builds LLM-generated knowledge graphs, community summaries, and local vs global search — with use cases in legal, compliance, and biomedical data."
  category: ai-engineering
  tags:
    - graph rag
    - knowledge graph
    - microsoft graphrag
    - community detection
    - global search
    - local search
  premium: false
  magazines:
    - ai-engineering
  issue:
    id: rag-retrieval-issue
    number: 2
    part: 2
---

# Graph RAG Explained

> When your question is about the whole corpus — not a single paragraph — you need a graph.

**Graph RAG** augments retrieval with a **knowledge graph** built from your documents. Instead of only matching embedding similarity, the system understands **entities, relationships, and communities** across the entire dataset.

The landmark paper is **Edge et al. 2024** — *From Local to Global: A Graph RAG Approach to Query-Focused Summarization* ([arXiv:2404.16130](https://arxiv.org/abs/2404.16130)). Microsoft open-sourced the implementation as [GraphRAG on GitHub](https://github.com/microsoft/graphrag).

---

## Standard RAG vs Graph RAG

```
STANDARD RAG                         GRAPH RAG
─────────────                        ─────────

  Query                                Query
    │                                    │
    ▼                                    ▼
 Vector DB                           Query router
 (similarity)                              │
    │                          ┌───────────┴───────────┐
    ▼                          ▼                       ▼
 Top-K chunks              LOCAL search           GLOBAL search
    │                     (entity + traverse)    (community summaries)
    ▼                          │                       │
   LLM                          └───────────┬───────────┘
                                            ▼
                                           LLM
```

| | Standard RAG | Graph RAG |
|---|---|---|
| Index | Chunk embeddings | Entity graph + community summaries |
| Best for | Specific factual lookups | Themes, trends, corpus-wide QFS |
| Build cost | Low | High (LLM indexing pass) |
| Update cost | Re-embed changed docs | Rebuild graph communities |

---

## How GraphRAG indexes your data

**Stage 1 — Entity extraction.** An LLM reads source documents and extracts entities (people, orgs, concepts) and relationships.

**Stage 2 — Graph construction.** Entities become nodes; relationships become edges. Community detection (e.g. Leiden algorithm) finds densely connected clusters.

**Stage 3 — Community summaries.** The LLM pre-generates summaries for each community at multiple hierarchy levels — from high-level themes down to local topics.

```
                    ┌─────────────────┐
                    │  Level 0: Root  │
                    │  "AI Safety"    │
                    └────────┬────────┘
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │Community │  │Community │  │Community │
        │    A     │  │    B     │  │    C     │
        └────┬─────┘  └────┬─────┘  └────┬─────┘
             ▼             ▼             ▼
         entities      entities      entities
         + edges       + edges       + edges
```

This index is built **once** (expensive) and reused for many queries.

---

## Two search modes

### Local search — specific questions

*"What did Project Atlas conclude about latency?"*

1. Embed query → find matching **entities** in vector store
2. **Traverse** the graph from those entities — collect linked neighbors and relationships
3. Pass subgraph context to LLM → synthesize answer

### Global search — broad questions

*"What are the main themes in this dataset?"*

1. **No vector search** on individual chunks
2. Load **community reports** in batches
3. LLM scores each community summary for relevance
4. Top-ranked summaries → final synthesis

Global search is what standard RAG cannot do: it is **query-focused summarization (QFS)** over the entire corpus, not retrieval of similar paragraphs.

---

## Research highlights

| Work | Key finding |
|---|---|
| Edge et al. 2024 (GraphRAG) | Substantial gains on global sensemaking QFS vs naive RAG at ~1M tokens |
| Microsoft Research blog | GraphRAG improves comprehensiveness and diversity of answers on private narrative data |
| LlamaIndex KG modules | Ecosystem extensions for hybrid vector + graph retrieval |

---

## Use cases

| Domain | Why Graph RAG fits |
|---|---|
| **Legal / compliance** | Entity relationships, cross-reference clauses, regulatory themes |
| **Biomedical** | Drug–target–pathway graphs, literature synthesis |
| **Enterprise knowledge** | "What are our strategic themes this quarter?" over internal comms |
| **Investigation / OSINT** | Connect actors, events, and documents across a corpus |

---

## Trade-offs

**Pros**
- Answers global "what are the themes?" questions
- Relationship-aware context beats flat chunk retrieval
- Pre-built community summaries enable fast global queries after indexing

**Cons**
- **Expensive indexing** — LLM calls over entire corpus upfront
- **Slow to update** — new documents may require partial re-index
- **Complex ops** — graph storage, community hierarchy, dual search paths

---

## When to use Graph RAG

✅ Structured or semi-structured knowledge with rich entity relationships  
✅ Global sensemaking over large private corpora  
✅ Legal, compliance, biomedical, or investigative domains  
✅ You can afford upfront indexing cost and accept slower refresh cycles  

❌ Skip for simple FAQ lookup, real-time doc feeds, or tight latency budgets

→ **Next:** [Agentic RAG Explained](./03-agentic-rag-reasoning-loops.md)

---

*Part 2 of 5 · [Issue cover](./00-issue-cover-rag-vs-graph-vs-agentic.md)*
