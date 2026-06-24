# catalog-vision-rag
Hybrid RAG system for product catalogs — CLIP-based visual search + query-routed retrieval across structured metadata and review text, with citation-grounded answers and evaluation.


# Catalog Vision RAG

> **Status: planning phase.** This README is being written before the implementation, and will evolve commit by commit as the project progresses. See `docs/PROJECT_CHECKLIST.md` for the full pre-build checklist this project follows.

## What this is

A multimodal product intelligence assistant for retail catalogs. Upload a product image, get visually similar items from a real catalog, then ask natural-language questions about any product — answered from a combination of structured specs and (synthetic) customer reviews, with sources cited.

This is not a single-source RAG chatbot. It is a **hybrid retrieval system** that routes each question to the right data source — structured metadata, semantic search over reviews, or both — depending on what the question actually needs.

## Why this project

Two skills, demonstrated together instead of separately:
- **Visual retrieval** — CLIP-based image embeddings + vector similarity search
- **RAG system design** — chunking, embedding, hybrid retrieval, query routing, and evaluation

Most portfolio RAG projects answer questions from a single document source. This one deliberately has two heterogeneous sources (structured specs vs. unstructured review text) that need different retrieval strategies — and a router that decides which to use per query.

## Architecture

Full breakdown in [`docs/architecture.md`](docs/architecture.md). Summary:

```
Image upload ──► CLIP encoder ──► visual similarity search (ChromaDB)
Text query   ──► query router ──┬──► metadata lookup (structured filter)
                                  ├──► reviews search (semantic, ChromaDB)
                                  └──► hybrid (both, for comparisons)
                                          │
                                          ▼
                                  context assembly ──► LLM synthesis ──► answer + sources
```

An evaluation layer sits alongside the system — not bolted on at the end — measuring retrieval precision, answer faithfulness, citation accuracy, and router accuracy (rule-based vs. LLM-based classification).

## Data

- **Catalog (images + metadata):** [Amazon Berkeley Objects (ABO) dataset](https://amazon-berkeley-objects.s3.amazonaws.com/index.html) — real product images and structured specs.
- **Reviews:** Synthetic, generated from each product's real metadata. ABO does not include customer reviews, and most other Amazon review datasets don't cleanly join to ABO's catalog without messy ID reconciliation. Generating reviews from real specs keeps the retrieval problem realistic (varied tone, length, and sentiment) without spending the project's limited timeframe on data-joining work that isn't the point of the exercise.

This is a deliberate, disclosed tradeoff — not a shortcut being hidden. The goal of this project is to demonstrate hybrid RAG system design, not to ship a production retailer integration.

## Tech stack

| Component | Choice |
|---|---|
| Image embeddings | CLIP |
| Vector store | ChromaDB (two collections: visual index, reviews index) |
| Metadata store | SQLite / pandas |
| LLM (synthesis + synthetic review generation) | Hugging Face (free-tier models) |
| Interface | Gradio |
| Backend (if in scope for v1 — see checklist) | FastAPI |

## Status

- [ ] Week 1 — Data prep + visual search core
- [ ] Week 2 — Hybrid RAG layer (router, metadata lookup, reviews search, synthesis)
- [ ] Week 3 — Evaluation, polish, demo

## Project planning

See [`docs/PROJECT_CHECKLIST.md`](docs/PROJECT_CHECKLIST.md) for the full pre-build checklist — scope decisions, technical risks, and the MVP definition this project is held to.
