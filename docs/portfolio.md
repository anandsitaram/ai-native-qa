# Portfolio

Seven reference blueprints for demonstrating AI-Native QA in practice. Each is scoped around a real QA problem, not a tech demo — and each is meant to be built with production discipline: an architecture diagram, Docker, CI/CD, observability, and a test report, not just a script that ran once on a laptop.

Use this as a template: fork it, swap in your own repo links, and track your own build status.

!!! note "How to read the status column"
    - **Planned** — scoped, not started
    - **In progress** — actively being built
    - **Shipped** — repo public, README + demo complete

| # | System | Problem it solves | Stack | Status | Repo |
|---|--------|--------------------|-------|--------|------|
| 1 | **GenAI & Multi-Agent Testing Toolkit** | Agent-based test generation and orchestration for software testing | LangChain, AutoGen, Ollama | Planned | _link pending_ |
| 2 | **Private On-Prem RAG Assistant** | Retrieval-augmented QA assistant for regulated/sensitive environments with zero cloud data egress | Ollama, ChromaDB, FastAPI, Chainlit | Planned | _link pending_ |
| 3 | **AI Log Analysis Engine** | Separates known-flaky noise from genuine regressions in test/CI logs | Cloud LLM API, LangGraph, SQL | Planned | _link pending_ |
| 4 | **AI Defect Triaging System** | Classifies and routes incoming defects using historical patterns | Cloud LLM API, FastAPI | Planned | _link pending_ |
| 5 | **Self-Healing Test Framework** | Automation framework that repairs broken locators/selectors autonomously | Playwright, LLM API | Planned | _link pending_ |
| 6 | **Autonomous Regression System** | Agent-driven regression scoping and execution | LangGraph, Playwright | Planned | _link pending_ |
| 7 | **Release Risk Prediction System** | Predicts release risk from code/test/defect signals | LangGraph, ML/LLM hybrid | Planned | _link pending_ |

## Beyond the core seven

An **Enterprise Multi-Tenant AI Knowledge Platform** (Keycloak RBAC, pgvector, MinIO, React/Next.js) is a natural stretch project once the core seven are in place — deliberately scoped as a "later" item so it doesn't dilute focus on shipping the fundamentals first.

---

*This table is a starting template — rename, reorder, or drop entries to match the problems your own QA org actually has.*
