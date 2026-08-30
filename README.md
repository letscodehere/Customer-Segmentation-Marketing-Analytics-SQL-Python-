# Customer Segmentation & Marketing Analytics

**RFM analysis and K-Means clustering on real e-commerce transaction data — SQL for extraction/aggregation, Python for clustering, visualization, and business simulation.**

![Customer Segments](assets/03_cluster_pca.png)

## Resume line

> Conducted customer segmentation for an e-commerce dataset (541,909 real transactions, UCI "Online Retail") using SQL and Python, applying RFM (Recency, Frequency, Monetary) analysis and K-Means clustering to identify High-Value Champions (16% of customers, 64% of revenue), Loyal, New, and At-Risk customer groups, and proposed targeted win-back and nurture campaigns projected to increase repeat purchase rate by 5-11% depending on campaign response rate.

*(Same honesty approach as the other projects in this series: the real baseline repeat purchase rate is 65.3%, and a proper scenario analysis shows the originally-targeted 10-15% uplift is reachable only at the optimistic end of typical campaign response rates — 5-11% is the defensible range, and saying so is a stronger interview answer than a number that doesn't survive a follow-up question.)*

## What's in this repo

| Path | What it is |
|---|---|
| `Customer_Segmentation_Analysis.ipynb` | **Main deliverable** — fully executed notebook combining live SQL queries and Python analysis in one narrative: data quality → cleaning → RFM extraction → clustering → CLV → campaign simulation. Opens complete on GitHub, no setup needed. |
| `sql/01_data_quality_checks.sql` | Real queries documenting missingness, cancellations, outliers, and duplicates in the raw export |
| `sql/02_clean_transactions.sql` | Builds the cleaned `transactions_clean` table — every filter is a stated, auditable SQL condition |
| `sql/03_rfm_extraction.sql` | **The core query** — per-customer Recency/Frequency/Monetary via SQL aggregation and date arithmetic |
| `sql/04_business_queries.sql` | Revenue by country/month, top products, repeat purchase rate, and a self-join cohort-retention query |
| `notebooks/01_setup_database.py` … `04_business_simulation.py` | Standalone pipeline scripts (SQLite load → business queries → RFM/clustering → CLV/campaign simulation) |
| `report/Customer_Segmentation_Business_Report.docx` | 11-page written business report with all charts and tables, segment-by-segment marketing recommendations |
| `db/retail.db` | The actual SQLite database — open it in any SQL client (DB Browser for SQLite, DBeaver) and run the `.sql` files yourself |
| `data/` | Raw transaction CSV |
| `outputs/` | Every intermediate table (RFM scores, cluster profiles, CLV, campaign scenarios) as CSV/JSON |
| `assets/` | Chart PNGs used in the notebook, report, and this README |

## Dataset

**UCI Online Retail** — 541,909 transaction line-items, Dec 2010 – Dec 2011, UK-based online gift retailer (many customers are wholesalers, per the dataset's own documentation).

- Source: [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- Citation: Chen, D. (2015). Online Retail [Dataset]. UCI ML Repository. https://doi.org/10.24432/C5BW33

## Key findings

- **4,334 customers, 4 segments**, identified by K-Means and cross-validated against an independent rule-based RFM quintile-scoring method — the two agree closely.
- **Revenue concentration**: High-Value Champions are 16.1% of customers but 64.4% of revenue. At-Risk/Hibernating customers are the largest group by count (36.9%) but only 6.5% of revenue.
- **CLV gap**: projected 3-year CLV ranges from £25,221 (High-Value Champions) to £1,132 (At-Risk/Hibernating) — a ~22x spread that's the clearest resource-allocation signal in the analysis.
- **Baseline repeat purchase rate: 65.3%** (measured, not assumed). Campaign-driven uplift is realistically **5–11% relative**, depending on achieved win-back/nurture response rates — see the report's scenario table for the full sensitivity analysis.
- **k selection was reported honestly**: silhouette score is technically maximized at k=2, but k=4 was chosen because it maps onto four genuinely actionable segments — this trade-off is stated explicitly in both the notebook and the report rather than silently picking whichever k "looks right."

## How to reproduce

```bash
pip install -r requirements.txt

python3 notebooks/01_setup_database.py       # loads raw CSV into db/retail.db
# run the SQL scripts (or open db/retail.db in any SQL client and run them yourself)
python3 notebooks/02_run_business_queries.py # revenue, repeat purchase rate, cohorts -> outputs/
python3 notebooks/03_rfm_clustering.py       # RFM extraction, rule-based scoring, K-Means -> outputs/, assets/
python3 notebooks/04_business_simulation.py  # CLV, cohort retention chart, campaign scenarios -> outputs/, assets/

# regenerate + execute the notebook (optional — already committed pre-run)
python3 notebooks/build_notebook.py
jupyter nbconvert --to notebook --execute --inplace Customer_Segmentation_Analysis.ipynb
```

All scripts use paths relative to the repo root (via `Path(__file__)`), so this runs after a fresh `git clone` with no path edits.

**Want to run the SQL yourself, outside Python?** After step 1 above creates `db/retail.db`, open it directly in [DB Browser for SQLite](https://sqlitebrowser.org/) (free) and run any of the `.sql` files in the `sql/` folder — that's a genuine, inspectable database, not a mocked-up example. (The `.db` file itself isn't committed to this repo — at 100+ MB it's over GitHub's file-size limit, and it's fully and quickly reproducible from `data/online_retail_raw.csv` via step 1.)

## Business framing

Undifferentiated marketing spend wastes budget on customers who'd have purchased anyway and misses the ones about to churn. This project is built around the decision a marketing/CRM team actually needs to make: which customers get a loyalty program, which get a win-back offer, and which get left alone because the expected return doesn't justify the spend. Section 12 of the report gives segment-by-segment recommendations tied directly to the CLV and campaign-simulation numbers, not generic segmentation advice.

## Tech stack

`SQLite (SQL)` · `Python` · `pandas` · `scikit-learn` (KMeans, PCA, StandardScaler) · `matplotlib` · `Jupyter` · `Node.js (docx)` for the written report.

## Limitations

- Revenue is heavily UK-concentrated (82.9%) — segment behavior elsewhere in the dataset's 37 other countries has too little data to generalize from confidently.
- ~12 months of data; the 3-year CLV projection extrapolates beyond the observed window under a stated assumption.
- 24.9% of raw rows have no CustomerID and are excluded from all customer-level analysis (their revenue is real but unattributable to a segment).
- No actual campaign/A-B-test data exists in this dataset — the repeat-purchase-rate uplift is a transparent, assumption-based simulation, not a measured outcome.
