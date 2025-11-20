# 🌟 **Sales Data Analysis using Python & Pandas**

### 🧮 *Task 5 — Data Analytics on CSV Files*

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-yellow?logo=pandas" />
  <img src="https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
</p>

---

## 📁 **Project Overview**

This project analyzes a **Sales Dataset** using **Python, Pandas, and Jupyter Notebook/Colab**.
The goal is to extract **business insights**, visualize trends, and understand performance across categories, regions, and segments.

---

## 🔍 **Key Features**

✨ Load & explore CSV data
✨ Clean and preprocess data
✨ Summarize sales & profit
✨ Group data by Category, Region, Segment
✨ Visualize insights using Pandas plots
✨ Trend analysis using dates

---

## 📊 **Dataset Columns**

* **OrderID**
* **OrderDate**
* **CustomerID / CustomerName**
* **ProductID / ProductName**
* **Category / Sub-Category**
* **Region / Segment**
* **Sales, Quantity, Discount, Profit**

---

## 🚀 **Technologies Used**

| Tool                   | Purpose              |
| ---------------------- | -------------------- |
| 🐍 **Python**          | Programming          |
| 📊 **Pandas**          | Data analysis        |
| 📓 **Jupyter / Colab** | Notebook environment |
| 📈 **Pandas Plotting** | Visualization        |

---

## 🛠️ **Analysis Performed**

### ✔ **1. Data Loading**

```python
df = pd.read_csv("sales.csv")
```

### ✔ **2. Cleaning & Preprocessing**

* Converted `OrderDate` → datetime
* Extracted `Month`
* Checked null values & data structure

### ✔ **3. Insights Extracted**

#### 📌 Category-wise Sales

```python
df.groupby("Category")["Sales"].sum()
```

#### 📌 Region-wise Sales Distribution

```python
df.groupby("Region")["Sales"].sum()
```

#### 📌 Segment-wise Profit

```python
df.groupby("Segment")["Profit"].sum()
```

#### 📌 Monthly Sales Trend

```python
df.groupby("Month")["Sales"].sum()
```

---

## 📈 **Visualizations**

### 🔵 Category Sales — Bar Chart

```python
category_sales.plot(kind="bar", title="Sales by Category")
```

### 🟢 Region Sales — Pie Chart

```python
region_sales.plot(kind="pie", autopct="%1.1f%%")
```

### 🔴 Profit by Segment — Horizontal Bar

```python
segment_profit.plot(kind="barh")
```

### 🟣 Monthly Sales — Line Chart

```python
monthly_sales.plot(kind="line")
```

---

## 📦 **Project Structure**

```
📁 Sales-Analysis-Project/
│── 📄 sales.csv
│── 📓 Task5_Sales_Analysis.ipynb
│── 📘 README.md
```

---

## 🎯 **Final Outcome**

By completing this project, you practiced:

✔ Loading and understanding datasets
✔ Performing real-world data analysis
✔ Using groupby(), sum(), describe()
✔ Plotting with Pandas
✔ Extracting business insights from raw data

This is an essential beginner-to-intermediate data analysis task.

---

## 🧑‍💻 **How to Run**

1. Open **Jupyter Notebook / Google Colab**
2. Upload **sales.csv**
3. Open notebook file
4. Run all cells
5. Enjoy your charts and insights! 🎉

---

## ⭐ **Author**

**Kavya Patel**
💼 Data Science / Python Developer
📧 *[kavyapatel1952007@gmail.com](mailto:kavyapatel1952007@gmail.com)*

