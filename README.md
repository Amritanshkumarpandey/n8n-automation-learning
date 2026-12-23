# n8n Automation & AI Agents — Portfolio

**Author:** Amritansh Kumar Pandey  
**Platform:** n8n (Workflow Automation, API Integration & AI Agents)  
**Program:** n8n Academy Foundations Program (**N8N101**, **N8N102**, **N8N103**) + Custom AI Agent (**Rivet**)

Hands-on **AI Agents**, **API Integration Pipelines**, and **Workflow Automations** built with **n8n** — including a production-style **Sales Desk AI Agent (Rivet)** and all workflows from the **n8n Academy** courses (**N8N101**, **N8N102**, **N8N103**).

---

## Featured Project: Rivet — Sales Desk AI Agent

**Rivet** is an AI-powered sales desk assistant built for **Buchholz Industrial** using n8n's Agent Builder (`anthropic/claude-sonnet-5-5`). It answers sales team questions about **customers, orders, stock, and products** directly in **Slack** and **n8n Chat** using live company systems.

- **MCP Servers (`streamableHttp`):** Connected to `Buchholz catalog` and `Buchholz support` with read/write permission controls (`read: always_allow`, `write: require_approval`)
- **Tools & Data:** Logs sales rep requests into an **n8n Data Table** (`Rep requests`) and calls a **Delivery estimate** sub-workflow
- **Memory & Guardrails:** Built-in n8n memory, prompt caching, web search disabled (zero hallucination), and budget caps (`$40/month`, `$2/session`)
- **Links:** [Rivet README](./04-Rivet-Sales-Desk-AI-Agent/README.md) · [Agent Config (`rivet_agent.json`)](./04-Rivet-Sales-Desk-AI-Agent/rivet_agent.json)

![Rivet Agent Overview](./04-Rivet-Sales-Desk-AI-Agent/assets/rivet.png)

![Rivet Capabilities](./04-Rivet-Sales-Desk-AI-Agent/assets/capabilities.png)

![Rivet Chat Demo](./04-Rivet-Sales-Desk-AI-Agent/assets/rivet-demo.png)

![Rivet Slack Demo](./04-Rivet-Sales-Desk-AI-Agent/assets/rivet-slack-demo.png)

---

## n8n Academy Courses & Workflows

| Course | Section / Project | Key Concepts & Nodes | Docs | Workflow |
| :--- | :--- | :--- | :--- | :--- |
| **N8N101:** Essentials — Your First Workflows | **Section 1 — Academy Registration** | Manual Trigger, HTTP Request (`GET`), Query Parameters, Header Auth | [README](./01-N8N101-Foundation-Certification/Section-1-n8n-Foundations/README.md) | [JSON](./01-N8N101-Foundation-Certification/Section-1-n8n-Foundations/academy_registration.json) |
| **N8N101:** Essentials — Your First Workflows | **Section 2 — Sales Data Pipeline** | Split Out, Set expressions, IF branching, Summarize by region, Rename Keys, CSV Binary Upload | [README](./01-N8N101-Foundation-Certification/Section-2-Sales-Data-Pipeline/README.md) | [JSON](./01-N8N101-Foundation-Certification/Section-2-Sales-Data-Pipeline/sales_data_pipeline.json) |
| **N8N102:** Integrations — APIs & Connected Workflows | **Section 1 — API Integration Pipeline** | HTTP Pagination (`$pageCount + 1`), Parallel Calls, Merge Enrichment, Aggregate, `IF` + `Filter`, `Split In Batches`, Switch + Fallback | [README](./02-N8N102-API-Integration-Pipeline/Section-1-API-Integration-Pipeline/README.md) | [JSON](./02-N8N102-API-Integration-Pipeline/Section-1-API-Integration-Pipeline/api_integration_pipeline.json) |
| **N8N103:** In Practice — AI, Testing & Best Practices | **Section 1 — AI Feedback Pipeline** | Basic LLM Chain, Multi-Model Groq (`20b` + `120b`), Structured Output Parser, `Retry On Fail`, Set Mapping | [README](./03-N8N103-In-Practice/Section-1-Feedback-Pipeline/README.md) | [JSON](./03-N8N103-In-Practice/Section-1-Feedback-Pipeline/feedback_pipeline.json) |
| **N8N103:** In Practice — AI, Testing & Best Practices | **Section 1 — Customer Service AI Agent** | Chat Trigger, AI Agent, Groq LLM, 3 HTTP Request Tools (`$fromAI`), System Prompt & Tool Descriptions | [README](./03-N8N103-In-Practice/Section-1-Feedback-Agent/README.md) | [JSON](./03-N8N103-In-Practice/Section-1-Feedback-Agent/feedback_agent.json) |

---

## Workflow Previews

### N8N101 — Section 1: Academy Registration
![N8N101 Section 1 Workflow](./01-N8N101-Foundation-Certification/Section-1-n8n-Foundations/workflow-architecture.png)

### N8N101 — Section 2: Sales Data Pipeline
![N8N101 Section 2 Workflow](./01-N8N101-Foundation-Certification/Section-2-Sales-Data-Pipeline/assets/workflow-architecture.png)

![Regional Sales Investment Analysis](./01-N8N101-Foundation-Certification/Section-2-Sales-Data-Pipeline/assets/regional-sales-investment-analysis.png)

### N8N102 — Section 1: API Integration Pipeline
![N8N102 Section 1 Workflow](./02-N8N102-API-Integration-Pipeline/Section-1-API-Integration-Pipeline/workflow-architecture.png)

### N8N103 — Section 1: AI Feedback Pipeline
![N8N103 Feedback Pipeline Workflow](./03-N8N103-In-Practice/Section-1-Feedback-Pipeline/workflow-architecture.png)

### N8N103 — Section 1: Customer Service AI Agent
![N8N103 Customer Service AI Agent Workflow](./03-N8N103-In-Practice/Section-1-Feedback-Agent/workflow-architecture.png)

---

## Repository Structure

```text
n8n-automation-learning/
├── LICENSE
├── README.md
├── 01-N8N101-Foundation-Certification/
│   ├── Section-1-n8n-Foundations/
│   │   ├── README.md
│   │   ├── academy_registration.json
│   │   └── workflow-architecture.png
│   └── Section-2-Sales-Data-Pipeline/
│       ├── README.md
│       ├── sales_data_pipeline.json
│       └── assets/
│           ├── README.md
│           ├── regional-sales-investment-analysis.png
│           ├── sendreport-success-response.jpeg
│           └── workflow-architecture.png
├── 02-N8N102-API-Integration-Pipeline/
│   └── Section-1-API-Integration-Pipeline/
│       ├── README.md
│       ├── api_integration_pipeline.json
│       └── workflow-architecture.png
├── 03-N8N103-In-Practice/
│   ├── Section-1-Feedback-Pipeline/
│   │   ├── README.md
│   │   ├── feedback_pipeline.json
│   │   └── workflow-architecture.png
│   └── Section-1-Feedback-Agent/
│       ├── README.md
│       ├── feedback_agent.json
│       └── workflow-architecture.png
└── 04-Rivet-Sales-Desk-AI-Agent/
    ├── README.md
    ├── rivet_agent.json
    └── assets/
        ├── capabilities.png
        ├── rivet-demo.png
        ├── rivet-slack-demo.png
        └── rivet.png
```

---

## Core Skills Demonstrated

- **AI Agents & LLMs:** n8n AI Agent Builder (`Claude Sonnet 5.5`), LangChain AI Agent & LLM Chains (`Groq`), MCP Servers, Structured Output Parser, `$fromAI()` tool calling, Memory & Cost Guardrails
- **API Integration:** REST `GET`/`POST`, Header Authentication, built-in HTTP pagination (`$pageCount + 1`), parallel API calls, Slack integration
- **Data Transformation:** `Split Out`, `Merge` enrichment, `Aggregate`, `Summarize`, `Rename Keys`, `Set` expressions, CSV binary generation (`Convert to File`)
- **Flow Control & Reliability:** `IF`, `Filter`, `Switch` with fallback, `Split In Batches` loops, `executeOnce`, `Retry On Fail`
- **Security Hygiene:** All exported `.json` workflows are sanitized (`<YOUR_ASSESSMENT_ID>`, `<YOUR_CREDENTIAL_ID>`, etc.) with zero live secrets committed

---

## How to Use Any Workflow

1. Open any project folder above and download its `.json` file.
2. In n8n, go to **Workflows → Import from File** and select the `.json`.
3. Connect your own **Credentials** (Header Auth, Groq, Slack, MCP, etc.) and replace placeholder IDs (`<YOUR_ASSESSMENT_ID>` / `REPLACE_WITH_YOUR_ASSESSMENT_ID`).
4. Click **Execute Workflow** (or **Open Chat** for agents) to run it.

---

## Author & License

- **Author:** Amritansh Kumar Pandey
- **Professional Focus:** Data Science | Data Engineering | AI/ML | Workflow Automation & AI Agents
- **Technologies:** n8n, LangChain AI Agents & LLM Chains, Anthropic Claude (`claude-sonnet-5-5`), Groq (`openai/gpt-oss-20b`, `openai/gpt-oss-120b`), Model Context Protocol (MCP), REST APIs, Slack, and JSON/CSV Pipelines
- **License:** MIT License — This project is open-source under the MIT License. See the [LICENSE](./LICENSE) file for details.
