# AI & RAG Platform

**Status: in development · Target architecture and repository structure prepared.** No working deployment or benchmark results are claimed yet.

Build a retrieval-augmented generation prototype over a small, public document corpus. Return verifiable answers with source references rather than unsupported claims.

## Target architecture

![Target architecture](docs/architecture.png)

[Architecture in French](docs/architecture-fr.png) · [Technical design and acceptance criteria](docs/architecture.md) · [Portfolio](https://massambagueye.github.io/projects/ai-rag-platform/)

## Repository structure

```text
docs/
data/
src/ingestion/
src/retrieval/
src/generation/
src/api/
src/evaluation/
infra/
ui/
tests/
config/
```

Folder READMEs describe planned responsibilities. Runtime code, dependencies, configuration and execution instructions will be added progressively.

## Implementation roadmap

- [x] Define target architecture and initial folder structure
- [ ] Select permitted public corpus and annotate source metadata
- [ ] Implement extraction, chunking and local embeddings
- [ ] Set up pgvector and full-text index
- [ ] Implement hybrid retrieval and retrieval evaluation
- [ ] Add FastAPI, LLM adapter, citations and abstention
- [ ] Build Streamlit UI and measure latency/citation accuracy
- [ ] Document reproducible run and security assumptions

## Intended validation

Every factual answer cites retrieved evidence; unsupported questions abstain; retrieval Recall@k is measured on a labeled set; document access filters are tested.

## Running locally

This is an initial design scaffold, not yet a runnable application. Follow the roadmap before running services. Do not commit real credentials or private data.

Author: Massamba GUEYE
