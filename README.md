# KavachAI

**An on-premise, multi-agent AI workbench for industrial engineers.**

KavachAI answers questions about plant equipment, safety procedures and operating history using an organisation's own documents, drawings and data. Specialist agents gather the evidence, a verification agent checks the conclusions against it, and all AI inference runs on local models through [Ollama](https://ollama.com).

Built for Smart India Hackathon problem statement **SIH26117** (Mangalore Refinery and Petrochemicals Limited). This is a prototype, not production software.

## The problem

Answering "Has Pump P-102's condition deteriorated?" can mean checking inspection reports, maintenance logs, P&ID drawings, manuals and spreadsheets by hand. Public AI tools are not an option when that data is confidential.

## Features

- **Agentic investigations:** a planner splits a question into sub-tasks for the document, data, vision and knowledge agents, with live progress in the UI.
- **Evidence-backed answers:** findings link to their sources and are checked before the report is shown. The system can report insufficient evidence instead of guessing.
- **Multimodal input:** PDF, Word, Excel, CSV, images and scans. OCR moves from embedded text to Tesseract, EasyOCR and then a vision model.
- **Calculated trends:** numeric results come from code, not from the language model's arithmetic.
- **Office deliverables:** Word, PowerPoint and Excel files, plus PDF investigation reports.
- **Code tasks:** generated Python and its tests run in a Docker container with no network, a read-only filesystem and CPU and memory limits.
- **Human review:** reviewers can approve, reject or send back work.
- **Access control and audit:** five roles, optional TOTP multi-factor login, account lockout and a hash-chained security log.
- **Network monitor:** the Python backend blocks and records connections to hosts that are not on its allowlist.

## How it works

```mermaid
flowchart LR
    Q[Question and files] --> P[Planner]
    P --> D[Document agent]
    P --> A[Data agent]
    P --> V[Vision agent]
    P --> K[Knowledge agent]
    D --> S[Synthesis]
    A --> S
    V --> S
    K --> S
    S --> C[Verification]
    C --> R[Cited report]
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python 3.11, FastAPI, Server-Sent Events |
| Agents | LangGraph, LangChain, custom orchestrator |
| Storage | SQLite, ChromaDB |
| Documents | PyMuPDF, Tesseract, EasyOCR, pandas, ReportLab |

| Task | Default local model |
|---|---|
| Reasoning | `qwen2.5:3b` |
| Coding and calculation plans | `qwen2.5-coder:3b` |
| Vision | `qwen2.5vl:3b` |
| Embeddings | `nomic-embed-text` |

## Getting started

You need Python 3.11+, Node.js 20.9+, [Ollama](https://ollama.com) and [Tesseract OCR](https://github.com/tesseract-ocr/tesseract). Docker is needed only for code tasks.

**1. Download the models**

```bash
ollama pull qwen2.5:3b
ollama pull qwen2.5-coder:3b
ollama pull qwen2.5vl:3b
ollama pull nomic-embed-text
```

**2. Start the backend**

```bash
git clone https://github.com/nithishgoud1912/kavachai.git
cd kavachai/backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/seed_demo_users.py
uvicorn app.main:app --port 8000
```

The defaults work without a `.env` file. If you create one, include only the settings you want to change, because blank values stop the backend from starting.

**3. Start the frontend** in a second terminal

```bash
cd kavachai/frontend
npm ci
npm run dev
```

Open http://localhost:3000 and sign in with a demo account from `backend/scripts/seed_demo_users.py`. API docs are at http://localhost:8000/docs.

> The demo passwords are public. Use them only on your own machine, never on a shared or real deployment.

**Optional: enable code tasks**

```bash
docker pull python:3.11-slim
```

For an offline installation, see [docs/OFFLINE_DEPLOYMENT.md](docs/OFFLINE_DEPLOYMENT.md).

## Tests

```bash
cd backend
python -m pytest tests
```

## Project structure

```text
backend/app/agents/         Planner, specialist, synthesis and verification agents
backend/app/orchestrator/   Investigation pipeline and model routing
backend/app/langgraph/      Chat, investigation and approval graphs
backend/app/ingestion/      Text extraction, OCR, chunking and embedding
backend/app/routers/        REST and streaming API
backend/tests/              Unit and integration tests
frontend/app/               Next.js interface
docs/                       Offline deployment and multimodal workflow
```

## Limitations

- Output needs review by a qualified engineer and must not be the only basis for a safety decision.
- The network monitor covers the Python backend only. It does not certify that a whole deployment is air-gapped.
- There is no live SCADA or IoT integration.

## Documentation

[Product requirements](PRD.md) · [System requirements](SRS.md) · [Design](Design.md) · [API reference](API_Reference.md) · [Workflows](workflow.md)
