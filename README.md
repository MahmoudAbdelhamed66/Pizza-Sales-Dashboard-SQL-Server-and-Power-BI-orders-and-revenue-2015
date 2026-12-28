
# 🍕 Pizza Sales Analysis: SQL Server + Power BI

A two-page interactive Power BI dashboard connected to a SQL Server database, covering a full year of pizza orders (2015).

## 🎯 Project Overview

The goal is to answer practical sales questions for a pizza business:

- How much revenue did we make, and from how many orders?
- Which days and months are busiest?
- Which categories and sizes drive revenue?
- Which pizzas sell best, and which ones need a second look?

### Headline results

| | Metric | Value |
|:---:|---|---:|
| <img src="assets/icon-revenue.svg" width="36" alt=""> | Total revenue | **$817,860** |
| <img src="assets/icon-avg-order.svg" width="36" alt=""> | Average order value | **$38.31** |
| <img src="assets/icon-pizzas.svg" width="36" alt=""> | Total pizzas sold | **49,574** |
| <img src="assets/icon-orders.svg" width="36" alt=""> | Total orders | **21,350** |
| <img src="assets/icon-avg-pizzas.svg" width="36" alt=""> | Average pizzas per order | **2.32** |

## 📊 Dashboard

### Overview

<img width="877" height="501" alt="image" src="https://github.com/user-attachments/assets/e0a5b1aa-16ed-4417-a57f-592d13a8d2aa" />


### Best & Worst Sellers

<img width="880" height="496" alt="image" src="https://github.com/user-attachments/assets/bd14fd40-6643-49a3-a24b-bfd9cf4af166" />


Both pages have three slicers: **order date**, **category** and **size**.

## 💡 Key Findings

- 📅 **Friday is the busiest day** with 3,538 orders, 35% more than Sunday (2,624), the quietest.
- 📈 **July is the peak month** with 1,935 orders. October is the lowest with 1,646.
- 📏 **Large pizzas bring in 45.9% of revenue.** XL and XXL together stay under 2%.
- 🏆 **The Thai Chicken Pizza is first in revenue but only fifth in quantity**, so it earns more per pizza ($18.32) than the overall average ($16.50).
- 🔻 **The Brie Carre Pizza is last in revenue, quantity and orders**, which makes it the first candidate for a menu review.

| Category | Revenue share | Pizzas sold |
|---|---:|---:|
| Classic | 26.91% | 14,888 |
| Supreme | 25.46% | 11,987 |
| Chicken | 23.96% | 11,050 |
| Veggie | 23.68% | 11,649 |

| Rank | 🏆 Top 5 by revenue | Revenue | 🔻 Bottom 5 by revenue | Revenue |
|:---:|---|---:|---|---:|
| 1 | The Thai Chicken Pizza | $43,434 | The Brie Carre Pizza | $11,588 |
| 2 | The Barbecue Chicken Pizza | $42,768 | The Green Garden Pizza | $13,956 |
| 3 | The California Chicken Pizza | $41,410 | The Spinach Supreme Pizza | $15,278 |
| 4 | The Classic Deluxe Pizza | $38,181 | The Mediterranean Pizza | $15,361 |
| 5 | The Spicy Italian Pizza | $34,831 | The Spinach Pesto Pizza | $15,596 |

## 🗄️ SQL Layer

[`sql/pizza_sales_views.sql`](sql/pizza_sales_views.sql) creates 17 views on `dbo.pizza_sales`:

| Group | Views | What they return |
|---|:---:|---|
| Base | 1 | All rows of the sales table |
| KPIs | 5 | Revenue, average order value, pizzas sold, orders, pizzas per order |
| Charts | 5 | Orders by day and month, sales share by category and size, pizzas sold by category |
| Rankings | 6 | Top 5 and bottom 5 by revenue, quantity and orders |

Example:

```sql
CREATE OR ALTER VIEW dbo.vw_KPI_2_Avg_Order_Value AS
SELECT SUM(total_price) / COUNT(DISTINCT order_id) AS Avg_Order_Value
FROM dbo.pizza_sales
```

The report reads the `pizza_sales` table directly, because pre-aggregated views cannot respond to slicers. The views are there to check the dashboard numbers against SQL.

## 🧩 Data Model

```text
Calendar (1) ────────── (*) pizza_sales
   Date                      order_date
```

- **`pizza_sales`**: order_id, order_date, quantity, total_price, pizza_size, pizza_category, pizza_name
- **`Calendar`**: built in Power Query, with Month and Day sorted in calendar order

### DAX measures

```dax
Total Revenue        = SUM(pizza_sales[total_price])
Total Orders         = DISTINCTCOUNT(pizza_sales[order_id])
Total Pizzas Sold    = SUM(pizza_sales[quantity])
Avg Order Value      = DIVIDE([Total Revenue], [Total Orders])
Avg Pizzas per Order = DIVIDE([Total Pizzas Sold], [Total Orders])
Sales %              = DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED(pizza_sales)))
```

The full model definition is in [`model/pizza_sales_model.tmdl`](model/pizza_sales_model.tmdl).



## 🚀 How to Run

1. In SQL Server, have a database named `Pizza DP` with the sales data in a table named `dbo.pizza_sales`.
2. Run `sql/pizza_sales_views.sql` in SQL Server Management Studio.
3. Open `powerbi/Pizza_Sales_Dashboard.pbix` in Power BI Desktop.
4. Go to **Transform data → Edit parameters** and set `ServerName` to your own server, for example `localhost\SQLEXPRESS`.
5. Click **Refresh**, then compare the five cards with the KPI views.

## 📁 Repository Structure

```text
├── README.md
├── assets/        banner and icons
├── model/         pizza_sales_model.tmdl
├── powerbi/       Pizza_Sales_Dashboard.pbix
├── screenshots/   overview.png, best-and-worst-sellers.png
└── sql/           pizza_sales_views.sql
```

## 👤 Author

**Mahmoud AbdElHamed**

[![GitHub](https://img.shields.io/badge/GitHub-MahmoudAbdelhamed66-14284B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MahmoudAbdelhamed66)

🔗 Earlier version of this analysis in Excel: [Pizza Sales Analysis Dashboard (Excel)](https://github.com/MahmoudAbdelhamed66/Pizza-Sales-Analysis-Dashboard-Excel-)

