# RedAmon Deep Analysis — Securin Challenge

## Problem Statement
Analysis of RedAmon (Problem Statement #3) — A LangGraph-based ReAct agent for automated security reconnaissance and attack surface mapping.

## The Mission at a Glance
- Analyze RedAmon architecture and agent communication.
- Perform runtime failure and success analysis.
- Validate findings against vulnerable applications (OWASP Juice Shop & Custom App).
- Analyze cost and observability using Langfuse.
- Provide a live demo and walkthrough.

## Project Structure
```
redamon-securin-analysis/
├── README.md
├── docs/
│   ├── D1_architecture_analysis.md
│   ├── D2_runtime_failure_success.md
│   ├── D3_findings_validation.md
│   ├── D4_cost_observability.md
│   └── diagrams/
├── evidence/
│   ├── logs/
│   ├── screenshots/
│   └── langfuse_traces/
├── scripts/
│   ├── setup.sh
│   └── run_analysis.sh
├── findings/
│   ├── juice_shop_results.md
│   └── custom_app_results.md
└── docker-compose.yml
```

## Deliverables
| Deliverable | Document |
|---|---|
| D1: Architecture Analysis | [Link](docs/D1_architecture_analysis.md) |
| D2: Runtime Failure/Success | [Link](docs/D2_runtime_failure_success.md) |
| D3: Findings Validation | [Link](docs/D3_findings_validation.md) |
| D4: Cost & Observability | [Link](docs/D4_cost_observability.md) |
