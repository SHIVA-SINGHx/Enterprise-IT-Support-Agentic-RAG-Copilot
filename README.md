# Enterprise IT Support Agentic RAG Copilot

An AI-powered IT support assistant that answers employee questions from a company's private IT knowledge base, checks whether the retrieved information is relevant, and uses public web search only when the private material is not sufficient.

This repository contains a working full-stack demonstration: a FastAPI backend, a LangGraph-controlled RAG workflow, a browser-based chat interface, Pinecone vector storage, OpenAI chat and embedding models, Tavily web search, document ingestion, and SQLite query auditing.

> **Project status:** This is a demonstration/reference implementation, not a production-ready enterprise service. Review the security, privacy, access-control, and operational notes before using it with real company data.

## Table of contents

- [The problem this project solves](#the-problem-this-project-solves)
- [What the copilot does](#what-the-copilot-does)
- [How the agent works](#how-the-agent-works)
- [Architecture](#architecture)
- [Technology](#technology)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Local setup](#local-setup)
- [Configuration](#configuration)
- [Add documents to the knowledge base](#add-documents-to-the-knowledge-base)
- [Run with Docker](#run-with-docker)
- [Use the application](#use-the-application)
- [API reference](#api-reference)
- [Example scenarios](#example-scenarios)
- [Privacy and security considerations](#privacy-and-security-considerations)
- [Current limitations](#current-limitations)
- [Ideas for extending the project](#ideas-for-extending-the-project)

## The problem this project solves

IT teams repeatedly answer questions whose answers are already documented: how to connect to a VPN, reset a password, enroll in MFA, install approved software, or report a lost laptop. Employees may not know where the right policy or runbook lives, and conventional keyword search can return too many loosely related pages.

This creates several related problems:

- **Repetitive support work:** Service-desk staff spend time responding to recurring questions instead of higher-impact incidents.
- **Knowledge discovery:** Employees may not find the correct policy among handbooks, runbooks, and other internal files.
- **Trust and accuracy:** A generic chatbot can sound certain while inventing company-specific rules.
- **Freshness:** Internal documentation may not cover a current vendor outage or recently changed external guidance.
- **Visibility:** A simple question-and-answer interface does not explain which information source was used or why.

The project demonstrates one way to address these needs: retrieve private company material first, evaluate whether it is sufficient, and make the source-selection process visible. It uses a fictional company, **NovaRetail**, and sample IT documents so the workflow can be explored without representing a real organization's policies.

### Intended outcome

An employee can ask a natural-language IT question and receive:

1. A response based on internal documentation when that documentation supports an answer.
2. A clearly identified external answer when the private knowledge base is insufficient and web evidence is useful.
3. A request to contact the help desk when neither source provides enough reliable evidence.
4. A trace of the workflow decisions and citations where available.

The goal is to support employees and service-desk teams—not to replace IT staff, incident response, access-control systems, or approved company procedures.

## What the copilot does

- Routes greetings and casual messages directly, without retrieving documents.
- Routes IT support questions through a private knowledge-base search.
- Retrieves up to `TOP_K` relevant chunks from Pinecone.
- Uses a language model to grade whether the private evidence is sufficient.
- Uses Tavily web search if the private evidence is weak.
- Grades web evidence and can rewrite the query and retry within a configured limit.
- Produces answers from the selected evidence source and returns a decision trace.
- Accepts PDF, TXT, Markdown, and DOCX uploads through an admin-key-protected endpoint.
- Records the question, selected source, and trace in a local SQLite audit database.

## How the agent works

```text
Incoming message
       |
       v
Route with the language model
       |
       +-- Greeting / casual chat --> Direct response
       |
       +-- IT support question
               |
               v
        Retrieve private KB chunks from Pinecone
               |
               v
        Grade private evidence
          |                 |
       Sufficient          Weak
          |                 |
          v                 v
     Answer from KB     Search with Tavily
                             |
                             v
                      Grade web evidence
                       |             |
                   Sufficient       Weak
                       |             |
                       v             v
                  Web answer    Rewrite query and retry
                                      |
                           Retry limit reached?
                                      |
                                      v
                            Insufficient-evidence response
```

Unlike a basic `retrieve → generate` RAG flow, this LangGraph workflow uses conditional routing based on the message type and evidence grades. The browser UI displays the returned trace so users can see whether the request used the private KB, web search, or a direct response.

### Evidence and answer behavior

- Private-KB answers are instructed to use only retrieved private evidence and not invent policy details.
- Web answers are instructed to identify themselves as external information and advise validation with IT before changing company-managed systems.
- If web evidence remains weak after the configured retry, the workflow returns an insufficient-evidence message instead of intentionally fabricating a support answer.
- A trace is useful for transparency, but it is not a formal audit of model correctness or proof that a source is authoritative.

## Architecture

```text
Employee
   |
   v
HTML / CSS / JavaScript interface
   |  POST /api/chat
   v
FastAPI application
   |
   v
LangGraph workflow
   |                         |
   v                         v
Pinecone private KB       Tavily web search
   |                         |
   +------------+------------+
                |
                v
          OpenAI models
     chat, routing, grading,
     rewriting, embeddings

Other components:
  - SQLite: query and workflow-trace audit records
  - Local uploads directory: uploaded source files
```

### Document ingestion flow

```text
PDF / TXT / MD / DOCX
          |
          v
      Load text
          |
          v
Split into overlapping chunks
          |
          v
Create embeddings with OpenAI
          |
          v
Write vectors to Pinecone namespace
```

## Technology

| Area | Technology | Use in this project |
|---|---|---|
| Workflow orchestration | LangGraph | Stateful nodes, evidence checks, and conditional routing |
| API | FastAPI | Chat, health-check, and document-ingestion endpoints |
| Chat and reasoning model | OpenAI via LangChain | Routing, evidence grading, query rewriting, and answer generation |
| Embeddings | OpenAI embeddings | Convert document chunks and user queries into vectors |
| Vector database | Pinecone | Store and retrieve private knowledge-base chunks |
| External search | Tavily | Search the public web when private evidence is insufficient |
| Web interface | HTML, CSS, JavaScript, Jinja2 | Chat, source display, workflow trace, and document-upload modal |
| Audit storage | SQLite | Store questions, selected sources, timestamps, and traces |
| Document parsing | pypdf, python-docx, LangChain loaders | Read supported files before chunking |
| Containerization | Docker | Build and run the application in a container |

**Model configuration note:** The current implementation uses `ChatOpenAI` and `OpenAIEmbeddings`. Groq and HuggingFace embeddings are not part of the runtime configuration.

## Repository structure

```text
Enterprise-IT-Support-Agentic-RAG-Copilot/
├── app/
│   ├── api/
│   │   └── routes.py              # /api/health, /api/chat, /api/ingest
│   ├── core/
│   │   ├── config.py              # Environment-based settings and defaults
│   │   └── logging.py             # Application logging configuration
│   ├── rag/
│   │   ├── state.py               # Typed graph state and structured decisions
│   │   ├── vectorstore.py         # OpenAI embeddings and Pinecone access
│   │   └── workflow.py            # LangGraph workflow and answer generation
│   ├── services/
│   │   ├── audit.py               # SQLite query-audit persistence
│   │   └── ingestion.py           # File loading and text chunking
│   └── main.py                    # FastAPI app, static files, and home page
├── data/
│   ├── audit.db                   # SQLite query-audit database
│   └── sample_kb/
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
├── docs/                           # Project brief and FDE background documents
├── static/
│   ├── css/style.css
│   └── js/app.js
├── templates/
│   └── index.html
├── uploads/                        # Uploaded source documents
├── Agentic-RAG-demo/               # Notebook-oriented demonstration
├── Dockerfile
├── ingest_sample_kb.py             # Index all files from data/sample_kb
├── requirements.txt
├── run.py                          # Local development server entry point
└── README.md
```

## Requirements

- Python 3.11 (the Docker image uses Python 3.11)
- An OpenAI API key
- A Pinecone API key and a Pinecone account that can create/use an index
- A Tavily API key for web fallback
- Network access to the configured external services

The application can serve the page and health endpoint without proving that all provider credentials work. A chat request that needs an unconfigured provider will fail when that provider is first used.

## Local setup

Run commands from the directory containing `requirements.txt`.

### 1. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use the Python executable directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure credentials

Create a `.env` file in the project root and set the variables described in [Configuration](#configuration). Do not commit this file.

### 4. Index the sample knowledge base

```bash
python ingest_sample_kb.py
```

This reads the files in `data/sample_kb/`, splits them into chunks, creates embeddings, and writes them to the configured Pinecone index and namespace. This step requires valid OpenAI and Pinecone credentials.

### 5. Start the application

```bash
python run.py
```

The local development server listens on `http://127.0.0.1:8080`.

- Web application: <http://127.0.0.1:8080>
- FastAPI Swagger UI: <http://127.0.0.1:8080/docs>
- Health check: <http://127.0.0.1:8080/api/health>

## Configuration

The settings loader reads environment variables and a `.env` file in the project root. The variables below correspond to the current `app/core/config.py` implementation.

| Variable | Required for | Default | Description |
|---|---|---|---|
| `OPENAI_API_KEY` | Chat and embeddings | Empty | OpenAI credential. Required when a workflow invokes the chat model or vector search/ingestion creates embeddings. |
| `TAVILY_API_KEY` | Web fallback | Empty | Tavily credential, required when a question falls back to web search. |
| `PINECONE_API_KEY` | Private KB retrieval and ingestion | Empty | Pinecone credential. |
| `PINECONE_INDEX_NAME` | Pinecone | `fde-it-support-rag` | Index name. |
| `PINECONE_NAMESPACE` | Pinecone | `company-it-kb` | Namespace used for the company's knowledge base. |
| `OPENAI_MODEL` | Chat model | `gpt-4o-mini` | OpenAI chat model used by the workflow. |
| `EMBEDDING_MODEL` | Embeddings | `text-embedding-3-small` | OpenAI embedding model. The vector-store code has dimension mappings for `text-embedding-3-small` (1536), `text-embedding-3-large` (3072), `text-embedding-ada-002` (1536), and `all-minilm-l6-v2` (384); embeddings are still instantiated using the OpenAI embeddings integration. |
| `TOP_K` | Retrieval | `4` | Number of Pinecone chunks retrieved per private-KB search. |
| `MAX_RETRIES` | Workflow | `1` | Maximum query-rewrite retry after weak web evidence. |
| `ADMIN_API_KEY` | Document ingestion | `change-me` | Shared secret expected in the `X-Admin-Key` header. Set a strong value before running outside a local demo. |
| `APP_NAME` | UI and health response | `Enterprise IT Support Agentic RAG Copilot` | Application display/service name. |
| `APP_ENV` | General setting | `development` | Environment label; currently does not by itself enable production security controls. |
| `AUDIT_DB_PATH` | Audit storage | `<project>/data/audit.db` | SQLite database path. |
| `UPLOAD_DIR` | Ingestion | `<project>/uploads` | Destination for uploaded source files. |
| `SAMPLE_KB_DIR` | Sample ingestion script | `<project>/data/sample_kb` | Folder read by `ingest_sample_kb.py`. |

Example `.env`:

```env
OPENAI_API_KEY=replace_with_your_openai_key
TAVILY_API_KEY=replace_with_your_tavily_key
PINECONE_API_KEY=replace_with_your_pinecone_key

PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb
OPENAI_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small

ADMIN_API_KEY=replace_with_a_long_random_secret
APP_ENV=development
```

### Pinecone index and embedding dimensions

The vector-store code creates the configured Pinecone index if it does not exist. Its dimension must match the configured embedding model. **Important:** if the configured index already exists with a different dimension, the current `ensure_index()` implementation deletes and recreates that index. Do not point this demo at an index containing data you need to preserve when changing embedding models or dimensions. Back up or use a separate index before experimenting.

## Add documents to the knowledge base

### Option A: Index the sample documents

```bash
python ingest_sample_kb.py
```

The script loads files found directly inside `SAMPLE_KB_DIR`, chunks their contents, and writes the chunks to Pinecone.

### Option B: Upload a document in the UI

1. Open the application.
2. Select **Add Company Document**.
3. Enter the configured `ADMIN_API_KEY`.
4. Choose a `.pdf`, `.txt`, `.md`, or `.docx` file.
5. Select **Index Document**.

### Option C: Call the ingestion API

Send a multipart form upload to `POST /api/ingest` with the `X-Admin-Key` header. See [API reference](#api-reference) for an example.

### Chunking behavior

`app/services/ingestion.py` uses a recursive character text splitter with a chunk size of 900 characters, 120 characters of overlap, and start-index metadata. The parser supports:

- PDF using `PyPDFLoader`
- TXT and Markdown using `TextLoader` with UTF-8
- DOCX using `python-docx` paragraphs

The application stores uploaded files in `UPLOAD_DIR` and indexes extracted text in Pinecone. It does not currently provide document deletion, version management, duplicate detection, or a user interface for reviewing indexed content.

## Run with Docker

Build the image from the project root:

```bash
docker build -t enterprise-it-support-copilot .
```

Run it, providing the same credentials as for local setup:

```bash
docker run --rm -p 8080:8080 --env-file .env enterprise-it-support-copilot
```

The container listens on port `8080`. Open <http://127.0.0.1:8080>. The Docker image does not automatically ingest the sample knowledge base; run `ingest_sample_kb.py` in an appropriately configured environment before asking questions that depend on those sample documents.

## Use the application

The main page includes:

- A chat area for employee questions and answers.
- Example questions for VPN, password policy, and current vendor guidance.
- A **Final Source** field showing the selected response source.
- An **Agent Trace** panel displaying workflow decisions after a request finishes.
- An upload modal for indexing company documents.

The browser sends chat requests to `/api/chat`. The response is not streamed; the UI displays the answer after the workflow returns.

## API reference

### `GET /api/health`

Returns an application-level health response:

```json
{
  "status": "ok",
  "service": "Enterprise IT Support Agentic RAG Copilot"
}
```

This endpoint does not test connectivity to OpenAI, Tavily, or Pinecone.

### `POST /api/chat`

Request JSON:

```json
{
  "question": "How do I connect to the company VPN from home?"
}
```

The question must contain between 2 and 3000 characters. Example response shape:

```json
{
  "answer": "Follow the VPN steps in the company handbook...",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval → 4 chunks",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": [
    {
      "title": "company_it_handbook.md",
      "url": "",
      "type": "private_kb"
    }
  ],
  "rewritten_query": "How do I connect to the company VPN from home?"
}
```

Possible final `source_used` values include `private_kb`, `web_search`, `direct`, and `insufficient_evidence`. The exact trace and citation list depend on the workflow path and retrieved results.

### `POST /api/ingest`

Uploads one supported file as `multipart/form-data`. Include the admin key in `X-Admin-Key`.

Example using curl:

```bash
curl -X POST "http://127.0.0.1:8080/api/ingest" \
  -H "X-Admin-Key: replace_with_your_admin_key" \
  -F "file=@company-policy.pdf"
```

Example success response:

```json
{
  "message": "Document indexed",
  "file": "company-policy.pdf",
  "chunks": 8,
  "ids_created": ["..."]
}
```

Unsupported file types return HTTP 400. An incorrect admin key returns HTTP 401. The endpoint currently uses a single shared key; it does not provide individual user authentication or authorization.

## Example scenarios

### Internal policy question

**Ask:** “Can IT support ask me to share my MFA code?”

The sample handbook says employees must never share passwords or MFA codes. If the matching private-KB evidence is retrieved and graded sufficient, the workflow answers from the private knowledge base.

### VPN help

**Ask:** “How do I connect to the company VPN from home?”

The sample handbook describes the approved VPN client, sign-in, MFA, and basic troubleshooting. The expected path is private retrieval followed by a private-KB answer when the evidence is sufficient.

### Current external information

**Ask:** “What is the latest Microsoft Teams outage guidance?”

If the internal documents do not contain sufficient evidence, the workflow can query Tavily, grade the web evidence, and answer with an external-information caution.

### Insufficient evidence

Ask about an issue that is not covered by the sample handbook or useful web results. If the evidence grader continues to mark the evidence weak and the retry limit is reached, the workflow returns a message directing the user to the IT help desk or asking for more details.

### Greeting

**Ask:** “Hello!”

The router can choose a direct response without Pinecone retrieval or web search.

## Privacy and security considerations

This code is a learning/demo implementation and needs additional safeguards before handling real company information:

- **Credentials:** Keep `.env` out of source control, use a secrets manager in deployment, rotate exposed keys, and set a strong `ADMIN_API_KEY`. The default admin key is not safe for deployment.
- **Ingestion access:** `/api/ingest` checks a shared static key. There is no user identity, role-based access control, key rotation mechanism, or rate limiting.
- **Chat access:** `/api/chat` has no authentication or per-user authorization in the current implementation.
- **Audit data:** Each successful chat request writes the question, source, timestamp, and trace to SQLite. Questions may contain sensitive information; define access and retention policies before collecting real queries.
- **Uploaded files:** Ingested source files are saved in `UPLOAD_DIR`. Protect that directory and define appropriate retention and cleanup procedures.
- **External providers:** Questions, retrieved context, and document content may be sent to external model, embedding, vector-database, or web-search services as part of the workflow. Review provider terms, data-processing settings, and company policy before use.
- **Evidence quality:** Model-based grading and generated citations are not guarantees of correctness. Verify answers against authoritative policies and source documents.
- **Pinecone index changes:** As noted above, a dimension mismatch currently triggers index deletion and recreation. Use a disposable index during development and never assume existing vectors will be preserved.
- **Transport and deployment:** Use HTTPS, restrict network access, configure secure deployment settings, and avoid exposing internal knowledge bases or admin endpoints publicly.

## Current limitations

- The sample KB is small and fictional; retrieval quality depends on the documents you index.
- The workflow uses model-based routing and evidence grading, which can make mistakes.
- Web fallback depends on Tavily availability and the quality/freshness of search results.
- The health endpoint confirms only that the FastAPI route responds, not that integrations are healthy.
- There is no conversation history, user identity, role-based access control, streaming response, document-management UI, document deletion, or feedback loop.
- The upload route does not implement production-grade file-size limits, malware scanning, or content validation.
- The audit database is a basic local SQLite log without a built-in retention or export workflow.
- The current workflow trace is intended for demonstration and troubleshooting, not compliance certification.
- There is no test suite included in the repository structure shown here; validate changes and integration behavior in your own environment.

## Ideas for extending the project

- Add SSO and role-based permissions for employees, IT staff, and administrators.
- Add file-size limits, malware scanning, document lifecycle management, and safe deletion.
- Track document owner, revision, effective date, and access scope in metadata.
- Add evaluation datasets for retrieval relevance, answer grounding, and routing decisions.
- Add human feedback and escalation to an IT ticketing system.
- Add monitoring for provider failures, latency, cost, and retrieval quality.
- Add retention controls and redaction for audit data.
- Add an integration health endpoint that checks dependencies without exposing secrets.
- Add deployment-specific configuration, HTTPS, rate limiting, and operational documentation.

---

This project is intended as a practical demonstration of an end-to-end Agentic RAG support workflow—from customer problem framing and knowledge ingestion to API, UI, and visible agent decisions.
