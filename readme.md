# 📊 Task 7: Sales Summary Analysis using SQLite & Python

## 📌 Objective

The goal of this project is to analyze sales data by integrating SQL with Python.
We extract useful insights such as total quantity sold and total revenue, and visualize the results using charts.

---

## 🛠️ Tools & Technologies

* **Python**
* **SQLite (sqlite3)**
* **Pandas**
* **Matplotlib**
* **Google Colab**

---

## 📂 Dataset

A small dataset is created manually and stored in a SQLite database (`sales_data.db`).
The dataset contains:

* Product Name
* Quantity Sold
* Price
* Category

---

## ⚙️ Project Workflow

1. **Database Creation**

   * Created SQLite database using `sqlite3`
   * Designed a table named `sales`

2. **Data Insertion**

   * Inserted sample sales records into the database

3. **SQL Queries**

   * Used `GROUP BY` to calculate:

     * Total quantity sold per product
     * Total revenue per product
     * Category-wise revenue

4. **Data Analysis**

   * Loaded SQL results into **Pandas DataFrame**
   * Displayed structured outputs

5. **Data Visualization**

   * Created bar charts using **Matplotlib**
   * Visualized:

     * Revenue by Product
     * Revenue by Category

---

## 🧾 SQL Queries Used

### 🔹 Product-wise Summary

```sql
SELECT product,
SUM(quantity) AS total_qty,
SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
```

### 🔹 Category-wise Summary

```sql
SELECT category,
SUM(quantity) AS total_items,
SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY category;
```

---

## 📊 Output

* Console output showing summarized data
* Bar charts representing:

  * Revenue by Product
  * Revenue by Category

---

## 💡 Key Insights

* Electronics category generates the highest revenue
* Accessories have higher sales volume
* Products like **Laptop** and **Phone** contribute significantly to total revenue

---

## 🎯 Learning Outcomes

* Learned how to connect Python with SQLite
* Practiced writing SQL queries inside Python
* Understood data manipulation using Pandas
* Created visualizations using Matplotlib

---

## ❓ Interview Questions & Answers

**1. How did you connect Python to a database?**
Using `sqlite3.connect()` method.

**2. What does GROUP BY do?**
It groups rows with the same values to perform aggregate functions.

**3. How did you calculate revenue?**
Using `quantity * price` inside SQL.

**4. What does Pandas do?**
It helps in handling and analyzing structured data.

**5. What is the benefit of using SQL inside Python?**
It allows efficient data querying and analysis in one environment.

---

## 📁 Project Structure

```
├── Sales_Summary.ipynb
├── sales_data.db
├── sales_chart.png
├── README.md
```

---

## 🚀 Conclusion

This project demonstrates how SQL and Python can be combined for efficient data analysis and visualization. It provides a foundation for real-world data analytics workflows.

---
