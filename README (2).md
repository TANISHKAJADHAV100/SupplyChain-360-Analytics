# SupplyChain 360 | Global Supply Chain & Business Intelligence

<img width="1262" height="681" alt="SupplyChain 360 Power BI dashboard" src="https://github.com/user-attachments/assets/b24abf50-c170-4f2b-b66f-3e97cab7a50a" />

An end-to-end analysis of delivery performance, sales and profitability across global markets, using **Python, MySQL, Power BI and Excel** on 180,519 order item records.

## Key Findings

- **54.83%** of order items were delivered late.
- **Second Class** shipping had the longest average delay (**1.99 days**), while Standard Class was on schedule on average.
- **18.71%** of order items made a loss.
- The **Consumer** segment brought in the most sales ($19.1M of $36.78M).
- **Fishing, Cleats, Camping & Hiking and Cardio Equipment** were the most profitable categories.
- **Europe and LATAM** were the leading markets.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Order Items | 180,519 |
| Total Revenue | $36.78 Million |
| Total Profit | $3.97 Million |
| Profit Margin | 10.78% |
| Average Order Value | $559.45 |
| Late Delivery Rate | 54.83% |
| On-Time / Advance Delivery Rate | 40.88% |
| Average Shipping Delay | 0.57 Days |
| Loss-Making Order Items | 18.71% |

The remaining deliveries were cancelled.

## Business Questions

1. How often are deliveries late, and which shipping modes perform worst?
2. Which categories, segments and markets drive sales and profit?
3. How much of the business is loss-making?

## Approach

| Step | What was done |
|---|---|
| Data preparation | Checked missing values, duplicates and outliers; converted date columns |
| Exploratory analysis | Studied distributions, trends and category, segment and market performance in Python |
| SQL analysis | Calculated KPIs and breakdowns in MySQL |
| Statistical testing | One-sample t-test, independent t-test, one-way ANOVA, chi-square test and Spearman correlation |
| Visualisation | Built an interactive Power BI dashboard |

## Recommendations

1. Investigate why Second Class shipments miss their schedule, and revise the promised delivery time if needed.
2. Review loss-making items, especially their pricing and discounts.
3. Keep tracking late delivery rate by shipping mode on the dashboard.
4. Prioritise the most profitable categories and review the weaker ones.

## Repository Files

| File | Contents |
|---|---|
| `Supply Chain Analysis1.0 (1).ipynb` | Python cleaning, analysis and statistical tests |
| `Supply_chain_Analysis_sql.sql` | MySQL queries |
| `Supply chain Analysis Dashboard.pbix` | Power BI dashboard |
| `Supply_Chain_analysis_Report_1.pdf` | Project report |

## How to Run

1. The dataset is not included in this repository. You need the cleaned CSV (`Supply_chain_Data_Cleaned.csv`).
2. **Python:** install `pandas`, `numpy`, `matplotlib`, `seaborn` and `scipy`, update the CSV path in the notebook, then run all cells.
3. **SQL:** create the database, import the CSV into a table named `supply_chain`, then run the queries.
4. **Dashboard:** open the `.pbix` file in Power BI Desktop.

## Author

**Tanishka Jadhav**, aspiring Data Analyst

B.Tech Computer Science and Engineering, Deogiri Institute of Engineering and Management Studies (2027)

[GitHub](https://github.com/TANISHKAJADHAV100)

---

© 2026 Tanishka Jadhav. All Rights Reserved.
