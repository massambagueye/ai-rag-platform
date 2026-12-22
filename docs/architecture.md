# Target architecture — AI & RAG Platform

Design status: in development. All runtime components described here are targets, not verified implementations.

![Architecture](architecture.png)

## Intended data flow

1. Ingest permitted public PDF/Markdown documents and record source URL, version, page and document ID.
2. Python extracts text and produces overlapping chunks; Sentence Transformers generates local embeddings. Version the embedding model and reindex when changed.
3. Store text, metadata and embeddings in PostgreSQL with pgvector; combine vector similarity with full-text retrieval.
4. FastAPI embeds queries, applies allowed-document filters, ranks hybrid results and selects top-k context. Optional reranking is planned.
5. A configurable LLM adapter generates answers with document/page citations. If supporting context is insufficient, abstain. Streamlit renders response and source links.
6. Evaluate Recall@k, groundedness, citation correctness and latency on an annotated set. Treat retrieved documents as untrusted text, not instructions. Keep secrets in environment variables.

## Acceptance criteria

Every factual answer cites retrieved evidence; unsupported questions abstain; retrieval Recall@k is measured on a labeled set; document access filters are tested.

## Development milestones

- [ ] Select permitted public corpus and annotate source metadata
- [ ] Implement extraction, chunking and local embeddings
- [ ] Set up pgvector and full-text index
- [ ] Implement hybrid retrieval and retrieval evaluation
- [ ] Add FastAPI, LLM adapter, citations and abstention
- [ ] Build Streamlit UI and measure latency/citation accuracy
- [ ] Document reproducible run and security assumptions
