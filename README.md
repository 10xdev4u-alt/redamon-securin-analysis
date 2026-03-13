# RedAmon Deep Analysis — Securin Challenge

## 🛠️ Mission: Autonomous Security Dissection
This repository contains a comprehensive technical analysis of **RedAmon**, a LangGraph-based ReAct agent for automated offensive security. 

Instead of a standard deployment, we performed a **deep-tier architectural audit**, resolving critical production bugs in observability and network routing while forcing the agent to demonstrate high-impact exploitation against OWASP-standard targets.

## 📊 Key Insights at a Glance
- **Cost Efficiency:** Critical vulnerability discovery achieved at **$0.0077 per finding**.
- **Architectural Mastery:** Live-patched the Langfuse v4.0.0 SDK into the core orchestration engine.
- **Root Cause Recovery:** Remediated multi-homed Docker routing failures and environmental wordlist dependencies.
- **Graph-First Recon:** Successfully populated Neo4j Attack Surface Graphs with verified SQLi and IDOR findings.

## 📁 Project Structure
```text
redamon-analysis/
├── docs/
│   ├── D1_architecture_analysis.md   # LangGraph & MCP Topology
│   ├── D2_runtime_failure_success.md # Post-Mortem of Network/Safety Logic
│   ├── D3_findings_validation.md     # Verified Juice Shop Vulnerabilities
│   ├── D4_cost_observability.md      # Financial Audit & Token Math
│   ├── D4_langfuse_deep_dive.md      # Engineering Report on SDK Patching
│   └── D5_demo_walkthrough.md        # Script for Evaluator Presentation
├── evidence/                         # Logs & Trace Metadata
│   ├── langfuse_traces/              # Raw JSON Telemetry Data
│   └── snapshots/                    # RedAmon Project Export (ZIP)
├── findings/                         # Raw Scan Result Snippets
└── redamon/                          # The Patched Target Repository
```

## 🏆 Deliverables Matrix
| # | Deliverable | Technical Focus | Status |
|---|---|---|---|
| **D1** | [Architecture Analysis](docs/D1_architecture_analysis.md) | LangGraph, MCP, & State Machines | [COMPLETE] |
| **D2** | [Failure/Success Report](docs/D2_runtime_failure_success.md) | Network Isolation & Stealth Hallucination | [COMPLETE] |
| **D3** | [Findings Validation](docs/D3_findings_validation.md) | SQLi, IDOR, & Admin Takeover Proofs | [COMPLETE] |
| **D4** | [Cost & Observability](docs/D4_cost_observability.md) | Token Tax analysis via Langfuse | [COMPLETE] |
| **D4.5**| [Langfuse Deep Dive](docs/D4_langfuse_deep_dive.md) | Reverse-Engineering the SDK v4.0 Patch | [COMPLETE] |
| **D5** | [Live Demo Script](docs/D5_demo_walkthrough.md) | Execution Narrative for Evaluators | [COMPLETE] |
| **Final** | [Full Technical Report (PDF)](evidence/Securin_RedAmon_Report.pdf) | Compiled Analysis Deliverable | [READY] |

## 🚀 The Engineering Journey
1. **Infrastructure Recovery:** Fixed container network routing to enable agent-to-target communication.
2. **Core Patching:** Debugged and resolved a `TypeError` in the Langfuse integration to enable telemetry.
3. **Tactical Intervention:** Injected custom wordlists into the Kali sandbox to overcome minimized environment limits.
4. **Prompt Engineering:** Developed a "Nuclear Override" strategy to bypass passive stealth logic and force active exploitation.
