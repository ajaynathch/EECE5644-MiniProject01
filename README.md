# Cobblestone Gifts — Sales Data Cleaning & Analysis
**EECE 5644 · Mini-Project #01 · Summer 2026 — Chittela Ajayanath**

Cleaning and analysis of a raw, never-touched export of ~542,000 transaction lines from a UK online
gift retailer (UCI *Online Retail* / Kaggle *E-Commerce Data*). The project profiles the messy data,
makes and documents defensible cleaning decisions, builds a tidy completed-sales dataset, and answers
seven business questions for the Head of Commercial.

## What this project does
1. **Loads & profiles** the raw file (correct ISO-8859-1 encoding, shape, missingness, impossible values).
2. **Cleans** it — removes cancellations, non-product service codes, impossible prices/quantities, and
   duplicates; standardises country labels; handles missing values with a justified policy.
3. **Engineers & aggregates** features (revenue, regions, monthly trend, per-customer summaries).
4. **Answers** seasonality, best-sellers, markets, customer concentration, order value, returns, and a
   data-quality memo — with charts.

Every one of the **21 required pandas techniques** is labelled by its number in the notebook
(e.g. `### 3.13 Dropping duplicates`). The raw DataFrame is loaded once and never mutated.

## Repository contents
| File | What it is |
|------|-----------|
| `cleaning_notebook.ipynb` | Main notebook — all 21 techniques + 7 business questions (executed, with outputs). |
| `clean_online_retail.csv` | Cleaned completed-sales dataset (522,568 rows). |
| `data_dictionary.md` | Dictionary of the final columns. |
| `findings_summary.md` | One-page answers to the seven business questions. |
| `cleaning_decisions_log.md` | The judgment calls made and why. |
| `chart_monthly_revenue.png`, `chart_top_products.png`, `chart_top_markets.png` | Findings charts. |
| `build_notebook.py` | Generator that builds the notebook (reproducibility helper). |
| `requirements.txt` | Python libraries and versions. |

> `data.csv` and `Online_Retail.xlsx` are the raw inputs and are **not** committed (see *Download the dataset*).

## Download the dataset
The notebook reads a file named **`data.csv`** in the project root.

**Option A — Kaggle (recommended, matches the assignment):**
1. Open https://www.kaggle.com/datasets/carrie1/ecommerce-data → **Download**, unzip.
2. Place the resulting `data.csv` (~45 MB, 541,909 rows) in the project root.

Or with the Kaggle API:
```bash
pip install kaggle            # put kaggle.json in ~/.kaggle/
kaggle datasets download -d carrie1/ecommerce-data
unzip ecommerce-data.zip      # -> data.csv
```

**Option B — UCI original (no Kaggle account needed):** download the original Excel file and convert
it to the exact `data.csv` the notebook expects:
```bash
curl -L -o Online_Retail.xlsx \
  "https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx"
python3 - <<'PY'
import pandas as pd
df = pd.read_excel("Online_Retail.xlsx")
df["InvoiceDate"] = pd.to_datetime(df["InvoiceDate"]).dt.strftime("%m/%d/%Y %H:%M")
df.to_csv("data.csv", index=False, encoding="ISO-8859-1")
print("wrote data.csv", df.shape)
PY
```

## How to run
```bash
pip install -r requirements.txt
# ensure data.csv is in the project root, then:
jupyter notebook cleaning_notebook.ipynb        # run all cells
# or run headless end-to-end:
jupyter nbconvert --to notebook --execute --inplace cleaning_notebook.ipynb
```
Running the notebook regenerates `clean_online_retail.csv` and the three chart PNGs.

## Summary of findings
- **~£10.2M** total revenue; sharp seasonal peak in **November (~+84% vs an average month)**.
- Revenue and unit best-seller lists differ — a mix of **priced margin drivers** and **cheap traffic staples**.
- Top non-UK markets: **Netherlands & Ireland** (few big wholesalers); **Germany & France** have the
  broadest customer bases → best expansion bets.
- **Wholesale-driven:** top 1% of customers ≈ **32% of revenue**; non-UK orders (~£813) dwarf UK (~£487).
- Cancellations: **~1.7% of lines, ~9% by value** — concentrated, mostly admin/large reversals.
- Cleaning removed **~3.6%** of raw rows; trustworthy for top-line reporting, with a footnote that
  customer-level figures cover the ~75% of revenue with a known customer ID.

See `findings_summary.md` for the full one-pager.
