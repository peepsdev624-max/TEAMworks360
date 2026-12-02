# TEAMworks360 — Vercel, Turso Cloud & Private Vercel Blob Setup Guide

This document describes the cloud infrastructure, environment variables, storage architecture, and ongoing maintenance procedures for **TEAMworks360** in production.

---

## 1. Production Architecture Overview

| Layer | Service | Purpose |
| :--- | :--- | :--- |
| **Source Control & CI/CD** | GitHub (`main` branch) | Pushing commits automatically triggers a Vercel production build and deployment. |
| **Application Hosting** | Vercel Serverless (Python / Flask) | Serves the Flask API (`app.py`) and static frontend (`static/`). |
| **Primary Database** | Turso Cloud (`libsql`) | Cloud-hosted SQLite database accessed over HTTPS via `globals.query_db()`. |
| **File & Signature Storage** | Private Vercel Blob | Stores Goods In delivery documents and Despatch Note PNG signatures outside Vercel's ephemeral filesystem. |

---

## 2. Vercel Environment Variables

Configured in **Vercel Dashboard → `teamworks360` → Settings → Environment Variables** (enabled across **Production**, **Preview**, and **Development**):

| Key | Purpose | How It Was Generated / Obtained |
| :--- | :--- | :--- |
| `SECRET_KEY` | Signs Flask session cookies so user logins and 2FA states persist across serverless cold starts. | Generated via `python -c "import secrets; print(secrets.token_hex(32))"` (64-character hex string). |
| `TURSO_DB_URL` | Connection URL for the production Turso Cloud SQLite database (`libsql://...`). | Copied from **Turso Cloud Dashboard → Database → Connect**. |
| `TURSO_AUTH_TOKEN` | Read/write authentication token for Turso Cloud. | Generated in **Turso Cloud Dashboard → Database → Generate Token**. |
| `BLOB_READ_WRITE_TOKEN` | Authenticates `vercel.blob` SDK calls against the Private Blob store. | Automatically injected by Vercel when linking the Blob store to the project. |

> **Important:** Whenever an environment variable is added or rotated in Vercel, trigger a **Redeploy** (**Deployments → ⋯ → Redeploy**) so new serverless instances pick up the updated value.

---

## 3. Private Vercel Blob Configuration

Because Vercel serverless functions run on an ephemeral, read-only filesystem, all uploaded files and signatures are stored in **Private Vercel Blob** (`access="private"`):

### Store Setup
1. **Vercel Dashboard → Storage → Create Database → Blob**.
2. Set access level to **Private** (unauthenticated direct links to `*.blob.vercel-storage.com` are blocked by Vercel).
3. Linked to the **`teamworks360`** project (which injects `BLOB_READ_WRITE_TOKEN`).
4. Python SDK package `vercel` is listed in `requirements.txt`.

### Storage Paths & Access Flow

| Feature | Blob Path Pattern | SDK Functions Used | Security & Limits |
| :--- | :--- | :--- | :--- |
| **Goods In Documents** | `goods-in/<32-char-hex>.<ext>` | `put_blob()`, `get_blob()`, `delete_blob()` | Capped at **4 MB** combined per upload (enforced in both `app.js` and `app.py` to stay below Vercel's 4.5 MB edge payload cap). |
| **Despatch Signatures** | `signatures/<32-char-hex>.png` | `put_blob()`, `get_blob()`, `delete_blob()` | Fetched into `io.BytesIO` and rewound (`seek(0)`) in `despatch_pdf.py` to embed into PDFs in memory. |

* **Authenticated Proxy:** Users never access Blob URLs directly. All downloads flow through `@login_required` Flask endpoints that verify permissions, record an entry in `audit_log` via `log_document_access()`, fetch bytes via `blob.get_blob(url, access="private")`, and stream them to the browser.
* **Automatic Cleanup:** Deleting a Goods In record (`delete_goods_in()`) or replacing a signature deletes the orphaned file from Vercel Blob. Multi-file upload failures automatically roll back any blobs uploaded in that batch.

---

## 4. Turso Cloud Database & Performance Configuration

### Key Operational Rules
* **Manual Schema Migrations:** Vercel imports `app` directly and does **not** run `if __name__ == "__main__":` (`run_startup_tasks()`). Whenever new tables or columns are added to `schema.sql` / `migrations.py`, apply the `CREATE TABLE` or `ALTER TABLE` statements directly in the **Turso Cloud SQL Console** prior to deploying code.
* **Row-Read Optimisation:**
  * Primary list screens (**Works Orders**, **Quotes**, **Purchase Orders**, **Goods In**, **Despatch Notes**, **Customer Invoices**, **Supplier Invoices**, and **Labour Entries**) use server-side SQL pagination (`LIMIT 50 OFFSET ?`) so Turso reads ~50 rows per page instead of scanning entire tables.
  * `load_all_jobs_with_metrics()` scopes its 6 child `GROUP BY` aggregations to `works_order_id IN (...)` whenever ≤ 500 jobs are requested.
  * `compute_all_alerts()` pre-filters out `Completed`, `Closed`, and `Cancelled` jobs in SQL before computing metrics.

### Production SQL Indexes (Turso Cloud)
Run this idempotent script in the **Turso Cloud SQL Console** on a fresh database or after major schema updates:

```sql
CREATE INDEX IF NOT EXISTS idx_works_orders_status ON works_orders(status);
CREATE INDEX IF NOT EXISTS idx_works_orders_customer_id ON works_orders(customer_id);
CREATE INDEX IF NOT EXISTS idx_works_orders_contract_code ON works_orders(contract_code);
CREATE INDEX IF NOT EXISTS idx_quotes_customer_id ON quotes(customer_id);
CREATE INDEX IF NOT EXISTS idx_quotes_wo_id ON quotes(works_order_id);
CREATE INDEX IF NOT EXISTS idx_quotes_owner ON quotes(owner);
CREATE INDEX IF NOT EXISTS idx_quotes_date ON quotes(quote_date);
CREATE INDEX IF NOT EXISTS idx_quotes_status ON quotes(status);
CREATE INDEX IF NOT EXISTS idx_quote_labour_lines_quote_id ON quote_labour_lines(quote_id);
CREATE INDEX IF NOT EXISTS idx_purchase_orders_wo_id ON purchase_orders(works_order_id);
CREATE INDEX IF NOT EXISTS idx_purchase_orders_supplier_id ON purchase_orders(supplier_id);
CREATE INDEX IF NOT EXISTS idx_purchase_orders_status_hist ON purchase_orders(is_historic, status);
CREATE INDEX IF NOT EXISTS idx_purchase_order_lines_po_id ON purchase_order_lines(purchase_order_id);
CREATE INDEX IF NOT EXISTS idx_customer_invoices_wo_status ON customer_invoices(works_order_id, status);
CREATE INDEX IF NOT EXISTS idx_customer_invoices_date ON customer_invoices(invoice_date DESC, customer_invoice_id DESC);
CREATE INDEX IF NOT EXISTS idx_supplier_invoices_wo_status ON supplier_invoices(works_order_id, status);
CREATE INDEX IF NOT EXISTS idx_supplier_invoices_po_status ON supplier_invoices(purchase_order_id, status);
CREATE INDEX IF NOT EXISTS idx_supplier_invoices_supplier_status ON supplier_invoices(supplier_id, status);
CREATE INDEX IF NOT EXISTS idx_supplier_invoices_date ON supplier_invoices(invoice_date DESC, supplier_invoice_id DESC);
CREATE INDEX IF NOT EXISTS idx_labour_entries_wo_id ON labour_entries(works_order_id);
CREATE INDEX IF NOT EXISTS idx_labour_entries_work_date ON labour_entries(work_date);
CREATE INDEX IF NOT EXISTS idx_labour_entries_date ON labour_entries(work_date DESC, labour_entry_id DESC);
CREATE INDEX IF NOT EXISTS idx_stock_allocations_wo_id ON stock_allocations(works_order_id);
CREATE INDEX IF NOT EXISTS idx_goods_in_po_status ON goods_in(purchase_order_id, quantity_status);
CREATE INDEX IF NOT EXISTS idx_goods_in_documents_gi_id ON goods_in_documents(goods_in_id);
CREATE INDEX IF NOT EXISTS idx_goods_in_received_date ON goods_in(received_date DESC, goods_in_id DESC);
CREATE INDEX IF NOT EXISTS idx_despatch_notes_wo_status ON despatch_notes(works_order_id, status);
CREATE INDEX IF NOT EXISTS idx_despatch_note_lines_dn_id ON despatch_note_lines(despatch_note_id);
CREATE INDEX IF NOT EXISTS idx_despatch_notes_date ON despatch_notes(despatch_date DESC, despatch_note_id DESC);
CREATE INDEX IF NOT EXISTS idx_audit_log_table_record ON audit_log(table_name, record_id);
CREATE INDEX IF NOT EXISTS idx_enquiries_stage_followup ON enquiries(stage, next_follow_up);
CREATE INDEX IF NOT EXISTS idx_enquiry_activity_enquiry_id ON enquiry_activity(enquiry_id);
```

---

## 5. Ongoing Maintenance & Monitoring

1. **Database Backups:**
   * Turso Cloud provides automated point-in-time / daily snapshots in the **Turso Cloud Dashboard → Backups**.
   * For manual local backups, run `turso db shell <db-name> .dump > backup.sql` via the Turso CLI.
2. **Usage Monitoring:**
   * **Turso Cloud Dashboard → Usage:** Monitor **Rows Read** and **Rows Written** against monthly plan quotas.
   * **Vercel Dashboard → Usage & Logs:** Monitor serverless function execution duration, edge bandwidth, and Private Blob storage size, and inspect **Function Logs** if any HTTP `500` error occurs.
3. **Applying Future Customer Updates:**
   * Follow **`DEPLOYMENT_CHECKLIST.md`** whenever merging updated source files from the customer so `globals.query_db`, Private Vercel Blob storage, inline PDF previews, and 50-row SQL pagers are preserved.
