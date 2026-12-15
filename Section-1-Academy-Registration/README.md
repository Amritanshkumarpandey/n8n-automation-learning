# Section 1 — n8n Foundations (N8N101)

**Course:** n8n Academy — **N8N101: Essentials: Your First Workflows** (Section 1)

---

## What This Section Covers

This section introduces the core building blocks of **n8n** — learning how to navigate the workflow canvas, connect triggers and action nodes, run and inspect executions, pass JSON data between nodes, and make basic authenticated API requests.

---

## Key Concepts Practiced

1. **n8n Canvas & Interface** — Creating workflows, adding nodes, wiring connections, and organizing notes on the canvas.
2. **Triggers & Executions** — Starting workflows manually or on a schedule, running test executions, and inspecting node input/output data.
3. **Data Flow & Expressions** — Understanding how n8n passes items as JSON objects (`$json`) and mapping fields from one node to the next.
4. **Basic API Integration** — Using the **HTTP Request** node with authentication headers (such as `Header Auth` / `X-API-Key`) and sending parameters like `assessment_id`, `workflow_name`, and `tag`.

---

## What I Learned

- How n8n workflows are structured from **Trigger → Processing Nodes → Action/Output**
- How nodes pass arrays of JSON items downstream
- How to read execution logs and debug node inputs/outputs
- How to connect to an external API using **HTTP Request** and **Credentials** instead of hardcoding secrets
- How to tag and register a workflow cleanly for assessment

---

## Extra Things Good to Know (Best Practices)

- **Name Your Nodes Clearly:** Rename nodes (e.g., `GetOrders` instead of `HTTP Request1`) so anyone reading the workflow understands what each step does.
- **Keep Secrets in Credentials:** Always store API keys inside n8n **Credentials** (never paste raw keys directly into nodes if you plan to share the workflow).
- **Check Exact Field Names:** APIs are strict about spelling and casing (like `assessment_id` or `X-API-Key`), so always verify the payload in the node output panel.

---

## Next Section

Continue to **Section 2 — Sales Data Pipeline** ([View Section 2](../Section-2-Sales-Data-Pipeline/README.md)) to see these fundamentals applied to a full multi-branch data pipeline.
