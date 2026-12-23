# Section 1 — Academy Registration (N8N101)

**Course:** n8n Academy — **N8N101: Essentials: Your First Workflows** (Section 1)  
**Workflow File:** [`academy_registration.json`](./academy_registration.json)

![Section 1 Workflow Architecture](./workflow-architecture.png)

---

## What This Workflow Does

This is the first hands-on workflow in the n8n Foundations course. It starts manually and sends a registration request with query parameters (`assessment_id`, `workflow_name`, and `tag`) to the n8n Academy webhook using Header Authentication.

---

## Step-by-Step Flow

1. **TriggerManual** — Starts the workflow manually on the n8n canvas.
2. **SubmitRegistration** — Sends a `GET` request to `/webhook/course/foundations/register` using **Header Auth** (`Header Auth account`) and passes:
   - `assessment_id`
   - `workflow_name`: `Section 1 - Academy Registration`
   - `tag`: `foundations-course`

---

## What I Learned (N8N101)

- How to create a workflow from scratch and connect a **Manual Trigger** to an action node
- How to configure an **HTTP Request** node with **Query Parameters**
- How to set up and attach **Header Auth** credentials securely in n8n
- How to tag workflows (`n8n101`) and run test executions to verify API responses

---

## Extra Things Good to Know (Best Practices)

- **Name Your Nodes Clearly:** Using `TriggerManual` and `SubmitRegistration` makes even a 2-node workflow easy to understand.
- **Check Exact Query Parameter Names:** APIs are strict about spelling and casing (`assessment_id`, `workflow_name`, `tag`).
- **Keep Secrets Safe:** Never upload your real `assessment_id` or credential IDs to GitHub.

---

## How to Use This File

> **Note:** Personal `assessment_id`, HTTP Header Auth ID, workflow ID, and instance ID have been replaced with placeholders (`<YOUR_ASSESSMENT_ID>`, `<YOUR_CREDENTIAL_ID>`, `<YOUR_WORKFLOW_ID>`, `<YOUR_INSTANCE_ID>`).

1. Download [`academy_registration.json`](./academy_registration.json).
2. Open n8n and go to **Workflows → Import from File**.
3. Attach your **Header Auth** credential to `SubmitRegistration`.
4. Replace `<YOUR_ASSESSMENT_ID>` in `SubmitRegistration` with your own Assessment ID.
5. Click **Execute Workflow** to run it.
