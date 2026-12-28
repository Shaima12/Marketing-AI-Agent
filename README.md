# Marketing Intelligence Platform

Marketing Intelligence Platform is a Next.js and Python application for evidence-backed marketing investigations. It combines Supabase authentication, a brand profile, user-approved PostgreSQL connections, a marketing handbook indexed in Pinecone, and a stateful LangGraph agent.

The system plans an investigation, retrieves general marketing guidance, runs read-only SQL against selected business tables, collects evidence, verifies a structured report, and saves agent progress and results in conversation history.

## Table of Contents

- [Value Proposition](#value-proposition)
- [Main Features](#main-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [API Routes](#api-routes)
- [Agent and Data Flow](#agent-and-data-flow)
- [Evaluation](#evaluation)
- [Screenshots](#screenshots)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)

## Value Proposition

The platform is designed to keep analytical completion separate from text generation:

- **Brand context:** onboarding stores positioning, audience, voice, market, marketing goals, constraints, and measurement preferences.
- **Controlled business data:** each user can configure a PostgreSQL connection and select specific tables and columns for agent access.
- **Evidence-backed analysis:** quantitative findings come from SQL results rather than model-generated numbers.
- **Managed orchestration:** a LangGraph workflow controls planning, execution, replanning, reporting, verification, salvage, and abort behavior.
- **Inspectability:** the UI shows plan steps, execution status, findings, evidence references, limitations, and saved conversation state.

## Main Features

- Supabase sign-up, sign-in, profile, and brand workspaces.
- Multi-step brand onboarding.
- Brand profile and uploaded-document management.
- Channel selection and connection recording.
- PostgreSQL schema discovery and selected-table onboarding.
- Automatic creation of a limited PostgreSQL read role for the agent.
- Streaming agent chat with saved conversation and message history.
- LangGraph plan-and-execute workflow with replanning and execution budgets.
- Marketing handbook retrieval using Jina embeddings, Pinecone search, Reciprocal Rank Fusion, and Jina reranking.
- Read-only SQL execution with a 200-row result cap and 10-second statement timeout.
- Structured report verification and optional partial-report salvage.
- Terminal tracing and optional Langfuse callbacks.
- Gemini-based report evaluation over 10 reference questions.

## Architecture

```mermaid
flowchart TD
    User[User] --> Web[Next.js web application]
    Web --> Auth[Supabase authentication]
    Web --> Brand[Brand, profile and onboarding data]
    Web --> ChatAPI[Authenticated chat API]

    ChatAPI --> Child[Python chat_stream process]
    Child --> Graph[LangGraph agent]

    Graph --> Guide[Marketing handbook retrieval]
    Guide --> Groq[Groq query rewrites]
    Guide --> Jina[Jina embeddings and reranker]
    Guide --> Pinecone[Pinecone handbook index]

    Graph --> Plan[Create and validate plan]
    Plan --> Select[Select next step]
    Select --> Execute[Execute registered tools]

    Execute --> SQL[Guarded read-only SQL tool]
    SQL --> SupabaseData[Supabase connection metadata]
    SQL --> ExternalDB[Approved PostgreSQL tables]

    Execute --> Knowledge[Handbook knowledge tool]
    Execute --> Evidence[Evidence and agent state]
    Evidence --> Route{Continue, replan, report or abort}

    Route -->|Continue| Select
    Route -->|Replan| Plan
    Route -->|Report| Verify[Report verification]
    Verify -->|Accepted| Result[Structured report]
    Verify -->|Correction| Plan
    Verify -->|Unrecoverable| Salvage[Partial report or abort]

    Result --> ChatAPI
    Salvage --> ChatAPI
    ChatAPI --> Messages[Saved conversation and messages]
    Messages --> Web
```

### Agent workflow

The implementation defines these LangGraph nodes:

| Node | Responsibility |
|---|---|
| `guide` | Retrieves relevant marketing handbook sections |
| `plan` | Creates a structured investigation plan |
| `select_step` | Chooses the next executable step or routing outcome |
| `execute` | Runs investigation tools and stores evidence |
| `replan` | Revises the plan after insufficient or failed work |
| `decide` | Calls the report-only `submit_report` tool |
| `verify` | Checks report structure, evidence support, and citation rules |
| `salvage` | Produces a partial report when the full report cannot be accepted |
| `abort` | Ends unsuccessful execution with a reason |

## Technology Stack

| Area | Technology |
|---|---|
| Web framework | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Authentication and application database | Supabase |
| External business database | PostgreSQL |
| Agent framework | Python, LangGraph, LangChain tools |
| Primary model integration | Google Generative AI through `langchain-google-genai` |
| Handbook retrieval | Jina Embeddings v5, Jina reranker, Pinecone |
| Query rewriting | Groq OpenAI-compatible API |
| Validation | Pydantic and Pydantic Settings |
| Credential protection | AES-GCM credential encryption with a configured 32-byte key |
| Tracing | Langfuse-compatible callbacks when configured |
| Evaluation | Gemini LLM judge |

## Repository Structure

```text
.
├── src/
│   ├── app/
│   │   ├── api/assistant/chat/        # Streaming agent API
│   │   ├── api/data-connections/     # PostgreSQL discovery and role setup
│   │   ├── dashboard/                # Overview, brand and assistant pages
│   │   ├── onboarding/               # Brand onboarding flow
│   │   └── sign-in|sign-up/          # Authentication pages
│   ├── components/                   # React UI components
│   └── lib/                          # Supabase, PostgreSQL, crypto and MCP helpers
├── agent/
│   ├── graph/                        # LangGraph nodes, state and routing
│   ├── llm/                          # Model and system prompt configuration
│   ├── retrieval/                    # Handbook retrieval and retrieval tests
│   ├── tools/                        # Schema, SQL, knowledge and report tools
│   ├── data/                         # Brand profile and connection access
│   ├── security/                     # SQL and context controls
│   ├── verification/                 # Report verification and repair
│   ├── observability/                # Debug and Langfuse tracing
│   ├── scripts/                      # CLI, streaming and diagnostics
│   ├── schemas/                      # Plan and report models
│   ├── tests/                        # Agent and integration tests
│   └── evals/                        # Agent run artifacts
├── marketing_agent_eval_harness/
│   ├── questions.json
│   ├── gold_answers.json
│   ├── judge_question.py
│   ├── aggregate_results.py
│   └── judge_results/
├── package.json
└── agent/requirements.txt
```

## Installation and Setup

### Prerequisites

- Node.js 20 or later
- npm
- Python 3.10 or later
- A Supabase project
- A PostgreSQL database for business-data analysis
- API access for Google Generative AI, Pinecone, Jina, and Groq
- Gemini API access for rerunning the report judge

### 1. Install the web application

```bash
npm install
```

### 2. Configure environment variables

Create `/.env.local` for Next.js and `/agent/.env` for the Python process. The Python settings module loads `agent/.env` explicitly.

Generate a base64-encoded 32-byte AES key:

```bash
python -c "import os,base64; print(base64.b64encode(os.urandom(32)).decode())"
```

### 3. Install Python dependencies

The checked-in `agent/requirements.txt` is a frozen environment export and may not contain every framework package imported by this source. Start with it and install missing framework/provider packages explicitly as needed:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r agent/requirements.txt
python -m pip install langgraph langchain-core langchain-google-genai langfuse supabase pg8000 cryptography
```

On Windows PowerShell, activate the virtual environment with `.venv\Scripts\Activate.ps1`.

## Environment Variables

| Variable | Required | Used by | Purpose |
|---|---:|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Next.js and Python | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Yes | Next.js browser/server clients | Public Supabase client key |
| `SUPABASE_SECRET_KEY` | Yes | Next.js admin client | Server-side Supabase secret key |
| `SECRET_SUPABASE_KEY` | Yes | Python agent | Supabase service key |
| `CREDENTIALS_KEY` | Yes | Next.js and Python | Base64 32-byte AES key used for database credentials |
| `MODEL` | Yes | Python agent | Google Generative AI model name |
| `GOOGLE_API_KEY` | Yes | Python agent | Google Generative AI authentication |
| `JINA_API_KEY` | Yes | Retrieval | Jina embedding and reranking authentication |
| `GROQ_API_KEY` | Yes | Retrieval | Query-rewrite API authentication |
| `PINECONE_API_KEY` | Yes | Retrieval | Pinecone authentication |
| `AGENT_PYTHON_EXECUTABLE` | No | Next.js chat API | Python executable override; defaults to `python` |
| `LANGFUSE_PUBLIC_KEY` | No | Agent tracing | Langfuse public key |
| `LANGFUSE_SECRET_KEY` | No | Agent tracing | Langfuse secret key |
| `LANGFUSE_BASE_URL` | No | Agent tracing | Langfuse host override |
| `GEMINI_API_KEY` or `GOOGLE_API_KEY` | Evaluation only | Judge harness | Gemini judge authentication |

Example `.env.local`:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
SUPABASE_SECRET_KEY=your_server_secret_key
CREDENTIALS_KEY=base64_encoded_32_byte_key
AGENT_PYTHON_EXECUTABLE=python
```

Example `agent/.env`:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
SECRET_SUPABASE_KEY=your_server_secret_key
CREDENTIALS_KEY=base64_encoded_32_byte_key
MODEL=your_google_model_name
GOOGLE_API_KEY=your_google_api_key
JINA_API_KEY=your_jina_api_key
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key

# Optional
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_BASE_URL=
```

Never commit real credentials or rotate a key after onboarding if existing encrypted values need to remain readable.

## Running the Project

### Web application

```bash
npm run dev
```

Open `http://localhost:3000`.

### Production build

```bash
npm run build
npm run start
```

### CLI agent

Run a question for an existing brand:

```bash
python agent/scripts/ask.py <brand-id> "<marketing question>"
```

Additional diagnostics include:

```bash
python agent/scripts/check_data.py
python agent/scripts/check_glossary.py
python agent/scripts/ping_platform.py
python agent/scripts/latency_test.py
```

## API Routes

| Method | Route | Authentication | Purpose |
|---|---|---|---|
| `GET` | `/api/assistant/chat?conversationId=<id>` | Supabase user | Load messages for an owned conversation |
| `POST` | `/api/assistant/chat` | Supabase user | Start or continue a chat; streams NDJSON agent events |
| `POST` | `/api/data-connections` | Supabase user | Test and discover public PostgreSQL tables and save connection metadata |
| `POST` | `/api/data-connections/finalize` | Supabase user | Validate table/column selection and create the read-only agent role |
| `POST` | `/api/mcp/test` | None in route code | Test an external PostgreSQL connection and return schema discovery |

The chat POST body is:

```json
{
  "message": "Which products should I push next?",
  "conversationId": "optional-existing-conversation-id"
}
```

The route returns an NDJSON stream with events including `started`, `plan`, `working`, `step`, `result`, `done`, and `error`.

## Agent and Data Flow

### Supabase application schema

The application references these Supabase tables:

| Table | Stored data |
|---|---|
| `profiles` | User profile and onboarding progress |
| `brands` | Brand profile and strategy fields |
| `documents` | Knowledge-file metadata |
| `brand-documents` | Brand/document associations |
| `channel_connections` | Channel selections or connection metadata |
| `data_connections` | PostgreSQL connection metadata and discovery state |
| `data_connection_secrets` | Encrypted admin and agent credentials |
| `data_connection_tables` | Approved tables for the agent |
| `data_connection_columns` | Approved columns and descriptions |
| `conversations` | Chat conversations |
| `messages` | User messages and serialized agent-run state |

No migration directory or complete Supabase SQL schema is included in the repository. The deployed Supabase project must provide the tables and authorization policies above.

### Business database behavior

Database discovery is limited to `public` base tables and views. Users select tables and columns during onboarding.

The finalize route creates or resets a PostgreSQL role named from the brand ID, grants only selected columns, sets a 10-second statement timeout, disables connection creation, and enables default read-only transactions. Runtime SQL is additionally guarded to allow only a single `SELECT` or `WITH` statement and to reject semicolon chains and forbidden PostgreSQL system or mutation operations.

Runtime SQL is wrapped in a read-only transaction, limited to 200 rows, and audit entries are written to `audit.log`.

### Handbook retrieval

The implementation uses the Pinecone index `marketing-kb-jina`, namespace `handbook-md-jina-v5-small`, Jina embeddings with 1,024 dimensions, and Jina reranking. Retrieval rewrites the question through Groq, fuses rankings across sections with Reciprocal Rank Fusion, reranks candidates, and fetches complete section text.

## Evaluation

### Report judge

The repository includes a Gemini report judge for 10 reference questions. It reads:

- `marketing_agent_eval_harness/questions.json`
- `marketing_agent_eval_harness/gold_answers.json`
- Captured agent reports and SQL evidence

Run the judge:

```bash
cd marketing_agent_eval_harness
pip install -U google-genai
export GEMINI_API_KEY="your_key"
python judge_question.py all
python aggregate_results.py
```

On Windows PowerShell, set the key with `$env:GEMINI_API_KEY="your_key"`.

The scoring distinguishes:

- **Check pass rate:** passed checklist checks divided by 47 total checks.
- **Analysis coverage:** applicable conclusions, rules, reasons, caveats, and methods covered by reports.

### Checked-in judge results

The repository's checked-in aggregate report contains:

| Metric | Result |
|---|---:|
| Questions evaluated | 10 |
| Check pass rate | 93.62% (44/47) |
| Analysis coverage | 92.0% (46/50) |
| Judge failures | 0 |

The judge used `gemini-flash-latest` according to `report_judge_eval.json`. These are LLM-judge estimates over a 10-question sample, not human-validated measures or a guarantee of production accuracy.

The repository also contains agent-run artifacts and failed historical runs. Historical artifacts should not be treated as additional passing test coverage.

## Screenshots

No screenshots or demo images are currently checked into the repository. The verified UI areas are the public landing page, authentication pages, onboarding flow, dashboard, brand workspace, and assistant chat.

## Limitations

- A complete Supabase migration and seed file is not included.
- Brand-document vector RAG is not implemented; uploaded documents are stored as application knowledge metadata rather than retrieved by the agent.
- Channel integrations are represented in onboarding and connection tables; no generic social-platform analysis implementation is present.
- External web research is not implemented.
- MCP test code exists, but the agent's registered investigation tools are `get_schema`, `run_sql`, `retrieve_knowledge`, and `submit_report`.
- The report judge has no human-label validation.
- The 10-question evaluation sample is limited.
- The runtime `run_sql` implementation verifies read-only behavior through database transactions and role grants. It does not verify exact tenant isolation until Supabase RLS policies and database grants are reviewed in the deployed project.
- `agent/requirements.txt` is a broad environment export and may require explicit framework/provider package installation for a clean environment.
- No deployment configuration or infrastructure-as-code is included.

## Future Improvements

- Add reproducible Supabase migrations, seed data, and RLS policy tests.
- Add deterministic end-to-end tests and CI commands.
- Add brand-document chunking and vector retrieval.
- Add social-channel and marketplace integrations.
- Add external research tools with source verification.
- Improve cross-environment dependency manifests.
- Add deployment manifests for the web application and agent process.
- Expand evaluation beyond the 10-question judge dataset.
