# Findings Summary — Cobblestone Gifts FY Sales Review
**Prepared for the Head of Commercial · based on `clean_online_retail.csv` (522,568 completed-sale lines, Dec 2010 – Dec 2011)**

> All figures are on cleaned, completed sales (cancellations, non-products, and impossible prices/quantities removed). Per-customer figures cover the ~75% of revenue with a known customer ID.

### 1 · Seasonality
Total revenue for the year was **≈ £10.2M**. Sales build through the autumn and **peak in November 2011 at ~£1.45M — about 84% above the average month**, as wholesale buyers stock up for Christmas. (December 2011 reads low only because the data stops on the 9th.)
**→ Sep–Nov makes the year; protect stock and staffing through that window.** *(see `chart_monthly_revenue.png`)*

### 2 · Best sellers
The top-10-by-revenue and top-10-by-units lists only partly overlap. Revenue leaders such as the **Regency Cakestand 3 Tier (~£174k)** are higher-priced items; volume leaders (cake cases, popcorn holders) are cheap, fast-moving staples.
**→ Keep both: priced items drive margin, cheap staples drive traffic. Don't rank products by units alone.** *(see `chart_top_products.png`)*

### 3 · Markets
Outside the UK, the **Netherlands (~£284k) and Ireland (~£271k)** lead on revenue — each powered by a few large wholesale accounts. **Germany and France** have the **broadest customer bases (~90 distinct customers each)** on healthy revenue.
**→ Expand into Germany and France first — demand there is spread across many buyers, not one whale.** *(see `chart_top_markets.png`)*

### 4 · Customer concentration
This is a **wholesale-driven business**. The **top 1% of customers (~43 accounts) generate ~32% of revenue**, and the single largest buyer spends ~£279k.
**→ Retaining the top tier is the #1 commercial priority; losing a handful of accounts would dent the year.**

### 5 · Order value
Average order value is **~£518**. **Non-UK orders (~£813) are far larger than UK orders (~£487)** — overseas demand is dominated by bulk wholesale, while the UK mix includes many smaller retail baskets.
**→ Overseas customers are fewer but buy big; tailor logistics/terms to large shipments.**

### 6 · Returns & cancellations
Cancellations are **~1.7% of lines but ~9% of revenue by value** — a few large reversals, not many small ones. Much of the value is administrative (`AMAZONFEE`, `Manual` adjustments) plus a handful of big wholesale order reversals.
**→ Concentrated, not systemic; monitor the few return-prone accounts.**

### 7 · Data-quality memo
We removed **~3.6% of raw rows** (cancellations 9,288; non-products 2,332; bad quantities 1,336; bad prices 1,164; duplicates 5,221) and **kept** the ~131k rows missing a customer ID (real sales, flagged).
**Trust for a board report?** **Yes for totals, seasonality, products, and markets** (built on 96% clean, consistent rows). **One caveat:** per-customer claims cover only the ~75% of revenue with a known ID, so customer counts/concentration are directional — footnote in the deck.

---
*Charts: `chart_monthly_revenue.png`, `chart_top_products.png`, `chart_top_markets.png`. Full methodology in `cleaning_notebook.ipynb`; judgment calls in `cleaning_decisions_log.md`.*
