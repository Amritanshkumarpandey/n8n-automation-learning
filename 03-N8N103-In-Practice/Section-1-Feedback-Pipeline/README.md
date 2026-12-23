# Section 1 — AI Feedback Pipeline (N8N103)

**Course:** n8n Academy — **N8N103: In Practice: AI, Testing & Best Practices** (Section 1)  
**Workflow File:** [`feedback_pipeline.json`](./feedback_pipeline.json)

![Feedback Pipeline Workflow Architecture](./workflow-architecture.png)

---

## What This Workflow Does

This n8n workflow automatically fetches customer feedback from an API, uses AI (**Groq**) to classify the feedback (sentiment, topic, urgency, and key issue) in a structured JSON format, writes a tailored 2–3 sentence customer reply based on that classification, and sends the final result back to the API.

---

## Step-by-Step Flow

1. **TriggerManual** — Starts the workflow manually.
2. **GetFeedback** — Fetches customer feedback items from the Academy API.
3. **SetFeedbackItem** — Uses the **Limit** node to pick the first feedback item for processing.
4. **ClassifyFeedback** (+ **Groq Chat Model1** `openai/gpt-oss-20b` + **OutputParser**) — Analyzes the feedback and returns a strict JSON object with `sentiment`, `topic`, `urgency`, and `key_issue` (with **Retry On Fail**: 3 tries, 1000 ms wait).
5. **SetClassificationResult** — Maps the original feedback fields (`feedback_id`, `customer_name`, `message`) together with the AI classification fields using the **Set** node.
6. **GenerateReply** (+ **Groq Chat Model** `openai/gpt-oss-120b`) — Uses the classification to write a tone-matched 2–3 sentence reply (warm for positive, empathetic for negative/high urgency, next steps for billing/support).
7. **SendGeneratedReply** — Posts the classification, generated reply, and `model_used` back to the Academy API.

---

## What I Learned

- How to use **Basic LLM Chain** (`chainLlm`) with **Groq Chat Model** in n8n
- How to force clean JSON output from an AI model using **Structured Output Parser** (`outputParserStructured`)
- How to use **two different AI models** for different jobs (a smaller/faster model `openai/gpt-oss-20b` for classification, and a larger model `openai/gpt-oss-120b` for writing replies)
- How to turn on **Retry On Fail** (`maxTries: 3`, `waitBetweenTries: 1000`) on AI nodes to handle temporary errors
- How to combine original data and AI output cleanly using the **Set** node before sending it to an API

---

## Extra Things Good to Know (Best Practices)

- **Separate Classification from Reply Writing:** Splitting AI work into two simple chains (classify first → generate reply second) is much more reliable than asking one prompt to do everything at once.
- **Watch Out for Markdown in JSON:** Fast LLMs like Groq sometimes wrap JSON in ` ```json ... ``` `. Using a **Structured Output Parser** (with a JSON example) or a **Code** node to clean backticks prevents parsing errors.
- **Be Careful with `retryOnFail`:** Retries help with network or rate-limit (`429`) errors, but if a prompt itself is broken, retrying wastes API tokens—set a reasonable `waitBetweenTries` (1–5 seconds).
- **Keep Secrets Safe:** Never upload real API keys, Groq credentials, or Assessment IDs to GitHub.

---

## How to Use This File

> **Note:** Personal `X-Assessment-ID`, HTTP Header Auth ID, Groq credential ID, workflow ID, and instance ID have been replaced with placeholders (`<YOUR_ASSESSMENT_ID>`, `<YOUR_CREDENTIAL_ID>`, `<YOUR_GROQ_CREDENTIAL_ID>`, `<YOUR_INSTANCE_ID>`).

1. Download [`feedback_pipeline.json`](./feedback_pipeline.json).
2. Open n8n and go to **Workflows → Import from File**.
3. Connect your **Header Auth** credential and your **Groq API** credential.
4. Replace `<YOUR_ASSESSMENT_ID>` in `GetFeedback` and `SendGeneratedReply` with your own Assessment ID.
5. Click **Execute Workflow** to run it.
