# n8n Automation & AI Agents — Portfolio

Hands-on **AI Agents**, **API Integration Pipelines**, and **Workflow Automations** built with **n8n** — including a production-style **Sales Desk AI Agent (Rivet)** and all 5 projects from the **n8n Academy Foundations Program (N8N101, N8N102, N8N103)**.

---

## Featured Project: Rivet — Sales Desk AI Agent

**Rivet** is an AI-powered sales desk assistant built for **Buchholz Industrial** using n8n's Agent Builder (`anthropic/claude-sonnet-5-5`). It answers sales team questions about **customers, orders, stock, and products** directly in **Slack** and **n8n Chat** using live company systems.

- **Key Features:**
  - **MCP Servers (`streamableHttp`):** Connected to `Buchholz catalog` and `Buchholz support` with read/write permission controls (`read: always_allow`, `write: require_approval`)
  - **Tools & Data:** Logs sales rep requests into an **n8n Data Table** (`Rep requests`) and calls a **Delivery estimate** sub-workflow
  - **Memory & Guardrails:** Built-in n8n memory, prompt caching, web search disabled (zero hallucination), and budget caps (`$40/month`, `$2/session`)
- **Files & Demos:**
  - [View Rivet Documentation](./Rivet%20%E2%80%94%20AI%20Agent/README.md)
  - [Rivet Agent Config (`rivet_agent.json`)](./Rivet%20%E2%80%94%20AI%20Agent/rivet_agent.json)
  - [Slack Demo Screenshot](./Rivet%20%E2%80%94%20AI%20Agent/assets/rivet-slack-demo.png) · [Capabilities](./Rivet%20%E2%80%94%20AI%20Agent/assets/capabilities.png)

---

## n8n Academy Projects (Sections 1 – 5)

| Section | Project | Course | Key Concepts | Docs | Workflow |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Section 1** | **Academy Registration** | N8N101 | Manual Trigger, HTTP Request (`GET`), Query Params, Header Auth | [README](./Section-1-Academy-Registration/README.md) | [JSON](./Section-1-Academy-Registration/academy-registration.json) |
| **Section 2** | **Sales Data Pipeline** | N8N101 | Split Out, Set expressions, IF branching, Summarize by region, Rename Keys, CSV Binary Upload | [Docs](./Section-2-Sales-Data-Pipeline/documentation.md) | [JSON](./Section-2-Sales-Data-Pipeline/sales_data_pipeline.json) |
| **Section 3** | **API Integration Pipeline** | N8N102 | HTTP Pagination (`$pageCount`), Parallel Calls, Merge Enrichment, Aggregate, `IF` + `Filter`, `Split In Batches`, Switch + Fallback | [README](./Section-3-API-Integration-Pipeline/README.md) | [JSON](./Section-3-API-Integration-Pipeline/api_integration_pipeline.json) |
| **Section 4** | **AI Feedback Pipeline** | N8N103 | Basic LLM Chain, Multi-Model Groq (`20b` + `120b`), Structured Output Parser, `Retry On Fail`, Set Mapping | [README](./Section-4-Feedback_Pipeline-/README.md) | [JSON](./Section-4-Feedback_Pipeline-/feedback_pipeline.json) |
| **Section 5** | **Customer Service AI Agent** | N8N103 | Chat Trigger, AI Agent, Groq LLM, 3 HTTP Request Tools (`$fromAI`), System Prompt & Tool Descriptions | [README](./Section-5-Customer-Service-AI%20Agent/README.md) | [JSON](./Section-5-Customer-Service-AI%20Agent/feedback_agent.json) |

---

## Repository Structure

```text
n8n-automation-learning/
├── README.md
├── Rivet — AI Agent/
│   ├── README.md
│   ├── rivet_agent.json
│   └── assets/
│       ├── rivet.png
│       ├── capabilities.png
│       ├── rivet-demo.png
│       └── rivet-slack-demo.png
├── Section-1-Academy-Registration/
│   ├── README.md
│   ├── academy-registration.json
│   └── workflow-architecture.png
├── Section-2-Sales-Data-Pipeline/
│   ├── documentation.md
│   ├── sales_data_pipeline.json
│   └── assets/
├── Section-3-API-Integration-Pipeline/
│   ├── README.md
│   ├── api_integration_pipeline.json
│   └── workflow-architecture.png
├── Section-4-Feedback_Pipeline-/
│   ├── README.md
│   ├── feedback_pipeline.json
│   └── workflow-architecture.png
└── Section-5-Customer-Service-AI Agent/
    ├── README.md
    ├── feedback_agent.json
    └── workflow-architecture.png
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
