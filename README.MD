# AI Incident Triage & MCP Runbook Agent

[![incident_ci](https://github.com/rma10000/ai-incident-triage-mcp/actions/workflows/incident_ci.yml/badge.svg)](https://github.com/rma10000/ai-incident-triage-mcp/actions/workflows/incident_ci.yml)

[![M8ven MCP](https://m8ven.ai/badge/mcp/rma10000-ai-incident-triage-mcp-1hv5cz?v=5ea385e79aee51338043debbde7fb81d)](https://m8ven.ai/mcp/rma10000-ai-incident-triage-mcp-1hv5cz?s=readme)

A local Model Context Protocol (MCP) triage service that receives payment alert webhooks, queries SQLite error logs, pulls markdown runbooks, and writes instant incident summaries (£0 runtime cost)
When a P1 alert fires during peak payment traffic, the first 10 minutes are usually spent jumping between Datadog logs, SQL queries, and markdown runbooks just to figure out what broke

## Why I Built This 

I built this lightweight Model Context Protocol (MCP) triage service to automate that first-response step: when an alert webhook arrives, it queries recent SQLite error logs, pulls the relevant remediation steps from `runbooks.md`, and generates a clean triage summary.

## Before and After 
A quick look at how automated context retrieval replaces manual incident scrambling during high-severity payment outages

* Before: A P1 alert (ERR_AUTH_TIMEOUT) fires during peak payment traffic, forcing on-call engineers to manually query SQL logs, search markdown runbooks, and piece together merchant impact under pressure

* After: The /webhook/alert endpoint automatically correlates the alert code with recent SQLite 504 events, attaches the matching remediation steps from runbooks.md, and writes a complete triage report to triage_report.txt in seconds

## System Design
![System Design](docs/aitriagesystemdesign.svg)

## How It Works
Incoming payment alerts move through a deterministic four-step retrieval pipeline backed by local SQLite logs and markdown runbooks

 1. **MCP Tool Discovery (`/mcp/tools`):** Exposes available diagnostic tools and schemas so external MCP clients know what context queries are available
 2. **Alert Webhook Ingestion (`/webhook/alert`):** Listens for incoming P1 payment alerts and extracts the error code and merchant context
 3. **SQL Log & Runbook Correlation (`triage_agent.py`):** Queries recent local SQLite rows for matching HTTP error codes and pulls the exact remediation steps from `runbooks.md`
 4. **Triage Summary Output (`triage_report.txt`):** Combines the correlated log events and runbook instructions into a formatted summary file ready for incident channels

## First Time Setup and Launch
Both the offline pytest suite and the simulated P1 alert runner execute completely locally with zero API keys required (£0 cost)
Press Ctrl+C once the simulated triage report prints to stop the local server

### Mac and Linux
```bash
git clone https://github.com/rma10000/ai-incident-triage-mcp.git
cd ai-incident-triage-mcp
python -m venv .venv
source .venv/bin/activate                           # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pytest -v                                 # Run unit tests
python triage_agent.py                              # Start the agent and trigger a simulated P1 alert (press Ctrl+C once complete)

```

### Windows Powershell

```powershell
git clone https://github.com/rma10000/ai-incident-triage-mcp.git
cd ai-incident-triage-mcp
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -v
python triage_agent.py

```


## Rerunning Later

### Mac & Linux

```bash
source .venv/bin/activate
python triage_agent.py
```
### Windows Powershell

```powershell
.venv\Scripts\Activate.ps1
python triage_agent.py
```


## Test Results


* MCP Tool Discovery (test_triage.py): Verifies /mcp/tools returns valid tool definitions and schemas (100% pass)
* Runbook Lookup (test_triage.py): Confirms payment error codes map accurately to runbooks.md remediation sections (100% pass)
* End-to-End Alert Correlation (test_triage.py): Tests simulated P1 webhook payloads against SQLite log matching and triage_report.txt generation (100% pass)

### Example Output
```text
=== Automated Incident Triage Summary (P1) ===
Alert Code: ERR_AUTH_TIMEOUT
Correlated Log Events Found: 2
 - [auth-gateway] HTTP 504 | Merchant: merch_uk_01 | Upstream scheme timeout after 3000ms
 - [auth-gateway] HTTP 504 | Merchant: merch_uk_01 | Upstream scheme timeout after 3010ms

--- Recommended Runbook Action ---
## ERR_AUTH_TIMEOUT
- **Symptom**: High latency or HTTP 504 timeouts from upstream card scheme gateway.
- **Triage Action**: Query `incident_logs` for `status_code = 504` over the last 15 minutes and verify retry queue depth
- **Remediation**: Enable circuit-breaker fallback routing and notify merchant technical contacts if error rate exceeds 5%

Report saved to triage_report.txt
Task complete. Press Ctrl+C to stop server
```
https://github.com/rma10000/ai-incident-triage-mcp/blob/main/docs/triagereportrun.png?raw=true

## Engineering Trade Offs
Key architectural choices made to prioritize speed, reliability, and zero external dependencies during live incidents

* Deterministic retrieval over live LLM calls: Uses rule-based SQL queries and markdown parsing instead of an external LLM API, ensuring zero hallucinations during P1 incidents and £0 runtime cost
* Extensible LLM synthesis: Keeps the core retrieval layer decoupled so an optional OpenAI or Anthropic wrapper can be plugged in later to draft customer-facing status updates without touching the triage logic

## Project Structure 
Repository layout covering the MCP server, markdown runbooks, automated tests, and CI workflow

```diff
@@  ai-incident-triage-mcp/ @@

  
  ├── .github/workflows/           # Automated pytest CI pipeline
+ ├── triage_agent.py              # MCP Discovery endpoint, alert webhook and SQLite correlation logic
+ ├── runbooks.md                  # Structured markdown remediation guides for gateway timeouts, DB lock and 401 webhook errors
+ ├── test_triage.py               # Unit and integration test suite
+ ├── requirements.txt             # Python dependencies
  ├── docs/ #System Design diagram 
  └── README.md
```


