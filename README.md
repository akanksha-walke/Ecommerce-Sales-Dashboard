# 📊 PKB Ecommerce Sales Dashboard

A **Power BI Sales Analytics Dashboard** built on Indian e-commerce order data, providing deep insights into revenue, profitability, customer behaviour, and payment trends.

![Dashboard Preview](Dashboard_details.jpg)

---

## 🚀 Project Overview

This project analyses **500 orders** and **1,500 order detail records** to answer key business questions:

- Which states and customers generate the most revenue?
- Which product categories and sub-categories are most profitable?
- How does profit fluctuate month-by-month throughout the year?
- Which payment modes do customers prefer?

---

## 📁 Repository Structure

```
pkb-ecommerce-dashboard/
│
├── Orders.csv                  # Customer & order header data (500 rows)
├── Details.csv                 # Order line items with sales & profit (1500 rows)
├── Dashboard_details.jpg       # Screenshot of the Power BI dashboard

└── README.md                   # Project documentation (this file)
```

---

## 📂 Dataset Description

### `Orders.csv` — 500 rows, 5 columns

| Column        | Type   | Description                          |
|---------------|--------|--------------------------------------|
| Order ID      | String | Unique order identifier (e.g. B-26055) |
| Order Date    | Date   | Date the order was placed (DD-MM-YYYY) |
| CustomerName  | String | Name of the customer                 |
| State         | String | Indian state where order was placed  |
| City          | String | City of the customer                 |

### `Details.csv` — 1,500 rows, 7 columns

| Column       | Type    | Description                                      |
|--------------|---------|--------------------------------------------------|
| Order ID     | String  | Foreign key linking to Orders.csv                |
| Amount       | Integer | Total order value (₹)                            |
| Profit       | Integer | Profit earned on the order (₹)                   |
| Quantity     | Integer | Number of units sold                             |
| Category     | String  | Product category (Electronics, Clothing, Furniture) |
| Sub-Category | String  | Product sub-category (Printers, Saree, Tables…)  |
| PaymentMode  | String  | Payment method (COD, UPI, Credit Card, Debit Card, EMI) |

---

## 📊 Dashboard Highlights

### KPI Cards
| Metric          | Value   |
|-----------------|---------|
| Sum of Amount   | ₹438K   |
| Sum of Profit   | ₹37K    |
| Sum of Quantity | 5,615   |
| Sum of AOV      | ₹120.9K |

### Visuals Included

| Visual                    | Insight                                              |
|---------------------------|------------------------------------------------------|
| **Profit-Loss by Month**  | Bar chart showing monthly profit; losses visible in Aug, Sep, Oct, Dec |
| **Top States**            | Maharashtra leads in sales volume                    |
| **Quantity by Category**  | Clothing dominates at 62.62%; Electronics 20.55%; Furniture 16.83% |
| **Top Customers**         | Harivansh, Madhav, Madan Mohan, Shiva are top buyers |
| **Quantity by PaymentMode** | COD is most popular at 44%; UPI 21%               |
| **Profit by Sub-Category** | Printers and Bookcases are most profitable          |

### Filters / Slicers
- **Quarter filter**: Select All / Qtr 1 / Qtr 2 / Qtr 3 / Qtr 4
- **State dropdown**: Filter all visuals by state

---

## 🛠️ Tools Used

| Tool             | Purpose                          |
|------------------|----------------------------------|
| Power BI Desktop | Dashboard design & visualisation (free) |
| Microsoft Excel  | Data cleaning & inspection       |
| Python (optional)| EDA & statistical analysis       |

---


