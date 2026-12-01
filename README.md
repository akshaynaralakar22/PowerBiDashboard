# Power BI Dashboards Portfolio

Interactive Power BI dashboards built with dynamic charts, KPIs, slicers and filters to turn raw data into actionable business insights. Data preparation was done with Excel and Power Query, and calculations with DAX.

## Projects

| # | Project | Domain | Dashboard file | Dataset |
|---|---------|--------|----------------|---------|
| 1 | AI Impact on Jobs | Workforce / Technology | `AI_Impact_On_Job.pbix` | `AIjobimpact.xlsx` |
| 2 | Cafe Sales Dashboard | Retail / Food & Beverage | `Cafe_Dashboard.pbix` | `Cafesales.xlsx` |
| 3 | E-Commerce Dashboard | E-Commerce | `E_Commerce_Dashboard.pbix` | `ECommerce_dataset.xlsx` |

## Tools Used

- **Power BI Desktop**: dashboard design, interactive visuals, slicers and filters
- **Power Query**: data cleaning and transformation
- **DAX**: calculated columns and measures (KPIs)
- **Excel**: source datasets

---

## 1. AI Impact on Jobs

**Objective:** Analyse how AI is affecting jobs across roles and industries. Which industries are most exposed to automation, and where are jobs growing?

**Dataset:** `AIjobimpact.xlsx` | 120 records, 6 industries, 39 locations

**Key Insights:**
- **Manufacturing** has the highest average automation risk (75%) and is the only industry with a projected decline in job openings (-12% by 2030).
- **IT** shows the strongest growth (+59% openings by 2030), the highest remote-work ratio (70%) and the highest average salary ($94K).
- **Healthcare** has the lowest automation risk (27%).
- Total openings across all industries are projected to grow from 1.85M (2024) to 2.30M (2030), about +24%.

**Dashboard includes:** average salary and projected-openings cards, decomposition tree (job status, AI impact level, industry), average salary, automation risk and remote-work ratio by industry, projected openings funnel, location slicer.

**Dashboard Preview:**

![AI Impact Dashboard](ai_impact.png)

---

## 2. Cafe Sales Dashboard

**Objective:** Track cafe sales performance, including top products, revenue trends and customer buying patterns. Which products and times of day drive the most sales?

**Dataset:** `Cafesales.xlsx` | 200 orders, Jan-Jun 2025

**Key Insights:**
- Total revenue of ₹1.11 lakh, with an average order value of ₹555.55.
- **Evening** is the peak period with 38.6% of revenue (about ₹43K); Morning is the lowest at 17.1%.
- **Fries, Pizza and Burger** together contribute about 65% of revenue.
- Monthly revenue grew from ₹12K (Jan) to ₹30K (Jun), about 2.6x.
- **Cash** is the most used payment method (41%).

**Dashboard includes:** total sales and average sale cards, sales by product, sales by month, time-of-day donut, decomposition tree (product, time of day), payment-method chart, product slicer. Page 2 contains the written insights and recommendations.

**Dashboard Preview:**

![Cafe Dashboard](cafe.png)

---

## 3. E-Commerce Dashboard

**Objective:** Monitor e-commerce performance, including sales, orders, categories and customer trends. Which categories, countries and customers generate the most revenue, and how healthy is order fulfilment?

**Dataset:** `ECommerce_dataset.xlsx` | 200 orders, 150 customers, 7 countries

**Key Insights:**
- Total revenue of 105.7K, with an average order value of 528.55.
- **Home** (38.5%) and **Electronics** (27.9%) generate about 66% of revenue.
- **USA** is the top market with 36% of revenue; **Credit Card** is the most used payment method (55%).
- 85% of orders are delivered, only 1.6% are returned or cancelled, and 98% of reviews are positive.

**Dashboard includes:** total revenue and average order value cards, total amount by country, category funnel, payment-method pie, monthly trend, gender donut, country slicer.

**Dashboard Preview:**

![E-Commerce Dashboard](ecommerce.png)

---

## Process

1. **Data cleaning:** removed duplicates, handled missing values and fixed data types using Power Query
2. **Data modelling:** prepared the data for analysis and created relationships where needed
3. **DAX measures:** built KPIs such as total sales, averages and growth
4. **Visualisation:** designed interactive dashboards with charts, slicers and filters
5. **Insights:** interpreted the visuals to draw business conclusions

## How to View

1. Download the `.pbix` file of the project you want to open.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free for Windows).
3. Use the slicers and filters to explore the data.

You can also view the dashboard screenshots above without installing anything.

## Author

**Akshay Naralakar**
Data Analyst | Excel · SQL · Power BI · Python

- Email: [naralakarakshay22@gmail.com](mailto:naralakarakshay22@gmail.com)
- LinkedIn: [akshay-naralakar](https://www.linkedin.com/in/akshay-naralakar-962a47418)
- Portfolio: [Akshay Data Analyst Portfolio](https://akshaynaralakar22.github.io/Akshay-Data-Analyst-Portfolio/)
- Python Project: [Retail Sales Analysis](https://github.com/akshaynaralakar22/Retail_Sales_Analysis)
- GitHub: [akshaynaralakar22](https://github.com/akshaynaralakar22)
