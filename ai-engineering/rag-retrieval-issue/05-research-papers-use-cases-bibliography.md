---
publish_desk_active: true
author: "Ilakkuvaselvi Manoharan"
status: "published"
createdAt: "2026-06-25"
updatedAt: "2026-06-25"
publish_desk:
  title: "RAG Research Papers, Tools, and Use Cases — Bibliography"
  slug: rag-graph-agentic-research-bibliography
  excerpt: "Curated bibliography of foundational RAG papers, GraphRAG research, Agentic RAG frameworks (Self-RAG, CRAG, RAG-Critic), surveys, open-source tools, and production use cases."
  category: ai-engineering
  tags:
    - rag
    - graph rag
    - agentic rag
    - bibliography
    - research
    - papers
    - tools
  premium: false
  magazines:
    - ai-engineering
  issue:
    id: rag-retrieval-issue
    number: 2
    part: 5
---

# Research Papers, Tools & Use Cases

> A curated reading list for RAG practitioners and researchers.

---

## Foundational RAG

| Paper | Year | Link | Summary |
|---|---|---|---|
| **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** (Lewis et al.) | 2020 | [NeurIPS](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html) | Coined RAG; combines seq2seq LLM + dense Wikipedia index |
| **Dense Passage Retrieval** (Karpukhin et al.) | 2020 | [arXiv:2004.04906](https://arxiv.org/abs/2004.04906) | DPR retriever underpinning modern vector search |
| **REALM** (Guu et al.) | 2020 | [ICML](https://arxiv.org/abs/2002.08909) | Retrieval-augmented pretraining precursor |

---

## RAG surveys & paradigms

| Paper | Year | Link | Summary |
|---|---|---|---|
| **Retrieval-Augmented Generation for LLMs: A Survey** (Gao et al.) | 2024 | [arXiv:2312.10997](https://arxiv.org/abs/2312.10997) | Naive → Advanced → Modular RAG taxonomy |
| **Evaluation of RAG: A Survey** (Yu et al.) | 2024 | [ICCBD](https://doi.org/10.1145/3695080.3695156) | Metrics and eval frameworks |
| **RAG for AI-Generated Content: A Survey** (Zhao et al.) | 2024 | [arXiv:2402.19473](https://arxiv.org/abs/2402.19473) | RAG in multimodal / AIGC context |
| **Retrieval-Augmented Generation (RAG)** (Springer BISE) | 2025 | [Springer](https://link.springer.com/article/10.1007/s12599-025-00945-3) | Enterprise-oriented RAG overview |

---

## Graph RAG

| Paper / Resource | Year | Link | Summary |
|---|---|---|---|
| **From Local to Global: A Graph RAG Approach to QFS** (Edge et al.) | 2024 | [arXiv:2404.16130](https://arxiv.org/abs/2404.16130) | Microsoft GraphRAG paper — entity graph + community summaries |
| **GraphRAG GitHub** | 2024+ | [github.com/microsoft/graphrag](https://github.com/microsoft/graphrag) | Open-source indexing + local/global search pipeline |
| **GraphRAG Research Blog** | 2024 | [Microsoft Research](https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/) | Motivation: global questions fail naive RAG |
| **LlamaIndex Knowledge Graph** | — | [docs.llamaindex.ai](https://docs.llamaindex.ai) | KG + vector hybrid modules in ecosystem |

---

## Agentic RAG

| Paper | Year | Link | Summary |
|---|---|---|---|
| **Agentic RAG: A Survey** | 2025 | [arXiv:2501.09136](https://arxiv.org/abs/2501.09136) | Comprehensive agentic RAG taxonomy |
| **Self-RAG** (Asai et al.) | 2023 | [arXiv:2310.11511](https://arxiv.org/abs/2310.11511) | Reflection tokens: retrieve, generate, critique |
| **Corrective RAG (CRAG)** (Yan et al.) | 2024 | [arXiv:2401.15884](https://arxiv.org/abs/2401.15884) | Relevance classifier + web search fallback |
| **RAG-Critic** | ACL 2025 | [ACL Anthology](https://aclanthology.org/2025.acl-long.179/) | Error-critic guided agentic self-correction |
| **Adaptive RAG** (Jeong et al.) | 2024 | [arXiv:2403.14403](https://arxiv.org/abs/2403.14403) | Query complexity router (no retrieval vs single vs multi-step) |
| **FLARE / Active RAG variants** | 2023–24 | Various | Active retrieval during generation |

---

## Open-source tools

| Tool | Role | Link |
|---|---|---|
| **LangChain** | RAG primitives, retrievers, chains | [langchain.com](https://www.langchain.com) |
| **LangGraph** | Stateful agent loops, self-correction | [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/) |
| **LlamaIndex** | Indexing, query engines, KG | [llamaindex.ai](https://www.llamaindex.ai) |
| **Microsoft GraphRAG** | Graph index + QFS | [github.com/microsoft/graphrag](https://github.com/microsoft/graphrag) |
| **Haystack** | Production RAG pipelines | [haystack.deepset.ai](https://haystack.deepset.ai) |
| **RAGAS** | RAG evaluation metrics | [github.com/explodinggradients/ragas](https://github.com/explodinggradients/ragas) |
| **RAG-Critic** | Critic-guided workflow | [github.com/RUC-NLPIR/RAG-Critic](https://github.com/RUC-NLPIR/RAG-Critic) |

---

## Production use cases (by architecture)

### Standard RAG

- **Customer support bots** — policy docs, help center articles
- **Internal HR / IT FAQ** — handbook retrieval
- **Code documentation assistants** — repo README + API docs
- **E-commerce product Q&A** — catalog descriptions

### Graph RAG

- **Legal discovery** — entity-relationship maps across contracts
- **Compliance audits** — theme detection across regulatory filings
- **Biomedical literature review** — drug–gene–disease graph synthesis
- **Investigative journalism** — connect actors across leaked document sets

### Agentic RAG

- **Clinical decision support** — verify diagnosis against retrieved notes
- **Financial analyst copilots** — multi-hop queries across filings + market data
- **Enterprise research agents** — cross-department report synthesis
- **Complex customer escalation** — multi-source resolution with verification

---

## Eval benchmarks

| Benchmark | Focus |
|---|---|
| **RAGAS** | Faithfulness, answer relevance, context precision |
| **RAGBench** | End-to-end RAG system evaluation |
| **MultiHop-RAG** | Multi-hop retrieval accuracy |
| **GraphRAG eval sets** | Global QFS comprehensiveness + diversity |

---

## Further reading (articles & blogs)

- [Kore.ai — Agentic RAG Guide](https://www.kore.ai/blog/what-is-agentic-rag)
- [Microsoft GraphRAG docs](https://microsoft.github.io/graphrag)
- [Dr Julija — Naive vs Advanced vs Modular RAG](https://medium.com/@drjulija/what-are-naive-rag-advanced-rag-modular-rag-paradigms-edff410c202e)

---

## Issue navigation

| Part | Article |
|---|---|
| Cover | [Issue #2 — RAG vs Graph RAG vs Agentic RAG](./00-issue-cover-rag-vs-graph-vs-agentic.md) |
| 1 | [What Is RAG?](./01-what-is-rag-standard-retrieval.md) |
| 2 | [Graph RAG Explained](./02-graph-rag-knowledge-graphs.md) |
| 3 | [Agentic RAG Explained](./03-agentic-rag-reasoning-loops.md) |
| 4 | [Decision Guide](./04-when-to-use-what-decision-guide.md) |
| 5 | **Research & Use Cases** (this article) |

---

*Part 5 of 5 · AI Engineering Issue #2 · Publish Desk · June 2026*
