# 🛡️ Agentic SOC Analyst

> An autonomous AI-powered Security Operations Center analyst that queries Azure Log Analytics, hunts threats using GPT, and responds to high-confidence incidents — including automated VM isolation via Microsoft Defender for Endpoint.

![Python](https://img.shields.io/badge/Python-3.11+-blue?style=flat-square&logo=python)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?style=flat-square&logo=openai)
![Azure](https://img.shields.io/badge/Azure-Log_Analytics-0078D4?style=flat-square&logo=microsoftazure)
![Defender](https://img.shields.io/badge/Microsoft-Defender_for_Endpoint-0078D4?style=flat-square&logo=microsoft)

---

## What This Is

A fully agentic SOC analyst that replaces hours of manual log investigation with a single natural language query. The agent decides where to look, queries the right Azure log tables, analyzes the results with GPT, identifies threats, and — with your confirmation — can isolate compromised VMs directly through the Microsoft Defender API.

**Example interaction:**

```
> I'm worried that windows-target-1 might have been maliciously logged into in the last few days

[Agent] Validating tables and fields...
[Agent] Querying DeviceLogonEvents for windows-target-1 (72hr window)...
[Agent] 847 record(s) returned.
[Agent] Initiating cognitive threat hunt against target logs...
[Agent] Cognitive hunt complete. Took 14.3 seconds and found 3 potential threat(s)!

[!] High confidence threat detected on host: windows-target-1
    Suspicious logon from anomalous IP 185.220.101.x outside business hours
    Would you like to isolate this VM? (yes/no): yes
[+] VM successfully isolated.
```

---

## Architecture

```
Natural Language Query (user input)
        │
        ▼
┌─────────────────────┐
│  PROMPT_MANAGEMENT  │  ← Structures user intent into agent context
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  EXECUTOR           │  ← GPT determines WHERE and HOW to search
│  get_query_context  │  ← Returns: table, fields, device, timerange
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  GUARDRAILS         │  ← Validates table + field allowlist
│  validate_tables    │  ← Validates selected model
│  validate_model     │  ← Hard exits on any violation
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  EXECUTOR           │  ← Queries Azure Log Analytics Workspace
│  query_log_analytics│  ← KQL query with dynamic parameters
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  MODEL_MANAGEMENT   │  ← Counts tokens, selects appropriate model
│  choose_model       │  ← Respects rate limits + cost tiers
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  EXECUTOR           │  ← GPT analyzes logs for threats
│  hunt               │  ← Returns findings with confidence scores
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  RESPONSE ENGINE    │  ← High confidence = offer VM isolation
│  quarantine_vm      │  ← Calls Microsoft Defender for Endpoint API
└─────────────────────┘
```

---

## Security Design

This agent was built with strict security guardrails that prevent misuse and runaway behavior:

### Table & Field Allowlist (`GUARDRAILS.py`)

The agent can **only** query pre-approved Azure log tables and fields. Any table or field not on the allowlist causes an immediate hard exit. No exceptions.

| Allowed Table | Purpose |
|---------------|---------|
| `DeviceProcessEvents` | Process execution monitoring |
| `DeviceNetworkEvents` | Network connection analysis |
| `DeviceLogonEvents` | Authentication & logon tracking |
| `DeviceFileEvents` | File creation/modification detection |
| `DeviceRegistryEvents` | Registry change monitoring |
| `AzureNetworkAnalytics_CL` | NSG flow log analysis |
| `AzureActivity` | Azure control plane activity |
| `SigninLogs` | Azure AD sign-in monitoring |
| `AlertInfo` / `AlertEvidence` | Defender alert correlation |

### Model Allowlist

Only approved OpenAI models can be used. Each model has defined token limits, cost per million tokens, and rate limit tiers — the agent automatically selects the most appropriate model based on log volume.

### Human-in-the-Loop Isolation

VM isolation is **never automatic**. The agent always prompts for explicit confirmation before calling the Defender isolation API. This is a deliberate design choice — autonomous isolation without human approval is a safety anti-pattern in production SOC environments.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| LLM | OpenAI GPT-4.1 / GPT-4.1-nano (dynamic selection) |
| Log Source | Azure Log Analytics Workspace (KQL) |
| Auth | Azure DefaultAzureCredential |
| Response Action | Microsoft Defender for Endpoint API |
| Guardrails | Custom allowlist validation (tables, fields, models) |
| Token Management | tiktoken — cost-aware model selection |

---

## Prerequisites

- Python 3.11+
- Azure subscription with Log Analytics Workspace
- Microsoft Defender for Endpoint (for VM isolation)
- OpenAI API key
- Azure CLI installed and authenticated (`az login`)

---

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/Tyler9912/agentic-soc-analyst.git
cd agentic-soc-analyst

# 2. Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\Activate.ps1       # Windows PowerShell

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure credentials
cp _keys.example.py _keys.py
# Edit _keys.py and add your OpenAI API key + Log Analytics Workspace ID

# 5. Authenticate to Azure
az login

# 6. Run the agent
python _main.py
```

---

## Project Structure

```
agentic-soc-analyst/
├── _main.py              # Entry point — orchestrates the full agent loop
├── EXECUTOR.py           # Query engine — Log Analytics + Defender API calls
├── GUARDRAILS.py         # Security controls — table/field/model allowlists
├── MODEL_MANAGEMENT.py   # Token counting, cost estimation, model selection
├── PROMPT_MANAGEMENT.py  # System prompts, user prompt construction
├── UTILITIES.py          # Display helpers, context sanitization
├── _threats.jsonl        # Threat pattern reference data
├── _keys.example.py      # Credential template (safe to commit)
├── requirements.txt
└── .gitignore            # _keys.py is permanently excluded
```

---

## How It Works

### 1. Natural Language → Query Context
The user describes what they want to investigate in plain English. GPT interprets the request and returns a structured query context:
```json
{
  "table_name": "DeviceLogonEvents",
  "fields": "TimeGenerated, AccountName, DeviceName, RemoteIP",
  "device_name": "windows-target-1",
  "time_range_hours": 72,
  "about_individual_host": true
}
```

### 2. Guardrail Validation
Every table name and field is checked against the allowlist before any query is executed. This prevents prompt injection attacks from redirecting the agent to unauthorized data sources.

### 3. Log Analytics Query
The agent builds and executes a KQL query against Azure Log Analytics, returning structured log records for the specified timeframe and device.

### 4. Cognitive Threat Hunt
Log records are passed to GPT with a specialized threat hunting system prompt. The model analyzes patterns and returns findings with titles, descriptions, and confidence levels (low/medium/high).

### 5. Automated Response
For high-confidence threats on individual hosts, the agent offers VM isolation via the Microsoft Defender for Endpoint API — with mandatory human confirmation before execution.

---

## Roadmap

- [ ] User account disable response action (Azure AD)
- [ ] NSG rule modification for network-based threats
- [ ] Slack/Teams alerting integration
- [ ] Multi-host correlation analysis
- [ ] Automated incident ticket creation (ServiceNow/Jira)
- [ ] Integration with Security RAG for contextual ATT&CK mapping

---

## Related Projects

- **[Security RAG](https://github.com/Tyler9912/security-rag)** — queryable knowledge base covering MITRE ATT&CK, NIST CSF, and NIST SP 800-53. Planned integration to provide ATT&CK context for agent findings.
- **[LLM Red Team Evaluator](https://github.com/Tyler9912/llm-redteam)** — adversarial testing framework used to benchmark LLM security systems.

---

## ⚠️ Responsible Use

This tool is designed for use against infrastructure you own or have explicit written authorization to test. The VM isolation capability calls production Microsoft Defender APIs and will isolate real machines. Always test in a non-production environment first.

---

*Part of a security engineering portfolio focused on AI-powered defensive security systems.*
