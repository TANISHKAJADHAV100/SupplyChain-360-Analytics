# SupplyChain 360 | Global Supply Chain & Business Intelligence

**An end-to-end supply chain analytics project** focused on delivery performance, sales, profitability, and business operations across global markets.

Analyzed **180,519 order item records** using Python, MySQL, Power BI, and Excel to identify operational inefficiencies, evaluate business performance, and generate actionable insights.

---
<img width="1262" height="681" alt="Screenshot 2026-12-20 225957" src="https://github.com/user-attachments/assets/ffe5b30c-ab00-4aba-aebc-ddb44a1a390f" />

## Project Overview

SupplyChain 360 examines key business and operational metrics to understand how effectively orders are delivered, which product categories and customer segments generate the most revenue, and where the business is experiencing losses.

The project combines data cleaning, exploratory data analysis, SQL-based KPI calculations, statistical testing, and interactive dashboard development to support data-driven decision-making.

## Tech Stack

- **Programming:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy
- **Database:** MySQL
- **Visualization:** Power BI
- **Spreadsheet Analysis:** Microsoft Excel
- **Statistical Analysis:** Hypothesis Testing, Correlation Analysis

---

## Key Performance Indicators (KPIs)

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

## Key Findings

### 1. Delivery Performance
- 54.83% of order items were delivered late, indicating a significant delivery performance issue.
- Second Class shipping recorded the highest average delay of 1.99 days.
- Standard Class shipments were on schedule on average.
- The remaining 4.29% of order items were cancelled.

### 2. Sales and Customer Segments
- The Consumer segment generated the highest sales, contributing approximately **$19.1 million** out of $36.78 million in total revenue.
- Europe and LATAM emerged as the leading markets.

### 3. Product Profitability
- 18.71% of order items generated a loss.
- Fishing, Cleats, Camping & Hiking, and Cardio Equipment were among the most profitable categories.

### 4. Overall Business Performance
- The business generated $3.97 million in profit.
- The overall profit margin was 10.78%, highlighting opportunities to improve profitability and reduce loss-making transactions.

---

## Business Questions

This analysis addresses the following business questions:

1. How frequently are deliveries delayed, and which shipping modes perform the worst?
2. Which product categories, customer segments, and geographical markets drive sales and profitability?
3. What percentage of order items generate losses?
4. How effectively is the business performing in terms of revenue, profit, and delivery efficiency?
5. What operational and business improvements can be identified from the data?

---

## Project Workflow

| Step | Analysis Performed |
|---|---|
| Data Preparation | Checked missing values, duplicates, and outliers; converted date columns into appropriate formats. |
| Exploratory Data Analysis | Examined distributions, trends, and category-, segment-, and market-level performance using Python. |
| SQL Analysis | Used MySQL queries to calculate KPIs and analyze business performance across different dimensions. |
| Statistical Analysis | Conducted one-sample t-test, independent t-test, one-way ANOVA, chi-square test, and Spearman correlation. |
| Dashboard Development | Created an interactive Power BI dashboard to monitor key performance indicators and business trends. |

---

## Business Recommendations

Based on the analysis, the following actions are recommended:

- **Improve Delivery Efficiency:** Investigate the reasons behind Second Class shipping delays and review delivery commitments where necessary.
- **Reduce Loss-Making Transactions:** Examine product pricing, discount strategies, and other factors contributing to unprofitable order items.
- **Monitor Operational KPIs:** Track late delivery rates and shipping performance regularly through the Power BI dashboard.
- **Optimize Product Strategy:** Prioritize consistently profitable categories while reviewing the performance of weaker categories.
- **Strengthen Business Decision-Making:** Use segment-wise and market-wise performance insights to identify opportunities for growth.

---

## Repository Structure

| File | Description |
|---|---|
| `Supply Chain Analysis1.0 (1).ipynb` | Python notebook covering data cleaning, exploratory analysis, and statistical tests. |
| `Supply_chain_Analysis_sql.sql` | MySQL queries for KPI calculations and business analysis. |
| `Supply chain Analysis Dashboard.pbix` | Interactive Power BI dashboard. |
| `Supply_Chain_analysis_Report_1.pdf` | Detailed project report. |

---

## How to Run This Project

**Prerequisites**

- Python installed
- MySQL Server and MySQL Workbench
- Power BI Desktop
- Required Python libraries

**1. Clone the repository**

```bash
git clone https://github.com/TANISHKAJADHAV100/SupplyChain-360-Analytics.git
cd SupplyChain-360-Analytics
```

**2. Install Python dependencies**

```bash
pip install pandas numpy matplotlib seaborn scipy
```

**3. Run the Python notebook**

- Open `Supply Chain Analysis1.0 (1).ipynb` in Jupyter Notebook.
- Place the cleaned dataset (`Supply_chain_Data_Cleaned.csv`) in the appropriate location.
- Update the dataset path in the notebook.
- Run all cells to reproduce the analysis.

**4. Run the SQL analysis**

- Create a database in MySQL.
- Import the cleaned CSV into a table named `supply_chain`.
- Execute the queries in `Supply_chain_Analysis_sql.sql`.

**5. Explore the Power BI dashboard**

- Open `Supply chain Analysis Dashboard.pbix` using Power BI Desktop.
- If prompted, update the data source path to the location of your dataset.

**Note:** The dataset is not included in this repository. You must obtain the cleaned CSV file separately to reproduce the analysis.

---

## Project Outcomes

Through this project, I applied data analytics techniques to a large supply chain dataset and developed practical experience in:

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- SQL-based business analysis
- Statistical hypothesis testing
- KPI development and performance measurement
- Interactive dashboard creation
- Translating analytical findings into business recommendations

---

## Author

**Tanishka Jadhav**  
Aspiring Data Analyst | B.Tech Computer Science and Engineering (2027)  
Deogiri Institute of Engineering and Management Studies

- **GitHub:** [TANISHKAJADHAV100](https://github.com/TANISHKAJADHAV100)
- **LinkedIn:** [Tanishka Jadhav](https://www.linkedin.com/in/tanishka-jadhav2204)

---

*If you find this project useful, feel free to explore the repository and share your feedback.*

© 2026 Tanishka Jadhav. All Rights Reserved.
