# Hydraulic Systems Agentic RAG Copilot (MVP)

An agentic extension of my [RAG Copilot](https://github.com/davidprakash-ai/rag-copilot). It adds an internal quality judge, so the system can detect a weak answer, reformulate the query and retry on its own, instead of returning whatever the first pass produced.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/10gCAv8K84L06Z0VIemua_ffq6HoYeg-t)

- Project page: https://sites.google.com/view/davidprakash/home/agentic-rag-copilot
- Demo video: https://www.youtube.com/watch?v=jUUU_LjDxZc

## Data sources
Same as the base copilot: a public U.S. Navy fluid power manual, rig sensor readings [simulated data] and maintenance logs [simulated data]. No employer or client data is used.

## What the agent adds
**Self-evaluation and retry**
- An internal judge scores each answer on keyword coverage, chapter citation and an LLM-scored composite.
- When the score falls below a dynamic threshold, the agent reformulates the query, injects missing keywords and retries retrieval and generation.

**Smarter retrieval**
- A hybrid agentic retriever boosts relevant chapters using semantic chapter embeddings and chain-of-thought reasoning.
- It can optionally restrict retrieval to the most promising chapter.
- Mixed sensor-plus-troubleshooting questions get explicit sensor-value injection and chapter hints.

**Handling hard questions**
- Query decomposition splits a question into sub-questions, then synthesizes the answers.
- Self-consistency checks run generation at varied temperatures.

**Measuring the improvement**
- A built-in external judge compares agentic outputs against the baseline RAG copilot, so improvements are quantified rather than assumed. 

## Models and retrieval stack
- Dense embeddings: Qwen3-0.6B
- Keyword search: BM25 with SPLADE query expansion
- Reranking: Cross-Encoder
- Generation: DeepSeek-Qwen 1.5B

High-level flow and sequence diagrams are on the project page.

## Design choices and trade-offs
- The retry loop adapts effort to question difficulty and retrieval confidence, trading extra latency for robustness only when the first answer looks weak.
- Judging against a baseline makes the agentic layer justify its added complexity. 

## How to run
Click the Colab badge, then Runtime > Run all.

## Status and limitations
This is an MVP, not a production system. Before production it would need:
- Evaluation on a larger, held-out question set (the judge is partly LLM-scored and has its own bias)
- Permissioning and access control on documents and sensor data
- Monitoring, tracing and failure handling (retry limits, fallbacks)
- Integration with live rig data feeds

## Author
B David Prakash | https://sites.google.com/view/davidprakash
