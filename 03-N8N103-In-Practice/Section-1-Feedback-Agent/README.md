# Section 1 — Customer Service AI Agent (N8N103)

**Course:** n8n Academy — **N8N103: In Practice: AI, Testing & Best Practices** (Section 1)  
**Workflow File:** [`feedback_agent.json`](./feedback_agent.json)

![Customer Service AI Agent Workflow Architecture](./workflow-architecture.png)

---

## What This Workflow Does

This n8n workflow is an interactive **Customer Service AI Agent** powered by **Groq** (`openai/gpt-oss-120b`). A user chats with it using the **Chat Trigger**, and the AI Agent automatically decides which API tool to call to look up **order status**, **customer account info**, or **product details**, then replies in plain English.

---

## Step-by-Step Flow

1. **TriggerChat** — Opens a chat interface so users can send messages directly to the agent.
2. **FeedbackAgent** (AI Agent + **Groq Chat Model** `openai/gpt-oss-120b`) — Reads the customer's question, follows the system instructions (be helpful, ask for missing IDs, don't expose internal tool names), and picks the right tool:
   - **ToolGetOrderStatus** — Calls `/tools/order-status` using `order_id` (`$fromAI('order_id', ...)`)
   - **ToolGetCustomerInfo** — Calls `/tools/customer-info` using `customer_id` (`$fromAI('customer_id', ...)`)
   - **ToolGetProductInfo** — Calls `/tools/product-info` using `product_name` (`$fromAI('product_name', ...)`)

---

## Example Prompts to Test

- `"What subscription is CUST-108 on?"`
- `"Tell me about the Enterprise License"`
- `"Can you check order ORD-101?"`

---

## What I Learned (N8N103)

- How to build a conversational workflow using **Chat Trigger** + **AI Agent**
- How to connect multiple **HTTP Request Tools** (`httpRequestTool`) to an AI Agent
- How to let the AI fill in query parameters dynamically using `$fromAI('param_name', 'description', 'type')`
- How to write clear **Tool Descriptions** and a **System Message** so the AI knows *when* to call each tool and *when* to ask the user for missing details

---

## Extra Things Good to Know (Best Practices)

- **Write Clear Tool Descriptions:** The AI Agent decides which tool to use based only on your `toolDescription`. Always state what the tool returns and which parameter it requires.
- **Add Memory for Multi-Turn Chats:** In production, attach a **Simple Memory / Window Buffer Memory** node to the AI Agent so it remembers earlier messages in the same conversation.
- **Keep Secrets Safe:** Never upload real API keys, Groq credentials, webhook IDs, or Assessment IDs to GitHub.

---

## How to Use This File

> **Note:** Personal `X-Assessment-ID`, HTTP Header Auth ID, Groq credential ID, webhook ID, workflow ID, and instance ID have been replaced with placeholders (`<YOUR_ASSESSMENT_ID>`, `<YOUR_CREDENTIAL_ID>`, `<YOUR_GROQ_CREDENTIAL_ID>`, `<YOUR_WEBHOOK_ID>`, `<YOUR_INSTANCE_ID>`).

1. Download [`feedback_agent.json`](./feedback_agent.json).
2. Open n8n and go to **Workflows → Import from File**.
3. Connect your **Groq API** credential and your **Header Auth** credential on all 3 tools.
4. Replace `<YOUR_ASSESSMENT_ID>` in `ToolGetCustomerInfo`, `ToolGetProductInfo`, and `ToolGetOrderStatus` with your own Assessment ID.
5. Click **Open Chat** on `TriggerChat` to test the agent.
