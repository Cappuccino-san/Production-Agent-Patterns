# Production Agent Patterns (PAP-15): Enterprise Agentic AI Engineering Reference Architectures

[![CI](https://github.com/Cappuccino-san/Production-Agent-Patterns/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/Production-Agent-Patterns/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/Production-Agent-Patterns)](https://github.com/Cappuccino-san/Production-Agent-Patterns/releases)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-StateGraph-orange?logo=langchain&logoColor=white)](https://github.com/langchain-ai/langgraph)
[![Next.js 14](https://img.shields.io/badge/Next.js-14-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![SQLite WAL+FTS5](https://img.shields.io/badge/SQLite-WAL%20%2B%20FTS5-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)
[![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Discussions](https://img.shields.io/badge/Discussions-Join%20Q%26A-blue?logo=github&logoColor=white)](https://github.com/Cappuccino-san/Production-Agent-Patterns/discussions)

A comprehensive suite of **15 standalone, production-grade agentic AI engineering architectures**, microservices, and operational guardrails. Each reference implementation combines **FastAPI**, **LangGraph**, **Pydantic v2**, **SQLite (WAL mode + FTS5)**, and hardened multi-stage **Docker** containers, backed by deterministic, 100% offline **Pytest** suites and automated GitHub Actions CI.

---

## Quickstart

### 1. Clone the Repository

```bash
git clone https://github.com/Cappuccino-san/Production-Agent-Patterns.git
cd Production-Agent-Patterns
```

### 2. Run Any Python Subproject Locally (100% Offline)

Every subproject (`01` through `15`) is self-contained with its own `requirements.txt`, `pyproject.toml`, `.env.example`, and deterministic `tests/` suite requiring zero live LLM API keys:

```bash
cd 01-prompt-to-code-react-agent

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Bootstrap local environment variables from template
cp .env.example .env

# Install dependencies and run the full test suite
pip install -r requirements.txt
pytest -v

# Start the FastAPI microservice
uvicorn app.main:app --reload --port 8000
```

### 3. Run the Next.js Operations Cockpit (Subproject 15)

```bash
cd 15-public-architecture-teardown/frontend
npm install
npm run dev
# Open http://localhost:3000
```

---

## Docker Quickstart

Every subproject ships with a multi-stage non-root `Dockerfile`, `HEALTHCHECK` directive, strict `.dockerignore`, and `docker-compose.yml` for deterministic local/CI/production parity:

```bash
# Example: launch Subproject 02 (Hybrid RAG SQLite FTS5 Agent)
cd 02-rag-hybrid-sqlite-fts5-agent

# Copy template .env (never commit real .env files; .dockerignore excludes them from image layers)
cp .env.example .env

# Build and start the containerized service
docker compose up --build -d

# Verify container health
curl -fsS http://localhost:8000/health/live   # Subprojects 01–12
# curl -fsS http://localhost:8000/health      # Subprojects 13–15

# Tear down cleanly
docker compose down -v
```

> **Environment Injection Note:** `.dockerignore` files across the root and all 15 subprojects strictly exclude `.env`, `.env.*`, `.venv`, `__pycache__`, `node_modules`, and local `*.db` files from Docker build contexts. Pass runtime overrides via `docker compose` `env_file:` or `environment:` directives rather than baking secrets into container layers.

---

## System Architecture

```mermaid
flowchart TD
    subgraph CoreAgents["Tier 1: Core Autonomous Agents (01-06)"]
        direction LR
        A1["01: Prompt-to-Code ReAct Agent"]
        A2["02: Hybrid RAG SQLite FTS5"]
        A3["03: Plan-and-Execute Workflow"]
        A4["04: Self-Reflective Critic"]
        A5["05: Human-in-the-Loop Gate"]
        A6["06: Typed Multi-Agent Swarm"]
        A1 ~~~ A2
        A2 ~~~ A3
        A3 ~~~ A4
        A4 ~~~ A5
        A5 ~~~ A6
    end

    subgraph GovernanceSafety["Tier 2: Governance, Observability & Safety (07-12)"]
        direction LR
        G7["07: Async Slack HITL Gate"]
        G8["08: Trajectory Eval CI Gate"]
        G9["09: OpenTelemetry Tracer"]
        G10["10: Inter-Agent Sanitization Proxy"]
        G11["11: Sandboxed Code Executor"]
        G12["12: Cost Kill-Switch Middleware"]
        G7 ~~~ G8
        G8 ~~~ G9
        G9 ~~~ G10
        G10 ~~~ G11
        G11 ~~~ G12
    end

    subgraph ResilienceOps["Tier 3: Resilience & Production Operations (13-15)"]
        direction LR
        R13["13: API-to-Browser Fallback"]
        R14["14: Shadow Trajectory Comparator"]
        R15["15: Architecture Teardown Cockpit"]
        R13 ~~~ R14
        R14 ~~~ R15
    end

    CoreAgents --> GovernanceSafety
    GovernanceSafety --> ResilienceOps
```

---

## Engineering Differentiation

- **Deterministic Offline Verification:** All 15 subprojects execute full 5-tier Pytest pyramids (schemas, graph state machines, SQLite WAL/FTS5 persistence, FastAPI contracts, and boundary resilience) with zero external API keys or flaky network dependencies.
- **Typed State Machines & Contracts:** Strict Pydantic v2 `BaseModel` and `BaseSettings` schemas coupled with explicit LangGraph `StateGraph` transitions and cycle/budget guardrails prevent runaway loops and silent schema drift.
- **Production SQLite Storage Hygiene:** Native `PRAGMA journal_mode=WAL`, `PRAGMA synchronous=NORMAL`, `PRAGMA foreign_keys=ON`, and `PRAGMA busy_timeout=5000` with synchronized FTS5 full-text indices.
- **Defense-in-Depth Container & Secret Security:** Multi-stage non-root `Dockerfile`s with `HEALTHCHECK` probes, `.dockerignore` isolation across all 16 build contexts, full-history `gitleaks` CI scanning, and `.pre-commit-config.yaml` secret-leak hooks.

---

## Repository Catalog

| # | Directory | Name & Architecture | Key Technologies |
|---|---|---|---|
| **01** | [`01-prompt-to-code-react-agent`](./01-prompt-to-code-react-agent) | **Prompt-to-Code ReAct Agent**<br>ReAct loop with AST validation, dynamic code execution, and SQLite WAL run telemetry. | FastAPI, LangGraph, SQLite WAL, AST Validator |
| **02** | [`02-rag-hybrid-sqlite-fts5-agent`](./02-rag-hybrid-sqlite-fts5-agent) | **RAG Hybrid SQLite FTS5 Agent**<br>Reciprocal Rank Fusion (RRF) combining dense vector embeddings with SQLite FTS5 BM25 search. | SQLite FTS5, Vector Embeddings, RRF, FastAPI |
| **03** | [`03-plan-and-execute-workflow-agent`](./03-plan-and-execute-workflow-agent) | **Plan-and-Execute Workflow Agent**<br>Decomposes complex requests into directed task DAGs with replanning upon step failure. | LangGraph StateGraph, Dependency DAG, Pydantic |
| **04** | [`04-self-reflective-critic-agent`](./04-self-reflective-critic-agent) | **Self-Reflective Critic Agent**<br>Dual-agent Actor-Critic pattern with iterative self-critique, rubric evaluation, and convergence guardrails. | LangGraph, Actor-Critic, Convergence Thresholding |
| **05** | [`05-human-in-the-loop-approval-agent`](./05-human-in-the-loop-approval-agent) | **Human-in-the-Loop Approval Agent**<br>Synchronous/tokenized approval workflows with persistent pause/resume state and audit logging. | LangGraph Interrupts, SQLite WAL, FastAPI |
| **06** | [`06-typed-multi-agent-swarm`](./06-typed-multi-agent-swarm) | **Typed Multi-Agent Swarm**<br>Researcher, Coder, and Reviewer multi-agent swarm communicating strictly via typed Pydantic v2 models. | Pydantic v2, Multi-Agent Swarm, LangGraph |
| **07** | [`07-async-hitl-slack-gate`](./07-async-hitl-slack-gate) | **Async HITL Slack Gate**<br>Durable asynchronous approval gate dispatching interactive Slack Block Kit cards with webhook resumption. | Slack Block Kit, SQLite Checkpointing, Webhooks |
| **08** | [`08-trajectory-eval-ci-gate`](./08-trajectory-eval-ci-gate) | **Trajectory Eval CI Gate**<br>Automated CI gate replaying agent execution trajectories against reference golden DAGs to block regressive PRs. | CI/CD Gate, Golden DAGs, Trajectory Replay |
| **09** | [`09-opentelemetry-agent-tracer`](./09-opentelemetry-agent-tracer) | **OpenTelemetry Agent Tracer**<br>Distributed agent tracing engine capturing spans across LLM hops, tool calls, and state transitions. | OpenTelemetry, LangSmith/Arize Schema, Tracing |
| **10** | [`10-inter-agent-sanitization-proxy`](./10-inter-agent-sanitization-proxy) | **Inter-Agent Sanitization Proxy**<br>Zero-trust security proxy filtering prompt injections, adversarial overrides, and data exfiltration vectors. | Security Middleware, Regex/Regex-free Sanitizers |
| **11** | [`11-sandboxed-code-executor`](./11-sandboxed-code-executor) | **Sandboxed Code Executor**<br>Isolated containerized micro-sandbox with resource quotas, memory caps, AST screening, and zero internet egress. | Docker Isolation, Resource Limits, Security AST |
| **12** | [`12-cost-kill-switch-middleware`](./12-cost-kill-switch-middleware) | **Cost Kill-Switch Middleware**<br>Real-time token & cost tracking middleware with automatic kill switches at budget ceilings and fallback model routing. | Token Counting, Budget Enforcers, Circuit Breakers |
| **13** | [`13-api-to-browser-fallback-agent`](./13-api-to-browser-fallback-agent) | **API to Browser Fallback Agent**<br>Resilient agent routing layer falling back to headless browser automation when primary APIs experience outages. | Headless Automation, Fallback Routing, Playwright |
| **14** | [`14-shadow-trajectory-comparator`](./14-shadow-trajectory-comparator) | **Shadow Trajectory Comparator**<br>Traffic mirroring engine executing candidate agents in shadow mode to diff latency, pathing, and cost against production. | Traffic Shadowing, Metric Diffing, SQLite WAL |
| **15** | [`15-public-architecture-teardown`](./15-public-architecture-teardown) | **Public Architecture Teardown**<br>Interactive architectural teardown dashboard comparing topologies, cost benchmarks, and state machines. | Next.js/React, TypeScript, FastAPI, Visualizer |

---

## Environment Variables & Configuration

All **15/15 subprojects** include a tracked `.env.example` template validated by Pydantic `BaseSettings` (`pydantic-settings`). Root `.gitignore` ignores `**/.env` and `**/.env.*` while preserving `!**/.env.example`.

To bootstrap any subproject locally:

```bash
cd <subproject-dir>
cp .env.example .env
```

| Variable | Scope | Default / Example | Description |
| :--- | :--- | :--- | :--- |
| `DATABASE_PATH` | All 15 subprojects (`01`–`15`) | `data/<service>.db` | Path to local SQLite WAL/FTS5 database file |
| `ENVIRONMENT` | All 15 subprojects (`01`–`15`) | `development` / `production` | Runtime environment mode |
| `LOG_LEVEL` | All 15 subprojects (`01`–`15`) | `INFO` | Structured logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `HOST` / `PORT` | FastAPI services (`01`–`15`) | `0.0.0.0` / `8000` | Uvicorn HTTP bind host and port |
| `MAX_ITERATIONS` | `01`, `02`, `03`, `04` | `2`–`15` | Maximum LangGraph reasoning/critic loop iterations |
| `DEFAULT_TOP_K` / `RELEVANCE_THRESHOLD` | `02-rag-hybrid-sqlite-fts5-agent` | `5` / `0.0` | Hybrid RRF retrieval top-K and score threshold |
| `SLACK_WEBHOOK_SECRET` | `07-async-hitl-slack-gate` | `test-signing-secret` | Signing secret for Slack Block Kit webhook verification (placeholder only in `.env.example`) |
| `FRONTEND_PORT` | `15-public-architecture-teardown` | `3000` | Port exposed by the Next.js architecture teardown cockpit |

---

## Governance, Licensing & Standards

Production Agent Patterns (PAP-15) adheres to standardized open-source governance and security practices:

- [LICENSE](LICENSE): MIT License — Copyright (c) 2026 Cappuccino-san.
- [SECURITY.md](SECURITY.md): Vulnerability disclosure policy and GitHub Security Advisories reporting guidelines.
- [CONTRIBUTING.md](CONTRIBUTING.md): Architectural standards, 5-tier Pytest expectations, and pull request workflow.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1 community standards.
- Issue & PR Templates: [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml), [Feature Request](.github/ISSUE_TEMPLATE/feature_request.yml), and [Pull Request Template](.github/pull_request_template.md).
- Automation: [GitHub Actions CI/CD](.github/workflows/ci.yml), [Dependabot](.github/dependabot.yml), and [Pre-commit Hooks](.pre-commit-config.yaml).

---

## Verification / Testing

Every subproject (`01`–`15`) and the Next.js frontend are validated deterministically in CI and locally:

```bash
# 1. Python syntax & undefined-name lint across all 15 subprojects
for dir in [0-1][0-9]-*/; do
  ruff check "${dir}app" "${dir}tests" --select E9,F63,F7,F82
done

# 2. Offline deterministic Pytest suites (zero live LLM API keys required)
for dir in [0-1][0-9]-*/; do
  (cd "${dir}" && pytest -q)
done

# 3. Next.js & TypeScript frontend (Subproject 15)
cd 15-public-architecture-teardown/frontend
npx tsc --noEmit && npm run build
```

---

## Latest Release Highlights (`v0.1.0`)

- **15 Reference Architectures**: Complete FastAPI + LangGraph + Pydantic v2 + SQLite (WAL/FTS5) microservices across Core Agents (`01`–`06`), Governance & Safety (`07`–`12`), and Resilience & Operations (`13`–`15`).
- **Automated CI/CD & Secret Scanning**: Full-history Gitleaks secret scanning, Ruff linting, 15-subproject Pytest matrix, Next.js TypeScript/build checks, and Docker Compose validation.
- **Standardized Governance**: YAML issue forms, PR checklist template, `SECURITY.md`, `CONTRIBUTING.md`, and weekly grouped Dependabot updates.

---

## Roadmap

- **v0.2.0**: Add end-to-end Docker Compose integration smoke tests across multi-service patterns (`06`, `09`, `10`, `14`).
- **v0.3.0**: Publish OpenTelemetry collector dashboards and pre-built Grafana JSON templates for Pattern `09`.
- **v0.4.0**: Expand `15-public-architecture-teardown` with live trajectory replay comparisons from Pattern `14`.
