# 📊 Power BI Dashboard Guide — Bank Customer Insights
## Multi-Page Dashboard Setup (Step-by-Step)

---

## 🔧 STEP 1 — Import the Cleaned Data

1. Open **Power BI Desktop**
2. Click **Home → Get Data → Text/CSV**
3. Select `bank_cleaned_for_powerbi.csv`
4. Click **Transform Data** to open Power Query Editor
5. Verify these column types:

| Column | Type |
|--------|------|
| TransactionID | Text |
| CustomerID | Text |
| CustomerDOB | Date |
| CustGender | Text |
| Age | Whole Number |
| AgeGroup | Text |
| CustLocation | Text |
| CustAccountBalance | Decimal Number |
| IncomeBand | Text |
| TransactionDate | Date |
| TransactionYear | Whole Number |
| TransactionMonth | Whole Number |
| TransactionDay | Text |
| TransactionTime | Whole Number |
| TransactionAmount (INR) | Decimal Number |
| TxnBand | Text |

6. Click **Close & Apply**

---

## 📐 STEP 2 — Create DAX Measures

In the **Model view**, create a dedicated **Measures Table**:
- Home → Enter Data → name it `_Measures` → Load

Then create these measures (right-click `_Measures` → New Measure):

```dax
-- 1. Total Transactions
Total Transactions = COUNTROWS('bank_cleaned_for_powerbi')

-- 2. Total Transaction Amount
Total Amount (INR) = SUM('bank_cleaned_for_powerbi'[TransactionAmount (INR)])

-- 3. Average Transaction Amount
Avg Transaction Amount = AVERAGE('bank_cleaned_for_powerbi'[TransactionAmount (INR)])

-- 4. Avg Account Balance
Avg Account Balance = AVERAGE('bank_cleaned_for_powerbi'[CustAccountBalance])

-- 5. Unique Customers
Unique Customers = DISTINCTCOUNT('bank_cleaned_for_powerbi'[CustomerID])

-- 6. Avg Customer Age
Avg Customer Age = AVERAGE('bank_cleaned_for_powerbi'[Age])

-- 7. Female Customer %
Female % = 
DIVIDE(
    COUNTROWS(FILTER('bank_cleaned_for_powerbi', 'bank_cleaned_for_powerbi'[CustGender] = "F")),
    COUNTROWS('bank_cleaned_for_powerbi'),
    0
) * 100

-- 8. High Value Customers (Balance > 2L)
High Value Customers = 
COUNTROWS(
    FILTER('bank_cleaned_for_powerbi',
        'bank_cleaned_for_powerbi'[CustAccountBalance] >= 200000)
)
```

---

## 🗂️ STEP 3 — Dashboard Pages

### PAGE 1 — Executive Overview (KPI Summary)

**Background colour:** #F5F7FA

**Add these visuals:**

1. **Card visual** → `Total Transactions` → Title: "Total Transactions"
2. **Card visual** → `Unique Customers` → Title: "Unique Customers"
3. **Card visual** → `Total Amount (INR)` → Format: ₹ Indian Lakhs
4. **Card visual** → `Avg Customer Age` → Title: "Avg Customer Age"
5. **Donut Chart** → Legend: `CustGender`, Values: `Total Transactions`
6. **Bar Chart** → Axis: `IncomeBand`, Values: `Total Transactions`
   - Sort by: Income Band order (Very Low → Very High)
7. **Line Chart** → X-axis: `TransactionMonth`, Values: `Total Transactions`, Legend: `TransactionYear`
8. **Slicer** → Field: `TransactionYear` (style: Dropdown)
9. **Slicer** → Field: `CustGender` (style: Tile)

---

### PAGE 2 — Customer Demographics

1. **Clustered Bar Chart** → Axis: `AgeGroup`, Values: `Total Transactions`, Legend: `CustGender`
2. **Treemap** → Group: `CustLocation`, Values: `Total Transactions` (Top 20 locations)
3. **Column Chart** → Axis: `AgeGroup`, Values: `Avg Account Balance`
4. **Scatter Chart** → X: `Avg Account Balance`, Y: `Avg Transaction Amount`, Details: `AgeGroup`
5. **Slicer** → `IncomeBand`
6. **Slicer** → `AgeGroup`

---

### PAGE 3 — Income & Transaction Analysis

1. **Funnel Chart** → Category: `IncomeBand`, Values: `Unique Customers`
2. **Clustered Column Chart** → Axis: `IncomeBand`, Values: `Avg Transaction Amount`, Legend: `CustGender`
3. **Heatmap (Matrix visual)** → Rows: `AgeGroup`, Columns: `IncomeBand`, Values: `Total Transactions`
   - Enable: Conditional Formatting → Background Colour → Gradient (White → Dark Blue)
4. **100% Stacked Bar** → Axis: `AgeGroup`, Values: `Total Transactions`, Legend: `TxnBand`
5. **Card** → `High Value Customers`

---

### PAGE 4 — Transaction Behaviour & Trends

1. **Area Chart** → X: `TransactionDate` (Month hierarchy), Y: `Total Amount (INR)`, Legend: `TransactionYear`
2. **Column Chart** → Axis: `TransactionDay`, Values: `Total Transactions`
   - Reorder: Mon–Sun using a sort column
3. **Stacked Bar** → Axis: `CustLocation` (Top 10), Values: `Total Transactions`, Legend: `TxnBand`
4. **Gauge visual** → Value: `Avg Transaction Amount`, Min: 0, Max: 5000, Target: 1574
5. **Slicer** → `TransactionYear`
6. **Slicer** → `CustLocation`

---

## 🎨 STEP 4 — Formatting Tips

| Element | Recommendation |
|---------|---------------|
| **Theme** | Use built-in "Executive" or "Tides" theme |
| **Primary colour** | #1f77b4 (Blue) |
| **Accent colour** | #ff7f0e (Orange) |
| **Font** | Segoe UI (all visuals) |
| **Title bar** | Add a dark header rectangle + white text per page |
| **Page navigator** | Insert → Buttons → Navigator for multi-page UX |
| **Tooltips** | Enable report-page tooltips for key visuals |
| **Mobile layout** | Enable for each page (View → Mobile layout) |

---

## 📋 STEP 5 — Recommended IncomeBand Sort Order

Power BI alphabetises by default. Fix the order:

1. Go to **Data view**
2. Select `IncomeBand` column
3. Column Tools → **Sort by Column** → create a helper column:

```dax
IncomeBand Sort = 
SWITCH('bank_cleaned_for_powerbi'[IncomeBand],
    "Very Low (< 10K)", 1,
    "Low (10K–50K)", 2,
    "Medium (50K–2L)", 3,
    "High (2L–10L)", 4,
    "Very High (> 10L)", 5,
    0
)
```
Then sort `IncomeBand` by `IncomeBand Sort`.

Do the same for **AgeGroup** (Youth=1, Young Adult=2, …) and **TransactionDay** (Monday=1 … Sunday=7).

---

## ✅ Final Checklist

- [ ] All 4 pages created
- [ ] All DAX measures working
- [ ] Slicers cross-filter all visuals on the page
- [ ] Conditional formatting applied on segmentation matrix
- [ ] Mobile layout set for each page
- [ ] File saved as `Bank_Customer_Insights.pbix`
- [ ] Export to PDF for portfolio: File → Export → PDF

---

*Project by: [Your Name] | Data: bank_transactions.csv | Tools: Python, Pandas, NumPy, Power BI*
