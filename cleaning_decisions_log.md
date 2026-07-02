# Cleaning Decisions Log — Cobblestone Gifts

Judgment calls made while turning the raw export into a trustworthy completed-sales table.
Raw data (`data.csv`) was kept untouched; all changes were applied to a new object.

| # | Decision | What we did | Why |
|---|----------|-------------|-----|
| 1 | **Encoding** | Read `data.csv` with `encoding="ISO-8859-1"`. | File is not UTF-8; the `£` symbol breaks a UTF-8 read. |
| 2 | **Cancellations** | Removed the **9,288** lines whose `InvoiceNo` starts with `C`. | They are reversals, not completed sales; counted separately for Q6. |
| 3 | **Non-product codes** | Removed **2,332** lines with service/adjustment codes: `POST, DOT, M, C2, D, S, BANK CHARGES, AMAZONFEE, CRUK, B, PADS`. | Postage, manual adjustments, fees, charity commission and bad-debt entries are not product sales. |
| 4 | **Kept real-but-odd codes** | Retained codes like `DCGSSGIRL`, `DCGS0003`. | Their descriptions are genuine products (e.g. "GIRLS PARTY BAG"). |
| 5 | **Impossible quantities** | Removed **1,336** lines with `quantity <= 0`. | A completed sale must move a positive number of units. |
| 6 | **Impossible prices** | Removed **1,164** lines with `unit_price <= 0`. | Zero/negative price is not a valid sale (free samples / adjustments). |
| 7 | **Blank descriptions** | Dropped rows with a missing `description` (all coincided with removed adjustment rows). | Non-informative; they are data-quality noise, not products. |
| 8 | **Missing `customer_id` (~25%)** | **Kept** the ~131k rows and added a `missing_customer` flag instead of dropping or imputing. | They are real completed sales; dropping them would understate revenue by ~25%. Customer-level questions use only identified buyers, stated each time. |
| 9 | **Duplicate lines** | Removed **5,221** exact-duplicate rows with `drop_duplicates()`. | Identical lines are double-counts that would inflate revenue. |
| 10 | **Country labels** | `EIRE→Ireland`, `RSA→South Africa`, `Unspecified→null`. | Standardise inconsistent labels; `Unspecified` is not a real country. |
| 11 | **Column names** | Renamed all columns to `snake_case`. | Consistent, code-friendly naming. |
| 12 | **Dropped helper column** | Removed the `is_cancelled` scratch flag. | After cancellations are gone it is uniformly `False` and carries no information. |
| 13 | **Region join** | Added `region` via a **left** join, not inner. | A left join never drops sales for unmapped countries; an inner join would silently lose them. |

**Net effect:** 541,909 raw rows → **522,568 clean rows** (removed 19,341, ≈ **3.6%**).

**Assumptions:** leading `C` invoice = cancellation; the listed codes are non-products; `quantity ≤ 0`
or `unit_price ≤ 0` is never a valid sale; exact-duplicate lines are double-counts; rows missing a
`customer_id` are still legitimate sales.
