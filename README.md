# 🛒 E-commerce Sales Analysis (PySpark)

![Python](https://img.shields.io/badge/Python-3-blue)
![PySpark](https://img.shields.io/badge/PySpark-Apache%20Spark-orange)
![Colab](https://img.shields.io/badge/Google-Colab-yellow)

An end-to-end PySpark pipeline that cleans e-commerce order data and analyses monthly, city-wise and category-wise revenue.

> **Note:** The data is synthetic and generated inside the notebook, for learning purposes.

## 🔄 Pipeline
`Raw CSV → Cleaning → Join → Aggregations → Window Function → Spark SQL → Parquet`

## ✨ What I did
- Removed duplicate orders and filled missing city values
- Joined orders with product data and calculated revenue
- Ranked top products per category using `dense_rank`
- Calculated category revenue share with Spark SQL
- Saved the output as Parquet, partitioned by month

## 📊 Key Insights
| Metric | Result |
|---|---|
| Top category | Electronics (86.94% of revenue) |
| Top product | Laptop |
| Top city | Hyderabad |

## 📈 Visualizations

### Monthly Revenue
<img width="630" alt="Monthly revenue bar chart" src="https://github.com/user-attachments/assets/35ca7428-6ca6-41f9-ad68-52a82f200711" />

### City-wise Revenue
<img width="630" alt="City-wise revenue bar chart" src="https://github.com/user-attachments/assets/1c9e37b7-61fc-4e2c-8ed1-238ab61eea3e" />

### Revenue Share by Category
<img width="447" alt="Category revenue share pie chart" src="https://github.com/user-attachments/assets/00714d8a-4491-4686-96b7-784885804ac8" />

## 🛠️ Tools
PySpark, Spark SQL, Matplotlib, Google Colab

## ▶️ How to Run
1. Open `ecommerce_sales_analysis.ipynb` in Google Colab.
2. Click **Runtime → Run all**.
