# DocMind

DocMind is an agent application for developers and graduate students who read technical documentation and academic papers. It combines document-grounded Q&A with reading assistance so users can upload a long document, ask follow-up questions, inspect evidence, and get help understanding dense content faster.

## Status

This repository is in the initial planning stage. The first published artifact is the design spec for the V1 product.

## V1 Goals

- Upload and process PDF, Markdown, and TXT documents
- Ask grounded questions about a single document with citations
- Provide reading assistance actions such as summary, term explanation, method breakdown, and result interpretation
- Keep conversation and task history per document
- Show evidence snippets so answers can be verified quickly

## Planned Stack

- Frontend: Next.js
- Backend API: FastAPI
- Agent orchestration: LangGraph
- Database: PostgreSQL
- Vector retrieval: FAISS
- Model provider: Hugging Face Inference API or OpenAI API

## Product Direction

The first version is intentionally scoped as a polished single-user portfolio project:

- Focus on one document at a time
- Support both technical documentation and academic papers
- Prefer explicit workflows over open-ended autonomous behavior
- Emphasize grounded answers and explainability

## Repository Roadmap

1. Set up the frontend and backend application skeleton.
2. Build document ingestion, chunking, embedding, and retrieval.
3. Implement document Q&A with citations.
4. Add reading assistance jobs and task history.
5. Refine the UI with an evidence panel and better error handling.

## Design Spec

The current product design lives in [docs/superpowers/specs/2026-05-26-docmind-design.md](docs/superpowers/specs/2026-05-26-docmind-design.md).

## Long-Term Ideas

- Multi-document workspaces
- Embedded document viewer with source highlighting
- OCR support for scanned PDFs
- Saved notes and export workflows
- Collaboration features for team research
