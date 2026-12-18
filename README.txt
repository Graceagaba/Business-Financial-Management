# Nile Retailers — Financial Management Exam (Milestone 2)

Data management, integration and exploratory data analysis of customer behaviour,
sales transactions and monthly branch financials for **Nile Retailers (Uganda)**.

## Contents

- [Overview](#overview)
- [Datasets](#datasets)
- [Notebook structure](#notebook-structure)
- [Key findings](#key-findings)
- [How to run](#how-to-run)
- [Requirements](#requirements)
- [Limitations](#limitations)

## Overview

This notebook covers **Milestone 2: Data Management and Exploratory Data Analysis**:

1. **Data inspection & preparation** — structure, missing values, duplicates, consistency checks, outlier review and cleaning decisions.
2. **Dataset integration** — linking `Customer_Behaviour` to `Sales_Transactions` on `Customer_ID`.
3. **Descriptive summaries & visualisations** — distributions, churn rates and segment comparisons.

All monetary values are in **Uganda shillings (UGX)**.

## Datasets

| Dataset | Rows × Columns | Grain | Key identifier |
|---|---|---|---|
| `Customer_Behaviour` | 800 × 13 | One row per customer | `Customer_ID` |
| `Sales_Transactions` | 6,000 × 17 | One row per transaction (Jan 2024 – Dec 2025) | `Transaction_ID` |
| `Monthly_Branch_Financials` | 96 × 18 | One row per branch per month (4 branches × 24 months) | `Branch` + `Month` |

Source file: `Nile_Retailers_Project_Exam_Data.xlsx` (three sheets with the same names as the datasets).

## Notebook structure

| Section | What it does |
|---|---|
| **a) Data inspection and preparation** | Loads sheets, checks dtypes, missing values, duplicates, consistency identities (revenue, COGS, gross profit, balance sheet), and 1.5×IQR outliers. Documents every cleaning decision with flag columns. |
| **b) Integrate datasets** | Left-joins transactions to customers (`validate="many_to_one"`), confirms 6,000/6,000 matched and all 800 customers have ≥1 transaction. |
| **c) Descriptive summaries and visualisations** | Summary statistics, churn rate (21.4%), segment breakdowns (loyalty, gender, customer type, location), and behaviour charts. |

## Key findings

- **No duplicates** in `Customer_ID`, `Transaction_ID` or `Branch-Month`.
- **Missing values:** `Location` 24 (3.0%), `Satisfaction_Score` 20 (2.5%), `Complaints` 16 (2.0%), `Product_Category` 48 (0.8%), `Discount_Rate` 60 (1.0%). No missing values in financials.
  - `Location` and `Product_Category` → recoded to `"Unknown"` with flag columns.
  - `Discount_Rate` → recalculated exactly from `Discount_UGX / (Quantity × Unit_Price)`.
  - `Satisfaction_Score` and `Complaints` → **not imputed** (would bias survey-based models); excluded only from analyses that use them.
- **Consistency:** revenue, COGS and gross profit reconcile exactly; discount amount vs rate differs by ≤ UGX 93 (rounding); balance sheet balances within UGX 1.
- **Unusual but plausible:** 302 transactions with negative gross profit (heavy discounting), 77 fraud flags, 8 customers spending exactly UGX 30,000 (possible recording floor). All retained.
- **Integration:** all 6,000 transactions matched a customer; all 800 customers have 1–17 transactions (mean 7.5).
- **Churn:** overall 21.4%; non-loyalty members churn at 27.2% vs 13.4% for loyalty members.

## How to run

1. Clone the repo and open the notebook:
   ```bash
   git clone <your-repo-url>
   cd <your-repo>
   jupyter notebook Financial_Mgt_Exam.ipynb
   ```
2. Place `Nile_Retailers_Project_Exam_Data.xlsx` in the **same folder** as the notebook. The loader checks:
   ```python
   Path(r"D:\Datasets\Nile_Retailers_Project_Exam_Data.xlsx")
   Path("Nile_Retailers_Project_Exam_Data.xlsx")
   ```
   and falls back to the second path if the first doesn't exist.
3. Run all cells top-to-bottom (`Kernel → Restart & Run All`).

## Requirements

```text
pandas
numpy
matplotlib
seaborn
scipy
statsmodels
scikit-learn
openpyxl
jupyter
```

Install with:
```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn openpyxl jupyter
```

A random seed (`np.random.seed(42)`) is set for reproducibility.

## Limitations

- Customer attributes repeat on every transaction row, so frequent buyers carry more weight in transaction-level views; customer-level statistics are computed from `Customer_Behaviour`.
- The transaction `Branch` can differ from the customer's recorded `Location`.
- `Churned`, `Satisfaction_Score` and `Average_Monthly_Spending_UGX` are single values per customer — **no time dimension**, so trends over time cannot be studied.
- `Monthly_Branch_Financials` has only 24 points per branch, so seasonality cannot be confirmed.
- Associations are **cross-sectional and correlational**, not causal.

## Author

- **Name:** Kirabo Grace
- **Course/Exam:** Business,Management and Financial Analytics
- **Date:**18/12/2026