# TEAMworks360 — Customer Code Merge & Vercel Deployment Checklist

Use this checklist whenever the customer sends updated source files (`app.py`, `static/js/app.js`, `despatch_pdf.py`, `schema.sql`, `migrations.py`, etc.).

The customer develops locally against desktop SQLite (`sqlite3`) and local disk storage, whereas production runs on **Vercel Serverless + Turso Cloud (`libsql`) + Private Vercel Blob**. Never overwrite production files blindly—run through these 6 steps first.

---

## 1. Architecture Differences Reference

| Component | Customer Local Build | Vercel + Turso Cloud Production |
| :--- | :--- | :--- |
| **Database Driver** | Local SQLite (`sqlite3`) via `db.execute(...)` | **Turso Cloud (`libsql`)** via `globals.query_db(db, ...)` |
| **Row Access** | `sqlite3.Row` (supports `r` index and `r["col"]` key) | **Plain Python `dict`** (`r["col"]` or `r.get("col")` **only**—numeric `r` crashes) |
| **Exceptions** | `except sqlite3.IntegrityError:` | `except Exception:` (Turso raises `libsql` errors, not `sqlite3` errors) |
| **File Storage** | Local disk (`uploads/`, `signatures/`, `file.save`, `os.remove`) | **Private Vercel Blob** (`blob.put_blob`, `blob.get_blob`, `blob.delete_blob`) |
| **Upload Limits** | Unlimited local disk | **4 MB app limit** (Vercel enforces a hard 4.5 MB serverless payload cap) |
| **Schema Migrations** | Auto-runs `migrations.py` on local startup (`run_startup_tasks()`) | **Manual SQL in Turso Console** (Vercel skips `if __name__ == "__main__":`) |
| **Query & Paging Scale** | Fast local disk reads; loads full tables into JS | **Network DB + Row-Read Billing**: uses bulk `IN (...)` queries, SQL indexes, and 50-row SQL `LIMIT/OFFSET` pagination |

---

## 2. Step-by-Step Merge Checklist

### Step 1: Sync Schema Changes to Turso Cloud First
Vercel imports the Flask `app` object directly and does **not** run `run_startup_tasks()` or `migrations.py` on deploy.
- [ ] Diff the customer's `schema.sql` and `migrations.py` against your current repository files.
- [ ] Run any new `CREATE TABLE` or `ALTER TABLE ... ADD COLUMN` statements in the **Turso Cloud SQL Console** *before* deploying updated code to Vercel.
- [ ] Run `CREATE INDEX IF NOT EXISTS ...` for any newly added foreign keys or frequently filtered columns (see master index script in Section 3).

### Step 2: Convert New Database Queries in `app.py` to Turso (`globals.query_db`)
Search all new or modified functions in `app.py` for:
- [ ] **`db.execute(`** → Replace with `globals.query_db(db, sql, params, one=True/False)` (or `globals.execute_db` if used for writes).
- [ ] **Numeric row indexing (`row`, `r`)** → Replace with named dictionary keys (`row["count"]`, `r["id"]`, or `r.get("col")`).
- [ ] **`except sqlite3.IntegrityError:`** → Replace with `except Exception:` (leave `sqlite3` inside `run_startup_tasks()` alone, as it only runs locally).
- [ ] **Python `set` passed as SQL params** → Wrap sets in `tuple(...)` before passing to `globals.query_db` (e.g., `tuple(ENQUIRY_OPEN_STAGES)`).

### Step 3: Eliminate N+1 Query Loops in `app.py`
Inspect every new `for ... in rows:` loop in `app.py`:
- [ ] Ensure there are **no `globals.query_db(...)` calls inside a `for` loop**.
- [ ] If the customer added a loop that queries child records or metrics per row, replace it with a single bulk `WHERE id IN (?, ?, ...)` query mapped into a dictionary before the loop.

### Step 4: Preserve Private Vercel Blob & PDF Rules (`app.py` & `despatch_pdf.py`)
Do **not** let customer updates overwrite your Vercel Blob or PDF handling:
- [ ] **Goods In uploads (`save_goods_in_documents` & `delete_goods_in`):** Keep `blob.put_blob(..., access="private")`, `blob.delete_blob(...)`, and the **4 MB** combined upload size limit (enforced in both `app.py` and `static/js/app.js`).
- [ ] **Despatch signatures (`save_despatch_signature`, `get_despatch_signature`, `get_despatch_note_pdf`):** Keep Private Vercel Blob storage and `BytesIO(blob_data.body)`.
- [ ] **`despatch_pdf.py`:** Keep the `io.BytesIO` wrapper and `sig_source.seek(0)` before `RLImage(sig_source, ...)`.
- [ ] **PDF Preview vs. Download (`get_quote_pdf`, `get_purchase_order_pdf`, `get_despatch_note_pdf`):** Keep `pdf_response(pdf_bytes, doc_number)` (serves `inline` when `?preview=1` is passed and `attachment` otherwise) and `" (preview)"` audit logging.

### Step 5: Preserve Server-Side Pagination & Frontend Customisations (`app.py` & `static/js/app.js`)
When merging `app.py` and `static/js/app.js`, keep your performance and onboarding customisations intact:
- [ ] **Server-side 50-row SQL pagers (`?page=1&limit=50`):** Keep paginated `list_*` endpoints (`list_works_orders`, `list_quotes`, `list_purchase_orders`, `list_goods_in`, `list_despatch_notes`, `list_customer_invoices`, `list_supplier_invoices`, `list_labour_entries`) and their matching `render*` functions (`wirePager(...)`) in `static/js/app.js`.
- [ ] **Bulk metrics & alerts scoping:** Keep `load_all_jobs_with_metrics` scoped to `wo_ids` when `len(wo_ids) <= 500`, and keep `compute_all_alerts` pre-filtering out `FINISHED_JOB_STATUSES`.
- [ ] **Password-to-2FA transition (`static/js/app.js`):** Keep `res.must_setup_2fa` handling inside `#force-password-form` so new users smoothly open the 2FA QR setup modal after changing their temporary password.
- [ ] **Dependencies & Environment Variables:** Ensure `vercel` remains in `requirements.txt` and Vercel environment variables (`SECRET_KEY`, `TURSO_DB_URL`, `TURSO_AUTH_TOKEN`, `BLOB_READ_WRITE_TOKEN`) remain configured.

---

## 3. Master SQL Index Script (Turso Cloud)

Run this idempotent script in the **Turso Cloud SQL Console** whenever setting up a fresh database or verifying index coverage:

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

## 4. Post-Deploy Smoke Test (5-Minute Check)

After pushing merged code to GitHub and letting Vercel finish deploying:
1. **Sign-in & Alerts:** Log in and confirm the Dashboard and top alert badge load cleanly with zero `500` errors in **Vercel → Logs**.
2. **Paginated Screens:** Open **Works Orders**, **Quotes**, **Purchase Orders**, **Goods In**, **Despatch Notes**, **Invoices**, and **Hours Quoted & Booked** (`Entries` + `Quoted vs Booked`) and click **Next →** on a pager.
3. **Reporting:** Open **Awaiting Invoicing**, **On-time Delivery**, **Deliveries Due**, and **Quote Follow-up** to verify all report queries succeed.
4. **PDF Preview & Download:** Click **Preview** (opens inline in a new browser tab) and **PDF** (downloads to device) on a Quote, Purchase Order, and signed Despatch Note.
5. **File Upload & Cleanup:** Upload a test document (< 4 MB) on **Goods In**, confirm it opens cleanly, and delete the test record.
