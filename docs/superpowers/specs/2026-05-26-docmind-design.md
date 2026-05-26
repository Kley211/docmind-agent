# DocMind Design Spec

## Overview

DocMind is a portfolio-grade agent application for developers and graduate students who need help reading technical documentation and academic papers. The product combines document-grounded question answering with reading assistance so users can upload a long document, understand it faster, ask follow-up questions, and inspect the evidence behind each answer.

The first release is intentionally scoped as a single-user application focused on one document at a time. It should feel like a polished agent product rather than a generic chatbot by emphasizing evidence-backed answers, task-oriented reading aids, and a clear separation between document ingestion, retrieval, and answer generation.

## Goals

- Help users understand technical documents and papers faster.
- Support follow-up questions grounded in the uploaded document.
- Explain difficult content in simpler terms without losing technical accuracy.
- Show citations and source snippets so users can verify answers quickly.
- Deliver a front-end and back-end architecture that is strong enough for a portfolio project and future extension.

## Non-Goals

- Multi-user collaboration, permissions, or auth-heavy product flows.
- OCR-first support for low-quality scanned documents.
- Cross-document blended knowledge bases in the first version.
- Unbounded autonomous agent behavior with open-ended tool use.
- Billing, team workspaces, or production-scale multi-tenant infrastructure.

## Target Users

Primary users are developers and graduate students reading technical documentation or academic papers. They want faster comprehension, grounded answers, terminology support, and lightweight analysis of methods or results without manually scanning the entire text repeatedly.

## Core User Flows

### 1. Upload and Process a Document

1. User uploads a PDF, Markdown, or TXT file.
2. The backend extracts text, identifies the document type, chunks content, generates embeddings, and stores metadata.
3. The UI shows processing progress and marks the document as ready when ingestion completes.

### 2. Ask Questions About the Document

1. User opens a document-specific conversation.
2. User submits a question.
3. The agent retrieves relevant chunks, evaluates evidence sufficiency, and generates an answer grounded in the document.
4. The UI shows the answer together with citations, source snippets, and document location data.

### 3. Use Reading Assistance Tasks

1. User clicks a predefined task such as summary, terminology explanation, section summary, method breakdown, or experiment interpretation.
2. The backend creates a job and runs a task-specific workflow using retrieval plus prompt templates adapted to document type.
3. The UI displays the structured result and lets the user revisit it later from task history.

## Product Scope

### In Scope for V1

- Single-document upload and processing
- PDF, Markdown, and TXT input support
- Document-grounded question answering with citations
- Reading assistance actions:
  - summary generation
  - term explanation
  - section summary
  - method breakdown
  - experiment/result interpretation
- Conversation history per document
- Task/job history per document
- Error states for parsing failure, weak evidence, and out-of-scope questions

### Out of Scope for V1

- Multi-document workspace querying
- Live collaborative annotation
- Advanced OCR pipelines
- Fine-grained role-based access control
- Agent self-directed browsing or unrestricted external tool orchestration

## Recommended Technical Approach

### Preferred Stack

- Frontend: Next.js
- Backend API: FastAPI
- Agent orchestration: LangGraph
- LLM provider: Hugging Face Inference API or OpenAI API
- Vector store: FAISS for local development, with a future path to pgvector
- Relational database: PostgreSQL
- File storage: local filesystem for V1, replaceable with object storage later

### Why This Stack

- Next.js provides a practical UI foundation for chat, document views, and task panels.
- FastAPI is well suited for file upload, async jobs, streaming responses, and Python-based document tooling.
- LangGraph makes the agent behavior explicit as a stateful workflow rather than a fragile prompt-only chain.
- FAISS keeps the first version simple while still supporting realistic retrieval behavior.
- PostgreSQL adds durable application state and makes the project feel like a complete product.

## High-Level Architecture

### System Components

- `Frontend Web App`
  - Upload flow
  - Document detail page
  - Chat and evidence panel
  - Task history and viewing
- `Backend API`
  - Upload endpoints
  - Document and conversation APIs
  - Job orchestration endpoints
  - Streaming answer responses
- `Document Processing Pipeline`
  - Text extraction
  - Document type classification
  - Chunking
  - Embedding generation
  - Metadata persistence
- `Agent Workflow Layer`
  - Question answering workflow
  - Reading assistance workflow
  - Evidence sufficiency checks
- `Storage Layer`
  - PostgreSQL for app state
  - FAISS for vector retrieval
  - Local file storage for uploaded assets

### Data Flow

1. User uploads a file from the frontend.
2. Backend stores the file and creates a document record.
3. Processing pipeline extracts and chunks text, creates embeddings, and indexes chunks.
4. User starts a conversation or runs a reading task.
5. Agent workflow retrieves relevant chunks and prepares a grounded response.
6. Backend stores outputs, citations, and job/message history.
7. Frontend renders the response with an evidence sidebar.

## Agent Workflow Design

### Question Answering Workflow

1. Accept document-scoped question.
2. Retrieve top relevant chunks from vector storage.
3. Check whether evidence is sufficient and relevant.
4. If evidence is weak, respond with a limitation-aware answer instead of fabricating.
5. Generate grounded answer with citations and snippet metadata.
6. Save the answer and references to conversation history.

### Reading Assistance Workflow

1. Accept a predefined task type.
2. Select a task-specific prompt and output shape.
3. Retrieve supporting chunks using document metadata and task context.
4. Generate a structured response.
5. Save the result as a job artifact linked to the document.

### Document Processing Workflow

1. Persist raw upload.
2. Extract text based on file type.
3. Detect whether the document is more like a paper or technical documentation.
4. Chunk the content with page and section metadata where available.
5. Generate embeddings and write vector index entries.
6. Mark the document as ready or failed with a visible reason.

## Data Model

### `documents`

- id
- title
- original_filename
- file_type
- document_kind
- storage_path
- parse_status
- parse_error
- summary
- created_at
- updated_at

### `document_chunks`

- id
- document_id
- chunk_index
- content
- page_number
- section_title
- token_count
- embedding_ref
- created_at

### `conversations`

- id
- document_id
- title
- created_at
- updated_at

### `messages`

- id
- conversation_id
- role
- content
- citations_json
- created_at

### `jobs`

- id
- document_id
- job_type
- status
- input_payload
- result_payload
- error_message
- created_at
- updated_at

## API Surface

### Document APIs

- `POST /documents/upload`
- `GET /documents/{id}`
- `GET /documents/{id}/chats`

### Conversation APIs

- `POST /conversations`
- `POST /conversations/{id}/ask`

### Job APIs

- `POST /documents/{id}/jobs`
- `GET /jobs/{id}`

### Evidence APIs

- `GET /messages/{id}/sources`

## Frontend Experience

### Main Screens

#### Upload Page

- Drag-and-drop file upload
- Processing state
- Retry and failure messaging

#### Document Detail Page

- Document metadata and readiness state
- Quick action cards for reading assistance tasks
- Entry points into chat and task history

#### Reading and Chat Page

- Main conversation panel
- Evidence sidebar that displays snippets, page numbers, or section titles
- Interaction pattern that lets users inspect the basis of each answer

#### History Page

- Previously uploaded documents
- Past reading assistance jobs
- Existing document-scoped conversations

## Error Handling

- Parsing failures should surface actionable reasons and permit retry.
- Retrieval failures or weak evidence should trigger cautious responses with clear limitations.
- Questions outside the document scope should be answered with an explicit statement that the answer is not supported by the uploaded material.
- Long-running jobs should expose pending, success, and failure states in the UI.

## Testing Strategy

### Backend

- Unit tests for parsing, chunking, and workflow routing
- Integration tests for upload, retrieval, and question answering APIs
- Regression tests for citation formatting and weak-evidence behavior

### Frontend

- Component tests for upload states, task cards, and evidence panel rendering
- End-to-end tests for upload -> process -> ask -> inspect evidence

### Product Validation

- Validate with one technical documentation sample and one academic paper sample
- Confirm that each reading assistance action produces consistent structured output
- Confirm that citation rendering remains usable across different document shapes

## Delivery Plan

### Recommended Milestones

1. Foundation
   - Project scaffolding
   - Database schema
   - File upload and storage
2. Ingestion
   - Parsing
   - Chunking
   - Embeddings
   - Retrieval
3. Agent Features
   - Question answering workflow
   - Reading assistance jobs
   - Citation formatting
4. Frontend Productization
   - Chat UI
   - Evidence panel
   - Task cards
   - History pages
5. Hardening
   - Error handling
   - Tests
   - Deployment readiness

## Trade-Off Summary

### Recommended Direction

Build a unified foundation that supports both papers and technical documentation through shared ingestion, retrieval, and chat infrastructure, then adapt the prompts and reading tasks by document type.

### Why This Is Better Than Narrower Alternatives

- It presents a stronger portfolio narrative than a single-mode chatbot.
- It showcases both agent workflow design and product engineering.
- It keeps the first release constrained while leaving clear room for future specialization.

## Future Extensions

- Multi-document workspaces
- Highlighted source alignment inside an embedded document viewer
- OCR support for scanned PDFs
- Saved study notes and export
- Multi-user collaboration and sharing
- Reranking and hybrid retrieval
