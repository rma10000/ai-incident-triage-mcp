# AI Incident Triage & MCP Runbook Agent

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

<svg class="light" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 693 600" width="693" height="600" id="mc282c9__root" data-diagram-type="ascii"><style>.mercat text{font-family:'Google Sans',Roboto,Arial,sans-serif;fill:var(--m-text);dominant-baseline:central}.mercat .m-node .m-shape{fill:var(--m-node-fill);stroke:var(--m-node-stroke);stroke-width:1.5px}.mercat .m-edge .m-path{fill:none;stroke:var(--m-line);stroke-width:1.5px}.mercat .m-note .m-shape{fill:var(--m-note-fill);stroke:var(--m-note-stroke);stroke-width:1px}.mercat .m-note .m-label{fill:var(--m-note-text)}.mercat .t-heading{font-size:14px;font-weight:600}.mercat .t-label{font-size:13px;font-weight:500}#mc282c9__root{--m-bg:#ffffff;--m-text:#1f1f1f;--m-line:#80868b;--m-node-fill:#f8f9fa;--m-node-stroke:#747775;--m-note-fill:#fef9e7;--m-note-stroke:#f39c12;--m-note-text:#1f1f1f}#mc282c9__root.dark{--m-bg:#1f1f1f;--m-text:#e3e3e3;--m-line:#ababab;--m-node-fill:#2d2e30;--m-node-stroke:#8e918f;--m-note-fill:#69550d;--m-note-stroke:#f39c12;--m-note-text:#e3e3e3}#mc282c9__root .outer-box{fill:var(--m-text);stroke:var(--m-node-stroke);stroke-width:1.75px;fill-opacity:0.06}#mc282c9__root .rect-pill,#mc282c9__root .stadium-pill{fill:var(--m-bg);stroke:var(--m-node-stroke);stroke-width:1.5px}#mc282c9__root .header-text{fill:var(--m-text);font-size:14px;font-weight:600;white-space:pre}#mc282c9__root .label-text{fill:var(--m-text);font-size:13px;font-weight:500;white-space:pre}#mc282c9__root .arrow-line,#mc282c9__root .bus-line{fill:none;stroke:var(--m-line);stroke-width:1.5px;stroke-linecap:round;stroke-linejoin:round}#mc282c9__root .annotation-text{fill:var(--m-text);font-size:12px;font-weight:500;white-space:pre}#mc282c9__root text{font-family:Google Sans Mono, Roboto Mono, monospace}</style><g class="mercat mercat-ascii"><defs><marker id="mc282c9__mk-arrow" refX="9.45" refY="3.4" markerWidth="10.8" markerHeight="6.8" markerUnits="userSpaceOnUse" orient="auto-start-reverse"><path d="M 0 0 L 10.8 3.4 L 0 6.8 Z" class="m-marker" fill="var(--m-line)" stroke="none"/></marker></defs><g class="m-node shape outer cluster" id="mc282c9__node__n0" data-role="step"><rect x="15" y="124" width="365.5" height="176" class="m-shape outer-box"/><text x="193.5" y="168" class="m-label t-heading header-text" text-anchor="middle">triage_agent.py (Local MCP Server)</text><text x="193.5" y="190" class="m-label t-heading header-text" text-anchor="middle">1. Reads alert code from webhook</text><text x="193.5" y="212" class="m-label t-heading header-text" text-anchor="middle">2. Queries SQLite incident_logs</text><text x="193.5" y="234" class="m-label t-heading header-text" text-anchor="middle">3. Finds matching header in runbooks.md</text><text x="193.5" y="256" class="m-label t-heading header-text" text-anchor="middle">4. Writes formatted triage_report.txt</text></g><g class="m-node shape outer cluster" id="mc282c9__node__n1" data-role="step"><rect x="440" y="124" width="238" height="110" class="m-shape outer-box"/><text x="554.75" y="157" class="m-label t-heading header-text" text-anchor="middle">MCP Client (Optional)</text><text x="554.75" y="179" class="m-label t-heading header-text" text-anchor="middle">Reads available tools</text><text x="554.75" y="201" class="m-label t-heading header-text" text-anchor="middle">&amp; input schemas</text></g><g class="m-node shape outer cluster" id="mc282c9__node__n2" data-role="step"><rect x="15" y="344" width="136" height="110" class="m-shape outer-box"/><text x="78.75" y="377" class="m-label t-heading header-text" text-anchor="middle">SQLite DB</text><text x="78.75" y="399" class="m-label t-heading header-text" text-anchor="middle">(Recent 504</text><text x="78.75" y="421" class="m-label t-heading header-text" text-anchor="middle">&amp; 401 logs)</text></g><g class="m-node shape outer cluster" id="mc282c9__node__n3" data-role="step"><rect x="202" y="344" width="178.5" height="110" class="m-shape outer-box"/><text x="287" y="377" class="m-label t-heading header-text" text-anchor="middle">runbooks.md</text><text x="287" y="399" class="m-label t-heading header-text" text-anchor="middle">(Symptom, Triage,</text><text x="287" y="421" class="m-label t-heading header-text" text-anchor="middle">&amp; Remediation)</text></g><g class="m-node shape inner" id="mc282c9__node__n4" data-role="step"><rect x="17" y="15" width="234" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="134" y="25" class="m-label t-label label-text" text-anchor="middle">Upstream Payment Failure</text></g><g class="m-node shape inner" id="mc282c9__node__n5" data-role="step"><rect x="25.5" y="37" width="480.5" height="20" rx="10" ry="10" class="m-shape stadium-pill"/><text x="265.75" y="47" class="m-label t-label label-text" text-anchor="middle">e.g. payment-webhook-reconciler sees repeated HTTP 504s</text></g><g class="m-node shape inner" id="mc282c9__node__n6" data-role="step"><rect x="102" y="521" width="174.5" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="189.25" y="531" class="m-label t-label label-text" text-anchor="middle">triage_report.txt</text></g><g class="m-edge" id="mc282c9__edge__n1__n0__0" data-role="connector"><line x1="440" y1="157" x2="381.85" y2="157" class="m-path arrow-line" marker-end="url(#mc282c9__mk-arrow)"/></g><g class="m-edge" id="mc282c9__edge__pt__pt__0" data-role="connector"><line x1="78.75" y1="487" x2="376.25" y2="487" class="m-path bus-line"/></g><g class="m-edge" id="mc282c9__edge__n0__n2__0" data-role="connector"><line x1="78.75" y1="300" x2="78.75" y2="342.65" class="m-path arrow-line" marker-end="url(#mc282c9__mk-arrow)"/></g><g class="m-edge" id="mc282c9__edge__n2__pt__0" data-role="connector"><line x1="78.75" y1="454" x2="78.75" y2="487" class="m-path bus-line"/></g><g class="m-edge" id="mc282c9__edge__n5__n0__0" data-role="connector"><line x1="129.75" y1="57" x2="129.75" y2="122.65" class="m-path arrow-line" marker-end="url(#mc282c9__mk-arrow)"/></g><g class="m-edge" id="mc282c9__edge__pt__n6__0" data-role="connector"><line x1="206.25" y1="487" x2="206.25" y2="519.65" class="m-path arrow-line" marker-end="url(#mc282c9__mk-arrow)"/></g><g class="m-edge" id="mc282c9__edge__n0__n3__0" data-role="connector"><line x1="274.25" y1="300" x2="274.25" y2="342.65" class="m-path arrow-line" marker-end="url(#mc282c9__mk-arrow)"/></g><g class="m-node m-note" id="mc282c9__note__a0" data-role="annotation"><text x="151" y="91" class="m-label t-label annotation-text" text-anchor="start">POST /webhook/alert</text></g><g class="m-node m-note" id="mc282c9__note__a1" data-role="annotation"><text x="329.5" y="91" class="m-label t-label annotation-text" text-anchor="start">(Alert Code: ERR_AUTH_TIMEOUT)</text></g><g class="m-node m-note" id="mc282c9__note__a2" data-role="annotation"><text x="397.5" y="179" class="m-label t-label annotation-text" text-anchor="start">GET</text></g><g class="m-node m-note" id="mc282c9__note__a3" data-role="annotation"><text x="389" y="201" class="m-label t-label annotation-text" text-anchor="start">/mcp/</text></g><g class="m-node m-note" id="mc282c9__note__a4" data-role="annotation"><text x="389" y="223" class="m-label t-label annotation-text" text-anchor="start">tools</text></g><g class="m-node m-note" id="mc282c9__note__a5" data-role="annotation"><text x="40.5" y="553" class="m-label t-label annotation-text" text-anchor="start">(Ready to paste into incident chat or hand off</text></g><g class="m-node m-note" id="mc282c9__note__a6" data-role="annotation"><text x="49" y="575" class="m-label t-label annotation-text" text-anchor="start">to ops-approval-orchestrator for sign-off)</text></g></g></svg>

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
  └── README.md
```


