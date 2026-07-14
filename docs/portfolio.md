# Portfolio

Seven systems, each scoped around a real QA problem and built with production discipline — architecture diagram, Docker, CI/CD, observability, and a test report, not just a working script. Each links out to its own repo once it ships.

!!! note "How to read the status column"
    - **Planned** — scoped, not started
    - **In progress** — actively being built
    - **Shipped** — repo public, README + demo complete

| # | System | Roadmap phase | Stack | Status | Repo |
|---|--------|----------------|-------|--------|------|
| 1 | **GenAI & Multi-Agent Testing Toolkit** — agent-based test generation and orchestration for software testing | Month 3 | LangChain, AutoGen, Ollama | In progress | _link pending_ |
| 2 | **Private On-Prem RAG Assistant** — fully local RAG for a client engagement, zero cloud data egress | Months 3–4 | Ollama, ChromaDB, FastAPI, Chainlit | In progress | _link pending_ |
| 3 | **AI Log Analysis Engine** — separates known-flaky noise from genuine regressions in test/CI logs | Months 5–6 | Cloud LLM API, LangGraph, SQL | Planned | _link pending_ |
| 4 | **AI Defect Triaging System** — classifies and routes incoming defects using historical patterns | Months 5–6 | Cloud LLM API, FastAPI | Planned | _link pending_ |
| 5 | **Self-Healing Test Framework** — automation framework that repairs broken locators/selectors autonomously | Months 5–6 | Playwright, LLM API | Planned | _link pending_ |
| 6 | **Autonomous Regression System** — agent-driven regression scoping and execution | Months 7–8 | LangGraph, Playwright | Planned | _link pending_ |
| 7 | **Release Risk Prediction System** — predicts release risk from code/test/defect signals | Months 7–8 | LangGraph, ML/LLM hybrid | Planned | _link pending_ |

## Beyond the roadmap

An **Enterprise Multi-Tenant AI Knowledge Platform** (Keycloak RBAC, pgvector, MinIO, React/Next.js) is scoped as a post-Month-8 stretch project — deliberately deferred so it doesn't dilute focus on the eight-month core roadmap.

---

*Update the table above as each repo ships — swap "link pending" for the actual GitHub URL and flip status to Shipped.*
