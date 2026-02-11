# RAG Workshop

Learn Retrieval-Augmented Generation from prototype to implementation.

## Overview

This is an educational workshop that teaches **Retrieval-Augmented Generation (RAG)** through three progressive exercises. Each exercise peels back a layer of abstraction, moving from cloud APIs and managed databases down to raw vector math and local models.

The exercises use a shared set of 12 fictional documents describing a fantasy realm called "Founders and Coders" — a microstate whose capital is "Localhost" on Port 3000, with characters like Dan the Archmage and Jaz the Navigator. The fictional setting ensures the LLM cannot answer from training data alone, making RAG genuinely necessary.

### Core RAG pipeline

All three exercises implement the same fundamental pipeline:

```
Documents ──► Chunk ──► Embed ──► Store
                                    │
Query ──► Embed ──► Search index ───┘
                        │
                   Top N chunks ──► LLM ──► Answer
```

1. **Ingestion** — Split documents into overlapping chunks, compute embeddings, store them
2. **Retrieval** — Embed the user's question, find the most similar chunks via cosine similarity
3. **Generation** — Pass retrieved chunks + question to an LLM, which answers using only the provided context

## Tech stack

| Component | Exercise 1 | Exercise 2 | Exercise 3 |
|-----------|-----------|-----------|-----------|
| Language | Python 3.10+ | Python 3.10+ | Python 3.10+ |
| Embeddings | OpenAI `text-embedding-3-small` (1536-dim) | `all-MiniLM-L6-v2` local (384-dim) | `all-MiniLM-L6-v2` local (384-dim) |
| Vector store | ChromaDB | — | numpy arrays on disk |
| Generation | Claude (Anthropic API) | — | Claude (Anthropic API) |
| Dependencies | `anthropic`, `openai`, `chromadb`, `python-dotenv` | `sentence-transformers` | `sentence-transformers`, `anthropic` |

## Repository structure

```
.
├── README.md
├── .gitignore
└── exercises/
    ├── 01-simple-rag/
    │   ├── README.md              # Full walkthrough: ingest.py + query.py
    │   └── documents/             # 12 fictional world-building text files
    ├── 02-exploring-embeddings/
    │   └── README.md              # Hands-on embeddings + cosine similarity
    └── 03-rag-from-scratch/
        ├── README.md              # Complete rag_from_scratch.py
        └── documents/             # Same 12 documents
```

Code is provided inline in each exercise's README — there are no standalone `.py` files in the repo. You create them yourself as you work through each exercise.

## Exercises

| # | Exercise | What you build | What you learn |
|---|----------|---------------|----------------|
| 1 | [Simple RAG](./exercises/01-simple-rag/) | `ingest.py` + `query.py` using OpenAI embeddings, ChromaDB, and Claude | End-to-end RAG pipeline with cloud APIs and a managed vector database |
| 2 | [Exploring Embeddings](./exercises/02-exploring-embeddings/) | `explore_embeddings.py` using sentence-transformers and numpy | What embeddings are, how cosine similarity works, that retrieval is just a dot product |
| 3 | [RAG from Scratch](./exercises/03-rag-from-scratch/) | `rag_from_scratch.py` with local embeddings, numpy search, and Claude | How to replace ChromaDB and OpenAI embeddings with five lines of numpy |

### Exercise progression

- **Exercise 1** is the "just make it work" version — cloud APIs handle embedding and retrieval
- **Exercise 2** zooms into embeddings specifically, showing that similarity search is fundamentally `np.dot(embeddings, query)`
- **Exercise 3** rebuilds the full Exercise 1 pipeline but replaces all external services (except generation) with local code

## Getting started

### Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/) (Exercises 1 & 3)
- An [OpenAI API key](https://platform.openai.com/) (Exercise 1 only)

### Setup

```bash
git clone https://github.com/foundersandcoders/rag-workshop.git
cd rag-workshop
```

For each exercise, create a virtual environment and install its dependencies:

```bash
cd exercises/01-simple-rag        # or 02-exploring-embeddings, 03-rag-from-scratch
python3 -m venv venv
source venv/bin/activate
pip install <dependencies>         # see each exercise README for the list
```

For exercises that use API keys, create a `.env` file:

```
ANTHROPIC_API_KEY=your-anthropic-api-key
OPENAI_API_KEY=your-openai-api-key
```

Then open the exercise README and follow along.

## Key concepts

| Concept | Where it's covered |
|---------|--------------------|
| Document chunking (500-char chunks, 50-char overlap) | Exercises 1 & 3 |
| Embedding models (cloud vs. local) | All exercises |
| Cosine similarity / dot product for normalized vectors | Exercises 2 & 3 |
| Vector databases (ChromaDB with HNSW index) | Exercise 1 |
| Brute-force similarity search with numpy | Exercises 2 & 3 |
| System prompts for context-only answering | Exercises 1 & 3 |
| Index persistence (JSON + `.npy` files) | Exercise 3 |

## Documents

The `documents/` directories contain 12 text files (~560–800 characters each) describing a fictional world:

| File | Content |
|------|---------|
| `founders_and_coders.txt` | The microstate itself — capital Localhost, currency Tokens, governance by Standup council |
| `dan_the_archmage.txt` | Dan Sheridan, specialist in Model Architecture, familiar raven "Cursor" |
| `annie_the_enchantress.txt` | Annie, enchantments and prompt crafting |
| `jason_the_forgemaster.txt` | Jason, infrastructure and deployment |
| `jaz_the_navigator.txt` | Jaz, exploration and wayfinding |
| `jess_the_warden.txt` | Jess, protection and security |
| `izaak_the_artificer.txt` | Izaak, artefact creation |
| `guilds_and_schools.txt` | Organisations within the realm |
| `landmarks_and_locations.txt` | Geography and notable places |
| `notable_events.txt` | Historical events |
| `semantic_kelp.txt` | Mysterious undersea plant |
| `visitors_and_travellers.txt` | Outsiders passing through the realm |
