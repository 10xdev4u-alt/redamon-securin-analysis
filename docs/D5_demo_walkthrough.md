# D5: Live Demo & Walkthrough Script

## 1. Introduction (2 Minutes)
- **The Pitch:** "Today we are analyzing RedAmon, an autonomous offensive security agent. Most people just run the tool; we dissected the engine, fixed its core observability, and manually remediated network isolation to prove its full potential."
- **Key Highlight:** Mention that we patched the Langfuse integration live during deployment to ensure 100% data integrity for cost analysis.

## 2. Architecture Walkthrough (3 Minutes)
- **Diagram Reference:** Open `docs/D1_architecture_analysis.md`.
- **The "Who Calls Who":** Explain the decoupling of the "Brain" (Orchestrator) and the "Hands" (Kali Sandbox) via the Model Context Protocol (MCP).
- **Visual Proof:** Show **Figure 2: The Attack Surface Graph** from D1.
- **Persistence:** Briefly show the Neo4j dashboard. Point out how nodes are created automatically as the agent thinks.

## 3. The "Battle Scars" - Failure & Recovery (4 Minutes)
- **The Network Bug:** Explain how the agent initially failed because it couldn't "see" the target across Docker networks.
- **The "Stealth" Paradox:** Show how the agent's internal safety rules actually caused it to miss vulnerabilities, requiring our "Nuclear Override" prompt.
- **Visual Proof:** Show **Figure: Early Exit Failure** from D2.
- **Manual Intervention:** Highlight the injection of wordlists into the Kali sandbox—proving that a security analyst is still needed to provide the right "ammunition" for the AI.

## 4. Findings & Evidence (4 Minutes)
- **Juice Shop Demo:** Show the SQLmap execution trace. Point out the login bypass against `admin@juice-sh.op`.
- **Visual Proof:** Show **Figure 1: Visual representation of the autonomous attack chain** from D3.
- **IDOR Proof:** Explain the session storage manipulation that allowed accessing other users' baskets.
- **Neo4j View:** Show the final Attack Surface Graph populated with Critical and High severity findings.

## 5. Cost & Observability (2 Minutes)
- **Langfuse View:** Show the trace timeline.
- **Visual Proof:** Show **Figure 3 and 4** from D4.
- **The "Token Tax":** Explain why every "Thought" costs 25k tokens.
- **ROI:** Conclude with the fact that finding a critical SQLi bug cost less than a single cent ($0.007).

## 6. Conclusion
- RedAmon is an incredible force multiplier for reconnaissance and structured data gathering.
- It excels at tool orchestration but requires a skilled analyst to bridge environmental gaps (networking, wordlists, and prompt safety).
- **Final Verdict:** Modern Red Teaming is moving from "Manual Execution" to "Autonomous Orchestration Management."
