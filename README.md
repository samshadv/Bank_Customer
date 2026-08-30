# Bank Customer Insights & Interactive Dashboard

> **End-to-end Data Analysis | Python · Excel · Power BI**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-blue?logo=numpy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Excel](https://img.shields.io/badge/Excel-Pivot%20Tables-darkgreen?logo=microsoftexcel)
![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)

---

##  Project Overview

Analysed **868,118 banking transactions** to uncover customer behaviour patterns that support **targeted marketing**, **risk assessment**, and **customer retention strategy**.

The project follows a complete 3-tool data workflow:

```
Raw Data (1M+ rows)
       ↓
 Excel — Quick pivot table exploration
       ↓
 Python — Deep cleaning, feature engineering & 15 EDA visualisations
       ↓
 Power BI — 4-page interactive dashboard with DAX measures
```

---

##  Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python (Pandas, NumPy)** | Data cleaning, feature engineering, statistical analysis |
| **Matplotlib & Seaborn** | 15 professional visualisations |
| **Jupyter Notebook** | Interactive development environment |
| **Excel** | Pivot tables, charts, initial exploration |
| **Power BI** | 4-page interactive dashboard with DAX measures |

---

##  Project Structure

```
Bank_Customer_Insights/
│
├──  Bank_Customer_Insights_EDA.ipynb   ← Main analysis notebook (15 plots)
├──  Bank_Customer_Insights_Excel.xlsx  ← Excel pivot analysis (7 sheets)
├──  bank_cleaned_for_powerbi.csv       ← Cleaned & enriched dataset
├──  POWERBI_DASHBOARD_GUIDE.md         ← Power BI build guide & DAX measures
│
├──  Visualisations/
│   ├── plot_01_age_distribution.png
│   ├── plot_02_gender_analysis.png
│   ├── plot_03_income_bands.png
│   ├── plot_04_transaction_trends.png
│   ├── plot_05_top_locations.png
│   ├── plot_06_balance_vs_txn.png
│   ├── plot_07_day_of_week.png
│   ├── plot_08_heatmap.png
│   ├── plot_09_segmentation_matrix.png
│   ├── plot_10_txn_bands.png
│   ├── plot_11_gender_agegroup.png
│   ├── plot_12_balance_distribution.png
│   ├── plot_13_city_stats.png
│   ├── plot_14_monthly_heatmap.png
│   └── plot_15_executive_dashboard.png
│
└──  README.md
```

---

##  Dataset

| Property | Detail |
|----------|--------|
| **Source** | bank_transactions.csv |
| **Raw Rows** | 1,048,567 transactions |
| **After Cleaning** | 868,118 rows |
| **Columns** | 9 original → 16 after feature engineering |
| **Date Range** | August – October 2016 |

### Original Columns
`TransactionID` · `CustomerID` · `CustomerDOB` · `CustGender` · `CustLocation` · `CustAccountBalance` · `TransactionDate` · `TransactionTime` · `TransactionAmount (INR)`

---

##  Data Cleaning Steps

- ✅ Parsed `CustomerDOB` and `TransactionDate` to proper datetime format
- ✅ Engineered `Age` column from date of birth using reference date
- ✅ Removed invalid gender records (value = 'T')
- ✅ Removed logical age outliers (Age < 10 or Age > 100)
- ✅ Dropped rows with missing critical fields (DOB, Account Balance)
- ✅ Filled minor nulls in CustLocation with 'Unknown'

---

##  Feature Engineering

Three new columns created using **`pd.cut()` binning technique**:

| Feature | Type | Bands |
|---------|------|-------|
| `IncomeBand` | Account Balance segmentation | Very Low · Low · Medium · High · Very High |
| `AgeGroup` | Customer age segmentation | Youth · Young Adult · Middle Age · Senior · Elder |
| `TxnBand` | Transaction amount segmentation | Micro · Small · Medium · Large · Very Large |

---

## 📈 EDA — 15 Visualisations

| # | Plot | Key Finding |
|---|------|-------------|
| 1 | Age Distribution | Most customers are Young Adults (26–35) |
| 2 | Gender Analysis | 73% male, females have comparable transaction amounts |
| 3 | Income Bands | 60% customers in Low/Very Low balance bands |
| 4 | Transaction Trends | Monthly volume and amount trends over time |
| 5 | Top 15 Locations | Mumbai, Delhi, Bangalore are top 3 cities |
| 6 | Balance vs Txn Scatter | Higher balance = larger transactions |
| 7 | Day of Week | Weekday transactions dominate |
| 8 | Correlation Heatmap | Weak linear correlations — non-linear patterns |
| 9 | Segmentation Matrix | Young Adults + Low Income = largest segment |
| 10 | Transaction Bands | Micro transactions most frequent by count |
| 11 | Gender × Age Group | Male Young Adults are the dominant sub-group |
| 12 | Balance Distribution | 75% customers below Rs.50K balance |
| 13 | City-wise Stats | High balance cities ≠ always high transaction cities |
| 14 | Monthly Heatmap | August has highest transaction volume |
| 15 | Executive Dashboard | All KPIs in one master summary view |

---

##  Excel Analysis (7 Sheets)

| Sheet | Content |
|-------|---------|
|  README | Project overview and sheet guide |
|  Raw Sample | First 1,000 rows of cleaned data |
|  Pivot - Location | Total Transaction Amount & Count by City (Top 30) |
|  Pivot - Gender | Gender summary + Gender × Income Band crosstab |
|  Pivot - Age | Full analysis by Age Group with bar chart |
|  Pivot - Monthly | Year × Month trend with DataBar formatting |
|  Key Insights | 7 business insights with recommendations |

---

##  Key Business Insights

| # | Insight | Business Action |
|---|---------|----------------|
| 1 | **73% male customers** dominate transactions | Launch female-targeted savings & insurance products |
| 2 | **Young Adults (26–35)** are the largest segment | Focus loans, SIPs & credit cards on this group |
| 3 | **60% customers** in Low/Very Low balance bands | Risk flag for credit — prioritise financial literacy |
| 4 | **Mumbai, Delhi, Bangalore** are top 3 cities | Invest in branch capacity & digital UX in metros |
| 5 | **August** has the highest transaction volume | Pre-plan staffing and liquidity for peak months |
| 6 | **Higher balance = larger transactions** | High-balance customers are high-value — retain them |
| 7 | **Weekday transactions** dominate weekends | Schedule maintenance & batch jobs on weekends |

---

##  Power BI Dashboard (4 Pages)

| Page | Visuals |
|------|---------|
| **Page 1 — Executive Overview** | KPI cards, gender donut, income bar, monthly trend, slicers |
| **Page 2 — Demographics** | Age group bar, city treemap, balance by age, scatter |
| **Page 3 — Income Analysis** | Funnel chart, segmentation heatmap matrix, stacked bar |
| **Page 4 — Transaction Trends** | Area chart, day of week, gauge visual, city split |

**DAX Measures:** Total Transactions · Unique Customers · Total Amount · Avg Transaction Amount · Avg Account Balance · Avg Customer Age · Female % · High Value Customers

---

##  How to Run

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/bank-customer-insights.git
cd bank-customer-insights
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Open the notebook**
```bash
jupyter notebook Bank_Customer_Insights_EDA.ipynb
```

**4. Run all cells**
```
Kernel → Restart & Run All
```

>  Make sure `bank_transactions.csv` is in the same folder as the notebook before running.

---

##  Author

**Samm**
B.Tech Computer Science & IT
Ajeenkya DY Patil University, Pune (2024–2028)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/yourprofile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/yourusername)

---

*If you found this project helpful, please ⭐ star the repository!*
