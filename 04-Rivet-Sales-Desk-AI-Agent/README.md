# Rivet — Sales Desk AI Agent (n8n)

**Role:** Sales Desk Assistant for **Buchholz Industrial**  
**Agent Config File:** [`rivet_agent.json`](./rivet_agent.json)

![Rivet Agent Overview](./assets/rivet.png)

![Rivet Capabilities](./assets/capabilities.png)

![Rivet Chat Demo](./assets/rivet-demo.png)

![Rivet Slack Demo](./assets/rivet-slack-demo.png)

---

## What Rivet Does

**Rivet** is an AI Agent built in n8n that helps a sales team get quick answers about **customers, orders, stock, and products**. It connects to **MCP servers** (Model Context Protocol), a **Delivery estimate** sub-workflow, and an **n8n Data Table** (`Rep requests`), and works inside both **n8n Chat** and **Slack**.

---

## Key Capabilities & Architecture

- **Model & Guardrails:**
  - Uses **`anthropic/claude-sonnet-5-5`** with **Prompt Caching** enabled and **Web Search** disabled (so it only uses company data).
  - **Budget Guardrails:** `$40/month` limit (`80%` alert) and `$2` max per session.
  - **Memory:** Built-in n8n memory enabled to remember conversation context.
- **Connected MCP Servers (`streamableHttp`):**
  1. **Buchholz catalog** — Looks up product and catalog information (`read: always_allow`, `write: require_approval`).
  2. **Buchholz support** — Looks up customer and order support data (`read: always_allow`, `write: require_approval`).
- **Connected Tools:**
  1. **Log rep request** (`Data Table Tool`) — Saves sales rep requests permanently into the `Rep requests` n8n Data Table.
  2. **Delivery estimate** (`Workflow Tool`) — Calls a separate n8n sub-workflow to calculate delivery estimates.
- **Channels:**
  - **n8n Chat** + **Slack** (`messagingExperience: "agent"`).

---

## What I Learned

- How to write strict **System Instructions** (short casual tone, units + euro prices, and zero hallucination: never guess a price, order status, or stock level).
- How to connect external systems to an AI agent using **MCP Servers** with **read vs. write approval permissions** (`always_allow` for reads, `require_approval` for writes).
- How to combine **n8n Data Tables**, **Sub-Workflow Tools**, **Memory**, and **Cost Guardrails** in one agent.
- How to deploy an n8n agent to **Slack** as well as **n8n Chat**.

---

## How to Use This File

> **Note:** Personal project ID, Data Table ID, sub-workflow ID, MCP credential ID, task ID, and Slack credential ID have been replaced with placeholders (`<YOUR_DATA_TABLE_ID>`, `<YOUR_PROJECT_ID>`, `<YOUR_WORKFLOW_ID>`, `<YOUR_MCP_CREDENTIAL_ID>`, `<YOUR_TASK_ID>`, `<YOUR_SLACK_CREDENTIAL_ID>`).

1. Download [`rivet_agent.json`](./rivet_agent.json).
2. Import the agent into your n8n instance.
3. Connect your own **Data Table** (`Rep requests`), **Delivery estimate** sub-workflow, **MCP Server** credentials, and **Slack** credential.
4. *(Tip)* Update the `Delivery estimate` tool description to clearly state when Rivet should call it and what it returns.
5. Test Rivet in **n8n Chat** or **Slack**.
