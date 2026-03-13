# D1: Architecture & Agent Communication Analysis

## 1. Agent Architecture Map

```text
[ TARGET: localhost:3090 ]
           |
           v
+-----------------------------------------------------------------------+
|                         RECON ORCHESTRATOR (Port 8010)                |
|  (Controls the lifecycle of the 6-Phase Reconnaissance Pipeline)      |
+-----------------------------------------------------------------------+
           |
           |  1. Domain Discovery (WHOIS, Subdomains, DNS)
           |  2. Port Scanning (Naabu)
           |  3. HTTP Probing (Httpx + Wappalyzer)
           |  4. Resource Enum (Katana + GAU)
           |  5. Vuln Scanning (Nuclei + MITRE Enrichment)
           |  6. Secret Hunting (GitHub Secret Hunt)
           v
+---------------------------+          +--------------------------------+
|      NEO4J DATABASE       | <------> |        POSTGRES DATABASE       |
|  (Attack Surface Graph)   |          |    (Project & User Settings)   |
+-------------^-------------+          +--------------------------------+
              |
              | (Data feeds into the Agent)
              v
+-----------------------------------------------------------------------+
|                       AI PENTEST AGENT (LangGraph)                    |
|                                                                       |
|   [ WORKING MEMORY ] <--- (EvoGraph) ---> [ LONG-TERM MEMORY ]        |
|   (In-Memory State)                        (Neo4j Persistence)        |
|                                                                       |
|      +---------------------------------------------------------+      |
|      |  REACT LOOP: Thought -> Action (MCP Tools) -> Output    |      |
|      +----------------------------+----------------------------+      |
|                                   |                                   |
|             +---------------------+---------------------+             |
|             |                     |                     |             |
+-------------v---------------------v---------------------v-------------+
|    [ MCP TOOLS ]           [ LITELLM PROXY ]        [ LANGFUSE ]      |
| (Metasploit, Hydra,       (Unified LLM Access)    (Trace & Cost       |
|  Nmap, Search)                                      Observability)    |
+-----------------------------------------------------------------------+
```

## 2. Component Analysis

| Component | Role | Technology | Implementation |
|---|---|---|---|
| **Recon Orchestrator** | Manages the 6-phase static recon pipeline | FastAPI / Docker | `recon_orchestrator/` |
| **Agent Orchestrator** | Dynamic ReAct agent for exploitation | LangGraph / Python | `agentic/orchestrator.py` |
| **Attack Surface Graph** | Stores structural target data | Neo4j | `graph_db/neo4j_client.py` |
| **EvoGraph** | Stores behavioral agent history (Memory) | Neo4j / LangGraph | `agentic/state.py` |
| **MCP Toolset** | Sandbox for offensive tool execution | Docker / MCP | `kali-sandbox/` |

## 3. Agent Communication & State Flow

RedAmon utilizes **LangGraph** to maintain a stateful conversation during the exploitation phase.

### LangGraph State Schema (`AgentState`)
- **`messages`**: Standard LangChain message history.
- **`current_phase`**: Tracks progression (Informational -> Exploitation -> Post-Exploitation).
- **`todo_list`**: An LLM-managed list of tasks.
- **`execution_trace`**: A history of every `Thought -> Tool -> Output` iteration.
- **`chain_memory`**: (EvoGraph) Structured accumulation of findings, failures, and decisions.

### Communication Loop
1. **Think**: The agent analyzes the current Neo4j graph and state to decide the next action.
2. **Act**: The agent selects an MCP tool (e.g., `metasploit_exploit`) and executes it in the `kali-sandbox`.
3. **Observe**: The output is captured, summarized, and injected back into the `AgentState`.
4. **Persist**: The decision and result are asynchronously written to the **EvoGraph** in Neo4j.

## 4. Dual-Memory Architecture (EvoGraph)

RedAmon distinguishes between "what exists" (Recon) and "what was done" (EvoGraph).

- **Short-Term Memory**: Stored in `MemorySaver` (in-memory) checkpoints. Allows the agent to resume sessions after approval or interruption.
- **Long-Term Memory**: Stored in Neo4j. The agent can query prior `AttackChain` nodes to see which exploits worked on similar targets in previous projects, enabling **cross-session learning**.

## 5. Observability Bridge (Langfuse)

We have surgically integrated **Langfuse** into the `AgentOrchestrator` to capture:
- **Traces**: Full visualization of the LangGraph node transitions.
- **Costs**: Accurate token usage and USD cost per LLM call.
- **Latency**: Time spent in the "Think" phase vs. "Tool Execution".
