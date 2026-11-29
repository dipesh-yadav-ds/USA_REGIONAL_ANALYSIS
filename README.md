# 📊 USA Regional Sales Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end data analytics project on **Acme Co.'s USA sales (Jan 2014 – Feb 2018)**: from raw multi-sheet Excel data through cleaning, feature engineering and exploratory analysis in Python, to an interactive three-page **Power BI** dashboard.

> **Goal:** identify the key revenue and profit drivers across products, channels, customers, states and regions, uncover seasonal patterns and outliers, and turn them into actionable business recommendations.

![Power BI dashboard preview](images/dashboard/01_executive_overview.png)

---

## 📌 Key Numbers at a Glance

| Metric | Value |
|---|---|
| Total Revenue | **$1.24 B** |
| Total Profit | **$461.8 M** |
| Overall Profit Margin | **37.4 %** |
| Orders (transactions) | **64,104** |
| Customers / Products / States | 175 / 30 / 47 |
| Period | Jan 2014 – Feb 2018 |

---

## 🗂️ Repository Structure

```text
USA_REGIONAL_ANALYSIS/
│
├── EDA_Regional_Sales_Analysis.ipynb   # Full Python analysis (ingestion → EDA → insights)
├── data/
│   ├── raw/Regional_Sales_Dataset.xlsx # Raw source workbook (6 sheets)
│   └── Sales_data_EDA_Exported.csv     # Cleaned, analysis-ready dataset (output of the notebook)
├── dashboard/
│   └── USA_Regional_Sales_Report.pbix  # Interactive Power BI report (3 pages)
├── images/                             # Notebook charts + dashboard/ screenshots
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🔄 Project Workflow

```text
Data Ingestion → Data Profiling → Cleaning & Wrangling → Feature Engineering
        → Exploratory Data Analysis → Business Insights → Power BI Dashboard
```

1. **Data Ingestion** – Loaded six related sheets from the source workbook: Sales Orders, Customers, Products, Regions, State-Region mapping and 2017 Budgets.
2. **Data Profiling** – Checked shapes, column structure, data types, missing values, duplicates and table relationships.
3. **Cleaning & Wrangling** – Fixed headers, merged tables, dropped redundant columns, standardised and renamed columns, and kept budgets only for 2017 orders.
4. **Feature Engineering** – Created `total_cost`, `profit`, `profit_margin_pct`, month fields (`order_month`, `order_month_name`, `order_month_num`) and geographic attributes (state name, US region, lat/lon).
5. **Exploratory Data Analysis** – 16 analyses covering time series, univariate, bivariate and multivariate views (see below).
6. **Power BI** – The cleaned dataset powers a three-page interactive report.

---

## 📈 Exploratory Analysis Highlights

### Monthly revenue trend
![Monthly revenue trend](images/01_monthly_revenue_trend.png)

Monthly revenue stays in a narrow **$23M–$26.5M** band with mild seasonality: **February** is one of the weakest months every year, while May and August are the strongest overall. The lowest month, February 2017 (≈$21.2M), is worth investigating.

### Sales by channel & revenue by region
<p float="left">
  <img src="images/05_sales_by_channel.png" width="38%" />
  <img src="images/09_revenue_by_region.png" width="60%" />
</p>

- **Wholesale** brings in **54 %** of revenue, **Distributor ~31 %** and **Export ~15 %**.
- **West** leads (~$372M), followed by **South** (~$335M) and **Midwest** (~$320M); **Northeast** trails (~$208M).

### Top products by revenue
![Top products](images/03_top_products_revenue.png)

**Products 26 and 25** stand out at ~$117M and ~$110M, well ahead of the rest of the top 10.

### Revenue by state
![Top states](images/12_top_states_revenue.png)

![Sales by state map](images/16_sales_by_state_map.png)

**California** leads with ~$229M, about twice the next state, followed by Illinois (~$111M), Florida (~$90M) and Texas (~$84M).

### Customers: top vs. bottom
![Top and bottom customers](images/10_top_bottom_customers.png)

### Order value distribution & correlations
<p float="left">
  <img src="images/06_order_value_distribution.png" width="62%" />
  <img src="images/15_correlation_heatmap.png" width="36%" />
</p>

- Order values are **right-skewed**: the median transaction is ~$14K, three quarters are below ~$27K, and a long tail reaches ~$79K.
- **Unit price** is the main driver of revenue (r ≈ 0.91) and profit (r ≈ 0.79).

### 2017 budget vs actual
![2017 budget vs actual](images/17_budget_vs_actual_2017.png)

Actual 2017 revenue (~$293.8M) is about **4.7x** the 2017 budget (~$62.7M), and every product sits between ~3.4x and ~6.3x. A gap this large and uniform suggests the budgets were set on a different basis, so the useful view is **relative**: Products 29, 6, 19 and 22 did best against budget, and Products 23, 30, 27 and 1 did worst.

More charts (seasonality, margins by channel, unit-price spread, customer segmentation) are in the [`images/`](images) folder and the notebook.

---

## 💡 Key Insights

- **Channel concentration:** over half of revenue depends on Wholesale; Export is the smallest channel but has the highest average margin (~37.9 %).
- **Uniform profitability:** average margins differ by less than 1 percentage point across channels (37.1 %–37.9 %) and most transactions have margins between 17 % and 58 %, with no strong link to unit price.
- **Product concentration:** two products (26 & 25) clearly lead revenue at ~$110M+ each, while the rest of the top 10 earn ~$52M–$78M.
- **Geographic concentration:** California alone generates ~$229M (18.5 % of revenue); the Northeast is the weakest region (16.9 %).
- **Customer concentration:** the top 10 customers each contribute ~$10M–$12.6M, about 2–3 times the bottom 10 (~$4M–$5M).
- **Budget vs actual (2017):** every product's revenue is ~3.4x–6.3x its budget, so the budgets need checking before they are used as targets; Products 23, 30, 27 and 1 performed weakest relative to budget.

## ✅ Recommendations

1. **Outlier strategy** – Review high-price outlier transactions (mainly Products 22, 15, 27, 7 and 2) separately when calculating averages.
2. **Margin uplift** – Apply pricing levers from top products to mid/low-tier products; reduce costs on underperformers.
3. **Export growth** – Invest in targeted overseas marketing and distributor partnerships to reduce reliance on Wholesale.
4. **Seasonal planning** – Plan promotions and inventory around the February dip and the May and August peaks, and investigate the February 2017 low.
5. **Regional focus** – Grow order volume in mid-tier states and the Northeast.
6. **Budget process** – Confirm how the 2017 budgets were built, then review the products that performed weakest against budget (Products 23, 30, 27 and 1).

---

## 📊 Power BI Dashboard

The report [`dashboard/USA_Regional_Sales_Report.pbix`](dashboard/USA_Regional_Sales_Report.pbix) has three pages with page navigation, bookmarks (Top 5 / Bottom 5) and slicers for **channel, region, month and year**.

### 1. Executive Overview & Trends
![Executive Overview & Trends](images/dashboard/01_executive_overview.png)

KPI cards (Revenue, Profit, Margin, Orders, Revenue per Order), monthly revenue and profit trends, the order-value distribution (one bar per value range, each transaction counted once) and unit price vs. profit margin.

### 2. Product & Channel Performance
![Product & Channel Performance](images/dashboard/02_product_channel_performance.png)

Best-selling and highest-margin products, customer positioning by revenue vs. margin, and revenue, profit and margin by channel.

### 3. Geographic & Customer Insights
![Geographic & Customer Insights](images/dashboard/03_geographic_customer_insights.png)

Top/bottom 5 customers and states (switchable with bookmarks), revenue and margin by region, and a profit-by-state map.

> To explore it interactively, download the `.pbix` file and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/dipesh-yadav-ds/USA_REGIONAL_ANALYSIS.git
cd USA_REGIONAL_ANALYSIS

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook EDA_Regional_Sales_Analysis.ipynb
```

**About the data:** the raw workbook is included at [`data/raw/Regional_Sales_Dataset.xlsx`](data/raw/Regional_Sales_Dataset.xlsx), so the notebook runs end to end from the repository root (in Google Colab it reads the original Google Drive path instead). The cleaned output, [`data/Sales_data_EDA_Exported.csv`](data/Sales_data_EDA_Exported.csv), is the dataset used by the Power BI report.

### 📝 Data notes
- **Each row is one transaction.** Every order number appears exactly 6 times in the source data, on different dates and with different delivery locations, so orders are counted as rows (64,104) and order value uses each row's revenue rather than grouping by order number.
- **Budgets** exist only for 2017, so budget values are blank for other years. Actual 2017 revenue is ~4.7x the total budget for every product, which suggests the budgets use a different basis; the notebook therefore compares products relative to each other.
- **2018** contains only January and February, so it is excluded from month-of-year seasonality charts.

---

## 🛠️ Tools & Technologies

- **Python** – Pandas, NumPy, Matplotlib, Seaborn, Plotly
- **Jupyter Notebook / Google Colab**
- **Power BI Desktop**

---

## 👤 Author

**Dipesh Yadav** – BSc (Hons) Data Science, Department of Computer and Computational Sciences, Nalanda University Centre, Neemrana

If you found this project useful, consider giving it a ⭐!

## 📄 License

This project is licensed under the [MIT License](LICENSE).
