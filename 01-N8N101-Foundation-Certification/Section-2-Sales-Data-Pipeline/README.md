# Section 2 — Sales Data Pipeline (N8N101)

**Course:** n8n Academy — **N8N101: Essentials: Your First Workflows** (Section 2)  
**Workflow File:** [`sales_data_pipeline.json`](./sales_data_pipeline.json)

![Section 2 Workflow Architecture](./assets/workflow-architecture.png)

---

## What This Workflow Does

This n8n workflow automatically fetches sales order data from an API, splits each order into its own item, calculates the order total (`quantity * unit_price`), filters for delivered orders, summarizes sales by region, converts the regional report into a CSV file, and sends both the analysis and the CSV report back to the API.

---

## Step-by-Step Flow

1. **TriggerManual** — Starts the workflow manually.
2. **GetSalesData** — Fetches the raw sales orders JSON from the Academy API (`GET /sales-data`).
3. **SplitOrders** — Uses **Split Out** (`orders`) to turn the nested orders array into individual items.
4. **SetOrderTotals** — Uses the **Set** node to calculate `order_total` (`={{ $json.quantity * $json.unit_price }}`) while keeping the rest of the order fields.
5. From **SetOrderTotals**, the workflow splits into **two branches**:
   - **Branch 1 (All Orders):**
     - **AggregateOrders → SendOrders** — Groups all orders back into an `orders` array and posts them to `/process-orders`.
   - **Branch 2 (Delivered Orders & Regional Report):**
     - **FilterDelivered** — Uses an **IF** node to keep `status == "delivered"` (non-delivered orders go to **IgnoreNonDelivered**).
     - **SummarizeByRegion** — Groups delivered orders by `region` and calculates `sum`, `count`, and `average` of `order_total`.
     - **UpdateFieldNames** — Renames the summary keys (`order_totals`, `order_count`, `average_order_total`).
     - Splits again into two outputs:
       - **AggregateRegions → SendAnalysis** — Groups the regional summaries into `regions` and posts them to `/validate-analysis`.
       - **SetReportMetadata → ConvertToCSV → SendReport** — Adds `report_generated` timestamp (`$now.format('yyyy-MM-dd HH:mm:ss')`) and `assessment_id`, converts the data into a binary CSV file (`report`), and uploads it to `/send-report`.

---

## What I Learned (N8N101)

- How to unpack nested arrays into separate items using **Split Out**
- How to compute new fields with expressions (`$json.quantity * $json.unit_price`) in the **Set** node
- How to branch a workflow into parallel paths and filter items using the **IF** node
- How to group and calculate metrics (`sum`, `count`, `average`) by category using **Summarize**
- How to rename JSON keys cleanly using **Rename Keys** (`UpdateFieldNames`)
- How to create and send a **binary CSV file** using **Convert to File** + **HTTP Request** (`binaryData`)

---

## Extra Things Good to Know (Best Practices)

- **Clean Keys Before Exporting:** Renaming auto-generated keys (like `sum_order_total` → `order_totals`) makes API payloads and CSV column headers much cleaner.
- **Keep Binary Property Names Matching:** `ConvertToCSV` outputs to `binaryPropertyName: "report"`, and `SendReport` reads from `inputDataFieldName: "report"` — both must match!
- **Keep Secrets Safe:** Always replace real Assessment IDs with placeholders (`REPLACE_WITH_YOUR_ASSESSMENT_ID`) before pushing to GitHub.

---

## How to Use This File

> **Note:** `X-Assessment-ID` and `assessment_id` are already replaced with `REPLACE_WITH_YOUR_ASSESSMENT_ID`.

1. Download [`sales_data_pipeline.json`](./sales_data_pipeline.json).
2. Open n8n and go to **Workflows → Import from File**.
3. Attach your **Header Auth** credential to the HTTP Request nodes.
4. Replace `REPLACE_WITH_YOUR_ASSESSMENT_ID` in `GetSalesData`, `SendOrders`, `SetReportMetadata`, `SendAnalysis`, and `SendReport` with your own Assessment ID.
5. Click **Execute Workflow** to run it.
