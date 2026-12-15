# Hydraulic Systems Agentic RAG Copilot (MVP)

An agentic extension of a baseline RAG copilot for hydraulic-rig maintenance questions. It adds query rewriting, chapter-aware retrieval, query decomposition, and an LLM judge that can trigger a retry.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidprakash-ai/agentic-rag-copilot/blob/main/HYDRAULIC_RIG_AGENTIC_RAG_COPILOT.ipynb)

- Project page: https://sites.google.com/view/davidprakash/home/agentic-rag-copilot
- Demo video: https://www.youtube.com/watch?v=jUUU_LjDxZc

## Data (be aware: mostly synthetic)
- **Manual:** the public U.S. Navy Fluid Power manual, downloaded from maritime.org at run time.
- **Sensor readings:** synthetic. 500 hourly samples from seeded Gaussians (seed 42), with faults injected at fixed points (cooler degradation, pump leakage, a vibration spike).
- **Maintenance logs:** generated from templates over the synthetic sensor data.
- **Alarm thresholds:** a short hand-written knowledge base.

No employer or client data is used.

## Pipeline
- **Retrieval:** Qwen3-Embedding-0.6B dense vectors in ChromaDB, BM25, SPLADE query expansion, MiniLM cross-encoder reranking, and diversity re-ranking, with weights adapted to the question type.
- **Generation:** DeepSeek-R1-Distill-Qwen-1.5B, with chapter citations.

## What the agent layer adds
- Chain-of-thought rewrite of troubleshooting and procedural queries, with a likely-chapter hint used to bias or filter retrieval
- Query decomposition for multi-part questions, then synthesis
- An LLM judge (1-5 composite, plus keyword-coverage and chapter-presence signals) that can trigger one query-reformulation retry below a fixed threshold of 3.0
- A second-pass self-consistency check for troubleshooting questions

Maintenance questions are routed to the baseline pipeline.

## Results (6 test questions)
Judged by the same 1.5B model, scored 1-5:

| | Baseline | Agentic |
|---|---|---|
| Average score | 3.31 | 3.54 |

Two questions improved (+0.80, +0.57) and four were unchanged. The retry did not trigger in these runs. Agentic latency ranged from roughly 8 to 55 s on a Tesla T4, against roughly 8 to 25 s for the baseline.

## Limitations (honest)
- Small test set (6 questions) and a judge that is the same small model as the generator, so it is not independent and can be biased.
- The post-processing (forced chapter citation, keyword injection) can raise chapter and keyword scores without improving correctness.
- The retry threshold is fixed, and the temperature variation in the self-consistency pass has no effect because generation is deterministic.
- Synthetic sensor data, so it says nothing about real-rig behaviour.

## Before production
Held-out evaluation with human or stronger-model grading, a real sensor feed, access control, tracing and failure handling.

## Run
Open in Colab with a T4 GPU and choose Runtime > Run all. The first cell installs dependencies. No API keys are needed.

## Author
B David Prakash | https://sites.google.com/view/davidprakash
