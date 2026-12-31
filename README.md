<div align='center'>

<img src="docs/Logo.jpeg" width="150" alt="MasterMind-AI Logo">

</div>

# ♟️ MASTERmind AI

### An Agentic AI-Powered Grievance Redressal Ecosystem

**Every Complaint Has a Strategy. Every Voice Deserves a Resolution.**

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-1C3C3C)](https://www.langchain.com/langgraph)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

**MASTERmind AI** is an intelligent, multi-agent grievance redressal ecosystem designed to transform traditional complaint-management systems into a proactive, transparent, and AI-assisted resolution platform.

It combines Agentic AI, Retrieval-Augmented Generation (RAG), intelligent workflow orchestration, machine learning, predictive SLA analytics, and structured human oversight to improve how public grievances are received, understood, classified, prioritised, investigated, and resolved.

Instead of functioning as a traditional submit-and-wait complaint portal, MASTERmind AI coordinates specialised AI agents and deterministic backend services to support the complete grievance lifecycle.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Core Capabilities](#-core-capabilities)
- [Agentic AI Architecture](#-agentic-ai-architecture)
- [Grievance Processing Workflow](#-grievance-processing-workflow)
- [Intelligence and Machine Learning](#-intelligence-and-machine-learning)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Security and Responsible AI](#-security-and-responsible-ai)
- [User Roles](#-user-roles)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Database Setup](#-database-setup)
- [Running the Application](#-running-the-application)
- [Docker Deployment](#-docker-deployment)
- [API and Health Monitoring](#-api-and-health-monitoring)
- [Testing and Quality Assurance](#-testing-and-quality-assurance)
- [Hackathon Demonstration](#-hackathon-demonstration)
- [Production Deployment Architecture](#-production-deployment-architecture)
- [Responsible AI Principles](#-responsible-ai-principles)
- [Project Roadmap](#-project-roadmap)
- [Contributing](#-contributing)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 🌐 Overview

Public grievance redressal is an essential component of effective governance. Citizens need a reliable mechanism to report problems, receive acknowledgement, track progress, and obtain timely resolutions.

However, conventional grievance platforms frequently depend on manual processing, fragmented departmental workflows, and reactive escalation mechanisms.

MASTERmind AI introduces an intelligent coordination layer that assists the grievance lifecycle through:

- Multilingual complaint intake.
- AI-assisted complaint understanding and normalisation.
- Structured information extraction.
- Policy-aware categorisation.
- Department recommendation and assignment.
- Duplicate complaint detection.
- Incident clustering.
- Historical precedent retrieval.
- Predictive SLA risk assessment.
- Proactive escalation support.
- Human review for sensitive cases.
- Transparent status tracking.
- Immutable audit records.

The platform is designed around a fundamental principle:

**AI should improve the speed and quality of grievance handling without replacing accountability, policy enforcement, or authorised human decision-making.**

---

## 🎯 Problem Statement

Traditional grievance management systems face several operational challenges:

| Challenge | Impact |
|---|---|
| Manual complaint classification | Slower processing and inconsistent categorisation |
| Language barriers | Citizens may struggle to communicate grievances effectively |
| Duplicate complaints | Repeated reports create fragmented departmental work |
| Delayed escalation | Critical cases may remain unattended |
| Lack of predictive monitoring | SLA violations are often identified too late |
| Fragmented information | Officers lack access to relevant historical precedents |
| Sensitive grievances | Improper handling can expose citizen identities |
| Limited transparency | Citizens have difficulty understanding complaint progress |
| Manual coordination | Departments may experience unnecessary administrative overhead |

These challenges demonstrate the need for a more intelligent, coordinated, and accountable grievance redressal ecosystem.

---

## 💡 Our Solution

MASTERmind AI transforms grievance management from a conventional complaint-registration workflow into an AI-assisted, multi-stage redressal ecosystem.

The platform combines specialised AI agents with deterministic business rules, structured databases, predictive analytics, and human-in-the-loop controls.

### How MASTERmind AI helps

1. **Understand:** Processes citizen complaints and identifies the underlying issue.
2. **Normalise:** Converts multilingual and code-mixed complaint descriptions into structured information.
3. **Classify:** Recommends relevant grievance categories using AI and authoritative master data.
4. **Validate:** Applies deterministic policy and category validation.
5. **Connect:** Identifies similar complaints and groups related reports into incidents.
6. **Research:** Retrieves relevant historical grievance precedents using local RAG.
7. **Predict:** Estimates potential SLA breach risks.
8. **Escalate:** Supports proactive escalation based on configured deadlines and risk conditions.
9. **Review:** Routes sensitive cases through authorised human review.
10. **Track:** Maintains complaint status, notifications, and auditable records.

---

## 🚀 Core Capabilities

### 1. Multilingual Intelligent Grievance Intake

Citizens can submit grievances through the complaint intake experience.

The system supports English, Hindi, and Marathi localisation and multilingual processing workflows.

Capabilities include:

- Complaint text processing.
- Language identification.
- Normalised complaint generation.
- Structured information extraction.
- Location and urgency extraction.
- Clarification workflows.
- Citizen confirmation before final grievance registration.

### 2. AI-Assisted Complaint Normalisation

The system processes citizen-written descriptions and generates a more structured representation of the reported problem.

For example:

**Original complaint:**

> Sir, hamare area Station Road mein last five days se streetlight band hai, please jaldi repair karwaiye.

**Expected structured understanding:**

- Issue: Streetlight not functioning.
- Location: Station Road.
- Duration: Five days.
- Requested action: Repair the streetlight.
- Language context: Hindi, Latin script, code-mixed text.

The original complaint remains available as source context. AI-generated interpretations should be treated as suggestions and validated before consequential actions.

### 3. Intelligent Categorisation and Department Assignment

MASTERmind uses structured category and department master data to support grievance classification.

The platform includes:

- Category master records.
- Department master records.
- Category-policy validation.
- Classification confidence handling.
- Department recommendation.
- Backend-controlled validation.

AI suggestions do not independently override authoritative backend policy.

### 4. Duplicate Detection and Incident Clustering

Similar grievances can be identified using multiple signals and grouped into shared incidents.

This helps departments understand whether several citizens are reporting the same underlying problem.

The system is designed to preserve:

- Individual grievance identities.
- Separate citizen tracking references.
- Independent status histories.
- Individual notifications.
- Shared incident associations.

This approach avoids treating duplicate detection as automatic complaint deletion or closure.

### 5. Retrieval-Augmented Generation (RAG)

MASTERmind incorporates a local precedent-retrieval pipeline.

It uses:

- Historical grievance records.
- Local TF-IDF vectorisation.
- Truncated SVD.
- ChromaDB persistent vector storage.
- Relevant precedent retrieval.

Retrieved historical grievances can provide useful context for officers and AI-assisted recommendations.

The RAG pipeline is advisory and does not replace authoritative policies or backend validation.

### 6. Predictive SLA Risk Assessment

The platform includes a Scikit-learn-based SLA breach prediction component.

It uses the trained model artifact:

`data/models/sla_breach_model_v1.joblib`

Capabilities include:

- SLA risk scoring.
- Risk-related contributing signals.
- Deterministic fallback when the optional model artifact is unavailable.
- Proactive monitoring support.
- Escalation-window evaluation.

### 7. Proactive SLA Monitoring and Escalation

A periodic SLA scheduler evaluates grievances and supports proactive escalation.

The implementation includes:

- Periodic SLA sweeps.
- Database-backed scheduler coordination.
- Scheduler leases and fencing.
- Configurable warning and escalation windows.
- Idempotent escalation processing.
- Supervisor acknowledgement workflows.

### 8. Sensitive Grievance Protection

Sensitive grievances receive additional protection.

The system supports:

- Identity-hiding controls.
- Restricted external AI tracing for sensitive cases.
- Masked identity information in general queues.
- Human-review routing.
- Role-based authorisation.
- Restrictions on autonomous sensitive-case resolution and closure.

### 9. Human-in-the-Loop Review

Sensitive and policy-triggered cases can be directed to authorised human reviewers.

Human reviewers can inspect the case and record an authorised decision.

AI recommendations do not replace the authority of designated reviewers.

### 10. Voice-Based Grievance Intake

The backend provides a voice intake endpoint:

`POST /api/intake/voice`

The documented workflow supports browser microphone uploads and Gemini-based audio/transcription processing, with safe transcript fallback or override paths where configured.

### 11. Notifications and Tracking

The platform maintains grievance-related notifications and tracking information.

The current demonstration notification sink uses database-backed simulated notifications.

**Important:** Simulated notifications are not equivalent to live SMS or email delivery. External delivery requires additional provider configuration and integration.

### 12. Auditability and Observability

MASTERmind maintains structured audit events and supports privacy-conscious workflow observability.

LangSmith integration can provide workflow traces for eligible, non-sensitive cases.

Sensitive cases are excluded from external tracing according to the configured privacy controls.

---

## 🧠 Agentic AI Architecture

MASTERmind AI uses LangGraph for workflow orchestration and specialised agent coordination.

The intake workflow is designed as a five-agent pre-confirmation process.

The agentic architecture separates AI-assisted reasoning from deterministic backend operations.

### Agentic workflow responsibilities

| Stage | Responsibility |
|---|---|
| Complaint understanding | Interpret the citizen's grievance |
| Language and normalisation | Identify language context and prepare structured text |
| Information extraction | Extract relevant complaint fields |
| Classification assistance | Suggest grievance category and department |
| Validation and confirmation | Support policy-aware validation and citizen confirmation |

The exact execution path and agent responsibilities are governed by the implemented LangGraph workflow.

### Why LangGraph?

LangGraph supports:

- Stateful workflow execution.
- Multi-step agent orchestration.
- Conditional transitions.
- Persistent checkpoints.
- Workflow recovery.
- Controlled execution.
- Integration with human review.

### Persistent workflow state

MASTERmind uses PostgreSQL-backed LangGraph checkpointing.

Checkpoint encryption is supported through a configured AES-256 encryption key.

This helps preserve workflow state while adding protection to persisted checkpoint data.

---

## 🔄 Grievance Processing Workflow

```mermaid
flowchart TD
    A["Citizen submits grievance"] --> B["Multilingual Intake"]
    B --> C["AI Complaint Understanding"]
    C --> D["Normalisation and Information Extraction"]
    D --> E["Category and Department Recommendation"]
    E --> F["Deterministic Policy Validation"]
    F --> G{"Citizen Confirmation"}
    G -->|Needs clarification| H["Clarification Workflow"]
    H --> C
    G -->|Confirmed| I["Register Grievance"]
    I --> J["Duplicate Detection"]
    J --> K["Incident Clustering"]
    K --> L["Historical Precedent Retrieval"]
    L --> M["SLA Risk Assessment"]
    M --> N{"Sensitive or Review Required?"}
    N -->|Yes| O["Authorised Human Review"]
    N -->|No| P["Department Processing"]
    O --> P
    P --> Q["SLA Monitoring and Escalation"]
    Q --> R["Status Tracking and Audit Logging"]
    R --> S["Grievance Resolution"]
```

### Workflow design principles

- Citizen confirmation before final registration.
- Deterministic validation for consequential operations.
- Persistent workflow state.
- Separate grievance and incident identities.
- Human oversight for sensitive cases.
- Auditable status transitions.
- Predictive monitoring rather than only reactive escalation.

---

## 🤖 Intelligence and Machine Learning

MASTERmind combines generative AI, retrieval-based intelligence, and traditional machine learning.

| Component | Technology | Purpose |
|---|---|---|
| Generative AI | Google Gemini API | Language understanding and AI-assisted processing |
| Agent orchestration | LangGraph | Stateful multi-agent workflow |
| AI framework | LangChain Core | AI application components |
| Observability | LangSmith | Workflow tracing and monitoring |
| Vector database | ChromaDB | Persistent vector storage |
| Text representation | TF-IDF | Local text vectorisation |
| Dimensionality reduction | Truncated SVD | Reduced-dimensional text representations |
| Machine learning | Scikit-learn | SLA risk prediction |
| Model persistence | Joblib | Saved ML pipeline and model artifacts |

### Local RAG architecture

```text
Historical Grievance Dataset
          |
          v
     Text Processing
          |
          v
       TF-IDF
          |
          v
   Truncated SVD
          |
          v
   ChromaDB Storage
          |
          v
   Relevant Precedent
          |
          v
 AI-Assisted Recommendation
```

The local embedding pipeline avoids requiring a separate hosted embedding API for this documented RAG implementation.

---

## 🏗️ System Architecture

MASTERmind follows a modular, layered architecture.

```mermaid
flowchart TB
    subgraph Experience["Experience Layer"]
        Citizen["Citizen Portal"]
        Officer["Officer Interface"]
        Supervisor["Supervisor Console"]
        Reviewer["Human Review Interface"]
    end

    subgraph Backend["Backend and Workflow Layer"]
        API["FastAPI Application"]
        Auth["Authentication and RBAC"]
        Workflow["LangGraph Workflow"]
        Policy["Policy Validation"]
        Scheduler["SLA Scheduler"]
    end

    subgraph Intelligence["Intelligence Layer"]
        Gemini["Google Gemini"]
        RAG["RAG Pipeline"]
        ML["SLA Prediction Model"]
        Duplicate["Duplicate Detection"]
    end

    subgraph Data["Data and Storage Layer"]
        PostgreSQL["Supabase PostgreSQL"]
        Chroma["ChromaDB"]
        Checkpoints["Encrypted Workflow Checkpoints"]
        Audit["Audit Events"]
    end

    Citizen --> API
    Officer --> API
    Supervisor --> API
    Reviewer --> API

    API --> Auth
    API --> Workflow
    Workflow --> Gemini
    Workflow --> Policy
    Workflow --> RAG
    Workflow --> Duplicate

    RAG --> Chroma
    Workflow --> Checkpoints
    ML --> PostgreSQL
    Scheduler --> PostgreSQL
    Policy --> PostgreSQL
    API --> PostgreSQL
    API --> Audit
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | User interface |
| TypeScript 5.7 | Type-safe application development |
| Vite | Development server and build tooling |
| Tailwind CSS 4 | Styling |
| React Router DOM 7 | Client-side routing |
| Lucide React | Interface icons |
| Vitest | Frontend testing |
| React Testing Library | Component testing |

### Backend

| Technology | Purpose |
|---|---|
| Python 3.13 | Backend runtime |
| FastAPI | REST API framework |
| Uvicorn | ASGI server |
| Pydantic 2 | Data validation |
| Pydantic Settings | Application configuration |
| HTTPX | HTTP client |
| Python Multipart | Multipart and file upload handling |

### AI and Agent Orchestration

| Technology | Purpose |
|---|---|
| LangGraph | Agentic workflow orchestration |
| LangChain Core | AI application framework |
| Google Gemini API | Generative AI and language processing |
| LangSmith | AI workflow observability |

### Database and Storage

| Technology | Purpose |
|---|---|
| Supabase PostgreSQL | Primary relational database |
| SQLAlchemy 2 | ORM |
| Alembic | Database migrations |
| Psycopg 3 | PostgreSQL driver |
| Psycopg Pool | PostgreSQL connection pooling |
| ChromaDB | Vector database |
| Joblib | Model artifact persistence |

### Machine Learning

- Scikit-learn
- TF-IDF vectorisation
- Truncated SVD
- Predictive SLA modelling
- Deterministic fallback logic
- SciPy

### Security and Reliability

- Role-Based Access Control (RBAC)
- AES-256 checkpoint encryption
- JWT-based authentication
- Password hashing support
- Database-backed rate limiting
- Request ID middleware
- CORS restrictions
- Policy validation
- Immutable audit-event records
- Sensitive-case tracing restrictions
- Database-backed scheduler leases

### DevOps and Deployment

- Docker
- Docker Compose
- Nginx
- Supabase
- Vercel
- Render deployment configuration
- Git and GitHub

---

## 🔐 Security and Responsible AI

Security is integrated into the application architecture rather than treated as an optional feature.

### Authentication and Authorisation

- Citizen and staff authentication flows.
- Role-based access control.
- Separate officer, supervisor, and human-reviewer access.
- Production authentication configuration.
- Restricted production token issuance.

### Data Protection

- AES-256 encrypted LangGraph checkpoints.
- Environment-based secret management.
- Sensitive-case identity masking.
- Privacy-conscious external AI tracing.
- Restricted access to sensitive grievance information.

### API Protection

- Rate-limiting middleware.
- Database-backed distributed rate limiting.
- Configurable sensitive-endpoint fail-closed behaviour.
- Request correlation through `X-Request-ID`.
- CORS origin restrictions.
- Backend-side validation.

### Audit and Accountability

The platform maintains structured audit events to support traceability of important operations and state changes.

### Responsible AI Controls

- AI recommendations are not authoritative policy decisions.
- Sensitive cases require human oversight.
- Citizen confirmation is part of the intake workflow.
- Backend policy validation governs consequential actions.
- External tracing is disabled for protected cases.
- Deterministic fallbacks support graceful degradation.

---

## 👥 User Roles

The application documents a five-role RBAC model.

| Role | General responsibility |
|---|---|
| Citizen | Submit grievances and track their progress |
| Officer | Process assigned grievances |
| Supervisor | Monitor department workloads and escalation |
| Human Reviewer | Review sensitive and policy-triggered cases |
| Administrator | Manage authorised administrative operations |

Actual permissions are enforced by backend authorisation and policy checks, not merely by frontend visibility.

---

## 📁 Project Structure

The repository is organised into frontend, backend, data, documentation, scripts, and test components.

```text
MASTERmind-AI/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── ...
│   ├── alembic/
│   ├── alembic.ini
│   ├── requirements.txt
│   ├── Dockerfile
│   └── docker-entrypoint.sh
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.ts
│   ├── nginx.conf
│   ├── Dockerfile
│   └── vercel.json
│
├── data/
│   ├── raw/
│   ├── chroma/
│   └── models/
│       └── sla_breach_model_v1.joblib
│
├── docs/
│   └── DEMO_AND_DEPLOYMENT.md
│
├── scripts/
│   ├── demo_seed.py
│   ├── migrate_to_postgres.py
│   ├── index_historical_grievances.py
│   └── train_sla_model.py
│
├── tests/
│
├── .env.example
├── .dockerignore
├── docker-compose.yml
└── README.md
```

*This is a high-level representation; individual modules and additional files are omitted for readability.*

---

## ⚙️ Getting Started

### Prerequisites

Install the following tools before setting up the application:

| Requirement | Recommended version |
|---|---|
| Python | 3.13 |
| Node.js | 22 or compatible supported version |
| npm | Compatible with installed Node.js |
| PostgreSQL | Supabase PostgreSQL or local PostgreSQL |
| Git | Latest stable version |
| Docker | Optional, for container deployment |

You will also need:

- A Supabase PostgreSQL database.
- A Google Gemini API key for configured AI functionality.
- Optional LangSmith credentials for workflow tracing.

### 1. Clone the Repository

```bash
git clone https://github.com/AnushkaBansode/mastermind-ai.git

cd mastermind-ai
```

### 2. Create a Python Virtual Environment

**macOS / Linux**

```bash
python3.13 -m venv .venv

source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3.13 -m venv .venv

.venv\Scripts\Activate.ps1
```

### 3. Install Backend Dependencies

```bash
pip install -r backend/requirements.txt
```

### 4. Install Frontend Dependencies

```bash
npm --prefix frontend install
```

### 5. Configure Environment Variables

Create a local environment file:

**macOS / Linux**

```bash
cp .env.example .env
```

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

Configure the required credentials and database connection.

---

## 🔑 Environment Configuration

MASTERmind uses environment-based configuration to separate application settings from source code.

### Core configuration

```env
# Application
APP_ENV=development

# Google Gemini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
GEMINI_TIMEOUT_SECONDS=15.0

# Database
DATABASE_URL=
MIGRATION_DATABASE_URL=
DB_CONNECTION_MODE=session

# Authentication
AUTH_SECRET_KEY=
CHECKPOINT_ENCRYPTION_KEY=

# Staff authentication
OFFICER_LOGIN_PASSWORD=
SUPERVISOR_LOGIN_PASSWORD=
HUMAN_REVIEWER_LOGIN_PASSWORD=

# Frontend CORS
CORS_ORIGINS=http://localhost:5173

# Vector database
CHROMA_PERSIST_DIRECTORY=./data/chroma

# Machine learning
SLA_MODEL_PATH=./data/models/sla_breach_model_v1.joblib

# Observability
LANGCHAIN_TRACING_V2=false
LANGCHAIN_API_KEY=
LANGCHAIN_PROJECT=mastermind-ai

# Frontend API
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_DEMO_PREVIEW_MODE=false
```

The repository's `.env.example` contains the full configuration reference, including database pool settings, authentication rate limits, scheduler configuration, SMTP settings, cache controls, and voice upload limits.

### Important security notes

- Never commit `.env`.
- Never expose API keys in frontend source code.
- Use strong, independently generated production secrets.
- Configure the exact permitted frontend origins.
- Use SSL-protected PostgreSQL connections in production.
- Keep staff credentials outside source control.
- Use a stable 32-byte checkpoint encryption key.
- Do not use development credentials in production.

---

## 🗄️ Database Setup

MASTERmind uses PostgreSQL as its primary structured database.

SQLAlchemy manages database access, while Alembic handles schema migrations.

### Run database migrations

From the repository root:

```bash
python -m alembic -c backend/alembic.ini upgrade head
```

To inspect the current migration revision:

```bash
python -m alembic -c backend/alembic.ini current
```

To inspect migration history:

```bash
python -m alembic -c backend/alembic.ini history
```

### Initialise supporting data and ML artifacts

```bash
python scripts/migrate_to_postgres.py
```

### Build the historical grievance vector index

```bash
python scripts/index_historical_grievances.py
```

### Train the SLA prediction model

```bash
python scripts/train_sla_model.py
```

These scripts prepare the relational data, local precedent index, and SLA model artifact required by the corresponding application components.

---

## ▶️ Running the Application

The frontend and backend run as separate development services.

### Start the Backend

From the repository root:

```bash
python -m uvicorn app.main:app \
  --app-dir backend \
  --reload \
  --host 127.0.0.1 \
  --port 8000
```

Backend:

`http://127.0.0.1:8000`

### Start the Frontend

Open another terminal:

```bash
npm --prefix frontend run dev
```

Frontend:

`http://localhost:5173`

### Verify Backend Health

```bash
curl http://127.0.0.1:8000/api/health
```

Check readiness:

```bash
curl http://127.0.0.1:8000/api/health/ready
```

---

## 🐳 Docker Deployment

MASTERmind includes Docker and Docker Compose packaging for containerised deployment.

### Build the containers

```bash
docker compose build
```

### Start the application

```bash
docker compose up -d
```

### Inspect container status

```bash
docker compose ps
```

### View logs

```bash
docker compose logs -f
```

### Run database migrations inside the backend container

```bash
docker compose exec backend \
  python -m alembic -c backend/alembic.ini upgrade head
```

### Stop the application

```bash
docker compose down
```

### Persistent storage

The Compose configuration provides persistent named volumes for:

- ChromaDB vector data.
- Machine learning model storage.
- Optional local PostgreSQL data.

The optional local PostgreSQL service is available through the `local-db` Compose profile.

```bash
docker compose --profile local-db up -d
```

---

## 🩺 API and Health Monitoring

The backend exposes health endpoints to support operational monitoring.

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Lightweight application liveness |
| `GET /api/health/ready` | Detailed subsystem readiness |
| `GET /api/health/ready?strict=true` | Strict readiness requiring optional local ML and RAG components |
| `POST /api/intake/voice` | Voice-based grievance intake |
| `GET /api/notifications` | Simulated notification sink |

### Readiness monitoring

The readiness probe reports subsystem states for:

- Database.
- Master data.
- LangGraph checkpointer.
- SLA model.
- RAG vector store.
- SLA scheduler.

The system supports degraded readiness for optional ML and RAG components when their artifacts are unavailable and configured fallback behaviour is available.

Use strict readiness checks when both optional local intelligence components must be ready.

---

## 🧪 Testing and Quality Assurance

Testing is important for validating the platform's workflow, API behaviour, and frontend functionality.

### Backend tests

```bash
python -m pytest tests/ -v
```

### Frontend type checking

```bash
npm --prefix frontend run typecheck
```

### Frontend tests

```bash
npm --prefix frontend run test
```

### Frontend production build

```bash
npm --prefix frontend run build
```

### Recommended verification areas

- Complaint intake and normalisation.
- Language identification.
- Information extraction.
- Category and policy validation.
- Citizen confirmation.
- Duplicate detection.
- Incident clustering.
- RAG retrieval.
- SLA risk prediction.
- Escalation idempotency.
- Sensitive grievance restrictions.
- Human-review authorisation.
- Authentication and rate limiting.
- Database concurrency.
- Audit-event integrity.
- Frontend routing and component behaviour.

---

## 🎬 Hackathon Demonstration

The repository includes a deterministic demo seeding script and a three-scenario demonstration runbook.

### Prepare the demo data

```bash
python scripts/demo_seed.py --seed
```

To reset only the reserved demonstration records and seed them again:

```bash
python scripts/demo_seed.py --reset
```

The script uses reserved synthetic demo identifiers and is designed to preserve unrelated grievance and historical records.

### Scenario 1 — Routine Public Grievance

**Example:** Water supply pipeline leakage on Station Road near Ward 4.

Demonstrate:

1. Citizen complaint submission.
2. Multilingual intake.
3. AI-assisted normalisation.
4. Structured information extraction.
5. Category and department recommendation.
6. Citizen confirmation.
7. Grievance registration.
8. Historical precedent retrieval.
9. SLA risk assessment.
10. Citizen tracking and simulated notification.

### Scenario 2 — Sensitive Grievance

**Example:** A harassment or safety-related complaint.

Demonstrate:

1. Sensitive grievance submission.
2. Identity-hiding controls.
3. Restricted external AI tracing.
4. Human-review routing.
5. Human Reviewer authentication.
6. Policy-trigger inspection.
7. Authorised review decision.
8. Restricted autonomous resolution and closure.

### Scenario 3 — Duplicate Complaints and Proactive Escalation

**Example:** Two citizens reporting the same water leakage problem in the same locality.

Demonstrate:

1. Two independent grievance submissions.
2. Duplicate similarity detection.
3. Shared incident association.
4. Separate tracking references.
5. Separate grievance histories.
6. SLA risk scoring.
7. Supervisor Console.
8. Proactive escalation alert.
9. Alert acknowledgement.
10. Idempotent SLA sweep execution.

For the complete demonstration instructions and scenario-specific identifiers, refer to:

[`docs/DEMO_AND_DEPLOYMENT.md`](docs/DEMO_AND_DEPLOYMENT.md)

---

## ☁️ Production Deployment Architecture

The repository documents a split deployment architecture.

| Component | Target platform | Responsibility |
|---|---|---|
| Frontend | Vercel | React SPA hosting |
| Backend | Render | Python FastAPI service |
| Database | Supabase | Managed PostgreSQL |
| AI | Google Gemini | Generative AI |
| Observability | LangSmith | Workflow tracing |

### Frontend deployment

Recommended configuration:

- Root directory: `frontend`
- Build command: `npm run build`
- Output directory: `dist`

The frontend includes SPA routing configuration for direct route access and page refreshes.

### Backend deployment

The documented Render configuration uses:

- Python 3.13 runtime.
- FastAPI and Uvicorn.
- Backend root application directory.
- Supabase PostgreSQL.
- Configured health-check endpoint.
- Persistent or reproducible local RAG artifacts.

### Database deployment

Supabase PostgreSQL provides the primary relational data store.

Production deployment requires correctly configured database credentials, SSL, connection pooling, and schema migrations.

**Deployment status:** The repository contains deployment instructions and configuration recommendations. The deployment runbook explicitly notes that its described cloud deployment had not yet been executed at the time it was documented. Verify live service status separately before describing the system as deployed in production.

---

## 🛡️ Responsible AI Principles

MASTERmind AI is designed around responsible and accountable AI-assisted governance.

### Human accountability

AI recommendations support authorised personnel. They do not replace human responsibility for sensitive or consequential decisions.

### Privacy by design

Sensitive-case information is protected through identity-hiding controls and restricted external tracing.

### Policy-first execution

Backend policy and state-machine validation govern consequential actions.

### Transparency

Grievance histories, notifications, and audit events support traceability.

### Reliability

Optional AI components can degrade gracefully where deterministic fallback behaviour is implemented.

### Citizen-centric design

The platform prioritises accessibility, multilingual communication, acknowledgement, and transparent grievance tracking.

---

## 🗺️ Project Roadmap

Potential future development directions include:

- Live SMS and email notification integrations.
- Additional Indian language support.
- Advanced speech recognition and multilingual voice interaction.
- Department-specific analytics and dashboards.
- Enhanced incident correlation.
- Advanced explainability for SLA predictions.
- External government system integrations.
- Additional document and evidence verification workflows.
- Expanded security monitoring and operational observability.
- Improved accessibility and mobile experience.

Future capabilities should be considered planned until their implementation and validation are completed.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

### Development workflow

1. Fork the repository.
2. Clone your fork.
3. Create a dedicated feature branch.
4. Implement the change.
5. Add or update relevant tests.
6. Run backend and frontend verification.
7. Commit your changes with a descriptive message.
8. Open a Pull Request for review.

Example:

```bash
git checkout -b feature/your-feature-name

git add .

git commit -m "feat: describe your implementation"

git push origin feature/your-feature-name
```

Please avoid committing:

- API keys.
- Database credentials.
- `.env` files.
- Personal citizen information.
- Sensitive production data.
- Unnecessary generated artifacts.

---

## 🙏 Acknowledgements

MASTERmind AI is built using open-source technologies and modern AI development frameworks.

We acknowledge the communities and maintainers behind:

- React
- Python
- FastAPI
- LangChain
- LangGraph
- Google Gemini
- PostgreSQL
- Supabase
- ChromaDB
- Scikit-learn
- Docker
- Vite
- Tailwind CSS

---

## 📄 License

Please refer to the repository's `LICENSE` file for the applicable licensing terms.

---

## ♟️ MASTERmind AI

**Transforming grievance redressal through intelligent coordination, predictive insights, and responsible AI.**

*Every Complaint Has a Strategy. Every Voice Deserves a Resolution.*

