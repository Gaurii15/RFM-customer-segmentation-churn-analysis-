# RFM-customer-segmentation-churn-analysis-
End-to-end customer analytics on 1M+ e-commerce transactions: SQL Server cleaning, Python RFM segmentation with a 90-day churn flag, and an interactive Power BI dashboard.
<div align="center">

# 🛋️ RFM Customer Segmentation & Churn Analysis

### End-to-end customer analytics on 1M+ e-commerce transactions using **SQL Server, Python and Power BI**

![SQL Server](https://img.shields.io/badge/SQL%20Server-SSMS-CC2927?logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

![Dashboard preview](images/05-business-overview-customer.png)

</div>

> **Demo project.** This project uses the public *Online Retail II* dataset. The IKEA name is used only to create a realistic demo business scenario ("IKEA Gifting"). It is **not** real IKEA data and is not affiliated with or endorsed by IKEA.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Workflow](#-workflow)
- [Step 1: Data Cleaning in SQL](#-step-1-data-cleaning-in-sql)
- [Step 2: RFM Segmentation in Python](#-step-2-rfm-segmentation-in-python)
- [Step 3: Power BI Dashboard](#-step-3-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations-by-segment)
- [Limitations](#-limitations)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Future Improvements](#-future-improvements)
- [Project Details](#-project-details)

---

## 🎯 Project Overview

IKEA Gifting is a demo UK-based online retailer of all-occasion giftware and home decor, with a large share of wholesale buyers. Leadership had no structured view of which customers drive revenue or which are disengaging, so retention and marketing spend were reactive and untargeted.

This project builds that view end to end:

1. **Clean** two years of raw transactions in **SQL Server**.
2. **Score and segment** every customer with **RFM analysis in Python**, and flag churn.
3. **Visualise** the results in an **interactive Power BI dashboard** with recommended actions per segment.

| 5,881 | $17.4M | $2,954 | 50.9% |
|:---:|:---:|:---:|:---:|
| Customers analysed | Total revenue | Avg customer value | Customers churned |

---

## 💼 Business Problem

**Objective:** Identify the most valuable customer segments and quantify churn risk, so marketing, CRM and retention teams can prioritise effort and spend instead of treating every customer the same.

**Business questions answered**

1. Who are our most valuable customers, and how much revenue do they contribute?
2. Which customers have gone quiet and are at risk of churning?
3. How do customer value and retention trend over time?
4. How do value and churn risk differ across countries?
5. What specific actions should the business take for each segment?

**Scope:** SQL cleaning, Python RFM segmentation, a fixed 90-day churn flag and a Power BI dashboard. Out of scope: predictive churn modelling, product-level recommendations, real-time scoring and running campaigns.

---

## 📦 Dataset

| Item | Detail |
|---|---|
| **Source** | [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (donated by Daqing Chen) |
| **Licence** | CC BY 4.0 |
| **Period** | 1 Dec 2009 to 9 Dec 2011 |
| **Size** | 1,067,371 rows across two yearly sheets (`Year 2009-2010`, `Year 2010-2011`) |
| **Columns** | `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer_ID`, `Country` |

> The source is a UK retailer, so original prices are in sterling. The dashboard shows a `$` symbol for presentation only. No currency conversion was applied.

**Citation:** Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

---

## 🛠️ Tech Stack

| Stage | Tool | Purpose |
|---|---|---|
| Clean and explore | **SQL Server (SSMS)** | Combine sheets, convert types, profile quality, de-duplicate |
| Analyse | **Python** (pandas, openpyxl, Jupyter) | RFM scoring, segmentation, churn flag |
| Visualise | **Power BI** | Interactive dashboard with drill-down |

---

## 🔄 Workflow

```mermaid
flowchart LR
    A["📄 Raw data<br/>Online Retail II<br/>1.07M rows"] --> B["🗄️ SQL Server<br/>Combine, validate,<br/>de-duplicate"]
    B --> C["🐍 Python<br/>RFM scores,<br/>segments, churn flag"]
    C --> D["📊 Power BI<br/>KPIs, segments,<br/>countries, trends"]
```

---

## 🗄️ Step 1: Data Cleaning in SQL

**File:** [`sql/SQLQuery1.sql`](sql/SQLQuery1.sql)

| Step | What was done |
|---|---|
| Import and combine | Imported both yearly sheets, checked row counts, stacked them with `UNION ALL` into `RetailCombined` and added a `SourceSheet` column |
| Safe type conversion | `TRY_CONVERT` for dates (styles 120 and 105 via `COALESCE`) and price (`DECIMAL(10,2)`), so bad values become `NULL` instead of failing |
| Validate | Counted total rows, failed dates and failed prices |
| Quality checks | Missing `Customer_ID`, zero or negative quantity, missing `Description`, exact duplicates |
| De-duplicate | `ROW_NUMBER()` over all columns, kept `RowNum = 1`, saved as `RetailCleaned` |

**Data profile**

| Metric | Value |
|---|---|
| Raw rows | 1,067,371 |
| Rows after de-duplication | **1,033,036** (34,335 exact duplicates removed, 3.2%) |
| Rows without `Customer_ID` | 235,151 (22.8%), excluded from RFM |
| Rows missing `Description` | 4,275 (0.4%), no impact on the analysis |

```sql
WITH Deduped AS (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY Invoice, StockCode, Description, Quantity,
                 InvoiceDate, Price, Customer_ID, Country
    ORDER BY (SELECT NULL)) AS RowNum
  FROM dbo.RetailCombined )
SELECT ... INTO dbo.RetailCleaned FROM Deduped WHERE RowNum = 1;
```

<p align="center">
  <img src="images/01-ssms-import-validation.png" width="48%" alt="SSMS import and validation">
  <img src="images/02-ssms-dedupe-cleaned.png" width="48%" alt="SSMS de-duplication and cleaned table">
</p>

---

## 🐍 Step 2: RFM Segmentation in Python

**File:** [`python/IKEA_RFM_Segmentation.ipynb`](python/IKEA_RFM_Segmentation.ipynb)

The cleaned data was filtered to rows with a `Customer_ID` and `Quantity > 0`. A **snapshot date of 10 Dec 2011** (the day after the last transaction) acts as "today".

| Metric | Calculation | Scoring (1 to 5) |
|---|---|---|
| **Recency (R)** | Days from the customer's last invoice to the snapshot date | Quintiles, reversed so recent buyers score 5 |
| **Frequency (F)** | Number of distinct invoices | Quintiles on `rank(method='first')` to avoid tied bin edges |
| **Monetary (M)** | Sum of `Quantity x Price` | Quintiles, highest spenders score 5 |
| **Churn flag** | `IsChurned = Recency > 90` | No purchase in the last 90 days |

**Segment rules** (checked top to bottom, first match wins)

| Order | Segment | Rule | Meaning |
|:---:|---|---|---|
| 1 | 🏆 Champions | R ≥ 4 and F ≥ 4 and M ≥ 4 | Recent, frequent, highest spend |
| 2 | 💙 Loyal | R ≥ 3 and F ≥ 3 | Consistent, moderate to high value |
| 3 | ⚠️ At Risk | R ≤ 2 and F ≥ 3 | Frequent buyers who have gone quiet |
| 4 | 🌱 New | R ≥ 4 and F ≤ 2 | Recent, not yet repeat buyers |
| 5 | 👀 Needs Attention | R = 3 and F ≤ 2 | Mid recency, low frequency |
| 6 | 💤 Lost | Everything else (R ≤ 2 and F ≤ 2) | No meaningful recent activity |

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5,4,3,2,1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1,2,3,4,5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1,2,3,4,5]).astype(int)
rfm['IsChurned'] = rfm['Recency'] > 90
```

The scores were merged back onto the transaction rows (with `InvoiceMonth` and `Revenue` columns) and exported to `EcommerceDashboardData.xlsx`, the Power BI data source.

<p align="center">
  <img src="images/03-python-load-data.png" width="48%" alt="Jupyter data load">
  <img src="images/04-python-rfm-table.png" width="48%" alt="Jupyter RFM table">
</p>

---

## 📊 Step 3: Power BI Dashboard

| Page | Contents |
|---|---|
| **Home / Navigation** | Landing page with buttons to the analysis pages |
| **Business Overview** | KPI cards (Total Customers, Total Revenue, Avg Customer Value, Churned %), Customer / Revenue toggle, Customers and Revenue by Segment, Retention by Segment, trends by Month, Quarter and Year |
| **RFM Analysis** | Segment / Country toggle, Segment Performance Summary, Segment by Avg Customer Value, Country Performance Summary, Top 5 Countries by Avg Customer Value, Churned % by Month, Quarter and Year |

**Dashboard features**

| Feature | How it is used |
|---|---|
| 🔖 **Bookmarks** | Bookmark-driven toggle buttons switch the same page between **Customer / Revenue** views (Business Overview) and **Segment / Country** views (RFM Analysis) |
| 🎨 **Conditional formatting** | Heat-map colour scales: Total Customers (blue) and Total Revenue (yellow) in the Segment Performance Summary, and average R, F and M scores (yellow, blue, grey) in the Country Performance Summary |
| 🎚️ **Slicers** | Month, Year, Quarter, Country, Segment and IsChurned, applied across all visuals |
| 🧭 **Navigation** | Clear all slicers button, back arrow and Home page links |

### Business Overview

| Customer view | Revenue view |
|:---:|:---:|
| ![Business Overview Customer](images/05-business-overview-customer.png) | ![Business Overview Revenue](images/06-business-overview-revenue.png) |

### RFM Analysis

| Segment view | Country view |
|:---:|:---:|
| ![RFM Segment](images/07-rfm-analysis-segment.png) | ![RFM Country](images/08-rfm-analysis-country.png) |

---

## 🔍 Key Insights

| Segment | Customers | % of customers | Revenue | % of revenue | Avg value / customer |
|---|---:|---:|---:|---:|---:|
| Champions | 1,291 | 22.0% | $11,836,648 | 68.1% | $9,169 |
| Loyal | 1,416 | 24.1% | $2,701,267 | 15.5% | $1,908 |
| At Risk | 821 | 14.0% | $1,586,359 | 9.1% | $1,932 |
| Lost | 1,524 | 25.9% | $653,885 | 3.8% | $429 |
| New | 442 | 7.5% | $392,022 | 2.3% | $887 |
| Needs Attention | 387 | 6.6% | $204,624 | 1.2% | $529 |
| **Total** | **5,881** | **100%** | **$17,374,804** | **100%** | **$2,954** |

1. **A fifth of customers deliver two thirds of revenue.** 1,291 Champions (22.0%) generate $11.8M (68.1%), about $9.2K each versus $2,954 overall. Lost, New and Needs Attention are 40% of customers but only 7.2% of revenue.
2. **Half of the customer base is churned.** 50.9% had no purchase in 90 days. All 1,524 Lost and 821 At Risk customers are churned, while no Champion or New customer is. Churned Lost and At Risk customers represent $2.24M (12.9%) of historic revenue.
3. **At Risk is the best win-back pool.** 821 customers with $1.59M historic revenue, about $1.9K each, equal to a Loyal customer and roughly 4.5x a Lost customer ($429).
4. **Loyal customers are already slipping.** 446 of 1,416 Loyal customers (31.5%) have passed the 90-day line, so a reminder before day 90 could stop them becoming At Risk.
5. **Q4 is the revenue engine.** Q4 brings $6.2M (about 36% of revenue) versus $3.4M in Q1. The ramp starts in September and peaks in November at about $2.32M and 2,584 customers.
6. **Growth has stalled.** 2010 revenue was $8.4M (4,233 customers) and 2011 was $8.3M (4,220 customers). 2011 data ends on 9 December, so this slightly understates 2011, but there is no growth.
7. **Churn by period reflects recency, not improvement.** The churn flag is measured once, on 10 Dec 2011, so recent periods naturally look better. The useful signal: 56.3% of 2010 shoppers have not returned, against 40.2% of December 2009 shoppers, suggesting many 2010 customers were one-time buyers.
8. **Country markets differ sharply in value.** Netherlands customers (22) generate $554K, about $25.2K each and roughly 8.5x the overall average. Top 5 by average value: EIRE $123K, Singapore $25.3K, Netherlands $25.2K, Australia $11.3K and Denmark $5.7K. EIRE's figure points to a few very large, probably wholesale, accounts.

> **What this means:** Retention effort should be weighted toward Champions and At Risk customers rather than spread evenly. With stable customer numbers and 50.9% churn, the business is replacing customers rather than growing, so win-back and retention are the clearest route to growth. Marketing capacity should peak from September.

---

## ✅ Recommendations by Segment

| Segment | Goal | Recommended actions and KPI |
|---|---|---|
| 🏆 **Champions** | Protect and reward | VIP or loyalty programme with early access to new ranges; account managers for large wholesale buyers; avoid heavy discounting. **KPI:** retention rate, repeat order value |
| 💙 **Loyal** | Grow | Bundles and cross-sell; tiered rewards toward Champion status; reminder at about 60 days of inactivity. **KPI:** % moving to Champions |
| ⚠️ **At Risk** | Win back (top priority) | Personalised win-back offers based on past categories; time-limited incentives; start with the highest past spenders. **KPI:** reactivation rate, revenue recovered |
| 👀 **Needs Attention** | Re-engage | Reminder emails before day 90; seasonal and trending product promotions. **KPI:** repeat purchase rate |
| 🌱 **New** | Convert to repeat | Welcome series and a second-purchase incentive within 30 to 45 days. **KPI:** second-purchase rate |
| 💤 **Lost** | Low-cost reactivation | Automated, low-cost campaigns only; exclude from paid media; suppress after repeated non-response. **KPI:** cost per reactivation |

**Across all segments:** start Q4 campaigns in September, and build a follow-up journey that turns Q4 first-time buyers into repeat customers.

---

## ⚠️ Limitations

- **Fixed 90-day churn rule** (per the project brief) is simple but not statistically derived. Wholesale buyers with longer buying cycles may be flagged too early. Wholesale and retail customers could not be separated.
- **Customers without an ID are excluded** (22.8% of rows). **Monetary is gross spend**, because returns are excluded rather than netted off. Non-product lines such as postage were not filtered.
- **Average R, F and M scores in Power BI are weighted by transaction count**, because the data is transaction-level. This is why the Total row shows about 4.3 for F and M even though quintile scores average 3.0 per customer. Use them to compare segments and countries, not as absolute values.
- **Country page totals differ slightly** (5,726 customers, $16.17M versus 5,881 and $17.37M) because that table carries an active filter.

---

## 📁 Repository Structure

```text
rfm-customer-segmentation-churn-analysis/
│
├── data/
│   ├── raw/                          # Online Retail II (not committed, see data/README.md)
│   └── processed/                    # RetailCleaned.csv, EcommerceDashboardData.xlsx (not committed)
│
├── sql/
│   └── SQLQuery1.sql                 # Import, clean, validate, de-duplicate
│
├── python/
│   └── IKEA_RFM_Segmentation.ipynb   # RFM scoring, segments, churn flag, export
│
├── powerbi/
│   └── IKEA_Customer_Analytics.pbix  # 3-page interactive dashboard
│
├── docs/
│   ├── IKEA_Gifting_BRD.docx         # Business Requirements Document
│   └── Project_Documentation.docx    # Full project write-up
│
├── images/                           # Screenshots used in this README
│   ├── 01-ssms-import-validation.png
│   ├── 02-ssms-dedupe-cleaned.png
│   ├── 03-python-load-data.png
│   ├── 04-python-rfm-table.png
│   ├── 05-business-overview-customer.png
│   ├── 06-business-overview-revenue.png
│   ├── 07-rfm-analysis-segment.png
│   └── 08-rfm-analysis-country.png
│
├── .gitignore
└── README.md
```

---

## 🚀 How to Run

**Requirements:** SQL Server with SSMS, Python 3 with `pandas` and `openpyxl`, Jupyter, Power BI Desktop.

1. **Get the data.** Download `online_retail_II.xlsx` from the [UCI repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and place it in `data/raw/`.
2. **SQL.** Create the database `EcommerceCustomerAnalytics`, import both sheets as `Year 2009-2010` and `Year 2010-2011`, then run [`sql/SQLQuery1.sql`](sql/SQLQuery1.sql). Export `dbo.RetailCleaned` to `data/processed/RetailCleaned.csv` **without a header row**.
3. **Python.** Install dependencies and run all notebook cells:
   ```bash
   pip install pandas openpyxl jupyter
   jupyter notebook python/IKEA_RFM_Segmentation.ipynb
   ```
   This creates `EcommerceDashboardData.xlsx`. Update the file paths in the notebook to match your folders.
4. **Power BI.** Open `powerbi/IKEA_Customer_Analytics.pbix`, point the data source to `EcommerceDashboardData.xlsx` and refresh.

---

## 🔮 Future Improvements

- Build a **predictive churn model** (logistic regression or gradient boosting) to score customers before they lapse.
- Estimate **customer lifetime value** to refine investment by segment.
- Separate **wholesale vs retail** customers using order-size patterns.
- Compare the rule-based segments against **K-means clustering** on the same RFM features.
- Add **product-category affinity** to personalise win-back offers.
- **Automate** the pipeline with a monthly scheduled refresh.

---

## 👩‍💻 Project Details

| | |
|---|---|
| **Project name** | IKEA Gifting: Customer Analytics & RFM Segmentation |
| **Prepared by** | **Gauri Borse**, Data Analyst |
| **Education** | B.Tech, Computer Engineering |
| **GitHub** | [github.com/your-username](https://github.com/your-username) |
| **LinkedIn** | [linkedin.com/in/your-profile](https://www.linkedin.com/in/your-profile) |

If you found this project useful, consider giving it a ⭐

---

<div align="center">
<sub>Made by Gauri Borse · Demo project, IKEA branding for illustration only</sub>
</div>

