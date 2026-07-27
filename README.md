# Fatih Kurt

**AI & Automation Engineer at Siemens** · B.Eng. Autonomous Vehicle Engineering, TH Ingolstadt

I build LLM systems that people actually use — retrieval pipelines, agent workflows, and the unglamorous plumbing that turns a prototype into something a team depends on.

```mermaid
flowchart LR
    D[Documents] --> C[Chunking] --> E[Embedding] --> V[(Vector store)]
    Q[Question] --> R[Hybrid retrieval]
    V --> R
    R --> K[Reranking] --> G[Answer + citations]
```

---

## What I'm working on

**Retrieval over technical documentation.** At Siemens I built and deployed a RAG system over a department's standards corpus (~500 documents) — ingestion, chunking, retrieval from a Chroma vector store, answer generation through the internal LLM API. Roughly 40 engineers use it instead of searching PDFs by hand.

**[rag-rfc-standards](https://github.com/Fatthkurt/rag-rfc-standards)** — the public version of that problem. RAG over IETF RFCs: ChromaDB retrieval, cross-encoder reranking, cited answers, FastAPI + CLI.

```console
$ rag ask "Which HTTP methods are idempotent?"

PUT and DELETE are idempotent: repeating the request has the same
intended effect as issuing it once. GET, HEAD, OPTIONS and TRACE are
also idempotent as they are safe methods.

sources    RFC 9110 §9.2.2  (0.89)
           RFC 9110 §9.2.1  (0.74)
retrieval  24 chunks → 4 after reranking · 1.3s
```

**AI concierge for boutique hotels** — a side project. Multilingual assistant on n8n with multi-tier LLM routing to keep inference costs sane.

---

## Background

| | |
|---|---|
| **Siemens** | RAG systems, LLM-based email classification, Power Automate workflows |
| **BMW Group** | Data pipelines on AWS + Snowflake, 30+ source systems; KPI dashboards for ~150 users |
| **Continental** | Embedded C/C++ and Yocto Linux for head-up display systems |
| **Magna** | Python test automation for safety-relevant vehicle functions |

**Bachelor thesis (1.3)** — Reinforcement learning for adaptive traffic signal control. PPO agents and human players controlling the same SUMO intersection, tracked in MLflow.

---

## Working with

**LLM** `LangChain` `CrewAI` `ChromaDB` `Ollama` `OpenRouter`
**Backend** `Python` `FastAPI` `Docker` `MLflow`
**Automation** `n8n` `Power Automate`
**Data** `AWS` `Snowflake` `SQL`
**Systems** `C/C++` `ROS 2` `Linux`

---

## Elsewhere

[LinkedIn](https://linkedin.com/in/fatih-kurt) · fatthkurt@outlook.com
Turkish (native) · German (C1) · English (C1) · Ingolstadt, Germany
