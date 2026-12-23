# Section 1 — API Integration Pipeline (N8N102)

**Course:** n8n Academy — **N8N102: Integrations: APIs & Connected Workflows** (Section 1)  
**Workflow File:** [`api_integration_pipeline.json`](./api_integration_pipeline.json)

![N8N102 Workflow Architecture](./workflow-architecture.png)

---

## What This Workflow Does

This n8n workflow automatically pulls order and customer data from an API, combines them together, sorts them by customer type and region, and sends priority orders to a queue in small batches.

---

## Step-by-Step Flow

1. **TriggerManual** — Starts the workflow manually.
2. **GetOrders** — Fetches all orders from the API page by page (pagination).
3. **GetCustomers** — Fetches all customer details at the same time (in parallel).
4. **MergeOrdersCustomers** — Matches each order with its customer using `customer_id`.
5. **AggregateOrders → SendToOrdersQueue** — Groups all combined orders together and sends them to the orders queue.
6. **CheckSubscriptionTier1** — Checks if the customer is **Enterprise** or not:
   - **If Enterprise:**
     - **FilterDelivered** — Removes orders that are already `delivered`.
     - **BatchPriorityOrders** — Splits the remaining orders into small batches of **5**.
     - **SendToPriorityQueue** — Sends each batch to the priority queue, then loops back for the next batch.
     - **FinalizePipeline** — Runs once after all batches finish and sends the final summary (`total_orders`, `enterprise_count`, `batch_size`).
   - **If Not Enterprise:**
     - **RouteByRegion** — Sends orders to `ProcessNorth`, `ProcessSouth`, `ProcessEast`, `ProcessWest`, or `ProcessFallback` (if the region is unknown).

---

## What I Learned

- How to fetch multiple pages of data using **HTTP Request pagination** (`$pageCount + 1`)
- How to run two API calls in **parallel** and join them with the **Merge** node
- How to group items together using **Aggregate** before sending to an API
- How to filter and split data using **IF**, **Filter**, and **Switch** (with a fallback branch)
- How to process items safely in small groups using **Split In Batches** (Loop Over Items)
- How to count items from earlier nodes using n8n expressions like `{{ $('MergeOrdersCustomers').all().length }}`

---

## Extra Things Good to Know (Next Steps)

- **Stop Condition in Pagination:** Always set when pagination should stop (for example, when the API returns empty data) so it doesn't loop forever.
- **Rate Limits & Retries:** In real projects, add a **Wait** node inside loops or turn on **Retry On Fail** so APIs don't block you for sending too many requests too fast.
- **Error Handling:** Add an **Error Trigger** workflow so you get notified if an API fails.
- **Keep Secrets Safe:** Never upload real API keys or Assessment IDs to GitHub.

---

## How to Use This File

> **Note:** My personal `X-Assessment-ID`, credential ID, and instance ID have been removed and replaced with `<YOUR_ASSESSMENT_ID>`, `<YOUR_CREDENTIAL_ID>`, and `<YOUR_INSTANCE_ID>`.

1. Download [`api_integration_pipeline.json`](./api_integration_pipeline.json).
2. Open n8n and go to **Workflows → Import from File**.
3. Add your own **Header Auth** credential in n8n.
4. Replace `<YOUR_ASSESSMENT_ID>` in the HTTP Request nodes with your own Assessment ID.
5. Click **Execute Workflow** to run it.
