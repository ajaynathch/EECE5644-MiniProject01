# Data Dictionary — `clean_online_retail.csv`

Cleaned, completed-sales dataset produced by `cleaning_notebook.ipynb`.
**522,568 rows × 11 columns.** One row = one product line on a completed (non-cancelled) sale.

| Column            | Type            | Description |
|-------------------|-----------------|-------------|
| `invoice_no`      | string          | Transaction (order) ID. All cancellation invoices (leading `C`) have been removed. |
| `stock_code`      | string          | Product code. Service/adjustment codes (POST, DOT, M, C2, D, S, BANK CHARGES, AMAZONFEE, CRUK, B, PADS) removed. |
| `description`     | string          | Product name, cleaned to stripped Title Case. No blanks remain. |
| `quantity`        | integer         | Units sold on the line. Always **> 0** after cleaning. |
| `invoice_date`    | datetime        | Order timestamp, parsed from text to `datetime64[ns]`. |
| `unit_price`      | float (£)       | Price per unit in GBP. Always **> 0** after cleaning, rounded to 2 dp. |
| `customer_id`     | float / null    | Customer number. **Null where the source row had no ID (~25%)** — these rows are kept (real sales) and flagged below. |
| `country`         | string / null   | Customer country. Labels standardised (`EIRE→Ireland`, `RSA→South Africa`); `Unspecified→null`. |
| `missing_customer`| boolean         | `True` when `customer_id` is null. Use to filter to identified buyers for customer-level analysis. |
| `revenue`         | float (£)       | `quantity * unit_price`, rounded to 2 dp. The line-level sales value. |
| `region`          | string / null   | Region rolled up from `country` via the lookup table (left join). Null for unmapped/`Unspecified` countries. |

### Provenance
- **Source:** UCI *Online Retail* (Kaggle *E-Commerce Data*, `carrie1/ecommerce-data`), 541,909 raw rows, Dec 2010 – Dec 2011.
- **Encoding of raw file:** ISO-8859-1.
- **Rows removed during cleaning:** 19,341 (~3.6%) — see `cleaning_decisions_log.md`.
