# B2B Commercial Sales & Margin Analytics

An end-to-end Python data analytics project analyzing **500+ B2B industrial sales transactions** across multiple regions, product categories, customer segments, and sales representatives. Built with **Pandas, NumPy, and Matplotlib**, this pipeline cleans raw transactional data, computes commercial profitability KPIs, evaluates discount-induced margin erosion, and generates a 4-panel executive dashboard.

---

## Business Problem & Objectives

In B2B industrial sales, top-line revenue growth often masks profitability erosion caused by unstructured discounting and operational fulfillment delays. This project addresses four key commercial questions:
1. **Revenue & Growth Trajectory:** How does net revenue trend month-over-month across the 18-month period (`Jan 2025 – Jun 2026`)?
2. **Product Portfolio Performance:** Which industrial product categories drive the highest net revenue and gross profit?
3. **Discount-to-Margin Leakage:** At what discount threshold does deal profitability fall dangerously close to or below the **15% minimum margin floor**?
4. **Regional & Sales Rep Efficiency:** How do regions and sales representatives compare across total revenue generated and average order fulfillment speed?

---

## Tech Stack

* **Python 3.x**
* **Pandas:** Data ingestion, missing-value imputation, time-series period grouping, multi-dimensional `groupby` aggregations.
* **NumPy:** Vectorized financial modeling, conditional COGS allocation (`np.where`), and statistical summaries.
* **Matplotlib:** Multi-panel executive dashboard visualization and high-resolution chart export.

---

## Project Structure

```text
B2B-Sales-Analytics/
├── b2b_sales_data_500.csv          # Transactional B2B sales dataset (500 records, 10 features)
├── analyze_b2b_sales.py            # End-to-end data cleaning, KPI engineering & visualization script
├── dataset_analysis_summary.png    # Generated 4-panel Matplotlib executive dashboard
└── README.md                       # Project documentation and key findings
```

---

## Dataset Overview

The dataset (`b2b_sales_data_500.csv`) captures **500 B2B orders** spanning **January 2025 to June 2026** with the following schema:

| Column | Description |
| :--- | :--- |
| `Order_ID` | Unique transaction identifier (`ORD-10000` to `ORD-10499`) |
| `Order_Date` | Date of order placement (`YYYY-MM-DD`) |
| `Region` | Sales territory (`South`, `West`, `North`, `East`) |
| `Category` | Industrial product line (`Industrial Valves`, `Hydraulic Pumps`, `Automation Sensors`, `Control Panels`) |
| `Segment` | Customer account tier (`Enterprise`, `Mid-Market`, `SMB`) |
| `Sales_Rep` | Assigned account executive |
| `Units` | Order quantity |
| `Unit_Price` | Unit selling price (INR) |
| `Discount_Pct` | Discount rate applied (`0%` to `25%`) |
| `Fulfillment_Days` | Lead-to-fulfillment cycle time in days |

---

## Methodology & Analytics Pipeline

1. **Data Cleaning & Imputation:**
   * Audited missing entries across `Discount_Pct` (12 nulls) and `Fulfillment_Days` (10 nulls) and applied median imputation to preserve distribution integrity without distortion from extreme outliers.
2. **Feature Engineering (Vectorized Financial KPIs):**
   * `Gross_Revenue` $= \text{Units} \times \text{Unit\_Price}$
   * `Net_Revenue` $= \text{Gross\_Revenue} \times (1 - \text{Discount\_Pct})$
   * `COGS` $= \text{Gross\_Revenue} \times \text{Category COGS Ratio}$ (`55%` for *Automation Sensors*; `64%` for other industrial equipment)
   * `Gross_Profit` $= \text{Net\_Revenue} - \text{COGS}$
   * `Profit_Margin_Pct` $= \left(\frac{\text{Gross\_Profit}}{\text{Net\_Revenue}}\right) \times 100$
3. **Exploratory & Commercial Aggregation:**
   * Evaluated descriptive statistics (mean, median, standard deviation, quartiles) and aggregated KPIs across `Region`, `Category`, `Sales_Rep`, and `Discount_Pct` tiers.
4. **Executive Dashboard Visualization:**
   * Built a 2x2 Matplotlib dashboard displaying Monthly Net Revenue Trends, Category Revenue Comparison, Margin Compression by Discount Tier (with a 15% margin floor benchmark), and Sales Representative Revenue Rankings.

---

## Key Insights & Commercial Takeaways

* **Discount Margin Erosion:** Average profit margin drops steadily from **~38.4%** at `0%` discount to **~18.0%** at `25%` discount—demonstrating why discounts at or above `20%` require deal-desk approval to protect the **15% margin floor**.
* **Core Revenue Drivers:** **Industrial Valves** and **Hydraulic Pumps** generate the largest share of top-line revenue, while **Automation Sensors** deliver stronger unit margins due to lower relative COGS (`55%`).
* **Regional & Rep Visibility:** Combining revenue totals with average fulfillment days highlights high-performing territories and account reps while flagging operational bottlenecks where delivery times exceed the ~11-day average.

---

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sachin-dev23/B2B-Sales-Analytics.git
   cd B2B-Sales-Analytics
   ```

2. **Install required libraries:**
   ```bash
   pip install numpy pandas matplotlib
   ```

3. **Run the analysis script:**
   ```bash
   python analyze_b2b_sales.py
   ```
   This prints the summary statistics, regional breakdown, and discount-tier tables to the console and saves the visual dashboard as `dataset_analysis_summary.png`.

---

## Author

**Sachin R** — Data Analyst | Business Analyst | Sales Analytics Specialist  
* **GitHub:** [Sachin-dev23](https://github.com/Sachin-dev23)  
* **LinkedIn:** `sachin.analyst`  
* **Email:** sachis972@gmail.com
