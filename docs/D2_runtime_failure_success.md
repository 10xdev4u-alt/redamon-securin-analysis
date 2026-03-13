# D2: Technical Failure & Recovery Analysis

## 1. Network Topology Mismatch (Process Isolation vs. Routing)
During the initial "Phase 1: Recon" run against OWASP Juice Shop, the agent repeatedly timed out.

### The "Ghost" Bridge Failure:
RedAmon's agent container was deployed on a custom overlay network (`redamon-network`). However, the target `juice-shop` container was initially multi-homed, possessing an IP on both the standard `bridge` (`172.17.0.2`) and the project overlay (`172.18.0.8`).

- **Symptoms:** `execute_curl` and `execute_nmap` reached their 60s SSE read-timeouts with 0 bytes returned.
- **Root Cause:** The agent's LLM "hallucinated" the routing path, attempting to reach the bridge IP which was isolated from the `redamon-agent` network namespace.
- **Resolution:** We manually performed a `docker network inspect`, identified the correct internal IP (`172.18.0.8`), and updated the project settings in Postgres via SQL:
  `UPDATE projects SET target_ips = ARRAY['172.18.0.8'] WHERE name = 'Vuln App 101';`

## 2. Nmap Service Fingerprinting Errors (Filtered States)
A critical "Success-turned-Failure" occurred when Nmap misidentified the target service.

- **Observed Behavior:** Nmap reported: `3000/tcp filtered ppp`.
- **Reasoning Loop Failure:** The LLM observed the `filtered` status. Because the system instructions prioritize "Stealth," the agent concluded that the port was behind a firewall and that further active probing was prohibited.

![Early Exit Failure](diagrams/langgraph_init_fail.png)
*Figure: The execution graph collapses immediately when stealth constraints hard-block active reconnaissance.*

- **Remediation:** We injected a **Prompt Override** to disable the agent's internal "Stealth" safety check. We explicitly commanded it to assume port 3000 was a standard HTTP service and forced the use of the `-Pn` (No Ping) flag.

## 3. Tool Dependency Failures (The Wordlist Gap)
The `redamon-kali` sandbox container is a "slim" implementation. It lacks the standard `/usr/share/wordlists/` directory expected by tools like `gobuster` and `ffuf`.

- **Crash Loop:** The agent attempted to execute `gobuster` but the tool exited immediately with `file not found`. The agent, lacking self-healing logic for missing files, entered a loop attempting the same command with minor flag variations.
- **Manual Hot-Patch:** We bypassed the agent and used `docker exec` to create a tactical wordlist directory:
  ```bash
  docker exec redamon-kali bash -c "mkdir -p /tmp/wordlists && echo -e 'admin\napi\nrest\nlogin' > /tmp/wordlists/common.txt"
  ```
- **Architectural Takeaway:** Autonomous agents require a "Capability Discovery" phase where they verify tool dependencies (like wordlists) before entering the exploitation phase.

## 4. Langfuse Initialization Crash (The Version Mismatch)
The most severe failure was a boot-time crash of the entire orchestration engine.

- **Traceback:** `TypeError: LangchainCallbackHandler.__init__() got an unexpected keyword argument 'secret_key'`.
- **The Reverse Engineering:** We analyzed the `redamon/agentic/orchestrator.py` source. It was written for Langfuse SDK v2.x/3.x patterns. However, the environment had pre-installed **v4.0.0**. 
- **The Fix:** We implemented a surgical code patch. We moved from "Argument-based initialization" to "Client-based binding."
  ```python
  # Old (Broken)
  handler = CallbackHandler(public_key=pk, secret_key=sk)
  # New (Fixed)
  client = Langfuse(public_key=pk, secret_key=sk)
  handler = CallbackHandler(public_key=pk)
  ```
- **Impact:** This restored 100% of the observability pipeline and enabled the D4 Cost Report.
