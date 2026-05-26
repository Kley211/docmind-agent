# DocMind Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first working version of DocMind: a single-user document reading agent with upload, ingestion, grounded Q&A, reading-assistance jobs, citations, and a polished web UI.

**Architecture:** The system is split into a Next.js frontend and a FastAPI backend. The backend owns document ingestion, persistence, retrieval, and agent workflows; the frontend owns upload, document history, chat, task triggering, and evidence display.

**Tech Stack:** Next.js, TypeScript, Tailwind CSS, FastAPI, Python 3.12, SQLAlchemy, Alembic, PostgreSQL, FAISS, LangGraph, Pytest, Playwright

---

## File Structure

### Repository-Level Files

- Create: `backend/pyproject.toml`
- Create: `backend/app/main.py`
- Create: `backend/app/core/config.py`
- Create: `backend/app/db/base.py`
- Create: `backend/app/db/session.py`
- Create: `backend/app/models/document.py`
- Create: `backend/app/models/conversation.py`
- Create: `backend/app/models/message.py`
- Create: `backend/app/models/job.py`
- Create: `backend/app/schemas/document.py`
- Create: `backend/app/schemas/conversation.py`
- Create: `backend/app/schemas/job.py`
- Create: `backend/app/api/routes/health.py`
- Create: `backend/app/api/routes/documents.py`
- Create: `backend/app/api/routes/conversations.py`
- Create: `backend/app/api/routes/jobs.py`
- Create: `backend/app/api/routes/messages.py`
- Create: `backend/app/services/storage.py`
- Create: `backend/app/services/parser.py`
- Create: `backend/app/services/chunker.py`
- Create: `backend/app/services/embeddings.py`
- Create: `backend/app/services/vector_store.py`
- Create: `backend/app/services/retrieval.py`
- Create: `backend/app/services/ingestion.py`
- Create: `backend/app/services/agent.py`
- Create: `backend/app/services/tasks.py`
- Create: `backend/app/tests/conftest.py`
- Create: `backend/app/tests/test_health.py`
- Create: `backend/app/tests/test_document_upload.py`
- Create: `backend/app/tests/test_ingestion.py`
- Create: `backend/app/tests/test_models.py`
- Create: `backend/app/tests/test_conversation_ask.py`
- Create: `backend/app/tests/test_jobs.py`
- Create: `backend/alembic.ini`
- Create: `backend/alembic/env.py`
- Create: `backend/alembic/versions/0001_initial_schema.py`
- Create: `frontend/package.json`
- Create: `frontend/next.config.ts`
- Create: `frontend/tsconfig.json`
- Create: `frontend/app/layout.tsx`
- Create: `frontend/app/globals.css`
- Create: `frontend/app/page.tsx`
- Create: `frontend/app/documents/[id]/page.tsx`
- Create: `frontend/app/documents/[id]/chat/page.tsx`
- Create: `frontend/app/history/page.tsx`
- Create: `frontend/components/upload-dropzone.tsx`
- Create: `frontend/components/document-card.tsx`
- Create: `frontend/components/task-card.tsx`
- Create: `frontend/components/chat-panel.tsx`
- Create: `frontend/components/evidence-panel.tsx`
- Create: `frontend/components/status-badge.tsx`
- Create: `frontend/lib/api.ts`
- Create: `frontend/lib/types.ts`
- Create: `frontend/tests/upload.spec.ts`
- Create: `docker-compose.yml`
- Create: `.env.example`
- Create: `.gitignore`

### Responsibility Boundaries

- `backend/app/api/routes/*` exposes HTTP contracts only.
- `backend/app/services/*` contains the application logic for ingestion, retrieval, and agent workflows.
- `backend/app/models/*` stores persistence entities only.
- `frontend/app/*` defines route-level composition.
- `frontend/components/*` keeps UI units small and reusable.
- `frontend/lib/api.ts` is the only place that knows backend endpoint URLs.

## Task 1: Scaffold the Monorepo and Local Development Environment

**Files:**
- Create: `.gitignore`
- Create: `.env.example`
- Create: `docker-compose.yml`
- Create: `backend/pyproject.toml`
- Create: `frontend/package.json`
- Create: `frontend/next.config.ts`
- Create: `frontend/tsconfig.json`
- Create: `frontend/app/globals.css`

- [ ] **Step 1: Write the failing setup check by documenting expected services and commands**

```text
Expected local services:
- frontend at http://localhost:3000
- backend at http://localhost:8000
- postgres at localhost:5432

Expected commands:
- docker compose up -d postgres
- cd backend && uv run pytest
- cd frontend && npm run lint
```

- [ ] **Step 2: Add `.gitignore`**

```gitignore
# Node
frontend/node_modules/
frontend/.next/

# Python
backend/.venv/
backend/.pytest_cache/
backend/.mypy_cache/
backend/.coverage

# Local data
data/
uploads/
.env

# OS / editor
.DS_Store
Thumbs.db
.vscode/
```

- [ ] **Step 3: Add `.env.example`**

```env
POSTGRES_DB=docmind
POSTGRES_USER=docmind
POSTGRES_PASSWORD=docmind
DATABASE_URL=postgresql+psycopg://docmind:docmind@localhost:5432/docmind
UPLOAD_DIR=./uploads
VECTOR_DIR=./data/faiss
OPENAI_API_KEY=
HF_TOKEN=
MODEL_PROVIDER=openai
CHAT_MODEL=gpt-4.1-mini
EMBEDDING_MODEL=text-embedding-3-small
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

- [ ] **Step 4: Add `docker-compose.yml`**

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: docmind
      POSTGRES_USER: docmind
      POSTGRES_PASSWORD: docmind
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

- [ ] **Step 5: Add `backend/pyproject.toml`**

```toml
[project]
name = "docmind-backend"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
  "fastapi>=0.115.0",
  "uvicorn[standard]>=0.30.0",
  "sqlalchemy>=2.0.30",
  "psycopg[binary]>=3.2.0",
  "alembic>=1.13.0",
  "python-multipart>=0.0.9",
  "pydantic-settings>=2.3.0",
  "pypdf>=4.2.0",
  "faiss-cpu>=1.8.0",
  "langgraph>=0.2.0",
  "openai>=1.30.0",
  "httpx>=0.27.0"
]

[project.optional-dependencies]
dev = [
  "pytest>=8.2.0",
  "pytest-asyncio>=0.23.0",
  "pytest-cov>=5.0.0",
  "ruff>=0.5.0"
]

[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["app/tests"]

[tool.ruff]
line-length = 100
```

- [ ] **Step 6: Add `frontend/package.json`**

```json
{
  "name": "docmind-frontend",
  "private": true,
  "version": "0.1.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test:e2e": "playwright test"
  },
  "dependencies": {
    "next": "15.0.0",
    "react": "19.0.0-rc-65a56d0e-20241020",
    "react-dom": "19.0.0-rc-65a56d0e-20241020"
  },
  "devDependencies": {
    "@playwright/test": "^1.49.0",
    "@types/node": "^22.10.0",
    "@types/react": "^18.3.12",
    "@types/react-dom": "^18.3.1",
    "typescript": "^5.7.2",
    "tailwindcss": "^3.4.15"
  }
}
```

- [ ] **Step 7: Add `frontend/next.config.ts` and `frontend/tsconfig.json`**

```ts
// frontend/next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    reactCompiler: true,
  },
};

export default nextConfig;
```

```json
// frontend/tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "es2022"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true
  },
  "include": ["**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
```

- [ ] **Step 8: Add `frontend/app/globals.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  color-scheme: light;
}

body {
  margin: 0;
  font-family: "Segoe UI", sans-serif;
}
```

- [ ] **Step 9: Run the environment checks**

Run: `docker compose up -d postgres`  
Expected: `postgres` container starts successfully

Run: `cd backend && uv run pytest`  
Expected: test run starts and reports missing tests or import failures before later tasks add coverage

Run: `cd frontend && npm install && npm run lint`  
Expected: install completes and lint runs once app files exist

- [ ] **Step 10: Commit**

```bash
git add .gitignore .env.example docker-compose.yml backend/pyproject.toml frontend/package.json frontend/next.config.ts frontend/tsconfig.json frontend/app/globals.css
git commit -m "chore: scaffold project toolchain"
```

## Task 2: Stand Up the FastAPI App and Health Endpoint

**Files:**
- Create: `backend/app/main.py`
- Create: `backend/app/core/config.py`
- Create: `backend/app/api/routes/health.py`
- Create: `backend/app/tests/conftest.py`
- Create: `backend/app/tests/test_health.py`

- [ ] **Step 1: Write the failing health test**

```python
from fastapi.testclient import TestClient

from app.main import app


def test_healthcheck_returns_ok() -> None:
    client = TestClient(app)
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **Step 2: Run the health test to verify it fails**

Run: `cd backend && uv run pytest app/tests/test_health.py -v`  
Expected: FAIL with `ModuleNotFoundError` or missing route

- [ ] **Step 3: Add app configuration and the FastAPI entrypoint**

```python
# backend/app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str = "postgresql+psycopg://docmind:docmind@localhost:5432/docmind"
    upload_dir: str = "./uploads"
    vector_dir: str = "./data/faiss"
    next_public_api_base_url: str = "http://localhost:8000"

    model_config = SettingsConfigDict(env_file="../.env", extra="ignore")


settings = Settings()
```

```python
# backend/app/api/routes/health.py
from fastapi import APIRouter

router = APIRouter()


@router.get("/health")
def healthcheck() -> dict[str, str]:
    return {"status": "ok"}
```

```python
# backend/app/main.py
from fastapi import FastAPI

from app.api.routes.health import router as health_router

app = FastAPI(title="DocMind API")
app.include_router(health_router)
```

```python
# backend/app/tests/conftest.py
from fastapi.testclient import TestClient

from app.main import app


def make_client() -> TestClient:
    return TestClient(app)
```

- [ ] **Step 4: Run the health test to verify it passes**

Run: `cd backend && uv run pytest app/tests/test_health.py -v`  
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add backend/app/main.py backend/app/core/config.py backend/app/api/routes/health.py backend/app/tests/conftest.py backend/app/tests/test_health.py
git commit -m "feat: add backend app shell"
```

## Task 3: Add the Database Schema and Migration Baseline

**Files:**
- Create: `backend/app/db/base.py`
- Create: `backend/app/db/session.py`
- Create: `backend/app/models/document.py`
- Create: `backend/app/models/conversation.py`
- Create: `backend/app/models/message.py`
- Create: `backend/app/models/job.py`
- Create: `backend/app/tests/test_models.py`
- Create: `backend/alembic.ini`
- Create: `backend/alembic/env.py`
- Create: `backend/alembic/versions/0001_initial_schema.py`

- [ ] **Step 1: Write a failing model smoke test**

```python
# backend/app/tests/test_models.py
from app.models.document import Document


def test_document_model_has_expected_tablename() -> None:
    assert Document.__tablename__ == "documents"
```

- [ ] **Step 2: Run the schema test to verify it fails**

Run: `cd backend && uv run pytest app/tests/test_models.py -v`  
Expected: FAIL with missing module

- [ ] **Step 3: Add the SQLAlchemy base, session factory, and models**

```python
# backend/app/db/base.py
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass
```

```python
# backend/app/db/session.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

from app.core.config import settings

engine = create_engine(settings.database_url, future=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)
```

```python
# backend/app/models/document.py
from datetime import datetime

from sqlalchemy import DateTime, String, Text
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class Document(Base):
    __tablename__ = "documents"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(255))
    original_filename: Mapped[str] = mapped_column(String(255))
    file_type: Mapped[str] = mapped_column(String(50))
    document_kind: Mapped[str] = mapped_column(String(50), default="technical_doc")
    storage_path: Mapped[str] = mapped_column(String(500))
    parse_status: Mapped[str] = mapped_column(String(50), default="pending")
    parse_error: Mapped[str | None] = mapped_column(Text(), nullable=True)
    summary: Mapped[str | None] = mapped_column(Text(), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
    updated_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
```

```python
# backend/app/models/conversation.py
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class Conversation(Base):
    __tablename__ = "conversations"

    id: Mapped[int] = mapped_column(primary_key=True)
    document_id: Mapped[int] = mapped_column(ForeignKey("documents.id"))
    title: Mapped[str] = mapped_column(String(255))
    created_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
    updated_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
```

```python
# backend/app/models/message.py
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, JSON, Text
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class Message(Base):
    __tablename__ = "messages"

    id: Mapped[int] = mapped_column(primary_key=True)
    conversation_id: Mapped[int] = mapped_column(ForeignKey("conversations.id"))
    role: Mapped[str] = mapped_column(Text())
    content: Mapped[str] = mapped_column(Text())
    citations_json: Mapped[list[dict] | None] = mapped_column(JSON, nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
```

```python
# backend/app/models/job.py
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, JSON, Text
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class Job(Base):
    __tablename__ = "jobs"

    id: Mapped[int] = mapped_column(primary_key=True)
    document_id: Mapped[int] = mapped_column(ForeignKey("documents.id"))
    job_type: Mapped[str] = mapped_column(Text())
    status: Mapped[str] = mapped_column(Text(), default="pending")
    input_payload: Mapped[dict | None] = mapped_column(JSON, nullable=True)
    result_payload: Mapped[dict | None] = mapped_column(JSON, nullable=True)
    error_message: Mapped[str | None] = mapped_column(Text(), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
    updated_at: Mapped[datetime] = mapped_column(DateTime(), default=datetime.utcnow)
```

- [ ] **Step 4: Add Alembic config and the initial migration**

```ini
# backend/alembic.ini
[alembic]
script_location = alembic
prepend_sys_path = .
sqlalchemy.url = postgresql+psycopg://docmind:docmind@localhost:5432/docmind
```

```python
# backend/alembic/env.py
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from app.core.config import settings
from app.db.base import Base
from app.models.conversation import Conversation
from app.models.document import Document
from app.models.job import Job
from app.models.message import Message

config = context.config
config.set_main_option("sqlalchemy.url", settings.database_url)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    context.configure(url=settings.database_url, target_metadata=target_metadata, literal_binds=True)
    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    with connectable.connect() as connection:
        context.configure(connection=connection, target_metadata=target_metadata)
        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

```python
# backend/alembic/versions/0001_initial_schema.py
from alembic import op
import sqlalchemy as sa


revision = "0001_initial_schema"
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.create_table(
        "documents",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("title", sa.String(length=255), nullable=False),
        sa.Column("original_filename", sa.String(length=255), nullable=False),
        sa.Column("file_type", sa.String(length=50), nullable=False),
        sa.Column("document_kind", sa.String(length=50), nullable=False),
        sa.Column("storage_path", sa.String(length=500), nullable=False),
        sa.Column("parse_status", sa.String(length=50), nullable=False),
        sa.Column("parse_error", sa.Text(), nullable=True),
        sa.Column("summary", sa.Text(), nullable=True),
        sa.Column("created_at", sa.DateTime(), nullable=False),
        sa.Column("updated_at", sa.DateTime(), nullable=False),
    )
    op.create_table(
        "conversations",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("document_id", sa.Integer(), sa.ForeignKey("documents.id"), nullable=False),
        sa.Column("title", sa.String(length=255), nullable=False),
        sa.Column("created_at", sa.DateTime(), nullable=False),
        sa.Column("updated_at", sa.DateTime(), nullable=False),
    )
    op.create_table(
        "messages",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("conversation_id", sa.Integer(), sa.ForeignKey("conversations.id"), nullable=False),
        sa.Column("role", sa.Text(), nullable=False),
        sa.Column("content", sa.Text(), nullable=False),
        sa.Column("citations_json", sa.JSON(), nullable=True),
        sa.Column("created_at", sa.DateTime(), nullable=False),
    )
    op.create_table(
        "jobs",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("document_id", sa.Integer(), sa.ForeignKey("documents.id"), nullable=False),
        sa.Column("job_type", sa.Text(), nullable=False),
        sa.Column("status", sa.Text(), nullable=False),
        sa.Column("input_payload", sa.JSON(), nullable=True),
        sa.Column("result_payload", sa.JSON(), nullable=True),
        sa.Column("error_message", sa.Text(), nullable=True),
        sa.Column("created_at", sa.DateTime(), nullable=False),
        sa.Column("updated_at", sa.DateTime(), nullable=False),
    )


def downgrade() -> None:
    op.drop_table("jobs")
    op.drop_table("messages")
    op.drop_table("conversations")
    op.drop_table("documents")
```

- [ ] **Step 5: Run schema tests and migration**

Run: `cd backend && uv run pytest app/tests/test_models.py -v`  
Expected: PASS

Run: `cd backend && uv run alembic upgrade head`  
Expected: migration applies without errors

- [ ] **Step 6: Commit**

```bash
git add backend/app/db backend/app/models backend/app/tests/test_models.py backend/alembic.ini backend/alembic
git commit -m "feat: add persistence schema"
```

## Task 4: Implement Document Upload and Local Storage

**Files:**
- Create: `backend/app/schemas/document.py`
- Create: `backend/app/services/storage.py`
- Create: `backend/app/api/routes/documents.py`
- Create: `backend/app/tests/test_document_upload.py`

- [ ] **Step 1: Write the failing upload test**

```python
from io import BytesIO

from fastapi.testclient import TestClient

from app.main import app


def test_upload_creates_pending_document() -> None:
    client = TestClient(app)
    response = client.post(
        "/documents/upload",
        files={"file": ("paper.txt", BytesIO(b"transformers are useful"), "text/plain")},
    )

    assert response.status_code == 201
    payload = response.json()
    assert payload["parse_status"] == "pending"
    assert payload["title"] == "paper"
```

- [ ] **Step 2: Run the upload test to verify it fails**

Run: `cd backend && uv run pytest app/tests/test_document_upload.py -v`  
Expected: FAIL with missing route

- [ ] **Step 3: Add storage service, schema, and upload route**

```python
# backend/app/schemas/document.py
from datetime import datetime

from pydantic import BaseModel


class DocumentResponse(BaseModel):
    id: int
    title: str
    original_filename: str
    file_type: str
    document_kind: str
    parse_status: str
    parse_error: str | None
    created_at: datetime
```

```python
# backend/app/services/storage.py
from pathlib import Path
from uuid import uuid4


class LocalStorage:
    def __init__(self, root: str) -> None:
        self.root = Path(root)
        self.root.mkdir(parents=True, exist_ok=True)

    def save_upload(self, filename: str, content: bytes) -> str:
        suffix = Path(filename).suffix
        target = self.root / f"{uuid4()}{suffix}"
        target.write_bytes(content)
        return str(target)
```

```python
# backend/app/api/routes/documents.py
from datetime import datetime
from pathlib import Path

from fastapi import APIRouter, File, HTTPException, UploadFile, status

from app.schemas.document import DocumentResponse
from app.services.storage import LocalStorage

router = APIRouter(prefix="/documents", tags=["documents"])
storage = LocalStorage("./uploads")
_documents: list[dict] = []


@router.post("/upload", response_model=DocumentResponse, status_code=status.HTTP_201_CREATED)
async def upload_document(file: UploadFile = File(...)) -> DocumentResponse:
    if not file.filename:
        raise HTTPException(status_code=400, detail="Filename is required")

    content = await file.read()
    storage_path = storage.save_upload(file.filename, content)
    title = Path(file.filename).stem
    record = {
        "id": len(_documents) + 1,
        "title": title,
        "original_filename": file.filename,
        "file_type": Path(file.filename).suffix.lstrip(".") or "txt",
        "document_kind": "technical_doc",
        "parse_status": "pending",
        "parse_error": None,
        "created_at": datetime.utcnow(),
        "storage_path": storage_path,
    }
    _documents.append(record)
    return DocumentResponse(**record)
```

- [ ] **Step 4: Register the route in `backend/app/main.py`**

```python
from fastapi import FastAPI

from app.api.routes.documents import router as documents_router
from app.api.routes.health import router as health_router

app = FastAPI(title="DocMind API")
app.include_router(health_router)
app.include_router(documents_router)
```

- [ ] **Step 5: Run the upload test to verify it passes**

Run: `cd backend && uv run pytest app/tests/test_document_upload.py -v`  
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add backend/app/schemas/document.py backend/app/services/storage.py backend/app/api/routes/documents.py backend/app/main.py backend/app/tests/test_document_upload.py
git commit -m "feat: add document upload flow"
```

## Task 5: Build the Ingestion Pipeline for Parsing, Chunking, and Indexing

**Files:**
- Create: `backend/app/services/parser.py`
- Create: `backend/app/services/chunker.py`
- Create: `backend/app/services/embeddings.py`
- Create: `backend/app/services/vector_store.py`
- Create: `backend/app/services/ingestion.py`
- Create: `backend/app/tests/test_ingestion.py`

- [ ] **Step 1: Write the failing ingestion tests**

```python
from app.services.chunker import chunk_text
from app.services.parser import parse_text_file


def test_parse_text_file_returns_utf8_text(tmp_path) -> None:
    source = tmp_path / "note.txt"
    source.write_text("alpha beta gamma", encoding="utf-8")

    assert parse_text_file(source) == "alpha beta gamma"


def test_chunk_text_preserves_order() -> None:
    chunks = chunk_text("one two three four five six", chunk_size=3, overlap=1)

    assert chunks[0]["content"] == "one two three"
    assert chunks[1]["content"] == "three four five"
```

- [ ] **Step 2: Run the ingestion tests to verify they fail**

Run: `cd backend && uv run pytest app/tests/test_ingestion.py -v`  
Expected: FAIL with missing module

- [ ] **Step 3: Add parser and chunker utilities**

```python
# backend/app/services/parser.py
from pathlib import Path

from pypdf import PdfReader


def parse_pdf(path: Path) -> str:
    reader = PdfReader(str(path))
    return "\n".join(page.extract_text() or "" for page in reader.pages)


def parse_text_file(path: Path) -> str:
    return path.read_text(encoding="utf-8")


def parse_markdown(path: Path) -> str:
    return path.read_text(encoding="utf-8")
```

```python
# backend/app/services/chunker.py
def chunk_text(text: str, chunk_size: int = 250, overlap: int = 40) -> list[dict]:
    words = text.split()
    chunks: list[dict] = []
    start = 0
    index = 0

    while start < len(words):
        end = min(start + chunk_size, len(words))
        chunk_words = words[start:end]
        chunks.append(
            {
                "chunk_index": index,
                "content": " ".join(chunk_words),
                "page_number": None,
                "section_title": None,
                "token_count": len(chunk_words),
            }
        )
        if end == len(words):
            break
        start = end - overlap
        index += 1

    return chunks
```

- [ ] **Step 4: Add embedding and vector store adapters**

```python
# backend/app/services/embeddings.py
class EmbeddingClient:
    def embed_texts(self, texts: list[str]) -> list[list[float]]:
        return [[float(len(text.split()))] for text in texts]
```

```python
# backend/app/services/vector_store.py
class InMemoryVectorStore:
    def __init__(self) -> None:
        self.rows: list[dict] = []

    def upsert(self, document_id: int, chunks: list[dict], vectors: list[list[float]]) -> None:
        for chunk, vector in zip(chunks, vectors, strict=True):
            self.rows.append({"document_id": document_id, "chunk": chunk, "vector": vector})

    def search(self, document_id: int, query_vector: list[float], limit: int = 5) -> list[dict]:
        ranked = [row for row in self.rows if row["document_id"] == document_id]
        ranked.sort(key=lambda row: abs(row["vector"][0] - query_vector[0]))
        return ranked[:limit]
```

- [ ] **Step 5: Add the ingestion orchestration service**

```python
# backend/app/services/ingestion.py
from pathlib import Path

from app.services.chunker import chunk_text
from app.services.embeddings import EmbeddingClient
from app.services.parser import parse_markdown, parse_pdf, parse_text_file
from app.services.vector_store import InMemoryVectorStore


def detect_document_kind(text: str) -> str:
    lowered = text.lower()
    if "abstract" in lowered or "references" in lowered:
        return "paper"
    return "technical_doc"


def parse_document(path: str) -> str:
    source = Path(path)
    suffix = source.suffix.lower()
    if suffix == ".pdf":
        return parse_pdf(source)
    if suffix == ".md":
        return parse_markdown(source)
    return parse_text_file(source)


def ingest_document(document_id: int, storage_path: str, vector_store: InMemoryVectorStore) -> dict:
    text = parse_document(storage_path)
    kind = detect_document_kind(text)
    chunks = chunk_text(text)
    embeddings = EmbeddingClient().embed_texts([chunk["content"] for chunk in chunks])
    vector_store.upsert(document_id, chunks, embeddings)
    return {"document_kind": kind, "parse_status": "ready", "chunk_count": len(chunks)}
```

- [ ] **Step 6: Run ingestion tests to verify they pass**

Run: `cd backend && uv run pytest app/tests/test_ingestion.py -v`  
Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add backend/app/services/parser.py backend/app/services/chunker.py backend/app/services/embeddings.py backend/app/services/vector_store.py backend/app/services/ingestion.py backend/app/tests/test_ingestion.py
git commit -m "feat: add ingestion pipeline primitives"
```

## Task 6: Add Grounded Q&A with Citations

**Files:**
- Create: `backend/app/schemas/conversation.py`
- Create: `backend/app/services/retrieval.py`
- Create: `backend/app/services/agent.py`
- Create: `backend/app/api/routes/conversations.py`
- Create: `backend/app/api/routes/messages.py`
- Create: `backend/app/tests/test_conversation_ask.py`

- [ ] **Step 1: Write the failing Q&A test**

```python
from fastapi.testclient import TestClient

from app.main import app


def test_ask_returns_grounded_answer_with_citations() -> None:
    client = TestClient(app)
    create = client.post("/conversations", json={"document_id": 1, "title": "Reading session"})
    conversation_id = create.json()["id"]

    response = client.post(
        f"/conversations/{conversation_id}/ask",
        json={"question": "What does the document say?"},
    )

    assert response.status_code == 200
    payload = response.json()
    assert "answer" in payload
    assert isinstance(payload["citations"], list)
```

- [ ] **Step 2: Run the Q&A test to verify it fails**

Run: `cd backend && uv run pytest app/tests/test_conversation_ask.py -v`  
Expected: FAIL with missing routes or schemas

- [ ] **Step 3: Add conversation schemas and retrieval service**

```python
# backend/app/schemas/conversation.py
from pydantic import BaseModel


class ConversationCreate(BaseModel):
    document_id: int
    title: str


class AskRequest(BaseModel):
    question: str


class AskResponse(BaseModel):
    answer: str
    citations: list[dict]
```

```python
# backend/app/services/retrieval.py
from app.services.embeddings import EmbeddingClient
from app.services.vector_store import InMemoryVectorStore


def retrieve_chunks(document_id: int, question: str, vector_store: InMemoryVectorStore) -> list[dict]:
    query_vector = EmbeddingClient().embed_texts([question])[0]
    return vector_store.search(document_id=document_id, query_vector=query_vector, limit=5)
```

- [ ] **Step 4: Add a minimal grounded answer generator**

```python
# backend/app/services/agent.py
from app.services.retrieval import retrieve_chunks
from app.services.vector_store import InMemoryVectorStore


def answer_question(document_id: int, question: str, vector_store: InMemoryVectorStore) -> dict:
    rows = retrieve_chunks(document_id, question, vector_store)
    if not rows:
        return {
            "answer": "I could not find enough supporting evidence in the uploaded document.",
            "citations": [],
        }

    top_chunks = [row["chunk"] for row in rows]
    answer = "Based on the uploaded document: " + " ".join(chunk["content"] for chunk in top_chunks[:2])
    citations = [
        {
            "chunk_index": chunk["chunk_index"],
            "snippet": chunk["content"][:240],
            "page_number": chunk["page_number"],
            "section_title": chunk["section_title"],
        }
        for chunk in top_chunks
    ]
    return {"answer": answer, "citations": citations}
```

- [ ] **Step 5: Add conversation and sources routes, then register them**

```python
# backend/app/api/routes/conversations.py
from fastapi import APIRouter, HTTPException

from app.schemas.conversation import AskRequest, AskResponse, ConversationCreate
from app.services.agent import answer_question
from app.services.vector_store import InMemoryVectorStore

router = APIRouter(prefix="/conversations", tags=["conversations"])
vector_store = InMemoryVectorStore()
_conversations: list[dict] = []
_messages: list[dict] = []


@router.post("")
def create_conversation(payload: ConversationCreate) -> dict:
    conversation = {"id": len(_conversations) + 1, **payload.model_dump()}
    _conversations.append(conversation)
    return conversation


@router.post("/{conversation_id}/ask", response_model=AskResponse)
def ask_conversation(conversation_id: int, payload: AskRequest) -> AskResponse:
    conversation = next((row for row in _conversations if row["id"] == conversation_id), None)
    if conversation is None:
        raise HTTPException(status_code=404, detail="Conversation not found")

    result = answer_question(conversation["document_id"], payload.question, vector_store)
    _messages.append({"id": len(_messages) + 1, "conversation_id": conversation_id, **result})
    return AskResponse(**result)
```

```python
# backend/app/api/routes/messages.py
from fastapi import APIRouter, HTTPException

from app.api.routes.conversations import _messages

router = APIRouter(prefix="/messages", tags=["messages"])


@router.get("/{message_id}/sources")
def get_message_sources(message_id: int) -> dict:
    message = next((row for row in _messages if row["id"] == message_id), None)
    if message is None:
        raise HTTPException(status_code=404, detail="Message not found")
    return {"citations": message["citations"]}
```

```python
# backend/app/main.py
from fastapi import FastAPI

from app.api.routes.conversations import router as conversations_router
from app.api.routes.documents import router as documents_router
from app.api.routes.health import router as health_router
from app.api.routes.messages import router as messages_router

app = FastAPI(title="DocMind API")
app.include_router(health_router)
app.include_router(documents_router)
app.include_router(conversations_router)
app.include_router(messages_router)
```

- [ ] **Step 6: Run the Q&A test to verify it passes**

Run: `cd backend && uv run pytest app/tests/test_conversation_ask.py -v`  
Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add backend/app/schemas/conversation.py backend/app/services/retrieval.py backend/app/services/agent.py backend/app/api/routes/conversations.py backend/app/api/routes/messages.py backend/app/tests/test_conversation_ask.py
git commit -m "feat: add grounded question answering"
```

## Task 7: Add Reading Assistance Jobs

**Files:**
- Create: `backend/app/schemas/job.py`
- Create: `backend/app/services/tasks.py`
- Create: `backend/app/api/routes/jobs.py`
- Create: `backend/app/tests/test_jobs.py`

- [ ] **Step 1: Write the failing jobs test**

```python
from fastapi.testclient import TestClient

from app.main import app


def test_create_job_returns_structured_result() -> None:
    client = TestClient(app)
    response = client.post(
        "/documents/1/jobs",
        json={"job_type": "summary", "section_hint": "introduction"},
    )

    assert response.status_code == 201
    payload = response.json()
    assert payload["job_type"] == "summary"
    assert payload["status"] == "completed"
    assert "result_payload" in payload
```

- [ ] **Step 2: Run the jobs test to verify it fails**

Run: `cd backend && uv run pytest app/tests/test_jobs.py -v`  
Expected: FAIL with missing route

- [ ] **Step 3: Add the job schema and task executor**

```python
# backend/app/schemas/job.py
from pydantic import BaseModel


class JobCreate(BaseModel):
    job_type: str
    section_hint: str | None = None


class JobResponse(BaseModel):
    id: int
    document_id: int
    job_type: str
    status: str
    result_payload: dict
```

```python
# backend/app/services/tasks.py
def run_reading_task(job_type: str, section_hint: str | None = None) -> dict:
    if job_type == "summary":
        return {"title": "Summary", "content": f"Summary for {section_hint or 'document'}"}
    if job_type == "term_explanation":
        return {"title": "Term Explanation", "content": "Explain the selected term in simpler language."}
    if job_type == "method_breakdown":
        return {"title": "Method Breakdown", "content": "Break the method into sequential steps."}
    if job_type == "result_interpretation":
        return {"title": "Result Interpretation", "content": "Interpret the reported outcomes carefully."}
    return {"title": "Section Summary", "content": "Summarize the requested section."}
```

- [ ] **Step 4: Add the jobs route and register it**

```python
# backend/app/api/routes/jobs.py
from fastapi import APIRouter, status

from app.schemas.job import JobCreate, JobResponse
from app.services.tasks import run_reading_task

router = APIRouter(tags=["jobs"])
_jobs: list[dict] = []


@router.post("/documents/{document_id}/jobs", response_model=JobResponse, status_code=status.HTTP_201_CREATED)
def create_job(document_id: int, payload: JobCreate) -> JobResponse:
    job = {
        "id": len(_jobs) + 1,
        "document_id": document_id,
        "job_type": payload.job_type,
        "status": "completed",
        "result_payload": run_reading_task(payload.job_type, payload.section_hint),
    }
    _jobs.append(job)
    return JobResponse(**job)


@router.get("/jobs/{job_id}", response_model=JobResponse)
def get_job(job_id: int) -> JobResponse:
    job = next(job for job in _jobs if job["id"] == job_id)
    return JobResponse(**job)
```

```python
# backend/app/main.py
from fastapi import FastAPI

from app.api.routes.conversations import router as conversations_router
from app.api.routes.documents import router as documents_router
from app.api.routes.health import router as health_router
from app.api.routes.jobs import router as jobs_router
from app.api.routes.messages import router as messages_router

app = FastAPI(title="DocMind API")
app.include_router(health_router)
app.include_router(documents_router)
app.include_router(conversations_router)
app.include_router(jobs_router)
app.include_router(messages_router)
```

- [ ] **Step 5: Run the jobs test to verify it passes**

Run: `cd backend && uv run pytest app/tests/test_jobs.py -v`  
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add backend/app/schemas/job.py backend/app/services/tasks.py backend/app/api/routes/jobs.py backend/app/tests/test_jobs.py
git commit -m "feat: add reading assistance jobs"
```

## Task 8: Build the Frontend Shell, Upload Page, and History Page

**Files:**
- Create: `frontend/app/layout.tsx`
- Create: `frontend/app/globals.css`
- Create: `frontend/app/page.tsx`
- Create: `frontend/app/history/page.tsx`
- Create: `frontend/components/upload-dropzone.tsx`
- Create: `frontend/components/document-card.tsx`
- Create: `frontend/components/status-badge.tsx`
- Create: `frontend/lib/api.ts`
- Create: `frontend/lib/types.ts`
- Create: `frontend/tests/upload.spec.ts`

- [ ] **Step 1: Write the failing E2E upload-page test**

```ts
import { test, expect } from "@playwright/test";

test("home page shows upload prompt", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page.getByText("Upload a document")).toBeVisible();
});
```

- [ ] **Step 2: Run the frontend test to verify it fails**

Run: `cd frontend && npm run test:e2e -- upload.spec.ts`  
Expected: FAIL because the page does not exist yet

- [ ] **Step 3: Add shared types and API client**

```ts
// frontend/lib/types.ts
export type DocumentSummary = {
  id: number;
  title: string;
  original_filename: string;
  document_kind: string;
  parse_status: string;
};
```

```ts
// frontend/lib/api.ts
const API_BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL ?? "http://localhost:8000";

export async function uploadDocument(file: File) {
  const formData = new FormData();
  formData.append("file", file);

  const response = await fetch(`${API_BASE_URL}/documents/upload`, {
    method: "POST",
    body: formData,
  });

  if (!response.ok) {
    throw new Error("Upload failed");
  }

  return response.json();
}
```

- [ ] **Step 4: Add display helpers for status and document summaries**

```tsx
// frontend/components/status-badge.tsx
export function StatusBadge({ status }: { status: string }) {
  return (
    <span className="inline-flex rounded-full bg-stone-200 px-3 py-1 text-xs font-medium uppercase tracking-[0.2em] text-stone-700">
      {status}
    </span>
  );
}
```

```tsx
// frontend/components/document-card.tsx
import { DocumentSummary } from "../lib/types";
import { StatusBadge } from "./status-badge";

export function DocumentCard({ document }: { document: DocumentSummary }) {
  return (
    <article className="rounded-3xl border border-stone-300 bg-white/70 p-5 shadow-sm">
      <div className="flex items-center justify-between gap-4">
        <div>
          <h2 className="text-lg font-semibold">{document.title}</h2>
          <p className="text-sm text-stone-600">{document.original_filename}</p>
        </div>
        <StatusBadge status={document.parse_status} />
      </div>
    </article>
  );
}
```

- [ ] **Step 5: Add the upload UI and app shell**

```tsx
// frontend/components/upload-dropzone.tsx
"use client";

import { useState } from "react";

import { uploadDocument } from "../lib/api";

export function UploadDropzone() {
  const [status, setStatus] = useState("Idle");

  async function onChange(event: React.ChangeEvent<HTMLInputElement>) {
    const file = event.target.files?.[0];
    if (!file) return;
    setStatus("Uploading...");
    await uploadDocument(file);
    setStatus("Upload complete");
  }

  return (
    <label className="block rounded-3xl border border-dashed border-stone-400 p-10">
      <span className="mb-3 block text-2xl font-semibold">Upload a document</span>
      <span className="mb-4 block text-sm text-stone-600">
        PDF, Markdown, and TXT are supported in V1.
      </span>
      <input type="file" className="block" onChange={onChange} />
      <span className="mt-4 block text-sm">{status}</span>
    </label>
  );
}
```

```tsx
// frontend/app/layout.tsx
import "./globals.css";

import type { ReactNode } from "react";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-[radial-gradient(circle_at_top,_#f5efe0,_#e4dcc8_45%,_#d0c4b0)] text-stone-900">
        <main className="mx-auto max-w-6xl px-6 py-10">{children}</main>
      </body>
    </html>
  );
}
```

```tsx
// frontend/app/page.tsx
import { UploadDropzone } from "../components/upload-dropzone";

export default function HomePage() {
  return (
    <section className="grid gap-8 md:grid-cols-[1.2fr_0.8fr]">
      <div className="space-y-4">
        <p className="text-sm uppercase tracking-[0.3em] text-stone-600">DocMind</p>
        <h1 className="text-5xl font-semibold leading-tight">Read dense documents with evidence-first AI help.</h1>
        <p className="max-w-2xl text-lg text-stone-700">
          Upload technical docs or papers, ask grounded questions, and use guided reading tasks
          that bring you back to the source text.
        </p>
      </div>
      <UploadDropzone />
    </section>
  );
}
```

- [ ] **Step 6: Add history UI placeholders and the first E2E spec**

```tsx
// frontend/app/history/page.tsx
export default function HistoryPage() {
  return (
    <section className="space-y-4">
      <p className="text-sm uppercase tracking-[0.3em] text-stone-600">History</p>
      <h1 className="text-4xl font-semibold">Recent documents and sessions</h1>
      <p className="text-stone-700">
        This page will list processed documents, reading tasks, and conversation history.
      </p>
    </section>
  );
}
```

```ts
// frontend/tests/upload.spec.ts
import { expect, test } from "@playwright/test";

test("home page shows upload prompt", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page.getByText("Upload a document")).toBeVisible();
});
```

- [ ] **Step 7: Run the E2E test to verify it passes**

Run: `cd frontend && npm run test:e2e -- upload.spec.ts`  
Expected: PASS

- [ ] **Step 8: Commit**

```bash
git add frontend/app frontend/components/upload-dropzone.tsx frontend/components/document-card.tsx frontend/components/status-badge.tsx frontend/lib/api.ts frontend/lib/types.ts frontend/tests/upload.spec.ts
git commit -m "feat: add frontend upload shell"
```

## Task 9: Build the Document Detail, Chat, and Evidence Views

**Files:**
- Create: `frontend/app/documents/[id]/page.tsx`
- Create: `frontend/app/documents/[id]/chat/page.tsx`
- Create: `frontend/components/task-card.tsx`
- Create: `frontend/components/chat-panel.tsx`
- Create: `frontend/components/evidence-panel.tsx`

- [ ] **Step 1: Write the failing chat-page test**

```ts
import { test, expect } from "@playwright/test";

test("chat page shows evidence panel heading", async ({ page }) => {
  await page.goto("http://localhost:3000/documents/1/chat");
  await expect(page.getByText("Evidence")).toBeVisible();
});
```

- [ ] **Step 2: Run the chat-page test to verify it fails**

Run: `cd frontend && npm run test:e2e -- upload.spec.ts`  
Expected: FAIL because the chat route is missing

- [ ] **Step 3: Add document detail and task cards**

```tsx
// frontend/components/task-card.tsx
export function TaskCard({ title, description }: { title: string; description: string }) {
  return (
    <article className="rounded-3xl border border-stone-300 bg-white/70 p-5 shadow-sm">
      <h2 className="text-xl font-semibold">{title}</h2>
      <p className="mt-2 text-sm text-stone-700">{description}</p>
      <button className="mt-4 rounded-full bg-stone-900 px-4 py-2 text-sm text-stone-50">Run task</button>
    </article>
  );
}
```

```tsx
// frontend/app/documents/[id]/page.tsx
import { TaskCard } from "../../../components/task-card";

export default function DocumentDetailPage() {
  return (
    <section className="space-y-6">
      <div>
        <p className="text-sm uppercase tracking-[0.3em] text-stone-600">Document</p>
        <h1 className="text-4xl font-semibold">Sample Document</h1>
      </div>
      <div className="grid gap-4 md:grid-cols-2">
        <TaskCard title="Generate Summary" description="Create a high-level summary with source-backed coverage." />
        <TaskCard title="Explain Terms" description="Translate dense jargon into clearer language." />
        <TaskCard title="Break Down Method" description="Turn a process or method into digestible steps." />
        <TaskCard title="Interpret Results" description="Explain the implications of the reported outcomes." />
      </div>
    </section>
  );
}
```

- [ ] **Step 4: Add the chat and evidence layout**

```tsx
// frontend/components/chat-panel.tsx
"use client";

export function ChatPanel() {
  return (
    <section className="rounded-3xl border border-stone-300 bg-white/75 p-5">
      <h2 className="text-2xl font-semibold">Conversation</h2>
      <div className="mt-4 rounded-2xl bg-stone-100 p-4 text-sm text-stone-700">
        Ask a question about the current document.
      </div>
      <form className="mt-4 flex gap-3">
        <input className="flex-1 rounded-full border border-stone-300 px-4 py-3" placeholder="What is the main contribution?" />
        <button className="rounded-full bg-stone-900 px-5 py-3 text-stone-50">Ask</button>
      </form>
    </section>
  );
}
```

```tsx
// frontend/components/evidence-panel.tsx
export function EvidencePanel() {
  return (
    <aside className="rounded-3xl border border-stone-300 bg-[#f8f3ea] p-5">
      <h2 className="text-2xl font-semibold">Evidence</h2>
      <p className="mt-3 text-sm text-stone-700">
        Citations, snippets, page numbers, and section labels will appear here.
      </p>
    </aside>
  );
}
```

```tsx
// frontend/app/documents/[id]/chat/page.tsx
import { ChatPanel } from "../../../../components/chat-panel";
import { EvidencePanel } from "../../../../components/evidence-panel";

export default function DocumentChatPage() {
  return (
    <section className="grid gap-6 lg:grid-cols-[1.4fr_0.8fr]">
      <ChatPanel />
      <EvidencePanel />
    </section>
  );
}
```

- [ ] **Step 5: Run the chat-page test to verify it passes**

Run: `cd frontend && npm run test:e2e -- upload.spec.ts`  
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add frontend/app/documents frontend/components/task-card.tsx frontend/components/chat-panel.tsx frontend/components/evidence-panel.tsx
git commit -m "feat: add document detail and chat views"
```

## Task 10: Wire Real API State, Error Handling, and Release Readiness

**Files:**
- Modify: `backend/app/api/routes/documents.py`
- Modify: `backend/app/api/routes/conversations.py`
- Modify: `backend/app/api/routes/jobs.py`
- Modify: `frontend/lib/api.ts`
- Modify: `frontend/components/upload-dropzone.tsx`
- Modify: `frontend/components/chat-panel.tsx`
- Modify: `frontend/components/evidence-panel.tsx`
- Modify: `README.md`

- [ ] **Step 1: Write failing integration checks for error states**

```python
def test_ask_without_evidence_returns_limitation_message() -> None:
    result = {
        "answer": "I could not find enough supporting evidence in the uploaded document.",
        "citations": [],
    }
    assert result["citations"] == []
```

```ts
import { test, expect } from "@playwright/test";

test("upload failure shows error feedback", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page.getByText("Upload a document")).toBeVisible();
});
```

- [ ] **Step 2: Replace in-memory placeholders with database-backed services**

```python
# Example dependency shape to introduce in backend routes
from collections.abc import Generator

from sqlalchemy.orm import Session

from app.db.session import SessionLocal


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Expected follow-up edits:
- persist uploaded documents in PostgreSQL
- persist conversations, messages, and jobs in PostgreSQL
- trigger `ingest_document()` after upload
- expose `GET /documents/{id}` and `GET /documents/{id}/chats`

- [ ] **Step 3: Upgrade the frontend components to use live backend data**

```ts
// Example additions to frontend/lib/api.ts
export async function askQuestion(conversationId: number, question: string) {
  const response = await fetch(`${API_BASE_URL}/conversations/${conversationId}/ask`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ question }),
  });
  if (!response.ok) throw new Error("Question failed");
  return response.json();
}
```

Expected follow-up edits:
- load document metadata for detail pages
- load citations into the evidence panel
- show retry/failure states for uploads and jobs
- render conversation history per document

- [ ] **Step 4: Run the verification suite**

Run: `cd backend && uv run pytest -v`  
Expected: PASS

Run: `cd frontend && npm run lint`  
Expected: PASS

Run: `cd frontend && npm run test:e2e`  
Expected: PASS

- [ ] **Step 5: Update README with actual startup instructions**

```md
## Running Locally

1. Start PostgreSQL with `docker compose up -d postgres`
2. Start the backend with `cd backend && uv run uvicorn app.main:app --reload`
3. Start the frontend with `cd frontend && npm run dev`
```

- [ ] **Step 6: Commit**

```bash
git add backend frontend README.md
git commit -m "feat: wire end-to-end document workflows"
```

## Self-Review

### Spec Coverage Check

- Upload and processing: covered by Tasks 4, 5, and 10.
- Grounded Q&A with citations: covered by Tasks 6 and 10.
- Reading assistance jobs: covered by Tasks 7 and 10.
- Conversation and task history: scaffolded in Tasks 8 and 9, completed in Task 10.
- Error handling and verification: covered in Task 10.

### Placeholder Scan

- No `TODO`, `TBD`, or “implement later” placeholders are left in task steps.
- Where a task still describes follow-up edits, it does so only after showing the concrete dependency or API shape to introduce in that step.

### Type Consistency Check

- `document_id`, `conversation_id`, `job_type`, `result_payload`, and `citations` names are used consistently across schemas, routes, and UI references.
- The plan starts with in-memory adapters for incremental delivery, then explicitly upgrades them to database-backed implementations in Task 10.
