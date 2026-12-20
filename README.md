# Shift-Left Test Data Engine

[![CI](https://github.com/Yugikratos/shift-left-test-engine/actions/workflows/test.yml/badge.svg)](https://github.com/Yugikratos/shift-left-test-engine/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Status](https://img.shields.io/badge/status-proof%20of%20concept-orange)

**A multi-agent system that turns a one-line test-data request into a masked, referentially-intact dataset loaded into a test environment.**

Testing ETL and data-warehouse changes needs realistic data, and preparing it is usually manual: engineers read legacy enterprise ETL metadata (such as DML/DDL record layouts) to work out which tables relate to each other, hand-write extraction SQL that keeps foreign keys intact, scrub personal data, and load the result into a test schema. Each batch takes hours, the steps are easy to get wrong, and copying production-like data into lower environments risks exposing PII. This engine automates the whole path: an orchestrator runs specialised agents that profile the metadata, subset the data with referential integrity preserved, mask PII deterministically, provision the result into a target database and validate it, all behind a REST API that can be deployed to Kubernetes through GitOps.

## Architecture

```mermaid
flowchart LR
    U["Tester / CI job"] -->|"POST /api/v1/provision"| API["FastAPI service"]
    API --> O["Orchestrator<br/>(validate request, plan, track status)"]

    subgraph Agents["Agent pipeline (shared context)"]
        direction LR
        P["Profiling agent<br/>DML/DDL parsing, PII + FK detection<br/>(optional LLM)"] --> S["Subsetting agent<br/>anchor-based, FK-safe SQL"]
        S --> M["Masking agent<br/>deterministic, type-aware"]
        M --> PR["Provisioning agent<br/>transactional load"]
        PR --> V["Validation<br/>row counts, columns, NOT NULL"]
    end

    O --> P
    V -->|"report"| O
    O -->|"status / results"| API

    SRC[("Source DB<br/>(SQLite / Postgres)")] --> S
    PR --> TGT[("Target test DB")]
    P -.->|"optional"| LLM["Claude API / AWS Bedrock"]

    subgraph Deploy["Deployment"]
        direction LR
        GH["GitHub Actions<br/>tests + image build"] --> IMG["Container image"] --> ARGO["ArgoCD"] --> K8S["Kubernetes<br/>Deployment + Service + Ingress"]
    end
    K8S -.->|"runs"| API
```

## Demo

![Terminal recording of the demo: profiling, subsetting, masking and provisioning complete, then masked before/after samples and 27/27 validation checks](docs/demo.webp)

*Real output of `python -m orchestrator.demo` on the bundled mock data. The final report prints all at once; it is slowed down here so it can be read. Log lines are hidden (`LOG_LEVEL=CRITICAL`), including the S3 upload errors you will see if no AWS credentials are set.*

## Results

Measured on bundled mock data (rule-based mode, no LLM key, 50 records requested per table):

| Metric | Result |
|---|---|
| End-to-end runtime | 4.5 s (about 2.5 s with `AWS_EC2_METADATA_DISABLED=true`) |
| Tables processed | 3 (130 fields profiled, 30 relationships mapped) |
| Rows extracted, masked and loaded | 150 |
| PII columns masked | 34, covering 1,648 values; none kept its original value |
| Orphaned foreign keys in the target | 0 |
| Validation checks passed | 27 / 27 |

Runtime is the median of 5 runs of `python -m orchestrator.demo`, including Python startup, on a Windows 11 laptop. About 2 s of it is a lookup for AWS credentials that were not present. The masking and foreign-key rows were checked by comparing the source and target databases directly.

## Quick start

### Windows / PowerShell

```powershell
git clone https://github.com/Yugikratos/shift-left-test-engine.git
cd shift-left-test-engine
python -m venv venv
venv\Scripts\Activate.ps1          # if blocked: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
pip install -r requirements.txt --prefer-binary
copy .env.example .env             # optional: add ANTHROPIC_API_KEY; works without it

python -m utils.db_setup           # seed synthetic source data (~780 rows) + empty target DB
python -m orchestrator.demo        # run the full pipeline in the terminal
python -m pytest tests/            # run the test suite

python -m uvicorn api.main:app --port 8000   # API + Swagger UI at http://127.0.0.1:8000/docs
```

### Docker

```bash
docker build -t shift-left-test-engine .
docker run --rm -p 8000:8000 shift-left-test-engine \
  sh -c "python -m utils.db_setup && uvicorn api.main:app --host 0.0.0.0 --port 8000"
# then open http://localhost:8000/docs
```

`docker-compose.yml` additionally starts a Postgres container standing in for the warehouse and a local registry for the GitOps simulation (see [Local GitOps simulation](#local-gitops-simulation)).

## POC status and limitations

This is a proof of concept built on synthetic data. Being explicit about what it is and is not:

- **Synthetic data only.** All source data is generated with Faker; the DML/DDL files in `mock_data/` are hand-written samples, not real schemas.
- **Validation lives inside the provisioning agent.** It is shown as its own stage in the diagram for clarity, but it is not a separate agent process.
- **Agents run sequentially in one process.** They share a context dict; there is no message bus, parallelism or distributed execution yet.
- **PII detection is pattern-based by default.** Column-name patterns catch common fields; free-text PII inside values is not detected. LLM-assisted profiling is optional and has not been evaluated systematically.
- **Enterprise mode is a scaffold.** Script generation for the legacy ETL and warehouse tools works, but remote execution runs against a mock SSH executor by default and has not been exercised against real systems.
- **Kubernetes/ArgoCD manifests are templates.** They are validated by a local simulation script, not by a production deployment. The CI image build does not push.
- **The async API endpoint is basic.** Background runs use FastAPI `BackgroundTasks`, with no queue, retries across restarts or auth.
- **Results are from mock data.** Three small synthetic tables on a laptop say nothing about performance at warehouse scale, and there is no measured comparison with the manual process.

---

## Tech Stack

### Language & Runtime
| Tool | Version | Purpose |
|---|---|---|
| Python | 3.10+ (3.14 local dev) | Core runtime |
| venv | built-in | Isolated virtual environment |

> On Python 3.14, install all packages with `--prefer-binary` to avoid C-extension build failures.

### Python Libraries
| Package | Version | Purpose |
|---|---|---|
| **fastapi** | 0.115.0 | REST API framework — async, auto-generates `/docs` Swagger UI |
| **uvicorn** | 0.30.6 | ASGI server that runs FastAPI |
| **pydantic** | 2.9.0 | Request/response validation, typed settings management |
| **python-dotenv** | 1.0.1 | Loads `.env` file into environment variables at startup |
| **anthropic** | 0.86.0 | Official Claude API client — used by ProfilingAgent in LLM mode |
| **pandas** | 2.2.2 | DataFrame operations for data extraction, transformation, and CSV export |
| **faker** | 28.4.1 | Generates realistic synthetic data for seeding DBs and PII masking |
| **sqlalchemy** | 2.0.48 | ORM and DB abstraction layer — used for SQLite in POC |
| **boto3** | 1.35.0 | AWS SDK — used for Bedrock LLM provider (optional) |
| **paramiko** | 3.5.0 | SSH client — used for enterprise remote execution (optional) |
| **rich** | 13.8.0 | Pretty terminal output — tables, colors, progress in CLI demo |
| **loguru** | 0.7.2 | Structured logging with automatic file rotation |
| **httpx** | 0.27.2 | Async HTTP client used internally and for API integration tests |
| **pytest** | 8.3.3 | Test framework — runs smoke tests and unit tests |

### Dev Tools
| Tool | Purpose |
|---|---|
| VS Code | IDE |
| Git | Version control |
| PowerShell | Shell (Windows) |
| Claude Code | AI coding assistant (claude.ai/code) |
| curl / Swagger UI | API testing (`http://localhost:8000/docs`) |
| SQLite | Lightweight local database for POC (no server needed) |

---

## Local GitOps simulation

Runs a local registry and installs ArgoCD into a local Kubernetes cluster (e.g. Docker Desktop or kind):
```powershell
# Boots up Sonatype Nexus 3 and installs ArgoCD into your local Kubernetes ecosystem!
.\init_local_gitops.ps1
```
* **Sonatype Nexus:** Available at `http://localhost:8081` (Admin password prints to terminal)
* **ArgoCD UI:** Available at `https://localhost:8080` (requires `kubectl port-forward svc/argocd-server -n argocd 8080:443`)

---

## All Commands Reference

| Command | What It Does |
|---|---|
| `venv\Scripts\Activate.ps1` | Activates the virtual environment (required every session) |
| `pip install -r requirements.txt` | Installs all dependencies |
| `pip install <pkg> --prefer-binary` | Safe install on Python 3.14 |
| `python -m utils.db_setup` | Creates and seeds SQLite databases with mock data |
| `python -m orchestrator.demo` | Runs full pipeline demo via CLI, no server needed |
| `python -m uvicorn api.main:app --port 8000` | Starts REST API server on port 8000 |
| `python -m uvicorn api.main:app --reload --port 8000` | Starts server with auto-reload on file changes (dev mode) |
| `python -m pytest tests/` | Runs all unit and integration tests |
| `curl http://localhost:8000/api/v1/health` | Health check — returns LLM mode, DB status |
| `curl http://localhost:8000/api/v1/tables` | Lists available tables in source database |
| `curl -X POST http://localhost:8000/api/v1/provision ...` | Submits and runs a provisioning request (synchronous) |
| `curl http://localhost:8000/api/v1/status/<id>` | Polls status of a provisioning request |
| `curl http://localhost:8000/api/v1/results/<id>` | Retrieves full results of a completed request |

---

## Project Structure

```
shift-left-test-engine/
├── agents/
│   ├── base_agent.py           # Abstract base — all agents inherit from this
│   ├── profiling_agent.py      # Parses DML/DDL, detects PII, maps relationships
│   ├── subsetting_agent.py     # Generates anchor-based SQL, extracts data slice
│   ├── masking_agent.py        # Type-aware PII anonymization using Faker (or XFR in enterprise)
│   └── provisioning_agent.py   # Loads masked data to target DB (or BTEQ in enterprise)
├── orchestrator/
│   ├── engine.py               # OrchestratorEngine — validates requests, runs pipeline
│   ├── coordinator.py          # AgentCoordinator — task assignment and progress tracking
│   ├── status.py               # StatusTracker — request lifecycle tracking
│   └── demo.py                 # CLI demo runner (no server required)
├── api/
│   └── main.py                 # FastAPI REST endpoints (6 routes) + lifespan startup
├── parsers/
│   ├── dml_parser.py           # Ab Initio DML format parser
│   └── ddl_parser.py           # Teradata DDL parser
├── config/
│   └── settings.py             # Env var loading, PII/relationship detection patterns
├── utils/
│   ├── db_setup.py             # Creates + seeds source_data.db (~780 mock records)
│   ├── llm_client.py           # LLM client (Anthropic/Bedrock) — returns None if unavailable
│   ├── logger.py               # Loguru logger with rotating file output
│   └── remote_executor.py      # SSH remote executor (mock/real) for enterprise mode
├── knowledge_base/
│   └── profiles/               # JSON profile reports saved after each run
├── mock_data/
│   ├── dml/                    # Ab Initio DML files (5 schemas)
│   └── ddl/                    # Teradata DDL files (4 tables)
├── extracted_data/             # CSVs output by SubsettingAgent
├── generated_scripts/          # XFR/BTEQ scripts output by enterprise mode
├── logs/                       # Loguru rotating logs (engine_{date}.log)
├── tests/
│   ├── test_pipeline.py        # Pipeline + agent tests (15 tests)
│   ├── test_api.py             # API endpoint tests (5 tests)
│   ├── test_parsers.py         # DML/DDL parser tests (10 tests)
│   ├── test_engine_features.py # Enterprise, retry, skip flags, persistence (18 tests)
│   └── test_coordinator_status.py # Coordinator + status tracker (14 tests)
├── source_data.db              # SQLite source DB (mock production data)
├── target_test.db              # SQLite target DB (provisioned test data)
├── metadata.db                 # SQLite persistent job store (survives restarts)
├── .env                        # Local config (ANTHROPIC_API_KEY — gitignored)
├── .env.example                # Template for .env
├── .github/workflows/test.yml  # GitHub Actions CI pipeline
├── docs/                       # Workflow guide, changelog, development notes
├── requirements.txt            # Pinned Python dependencies
└── Dockerfile                  # Container definition (Python 3.12)
```

---

## Pipeline internals

```
[API Request or CLI Demo]
        │
        ▼
[OrchestratorEngine]
   ├── Validates request (tables, scenario, date range)
   ├── Builds execution plan
   └── Passes mutable context dict through pipeline
        │
        ▼
[Agent Pipeline — sequential, context-passing]
   Step 1: ProfilingAgent     → Parses DML/DDL, detects PII, maps FK relationships
   Step 2: SubsettingAgent    → Generates SQL, extracts referentially-intact data slice
   Step 3: MaskingAgent       → Anonymizes PII fields with type-aware Faker routing
   Step 4: ProvisioningAgent  → Loads to target DB, runs row/column/null validation
        │
        ▼
[Output]
   ├── Profile Report (JSON → knowledge_base/profiles/)
   ├── Extracted CSVs (extracted_data/)
   ├── Masked Dataset (in-memory → target DB)
   └── Validation Report (returned via API or printed to terminal)
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| **GET** | `/api/v1/health` | Health check — returns LLM mode, database status |
| **GET** | `/api/v1/tables` | List available tables in source database |
| **POST** | `/api/v1/provision` | Submit and execute pipeline (synchronous) |
| **POST** | `/api/v1/provision/async` | Submit request and get receipt (async stub) |
| **GET** | `/api/v1/status/{request_id}` | Get pipeline execution status |
| **GET** | `/api/v1/results/{request_id}` | Get full results of a completed request |

**Agent communication:** A single mutable `context` dict flows through all agents. Each agent reads its inputs and writes its outputs into the same dict. Agents never call each other directly.

**Key context keys:**
- After Profiling: `context["profile_report"]`, `context["pii_summary"]`
- After Subsetting: `context["extracted_data"]`
- After Masking: `context["masked_data"]`
- Provisioning reads all of the above

---

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `ANTHROPIC_API_KEY` | `""` | Claude API key (optional — system works without it) |
| `LLM_PROVIDER` | `ANTHROPIC` | LLM provider: `ANTHROPIC` or `BEDROCK` |
| `LLM_MODEL` | `claude-sonnet-4-20250514` | Claude model to use |
| `ENTERPRISE_MODE` | `false` | Enable XFR/BTEQ script generation + SSH execution |
| `AWS_DEFAULT_REGION` | — | AWS region for Bedrock (required if `LLM_PROVIDER=BEDROCK`) |
| `ETL_SSH_HOST` | `etl-host.example.com` | Ab Initio server hostname (enterprise mode) |
| `ETL_SSH_USER` | `etl_user` | Ab Initio SSH user (enterprise mode) |
| `TD_SSH_HOST` | `warehouse-host.example.com` | Teradata server hostname (enterprise mode) |
| `TD_SSH_USER` | `warehouse_user` | Teradata SSH user (enterprise mode) |
| `LOG_LEVEL` | `INFO` | Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `DATABASE_URL` | `sqlite:///./test_data_engine.db` | Source DB connection string |
| `TARGET_DB_URL` | `sqlite:///./target_test.db` | Target DB connection string |
| `API_HOST` | `0.0.0.0` | API server bind address |
| `API_PORT` | `8000` | API server port |
| `MOCK_DATA_DIR` | `<project>/mock_data` | Path to mock DML/DDL data directory |
| `KNOWLEDGE_BASE_DIR` | `<project>/knowledge_base` | Path to knowledge base / profile reports |
| `DML_DIR` | `<MOCK_DATA_DIR>/dml` | Path to Ab Initio DML files |
| `DDL_DIR` | `<MOCK_DATA_DIR>/ddl` | Path to Teradata DDL files |

---

## Operating Modes

### Rule-Based Fallback (default, no API key needed)
- ProfilingAgent uses regex pattern matching from `config/settings.py`
- PII detection: column name patterns (`*_nm`, `*_addr`, `*_phone`, `*_email`)
- Relationship detection: matching `_id` / `_nbr` columns across tables
- Fully functional — just less intelligent than LLM mode

### LLM Mode — Anthropic Direct
- ProfilingAgent sends schema metadata to Claude for intelligent analysis
- Set `ANTHROPIC_API_KEY` in `.env` to enable

### LLM Mode — AWS Bedrock
- Routes LLM calls through AWS Bedrock instead of direct Anthropic API
- Set `LLM_PROVIDER=BEDROCK` and `AWS_DEFAULT_REGION` in `.env`
- Uses `boto3` — requires valid AWS credentials in environment

### Enterprise Mode
- Set `ENTERPRISE_MODE=true` to switch agents from local execution to script generation
- **MaskingAgent** generates Ab Initio `.xfr` transform scripts instead of in-memory masking
- **ProvisioningAgent** generates Teradata `.bteq` load scripts instead of SQLite inserts
- Scripts are executed remotely via SSH (`RemoteExecutor` — mock by default)
- Configure remote hosts via `ETL_SSH_HOST`, `ETL_SSH_USER`, `TD_SSH_HOST`, `TD_SSH_USER`
- Pipeline steps can be skipped with `skip_profiling`, `skip_subsetting`, `skip_masking`, `skip_provisioning` flags
- Skip validation enforces dependency chains (e.g., cannot skip subsetting without also skipping masking)
- Job state is persisted to `metadata.db` (SQLite) — jobs survive API restarts

---

## Agent Details

### ProfilingAgent
Reads DML/DDL files from `mock_data/`, parses field names and types, classifies each field as: PII, Control, SCD-2, Key, or Business. Detects FK relationships via naming conventions. Optionally calls Claude API for deeper analysis. Saves a JSON profile report to `knowledge_base/profiles/`.

### SubsettingAgent
Takes profiled tables and generates referentially-intact SQL using an anchor table strategy (IN-subquery joins). Validates FK integrity before extraction. Saves extracted data as CSVs to `extracted_data/`.

### MaskingAgent
Anonymizes PII fields with deterministic masking (same input always produces same output via a hash-keyed cache dict). Type-specific routing:
- `name`/`nm` fields → `fake.name()`
- `street`/`addr` fields → `fake.street_address()`
- `city`/`cty` fields → `fake.city()`
- `state`/`st_abbr` fields → `fake.state_abbr()`
- `zip`/`postal` fields → `fake.zipcode()`
- `phone`/`tel` fields → `fake.phone_number()`
- `email` fields → `fake.email()`
- `ssn` fields → `fake.ssn()`
- Other PII → `MASKED_????` (Faker lexify fallback)

### ProvisioningAgent
Loads masked data into target SQLite DB with transaction safety (rollback on partial failure). Runs validation checks: row counts match, all expected columns exist, NOT NULL constraints satisfied. Returns pass/fail per check.

---
---

## CI/CD

GitHub Actions runs automatically on every push to `main`:

1. Sets up Python 3.12
2. Installs dependencies from `requirements.txt`
3. Seeds the SQLite databases (`python -m utils.db_setup`)
4. Runs the full 4-agent pipeline demo (`python -m orchestrator.demo`)
5. Runs pytest — **62 tests** across pipeline, API, parsers, enterprise features, and coordinator/status (`python -m pytest tests/ -v`)

Workflow file: [`.github/workflows/test.yml`](.github/workflows/test.yml)

### Test Coverage
| Test File | Tests | What's Covered |
|---|---|---|
| `test_pipeline.py` | 15 | End-to-end pipeline, individual agents, input validation, edge cases |
| `test_api.py` | 5 | Health check, list tables, provision, 404 handling |
| `test_parsers.py` | 10 | DML/DDL parsing, field extraction, empty input handling |
| `test_engine_features.py` | 18 | Retry logic, skip flags, persistent storage, enterprise XFR/BTEQ generation, RemoteExecutor, Bedrock fallback |
| `test_coordinator_status.py` | 14 | AgentCoordinator task assignment/progress/reset, StatusTracker lifecycle/summary/errors |

---

## Enterprise stack mapping (Phase 2)

When productionizing, these POC components map to legacy enterprise ETL and warehouse tooling. "Done" means the code path exists and is tested against mocks, not that it has run against a real system.

| POC Component | Enterprise Replacement | Status |
|---|---|---|
| SQLite (source DB) | Teradata | **Done** — Refactored to agnostic SQLAlchemy Pandas pipelines mockable via Docker Compose Postgres |
| SQLite (target DB) | Teradata test schema | **Done** — same swap |
| Local DML files | Ab Initio GDE file system (RHEL paths) | Pending — config change only |
| Claude API direct | AWS Bedrock (Claude via Bedrock SDK) | **Done** — `LLM_PROVIDER=BEDROCK` in `llm_client.py` |
| In-memory masking | Ab Initio `.xfr` script generation | **Done** — `ENTERPRISE_MODE=true` in MaskingAgent |
| SQLite provisioning | Teradata `.bteq` script generation | **Done** — `ENTERPRISE_MODE=true` in ProvisioningAgent |
| Local execution | SSH remote execution via `paramiko` | **Done** — `RemoteExecutor` (mock by default) |
| Local JSON storage | AWS S3 (boto3) | **Done** — Migrated CSVs, Reports, and XFR/BTEQ Scripts to stream natively to AWS S3 Buckets, ensuring stateless Kubernetes scaling |
| Local Docker run | Docker → Nexus → ArgoCD → EKS | **Done** — Automated Nexus CI/CD and ArgoCD Sync (`argocd-application.yaml`) |
| FastAPI local server | EKS service + AWS ALB | **Done** — `k8s/` infrastructure created (`deployment`, `service`, `ingress`) |
| Autosys | Trigger provisioning jobs via Autosys JIL | Pending — replaces manual curl |
| Connect:Direct | File transfer of DML/DDL to engine | Pending — replaces local file reads |

---

## Further reading

- [docs/WORKFLOW.md](docs/WORKFLOW.md): detailed workflow and request lifecycle guide
- [docs/CHANGELOG.md](docs/CHANGELOG.md): project changelog
- [docs/DEVELOPMENT_NOTES.md](docs/DEVELOPMENT_NOTES.md): phase status and notable fixes

---

## License

[MIT](LICENSE)
