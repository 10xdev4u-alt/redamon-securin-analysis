---
Name: Prince Raj  
Year: 3rd Year, CSE  
Institution: Sri Venkateswara College of Engineering (SVCE)  
Project: RedAmon Deep Analysis (Securin AI Security Challenge)  
Date: March 13, 2026  
---

# D1: Comprehensive Architecture & Agent Communication Analysis

## 1. Executive Summary: The RedAmon Engine
RedAmon is a state-of-the-art offensive security autonomous agent built on the **LangGraph** framework. It leverages a **ReAct (Reasoning and Acting)** loop to bridge the gap between high-level LLM reasoning and low-level tactical tool execution. The system's core innovation lies in its decoupling: the "Brain" (Orchestrator) resides in a Python/FastAPI environment, while the "Hands" (Hacking Tools) are isolated in a specialized Kali Linux Docker sandbox. Communication between these layers is standardized via the **Model Context Protocol (MCP)**.

### System State Integrity
The finalized configuration, project parameters, and tool wave definitions used for the successful Juice Shop engagement are exported and available for review.
- **Snapshot Path:** `evidence/snapshots/Vuln_App_101_Snapshot.zip`
- **Utility:** This snapshot allows the evaluator to reconstruct the exact project environment, target scope, and LLM provider configurations.

## 2. Technical Topology & Network Isolation
The deployment architecture utilizes a multi-container Docker Compose stack to ensure process isolation and security.

```text
                                     +-----------------------+
                                     |   External Attacker   |
                                     |   (Web UI / CLI)      |
                                     +-----------+-----------+
                                                 |
                                                 | [WebSocket / JSON-RPC]
                                                 v
+-----------------------+            +-----------------------+            +-----------------------+
|   Persistence Layer   |            |   Orchestration Node  |            |   Execution Sandbox   |
|                       |            |   (The RedAmon Agent) |            |   (Kali Container)    |
|  +-----------------+  |            |  +-----------------+  |            |  +-----------------+  |
|  |  Neo4j Graph    | <------------ |  |  LangGraph Core | <------------ |  |  MCP Tool Srv   |  |
|  | (Attack Surface)|  |   [BOLT]   |  | (State Machine) |  |   [SSE]    |  | (Raw Binaries)  |  |
|  +-----------------+  |            |  +-----------------+  |            |  +-----------------+  |
|                       |            |          |            |            |          |            |
|  +-----------------+  |            |  +-----------------+  |            |  +-----------------+  |
|  |  Postgres SQL   | <------------ |  |  LiteLLM Proxy  | |            |  |  Naabu/Nmap/msf |  |
|  | (Checkpoints)   |  |   [REST]   |  | (Inference RT)  | |            |  |  Nuclei/sqlmap  |  |
|  +-----------------+  |            |  +-----------------+  |            |  +-----------------+  |
+-----------------------+            +-----------+-----------+            +-----------------------+
                                                 |
                                                 | [HTTPS / Tracing]
                                                 v
                                     +-----------------------+
                                     |   Observability RT    |
                                     |   (Langfuse Dashboard)|
                                     +-----------------------+
```

## 3. The LangGraph State Machine Deep-Dive
The agent's "Thinking" process is not linear; it is a cyclic directed graph. Every node in the graph is a Python function that consumes the current state and returns an updated one.

![LangGraph Basic ReAct Loop](diagrams/langgraph_basic_loop.png)
*Figure 1: The standard 2-step ReAct loop demonstrating the transition from Initialize -> Think -> Execute Tool -> Generate Response.*

### A. The Initialization Node
- **Logic:** Loads the `UserLlmProvider` settings from Postgres.
- **Guardrail Handshake:** Executes the `Target Guardrail` check. This node prevents the agent from targeting unauthorized public IPs. It resolves the target via reverse-DNS and checks against a blacklist of government and major tech domains.
- **Context Injection:** Queries Neo4j for existing nodes associated with the `project_id`. If findings already exist, they are injected into the LLM's context window to prevent duplicate tool calls.

### B. The ReAct Loop (Think -> Act -> Observe)
1. **The Think Node:** The Orchestrator constructs a prompt containing the **17,354-character System Instructions**. This includes the definition of all 10+ MCP tools and the 6-phase recon pipeline rules.
2. **The Decision Branch:** The LLM outputs a `json` block. If the `action` is `use_tool`, the graph transitions to the `execute_tool` node.
3. **The Execute Node:** This node is "Phase-Aware." It verifies if the requested tool (e.g., `sqlmap`) is allowed in the current phase (e.g., `informational`). If allowed, it initiates an MCP-SSE connection to the Kali container.

## 4. The Model Context Protocol (MCP) & Tool Handshaking
RedAmon uses MCP to standardize tool interaction. This solves the "Shell Escaping" nightmare common in older AI agents.

### Protocol Specification:
- **Transport:** Server-Sent Events (SSE) over HTTP.
- **Payload Structure:** 
  ```json
  {
    "method": "tools/call",
    "params": {
      "name": "execute_nuclei",
      "arguments": {
        "args": "-u http://172.18.0.8:3000 -tags sqli"
      }
    }
  }
  ```
- **Streaming Response:** The Kali container streams the raw stdout of the tool back to the agent. This allows the user to see "Live Terminal" output in the UI while the agent is still processing.

## 5. Persistence & Cross-Session Memory (EvoGraph)
RedAmon does not forget. It utilizes **EvoGraph** logic:
- **Short-term Memory:** The LangGraph `Checkpoint` system saves the entire message history to the `conversations` table in Postgres after every node transition.
- **Long-term Memory:** Neo4j stores the "Attack Surface." When the agent discovers a port, it creates an `(IP)-[:HAS_PORT]->(Port)` relationship. In future sessions, the agent queries the graph first:
  `MATCH (p:Port {number: 3000}) RETURN p`
  If data exists, it skips Nmap and moves straight to Nuclei.

![RedAmon Live Graph Map](../evidence/screenshots/redamon_ui/graph_map_initial.png)
*Figure 2: The Attack Surface Graph being dynamically populated in the Neo4j-backed UI.*

## 6. Security Analysis: Isolation & Escaping
- **Process Isolation:** The agent reasoning logic has NO access to the host's filesystem. It only interacts with the Kali sandbox via the MCP API.
- **Input Sanitization:** The use of structured JSON for tool arguments ensures that the LLM cannot perform a "Prompt Injection to Shell" attack against the orchestrator.
